# Kafka Concepts and Architecture

This note uses Apache Kafka **4.1** official documentation, matching the existing workspace command reference's 4.1.2 CLI-source baseline. The 4.1 documentation is an older release. The deployed Kafka version, metadata mode, client configuration, authorization policy, retention settings, and topology are unknown; compatibility with the deployment is unverified. Kafka 4.x uses KRaft, while older deployments may use ZooKeeper. See [Apache Kafka 4.1 documentation](https://kafka.apache.org/41/) and [KRaft versus ZooKeeper](https://kafka.apache.org/41/getting-started/zk2kraft/).

## Purpose and Components

Kafka is a distributed event-streaming platform. **Producers** publish events to topics; **consumers** fetch and process events from topics. A **broker** is a server process that stores partition data, serves producer and consumer requests, and participates in replication. A Kafka cluster contains a collection of brokers.

The main objects and roles are:

- **Event (record or message):** a key, value, timestamp, and optional headers.
- **Topic:** a named, logical stream of events, such as `payments` or `order-events`.
- **Partition:** an append-only, ordered log that is the unit of storage and client parallelism within a topic.
- **Replica:** a copy of a partition on another broker.
- **Partition leader:** the replica that accepts writes and normally serves reads for that partition.
- **Follower replica:** a replica that copies the leader's log.
- **Consumer:** a client that fetches records and tracks an offset position.
- **Consumer group:** a set of consumers sharing a `group.id` and cooperating on partition assignments.
- **Offset:** the position of a record or the next position within a partition; it is not a globally unique sequence across a topic.
- **Controller metadata quorum:** in KRaft, the Raft-based control plane that manages cluster metadata. It is separate from the replication of a topic partition.

The official [Kafka introduction](https://kafka.apache.org/41/getting-started/introduction/) describes these objects and the producer, consumer, broker, topic, and partition model.

## How the Components Interact

A common self-managed KRaft flow is:

1. A client gets cluster metadata from a broker listed in `bootstrap.servers`.
2. The metadata describes the topics and partitions and identifies each partition's leader broker.
3. A producer sends a record to the partition selected by its key or partitioning policy.
4. The partition leader appends the record to its log and replicates it to configured follower replicas.
5. Consumers fetch from partition leaders, track their positions, and commit offsets as recovery checkpoints.
6. A consumer group coordinates which subscribed partitions are assigned to which consumers.

All brokers can answer metadata requests; this is why a bootstrap list need not contain every broker. It does require at least one usable contact. A client refreshes metadata and re-contacts available endpoints when leadership or broker membership changes. The [Kafka design](https://kafka.apache.org/41/design/design/) and [Kafka protocol](https://kafka.apache.org/41/design/protocol/) pages explain metadata, producer routing, and partition fetching.

In KRaft mode, controllers manage metadata through a Raft quorum, while brokers handle client data traffic and partition replication. A combined node can perform both roles, subject to deployment configuration. In ZooKeeper deployments, an external ZooKeeper ensemble historically supplied coordination and metadata rather than the KRaft quorum. This mode difference is version-specific: do not assume ZooKeeper metrics or configuration exist in a KRaft cluster.

## Kafka Producers

A **producer** is a Kafka client that serializes application records and sends them to topic partitions. The Java Kafka producer is thread-safe and shares one sending, batching, and I/O pipeline among callers. The producer also contains a record accumulator, per-partition buffers, a network I/O thread, metadata cache, and retry state. Sharing one well-sized producer instance is generally preferable to creating a producer per thread. It must be closed when an application or process shuts down so that pending sends and resources are handled according to the client's close timeout and transaction state. See [KafkaProducer Javadoc](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html).

Other producer libraries expose similar concepts, but names and exact defaults may differ. The details below describe the Java 4.1 producer baseline and should be checked against the deployed client version.

### Publishing Flow

The normal asynchronous publish flow is:

1. The application creates a `ProducerRecord` containing a topic, optional key and partition, value, optional headers, and optional timestamp.
2. The key and value serializers convert objects to bytes.
3. The partitioner chooses an explicit partition, derives it from the key, or applies the library's no-key policy.
4. The record enters a per-partition batch in the producer accumulator. `send()` returns a future or invokes a callback later; it does not mean the broker has accepted the record.
5. The I/O thread sends a batch to the partition leader. The broker appends it and, for acknowledged sends, responds according to `acks` and replication rules.
6. The callback or future reports success with record metadata or reports a final failure. Automatic retries may continue in the interim.

Record metadata identifies the topic, partition, offset, timestamp, and other delivery information. A callback's success, rather than `send()` returning, is the point to treat as broker-acknowledged for ordinary asynchronous publishing. Application code must retain the returned future or provide a callback and handle rejection, timeout, retry, and shutdown paths.

Illustrative Java-style control flow is:

```text
ProducerRecord -> serialize -> choose partition -> accumulator/batch
                                      |
                                      v
                       partition leader -> append/replicate -> ack or retry/final error
                                      |
                                      v
                             callback/Future result
```

This is a concept flow, not a command or executable example.

### Partition and Key Choices

Partition choice controls parallelism and ordering:

- **Explicit partition:** the application chooses the partition. It bypasses normal key-hash and sticky partition selection; application responsibility includes partition-count changes and valid partition numbers.
- **Keyed record:** the Java 4.1 default partitioner hashes a non-null key by its serialized bytes to a partition. Stable serialized keys let all records for that key append to the same partition. The mapping is dependent on the topic's partition count and partitioner behavior.
- **Null key:** the Java 4.1 default partitioner uses sticky partitioning. It fills a partition until the batching condition changes the sticky partition, then moves to another available partition. Thus, `null` key order is the append order to each partition, not a total order for all partitions or a round-robin contract across old clients.
- **Custom partitioner:** a custom implementation can use application-specific rules. It must be inspected and tested because neither the partition count nor a key hash is guaranteed to be suitable for every workload.

Use a key when records for the same business entity must be processed in local partition order. Common examples are account ID, order ID, or device ID. Use a null or distribution-oriented key only when cross-key ordering is unnecessary. Do not include sensitive identifiers in support output or incident logs; a stable, non-sensitive surrogate key is preferable.

Partition key choices create tradeoffs:

| Choice | Benefit | Risk |
| --- | --- | --- |
| Stable account/entity key | Keeps entity events together and ordered | Hot account can overwhelm one partition and consumer |
| Random or null key | Spreads records across partitions | No application-level key order |
| Explicit partition | Complete application control | Harder scaling; partition changes require a migration plan |
| Custom partitioner | Encodes a domain routing policy | Inconsistent behavior across clients and partition-count changes |

Changing partition count does not rewrite existing records or move their keys. Existing keys can map differently after the mapping calculation changes. Verify key bytes rather than a human-readable key's assumed Java or JSON representation, and verify that all producers use compatible serialization.

### Ordering and Concurrency

Kafka guarantees append order in a partition. Ordering is not a guarantee across partitions, and it may be visible differently to transactional consumers. A producer will preserve record order for a partition as long as retry/partitioning behavior permits it. Idempotence is required to retain that ordering guarantee if retries and in-flight requests could otherwise reorder records.

With the Java producer, idempotence in Kafka 3.0 and later is enabled by default unless conflicting settings are supplied. Its relevant constraints are `acks=all`, `retries` greater than zero, and `max.in.flight.requests.per.connection` no greater than 5. Kafka 4.1 documentation states that the default `max.in.flight.requests.per.connection` is 5. Do not disable idempotence merely to reduce latency. Older brokers or clients may not support every guarantee or setting.

Several application patterns can break an application's intended sequence even when Kafka storage order is intact:

- multiple producer instances send the same key;
- application threads intentionally send out of business-event order;
- partition count changes or custom routing changes the partition;
- retries without idempotence are combined with conflicting ordering settings;
- a consumer processes partitions concurrently without restoring a partition-key sequence;
- transaction abort or read_committed isolation hides or changes what a consumer sees.

For a key-based workflow, define the producer call order, expected partition mapping, and failure/recovery behavior. Kafka cannot infer that “payment 2” should follow “payment 1” from timestamps or keys unless the producer and partition routing make them ordered.

### Acknowledgments and Durability

The producer `acks` setting describes when a produce request is considered acknowledged:

- `acks=0`: the producer does not wait for a broker acknowledgment. This minimizes acknowledgment latency but provides no broker write confirmation and can lose records.
- `acks=1`: the partition leader acknowledges after it has written the record locally. This is faster than `all`, but a leader failure can lose the record if it was not received by followers.
- `acks=all` (or `-1`): the leader waits for all in-sync replicas to acknowledge. It is the strongest producer acknowledgment and, together with topic replication and ISR policy, improves durability.

Kafka 4.1 documents `acks=all` as the default Java producer setting and idempotence as enabled by default. Acks are not by themselves a backup or disaster-recovery strategy. Check:

- topic replication factor;
- topic `min.insync.replicas`;
- current ISR count and under-replicated partitions;
- rack or availability-zone placement;
- disk persistence, broker failure, and cluster failure-domain policy;
- producer and broker timeouts;
- whether the application also requires local database or downstream write durability.

If `acks=all` is used with `min.insync.replicas=1`, acknowledgment can still require only the leader from an ISR of one; this is less durable than `min.insync.replicas=2` with a replication factor of at least three. Exact default and availability behavior is deployment and broker-version dependent. The Kafka Javadoc recommends replication factor at least three and `min.insync.replicas=2` for transactional topic durability.

Writes go to the OS page cache and the broker log before acks can complete. The presence of page cache does not replace replication or an explicit storage/recovery policy. Physical disk-flush behavior, fencing, controller quorum, disk health, and data-center outages must be assessed separately.

### Retries, Idempotence, and Delivery Scope

An ordinary Kafka producer can retry transient errors automatically. Java 4.1 retries default to `Integer.MAX_VALUE`, and Kafka recommends controlling retry behavior with `delivery.timeout.ms` rather than changing `retries` directly. `delivery.timeout.ms` bounds the time for sending, batching, acknowledgment, and retriable failures. It should exceed `linger.ms + request.timeout.ms` as a configuration relationship.

Retrying a broker failure can resend a record. Idempotence assigns producer epoch and sequence numbers and lets the broker reject duplicate appends for a producer session and partition sequence. It prevents internal Kafka retries from creating duplicate records. It does **not**:

- deduplicate application-level resends after process restart or a separate producer instance;
- provide exactly-once processing in an external database or API;
- guarantee that application business work will not repeat;
- preserve duplicates across a producer session or cluster migration where the producer sequence state is reset.

The Kafka Javadoc describes idempotence as session-local. If a send fails with no retry or application recovery path, shut down or isolate the producer and reconcile record metadata and downstream state rather than blindly retrying the original application operation. Blind application retries are not deduplicated merely because the producer is idempotent.

Delivery terms must be matched to both Kafka and application behavior:

- **At most once:** possible if retries are disabled and records or offsets are handled in a way that avoids replay. Kafka design can also be used to implement this, but application loss is possible.
- **At least once:** Kafka retries and/or offset recovery can deliver or process a record more than once.
- **Effectively exactly once inside Kafka:** idempotent or transactional producer guarantees for broker-visible records.
- **End-to-end exactly once:** additionally requires transactional consumer offsets and downstream effects or an external deduplication/idempotency mechanism.

### Transactions

A Kafka **transaction** atomically commits or aborts a set of sends across multiple topics and partitions as seen by read_committed consumers. One producer can have one open transaction at a time. Configure a stable `transactional.id`, call `initTransactions()`, begin, send, then commit or abort. Setting `transactional.id` implies idempotence. The Javadoc requires invoking `initTransactions()` exactly once before other transactional calls for that producer instance.

A practical transaction lifecycle is:

1. initialize the transactional producer;
2. begin a transaction;
3. send records to one or more partitions;
4. optionally include consumer offsets with `sendOffsetsToTransaction()` for read-process-write jobs;
5. commit after all sends and required application checkpoints succeed;
6. abort when an application or producer error makes the batch invalid.

Producer fencing ensures that an old producer with the same `transactional.id` is prevented from continuing after a newer or replacement instance is initialized. A producer fenced exception, out-of-order sequence, or authorization failure is generally not a recoverable state for that producer instance; close and replace or restart it. The Javadoc says that after a `KafkaException`, abort the transaction and retry when appropriate, while unrecoverable exceptions require closing the producer.

Transactions are not a distributed transaction spanning Kafka and an external database. Use a pattern such as Kafka+transactional offsets, an outbox table, inbox/deduplication store, or an external idempotency key to coordinate business state outside Kafka. Transactions also require read_committed consumers for the full Kafka-side visibility guarantee; `read_uncommitted` consumers can observe aborted transaction markers or associated data depending on when and how they fetch.

Transactional metadata and transaction state consume cluster resources. The transaction state replication, state log, transaction timeout, producer `transaction.timeout.ms`, and broker recovery behavior are deployment-dependent. Verify supported client/broker versions; the Java Javadoc states that transaction APIs require Kafka 0.11 brokers or newer.

### Batching and Latency

Kafka batching reduces network requests, disk-write fragmentation, and small I/O operations. The Java producer buffers unsent records by partition. Important controls are:

- `batch.size`: upper bound for an accumulated partition batch. It is not a total cluster or producer memory limit.
- `linger.ms`: how long the producer waits for a batch to fill. Kafka 4.1 producer configuration documents a 5 ms default, changed from 0 in Kafka 4.0. Other clients or older versions may differ.
- `buffer.memory`: total memory available for producer buffering.
- `max.block.ms`: maximum time record send or metadata operations may block while the buffer or metadata is unavailable.
- `compression.type`: compression used for batches.
- `max.request.size` and broker/topic limits: upper boundaries that can reject or constrain a send.

`linger.ms=0` does not guarantee one record per request: nearby records can still batch. Increasing linger or batch size usually trades a small amount of latency for fewer, more efficient requests and higher throughput. It can increase tail latency, buffer pressure, and delay in low-volume topics. Broker backpressure can cause an effective linger longer than the client setting.

Buffer exhaustion appears as blocked `send()` calls or `BufferExhaustedException` behavior after `max.block.ms`. It often means application production is faster than network, broker, or acknowledgment capacity, or that one partition is bottlenecked. Enlarge buffers only after diagnosing the producer and broker bottleneck; a larger buffer does not increase broker throughput and can increase memory retention and recovery loss.

Compression reduces transfer and log size for compressible payloads but consumes CPU and can increase a record or batch's processing cost. Broker and consumer decompression behavior, compression format support, and version compatibility are deployment concerns.

### Producer Troubleshooting

Start with producer metrics and separate application, client, network, metadata, leader, and replica symptoms:

| Symptom | Check |
| --- | --- |
| `send()` or close is slow/blocking | `buffer.memory`, `max.block.ms`, metadata reachability, `linger.ms`, broker acknowledgments, thread/future handling |
| `BufferExhaustedException` or dropped records | production vs acknowledgment rate, broker capacity, partition skew, `delivery.timeout.ms`, buffer size and memory |
| `TimeoutException` or delivery expiration | `linger.ms`, `request.timeout.ms`, `delivery.timeout.ms`, broker/network latency, ISR count, leader availability |
| `NotLeaderOrFollowerException`/leader changes | metadata refresh, listener reachability, broker restarts or elections, advertised addresses |
| `NotEnoughReplicas` or ISR timeout | follower lag, disk/network/broker health, replication factor, `min.insync.replicas` |
| authentication or authorization failures | listener, TLS/SASL settings, ACL principal and topic Describe/Write permissions |
| duplicated records | application-level retries, producer retries without idempotence, process restarts, duplicate external submission |
| missing or reordered key records | key serialization, partition count/custom partitioner, multiple producer instances, application send order, retries |
| low throughput despite idle brokers | one partition/key hotspot, oversized linger/batch, compression cost, network limits, acks, skewed key distribution |
| aborted or invisible transaction records | consumer isolation level, transaction timeout/state, fence/abort state, transaction state log health |

Useful Java producer metrics include `record-send-rate`, `record-error-rate`, `record-retry-rate`, `request-rate`, `request-latency-avg/max`, `batch-size-avg/max`, `buffer-available-bytes`, `buffer-exhausted-rate`, `produce-throttle-time-avg/max`, and per-topic send/error/retry metrics where exposed. Kafka 4.1 monitoring defines producer and topic metric names. Metric availability and names vary by client library and version.

Triage in this order:

1. confirm the client and broker versions, `client.id`, topic, partition, event key type, and authorization;
2. correlate callback/future errors with topic partition and timestamp;
3. inspect metadata and partition leader for the failing partition;
4. check producer `acks`, ISR, replication, delivery timeout, and retry behavior;
5. check buffer, batch, record size, compression, broker/network throughput, and disk health;
6. separate Kafka acknowledgment problems from application/database/API or downstream processing failures;
7. if transactions are used, verify `transactional.id`, fencing, transaction state, and read_committed consumer settings.

Do not replay an entire partition or resend all future by merely changing retries or partition count. Such actions can duplicate externally visible events or change key locality. Use partition and offset metadata, callback/future error type, and an application replay/deduplication plan.

## Topics and Records

A topic is a logical stream, not a queue owned by one consumer or a directory containing independent files. Kafka treats a topic as a collection of partition logs. A topic can have many producers and many consumer groups, and a record is not removed merely because a consumer fetched it.

The key influences partition choice. Kafka's normal behavior commonly keeps all records with the same key on the same partition and therefore in key-based append order. However, the exact partitioning rule depends on the producer, partitioner, topic partition count, record timestamp, and client/library behavior. Null or missing keys are often assigned through an availability-aware or round-robin policy. Changing the partition count or custom partitioner can alter key-to-partition mapping. The result should not be described as an ordering guarantee for an entire topic.

**Retention and compaction are separate from consumption.** Kafka retains data according to topic policy, and the policy can differ for different topics. A retention policy determines how old records or size-limited data become eligible for deletion. A compaction policy can preserve at least the latest value for a key and remove older records when segment compaction is eligible. Both are server-side policies, not consequences of consumer progress. Cross-check actual topic configuration rather than assuming a default or a retention period. See [basic topic operations](https://kafka.apache.org/41/operations/basic-kafka-operations/) for partition and topic behavior.

Offsets are partition-local. A record at offset 12 in partition 0 is not comparable to record 12 in partition 1. Offsets can contain gaps because transactions, aborted records, compaction, deletion, or administrative actions can cause a consumer to observe jumps. `position()` means the offset of the next record the consumer expects from a partition. A **committed offset** is the recovery checkpoint stored by the group or application. It is not proof that a database transaction, API call, email, or downstream business action completed.

Illustratively, consider a topic with two partitions:

| Partition | Records in append order |
| --- | --- |
| 0 | key=A offset 0, key=A offset 3, key=B offset 5 |
| 1 | key=C offset 1, key=C offset 4, key=D offset 6 |

The table is deliberately simple: real offsets need not be consecutive. Records A are ordered within partition 0, and C records are ordered within partition 1, but Kafka does not provide one total global order across both partitions.

## Partitions

A partition is the fundamental unit of ordering, parallelism, storage, replication, and assignment.

### Ordering

Kafka guarantees append order within a partition. This means a consumer sees the records of that partition as Kafka stored them, subject to transaction visibility and the consumer's isolation configuration. Kafka does not guarantee an application-defined time order across partitions, even if record timestamps appear to be ordered.

For key-based workflows, producers should use a stable key that matches the required locality. For example, all events for one account can go to the same partition, so the consumer processing that partition sees account events in append order. This does not make records for different account keys globally ordered, and it can create hotspots if a key has disproportionate volume.

### Partition Count and Parallelism

Each partition can be handled by only one active consumer in one consumer group for dynamic partition assignment. Therefore, one group with 10 partitions has at most 10 useful partition processing tasks even if 20 consumer instances start. Extra consumers remain connected but may have no partitions; in a multi-topic group, assignment is also constrained by each member's subscriptions. The same partition can be processed independently by different consumer groups.

Increasing partition count can improve parallelism and topic throughput, but it is not cost-free. It increases broker metadata, replication traffic, file and open-resource pressure, leader and controller work, and the number of assignments to manage. Partition count also affects key partitioning: adding partitions to a key-hashed topic can change which existing keys map to a partition. The Kafka 4.1 [basic operations page](https://kafka.apache.org/41/operations/basic-kafka-operations/) explicitly warns that adding partitions does not redistribute existing data and that Kafka 4.1 does not support reducing partitions.

Partitions are not the same as application threads. A partition can supply records to a consumer process, and that process may use one or several internal workers. Conversely, a highly concurrent application must still respect the partition as the unit of per-key ordering.

### Replication and In-Sync Replicas

Every partition has a replica set. One replica is the leader and the others are followers. A follower fetches the leader's log; if it keeps up within configured cluster and replica rules, it can be in the **in-sync replica (ISR)** set. ISR is not simply “all replicas still running.” It is a cluster-maintained status based on replication progress and broker configuration.

The leader accepts the partition's writes and is also the fetch source for clients when they read normally. If it fails, another replica becomes leader. The replica set and leader are tracked in topic/partition metadata, not in a consumer group.

Replication factor and acknowledgment settings describe different parts of durability:

- **Replication factor:** how many broker replicas can hold the partition.
- **ISR:** the replicas currently caught up enough to participate in the partition's synchronous-replica rules.
- **Producer `acks`:** how the producer interprets write confirmation.
- **Topic `min.insync.replicas`:** one of the cluster/topic conditions used to decide whether an acknowledgment policy can accept a write.

These values must be checked together. Replication factor 3 alone does not prove that a write reached all three replicas or that it can survive every failure scenario. Conversely, a replica being listed is not the same as it being in ISR. The [Kafka design page](https://kafka.apache.org/41/design/design/) describes partition leader routing and replication, while topic and broker configuration documentation should be consulted for exact installed setting names and semantics.

Illustrative triage: if a producer receives errors or sees elevated failures, separate (a) leadership availability, (b) the number and state of ISR replicas, (c) producer acknowledgment and delivery timeout settings, and (d) controller and broker network health. “The broker is reachable” proves only that endpoint connectivity worked; it does not prove that the partition's leader or all required replicas are healthy.

### Replication Lifecycle, Tradeoffs, and Failure Behavior

For each partition, the leader appends writes and followers fetch from that leader and append the same ordered log. A follower is in the **ISR** only while it is registered as live and sufficiently caught up under the cluster's replication rules; a broker being reachable does not by itself prove it is in ISR. In Kafka's replicated-log model, the leader advances the committed boundary when the current ISR has replicated the write. Consumers do not read records beyond that replication boundary. This does not mean every record is part of a successfully committed Kafka transaction: `read_uncommitted` consumers can see records from aborted transactions, while `read_committed` consumers apply transaction-visibility rules as well. Thus, replication is a broker-to-broker data-plane process; it is separate from controller metadata quorum health and from consumer-group membership.

The durability/availability tradeoff depends on the **current ISR**, not just the configured replication factor:

- With `acks=all` (also expressed as `-1`), the producer waits for the current ISR to acknowledge. “All” means all replicas currently in ISR, not necessarily every replica assigned to the partition.
- `min.insync.replicas` sets the minimum ISR size for a write using `acks=all`. If the ISR falls below it, the broker rejects the write rather than acknowledging it with fewer replicas. A higher minimum improves the number of copies required for acknowledgment, but reduces write availability during replica failures.
- `acks=1` confirms the leader's local append without waiting for followers; `acks=0` does not wait for a broker acknowledgment. Neither gives the producer the same confirmation as `acks=all`.

Illustrative case (not a recommended deployment setting): for replication factor 3 and `min.insync.replicas=2`, writes using `acks=all` can continue while two replicas remain in ISR. If the ISR shrinks to one, those writes fail until enough replicas recover or the configuration changes. Lowering the minimum to restore writes weakens the required replication at acknowledgment time; weigh that against the business impact of write unavailability rather than treating it as a routine fix. The broker may still replicate writes accepted with weaker `acks` asynchronously, and consumer visibility follows Kafka's committed-log rules rather than being equivalent to the producer's acknowledgment response.

If a leader fails, the controller can elect an eligible in-sync replica and clients refresh metadata. This usually creates a brief interruption; writes and reads resume only when leadership and the relevant availability conditions are satisfied. If no eligible ISR replica is available, the partition can remain unavailable. **Unclean leader election** is the availability-versus-consistency exception: permitting an out-of-sync replica to lead can restore service sooner, but its shorter log can truncate previously committed data. Kafka 4.1 documents unclean election as disabled by default; confirm the deployed broker's actual setting rather than relying on that baseline. A replication factor of three is not a guarantee against simultaneous loss of all copies, correlated rack/zone failure, disk loss, operator error, or a cluster-wide incident; replicas are not an independent backup.

For support, compare the affected partition's leader, assigned replicas, ISR count, under-replication state, and recent leader changes with producer errors and `acks`/`min.insync.replicas`. An under-replicated partition means replication margin is reduced, not automatically that data has been lost. Check follower broker health, inter-broker network, disk/log health, and rack placement. If `acks=all` writes fail, check whether ISR is below the minimum before changing producer retries or topic settings. If acknowledged data appears absent after failover, establish the exact failure timeline and election policy before replaying: an unclean election or an application-level duplicate/skip can have different causes.

### Failover and Reassignment

When a broker fails or is gracefully stopped, partitions hosted there can elect new leaders among eligible replicas. Leadership changes do not re-create the partition or move its offsets. When the broker rejoins, it may follow for partitions for which it is not the leader. Preferential or rebalanced leaders describe leadership placement, not data contents or consumer assignments.

Rack or availability-zone awareness can spread replicas across broker grouping IDs, but the exact placement and settings must be verified. Replication across racks improves resilience to one rack failure only if all partition replicas are not placed on the rack. Replicas cannot provide a backup with independent retention or point-in-time recovery: they are copies in the Kafka replication model.

## Consumer Groups

A consumer group is a logical subscriber made up of member processes or threads that share a `group.id`. Consumers in different groups can independently process the same retained records. Members of the same group divide subscribed partitions among themselves.

For a topic with four partitions and two members, a dynamic assignment may give partitions 0–1 to one member and 2–3 to the other. A new or restarted member can trigger reassignment, as can a member failure, a change in subscriptions, or an increase in partition count. A consumer group does not automatically preserve previous in-process application state unless the application stores it separately or uses a framework designed to do so.

### Subscribing versus Assigning

Normally, an application calls `subscribe()` to join a group and allow Kafka to assign topic partitions. A later call to `assign()` explicitly assigns partition objects and disables automatic group partition assignment. Manual assignment can be useful for local-state applications or administration, but each consumer acting independently must avoid offset commit conflicts; the Kafka 4.1 Java consumer Javadoc describes the manual-assignment mode and recommends a unique group ID for independent consumers in this case.

The Javadoc states that all consumers with the same `group.id` belong to a group and that one partition is assigned to exactly one consumer in that group at a time for dynamic assignment. It also explains that `poll()` maintains liveness and that `subscribe()` causes joins and rebalances. See [KafkaConsumer Javadoc](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html).

### Rebalances

A **rebalance** changes which consumer-group member owns which subscribed partitions; it does not move the partition log, reset its offsets, or change producer replication. In the common lifecycle, a consumer joins or leaves (deliberately or after failure detection), group membership/subscriptions or partition metadata changes, and the group coordinator and assignment protocol determine a new assignment. Consumers are notified as partitions are assigned, revoked, or lost. A member retaining an assignment can continue from its in-memory position; a new owner normally resumes from the group's committed position (or applies the configured reset policy if none is valid). During the transition, some partitions may pause; work already performed by an old owner is not automatically undone or recorded as complete.

Rebalances can be triggered when:

- a consumer joins or leaves;
- a consumer misses its liveness deadline or stops calling poll;
- new partitions are added to a subscribed topic;
- a topic matching a subscription pattern is created;
- a subscription or protocol state changes.

In the Java consumer's **Classic** protocol, group membership and assignment rely on the client poll/heartbeat lifecycle and the configured client-side assignor. Depending on the assignor, a rebalance can revoke a broad set of assignments before assigning again; the cooperative sticky assignor can make the transition incremental. Do not equate every rebalance with all consumers losing every partition. `max.poll.interval.ms` is an important liveness bound: slow processing that prevents timely polls can cause the member to leave or lose group ownership even if the application process is still running. In Classic, `session.timeout.ms` and `heartbeat.interval.ms` also affect failure detection.

Kafka 4.0 introduced the **Consumer** protocol (KIP-848), enabled by the Java client with `group.protocol=consumer`; Kafka 4.1 documents it as not enabled by default. It moves assignment strategy and heartbeat/session timing to broker-side configuration and uses fully incremental assignment, avoiding the Classic protocol's global synchronization barrier. Its options and limitations differ: for example, client-side `partition.assignment.strategy` and the Classic heartbeat/session settings do not apply. This is a versioned protocol choice, not a feature to assume is available on an older broker/client pair. Verify broker/client versions, group protocol, broker feature state, assignor, and any mixed-version rollout constraints before changing it.

An application using a rebalance listener should finish only safely completed work, commit the corresponding next offsets when appropriate, and release partition-local resources when partitions are revoked or lost. A callback is not a substitute for tracking which records actually finished: committing the consumer's latest fetched position while worker threads still have records in flight can skip unfinished work. Conversely, work completed before a commit may be repeated after reassignment. Keep `poll()` responsive while processing; for work moved to other threads, track completion per partition and do not commit past the highest contiguous completed offset. Exact callback order and protocol behavior are client/version dependent; consult the client Javadoc for the deployed version.

Frequent rebalances are normal during deployments or membership changes, but repeated churn can reduce throughput and increase duplicate work. Investigate poll-loop stalls, processing time per poll batch, downstream blocking, JVM pauses, broker/client network interruptions, unstable subscriptions, repeated restarts, and a mismatch between configured liveness bounds and actual workload. Smaller batches or decoupling processing from the poll loop may help, but make sure offset commits cannot move ahead of completed work. Static membership (`group.instance.id`) can reduce assignment churn during brief restarts when each member has a stable, unique identity; it delays reassignment while a static member is considered unavailable and does not remove failure detection or make concurrent duplicate identities safe.

For triage, correlate consumer rebalance/commit logs and metrics with group state, active membership and assignments, application poll cadence, processing duration, and broker/client connectivity. If the group is stable but one consumer has no partitions, compare active members and subscribed partitions: a group cannot assign more partition work than the subscription exposes, and consumers can be idle when members outnumber available partitions. If assignments keep changing, determine whether membership is actually flapping or whether topic/regex subscriptions and partition metadata are changing. A failed commit during a rebalance can indicate that ownership changed before the old member's commit completed; compare it with the partition's completed work and latest committed checkpoint before deciding whether replay is needed.

See the versioned [Consumer Rebalance Protocol](https://kafka.apache.org/41/operations/consumer-rebalance-protocol/) page for Classic versus Consumer protocol behavior, configuration differences, and limitations. Older Kafka deployments do not support the 4.0-era protocol merely because the 4.1 documentation describes it.

### Offsets, Lag, and Delivery Semantics

The Kafka consumer distinguishes the current **position** from the **committed position**:

- `position(partition)` is the next offset the consumer would give to the application.
- `committed(partition)` is the checkpoint restored after failures.

Lag is a position difference, commonly calculated as the end offset minus the committed offset or an observed consumer position. It is not inherently elapsed time and does not prove that downstream processing succeeded. It can become nonzero for reasons including slow processing, rebalances, partition hotspots, unavailable downstream dependencies, or records retained in Kafka with a gap.

Offset commits can be automatic or manual:

- The consumer's **position** advances as records are returned from `poll()`. The application can have work still in progress even though this position has advanced.
- A **commit** stores a recovery checkpoint for a group and partition. The committed value is the offset of the **next** record the application intends to process—not the offset of the last record completed. For example, after completing offset 14, commit 15. Offsets can have gaps, so the next valid record may have a larger numerical offset.
- In Kafka's built-in offset management, the group coordinator handles commit/fetch requests. The commit is appended to the compacted internal `__consumer_offsets` topic; the coordinator caches offsets for fetches, and a successful commit response depends on replication of that internal-topic record. Coordinator movement, recovery/loading, or replication trouble can delay or fail commits even when the data topic is healthy.
- **Automatic commits** periodically commit the consumer's progress. They are simple, but the application must consume/process all records returned by each poll before the next poll or close; otherwise the committed checkpoint can get ahead of unfinished work. This risk is especially important when processing records asynchronously or handing them to a worker queue.
- **Manual commits** let the application choose when to checkpoint. Committing only after the external side effect or local processing succeeds gives at-least-once recovery: a crash after the side effect but before the offset commit can cause the side effect to repeat. Committing before processing avoids that replay window but can lose work if the consumer fails before the side effect completes (at-most-once behavior). Use idempotent downstream writes, deduplication, or a transaction shared by the output and checkpoint when duplicate effects are unacceptable.
- Kafka transactions can atomically write Kafka output records and consumed offsets when the application uses the transactional producer APIs; `read_committed` consumers hide aborted transactional output. This Kafka-to-Kafka guarantee does not automatically include a database, API, or other external system. Committing an offset alone is never proof that business processing completed.

If a committed offset is absent or no longer valid because its record has expired from the topic, `auto.offset.reset` determines the client's behavior: Kafka 4.1 Java clients document `earliest`, `latest`, `by_duration:...`, or `none` (fail rather than choose). This setting is a fallback for missing/out-of-range offsets, not a routine rewind control for a valid committed offset. A reset to the end can skip retained backlog; resetting to the beginning can replay it. Check topic retention/compaction, group offset retention and administrative changes, the exact `group.id`, and the consumer's configured reset policy before interpreting an unexpected starting point. Defaults and supported options vary by client version.

Illustrative recovery:

1. A consumer receives records 10–14 and commits offset 15.
2. Offset 15 means the next record to process, not that record 14 has some hidden success acknowledgment.
3. If processing record 14 fails and the application restarts at 15, that record has not recovered.
4. If processing succeeds but commit is delayed and the process crashes, a different consumer may process records again.

To check whether processing is healthy, correlate partition lag and assignment with application completion metrics, commit behavior, downstream errors, and the time of the last successful result. Do not treat high lag alone as proof of a stuck process or low lag as proof of correct processing.

For offset-related incidents, separate these cases before attempting recovery:

| Symptom | Distinctions and checks |
| --- | --- |
| Records repeat after restart or rebalance | Compare last committed offsets with application completion; look for failure between side effect and commit, commit failures, and work in flight at revocation. Duplicates may be expected with at-least-once processing. |
| Records appear skipped | Check whether commits advanced beyond completed work, whether every poll batch was handled before the next poll/close, and whether parallel workers committed beyond the highest contiguous completed offset. Also check `auto.offset.reset` and retention if no valid committed offset remains. |
| Group has no committed offset or starts unexpectedly | Verify the exact `group.id`, whether this consumer uses `subscribe()` or manual `assign()`, offset/group retention and deletion history, topic start/end offsets, and reset policy. Do not infer this from a single lag reading. |
| Commit errors or high commit latency | Correlate client commit failures and coordinator changes with broker health and `__consumer_offsets` replication/availability. A commit can fail independently of fetching from the application's data-topic leader. |
| Offset lag rises but application appears healthy | Compare committed and current position with the partition's end offset, processing completion rate, poll/rebalance activity, and partition skew. Lag is an offset distance, not elapsed time or a downstream success metric. |

## Brokers and the Cluster

A broker is a server process responsible for storing partitions assigned to it and serving network requests. It may hold:

- partition leaders;
- follower replicas;
- `__consumer_offsets` or other internal partitions;
- metadata cache and client connection state;
- service threads and network resources;
- broker-local logs and disk paths.

A partition leader is a replica role, not a permanently special broker. Any broker with a replica can serve as leader after an election, subject to ISR, eligible-leader, controller, and configuration rules. Consequently, broker health should be assessed at both cluster and partition levels.

In KRaft mode:

- a broker is primarily a data-plane server;
- a controller is a metadata-plane role that participates in Raft;
- a process can be a broker, controller, or combined node;
- controller quorum health is distinct from partition ISR and leader availability.

In older ZooKeeper mode, broker coordination and metadata have a separate ZooKeeper dependency. Feature names, shutdown behavior, metrics, and configuration differ. The current deployment must be identified before using KRaft-only or ZooKeeper-only operational assumptions.

### Broker Failure Effects

If a broker-hosted partition leader fails and an eligible follower remains in ISR, the cluster can elect a follower as leader. Producer writes and consumer fetches can continue when the remaining leaders and availability requirements permit. If no in-sync or eligible replica is available, writes or reads for that partition can fail or become unavailable depending on the topic and cluster configuration.

If a follower fails, data may remain available as long as the leader and the configured acknowledgments/ISR requirements remain satisfied, but the replication margin is reduced. If many partition replicas are concentrated on a broker or rack, one failure can affect multiple partitions.

Broker maintenance should account for:

- disk capacity and log directories;
- partition leadership distribution;
- replication and under-replicated partition counts;
- network listeners and advertised addresses;
- producer acknowledgment and ISR requirements;
- controller or KRaft quorum health;
- client and broker TLS/SASL configuration;
- rack or zone placement.

Broker restart behavior and graceful leadership migration vary by metadata mode and version. Do not assume that a restart automatically restores every partition leader to the restarted broker.

## Support Perspective

Use the following distinctions during triage:

| Symptom | What to separate |
| --- | --- |
| Growing lag | production rate, consumption rate, consumer availability, rebalances, downstream latency, partition skew, committed offsets |
| Missing or reordered records in one application | key partitioning, retention, transactional visibility, commit timing, manual assignment, duplicate or skipped commits |
| Under-replicated partition | follower reachability, disk/log status, replication traffic, ISR, leader availability |
| Produce failures | partition leader, acknowledgment settings, ISR requirements, broker/network errors |
| Controller or metadata failures | KRaft quorum or ZooKeeper mode, metadata request errors, broker registration, versus partition replication |
| Broker unreachable | network/listener/advertised address, authentication, broker process, versus cluster-wide health |

These are illustrative troubleshooting categories, not an observed diagnosis. Confirm the deployed version, metadata mode, topic configuration, listener configuration, and authorization before treating metrics or command output as complete.

Do not copy event payloads, credentials, private keys, or sensitive business data into support notes or incident reports. Refer to topic names and non-sensitive partition or offset numbers only when necessary.

## Official Source Links

- [Kafka introduction and terminology](https://kafka.apache.org/41/getting-started/introduction/)
- [Kafka design: producer, consumer, persistence, replication concepts](https://kafka.apache.org/41/design/design/)
- [Kafka protocol: metadata and partition routing](https://kafka.apache.org/41/design/protocol/)
- [KafkaProducer Javadoc: producer buffering, send callbacks, idempotence, and transactions](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html)
- [Producer configuration: partitioning, acknowledgments, retries, batching, idempotence, and transactions](https://kafka.apache.org/41/configuration/producer-configs/)
- [Partitioner Javadoc: partition API and key/value inputs](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/Partitioner.html)
- [Basic Kafka operations: topics, partitions, leadership, and consumer groups](https://kafka.apache.org/41/operations/basic-kafka-operations/)
- [KafkaConsumer Javadoc: offsets, groups, failure detection, and manual assignment](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Distribution: group coordinator, committed-offset storage, and `__consumer_offsets`](https://kafka.apache.org/41/implementation/distribution/)
- [Consumer configuration: auto-commit, offset reset, polling, static membership, and group protocol](https://kafka.apache.org/41/configuration/consumer-configs/)
- [Consumer Rebalance Protocol: Kafka 4.0/4.1 Classic and Consumer protocols](https://kafka.apache.org/41/operations/consumer-rebalance-protocol/)
- [Broker configuration: broker-side group coordinator and replication settings](https://kafka.apache.org/41/configuration/broker-configs/)
- [Topic configuration: retention and topic-level policies](https://kafka.apache.org/41/configuration/topic-configs/)
- [KRaft versus ZooKeeper differences](https://kafka.apache.org/41/getting-started/zk2kraft/)
- [Kafka monitoring](https://kafka.apache.org/41/operations/monitoring/)
