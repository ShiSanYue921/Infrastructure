# Kafka Concepts and Architecture

This note uses Apache Kafka 4.1 documentation, an older documentation release matching the existing reference's 4.1.2 baseline. The deployed version, metadata mode, client configuration, and topology are unknown; compatibility is unverified. Kafka 4.x uses KRaft; older deployments may instead use ZooKeeper.

## Purpose and Components

Kafka is an event-streaming platform. **Producers** write events to **topics**; **consumers** read and process them. A topic is divided into **partitions**, each an ordered log hosted by brokers. Ordering is within a partition, not across the whole topic. Events are retained according to topic policy, rather than automatically removed when consumed. See [Kafka introduction](https://kafka.apache.org/41/getting-started/introduction/).

Partitions can have replicas on different brokers; a leader handles each partition and replicas provide redundancy. An **in-sync replica** (ISR) is a replica considered sufficiently caught up under the cluster's rules. A **consumer group** coordinates consumers and partition assignments; offsets represent positions and are not proof that downstream business processing completed.

## How It Fits Together

In KRaft mode, controllers manage cluster metadata through a Raft quorum, while brokers handle data requests. The metadata quorum is distinct from topic partition replication. See [KRaft versus ZooKeeper](https://kafka.apache.org/41/getting-started/zk2kraft/).

## Support Perspective

Illustrative example: a producer may face availability or durability constraints when partition replicas fall out of sync; consumer lag can grow when consumption trails production. Interpret lag, ISR, acknowledgments, and client errors together with the configured guarantees. A reachable broker does not establish cluster-wide or application health. No deployment was inspected.

## Records, Partitions, and Retention

An event or **record** has a key, value, timestamp, and optional headers. Each record has an offset within its partition; offsets identify positions, not global sequence numbers, and need not be consecutive. Partition choice affects ordering: a key can be used to select a partition, but behavior depends on the producer's partitioner and configuration. Separate consumer groups can independently read the same retained records. Retention and compaction policies are distinct from consumer progress; consumption does not itself delete a record. See [introduction](https://kafka.apache.org/41/getting-started/introduction/) and [consumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html).

## Durability and Consumer Progress

The partition leader handles writes and replicas track it. Producer **acknowledgments** determine what confirmation the producer waits for. With `acks=all`, the minimum ISR setting can reject writes when too few replicas are in sync, trading availability for the configured durability requirement. This is separate from controller quorum, which manages KRaft metadata. Replication factor alone does not establish the guarantee of a particular write. See [Kafka design](https://kafka.apache.org/41/design/design/).

Within a consumer group, partitions are assigned to consumers; assignment changes can trigger rebalancing. The current consumer position and the committed offset are different: the commit is a recovery checkpoint, not evidence that an external business action succeeded. Lag is a position difference, not inherently elapsed time or a count of successfully completed transactions; offsets may have gaps. Kafka transactions and consumer isolation settings change visibility and must be considered when used. See [consumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) and [design](https://kafka.apache.org/41/design/design/).

Illustrative triage: for growing lag, compare production and consumption rates, partition assignment, client errors and downstream processing. For failed writes, distinguish leader availability, ISR and acknowledgment requirements from controller quorum or network reachability. Do not inspect or record sensitive event payloads in shared notes.