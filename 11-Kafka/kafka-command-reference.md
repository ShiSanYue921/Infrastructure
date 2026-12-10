# Kafka Command Reference

Read-only diagnostics are listed first. This reference is for Apache Kafka **4.1** and
was checked against the Apache Kafka 4.1 documentation and the 4.1.2 CLI source on
2026-12-10. Kafka 4.1 is a documentation baseline, **not** evidence of the deployed
version. The deployed Kafka version, operating system, shell, metadata mode, TLS/SASL
settings, and topology are unknown.

Official 4.1 baseline:

- [Apache Kafka 4.1 operations](https://kafka.apache.org/41/operations/)
- [Basic Kafka operations](https://kafka.apache.org/41/operations/basic-kafka-operations/)
- [KRaft operations](https://kafka.apache.org/41/operations/kraft/)
- [Kafka monitoring](https://kafka.apache.org/41/operations/monitoring/)
- [Authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/)

## Assumptions And Prerequisites

- The examples assume a Linux host or container with Bash and an Apache Kafka
  distribution containing `bin/`. Run them from the Kafka installation directory.
  Java, PATH, and distribution packaging must be checked for the installed release.
  The deployment model (self-managed, orchestrated/containerized, or managed
  service) is unknown; confirm that the upstream CLI is available and supported
  from the chosen administration host. These are not PowerShell examples.
- `<bootstrap-host:port>` is a reachable broker listener from the execution host.
  Advertised addresses must also be reachable. Confirm the cluster by comparing the
  returned cluster ID or inventory before making changes.
- `<client-properties-file>` is an access-restricted Java properties file containing
  the approved listener, TLS, and SASL settings. Do not put passwords or tokens on
  the command line or paste secrets into incident notes. Omit `--command-config`
  only for an approved plaintext listener that needs no configuration.
- The principal needs cluster or resource-level permission. Kafka ACLs can hide or
  reject a resource, and an empty list may mean there are no visible resources or
  insufficient authorization. Consumer-protocol group inspection requires `Describe`
  on the group and on all subscribed topics. Kafka 4.1 KRaft authorization and
  ACL behavior is documented in [Authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/).
- Kafka 4.x is KRaft-only. Kafka 4.1 commands requiring ZooKeeper or a ZooKeeper
  ensemble do not apply. Older 3.x clusters may still be ZooKeeper-based and may not
  support every option below; verify CLI help and official documentation for that
  release.

Before querying a cluster, verify local CLI availability without changing state:

```bash
bin/kafka-topics.sh --version
bin/kafka-topics.sh --help
bin/kafka-consumer-groups.sh --help
bin/kafka-reassign-partitions.sh --help
bin/kafka-metadata-quorum.sh --help
```

Expected: the local tool version and options. The CLI version does not prove the
broker version. Use `--help` on every older or vendor-packaged CLI before running it.

## Topics

### List visible topics

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --list
```

To exclude internal topics:

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --list \
  --exclude-internal-topics
```

Expected: visible topic names. ACL filtering may make a known topic absent. Source:
[topic CLI source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/TopicCommand.java).

### Describe one topic

`--topic` may accept a regular expression. Prefer an exact name and escape regex
metacharacters:

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --topic "<topic-name>"
```

Expected: topic partition count, replication factor, non-default configs, plus each
partition's leader, replica list, and ISR. Compare replica and ISR counts. A missing
leader or shrinking ISR needs correlation with broker, disk, network, and controller
health. This command is read-only.

### Find unhealthy topic partitions

```bash
# Under-replicated partitions
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --under-replicated-partitions

# Partitions with no live/usable leader
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --unavailable-partitions

# ISR below the topic/effective minimum ISR
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --under-min-isr-partitions

# Partitions exactly at minimum ISR
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --at-min-isr-partitions
```

The first three are implemented in the 4.1.2 TopicCommand source. No rows is a useful
snapshot, not proof of continued health. `min.insync.replicas` can affect producer
availability when acknowledgments are `acks=all`; see
[topic configuration](https://kafka.apache.org/41/configuration/topic-configs/).

### Inspect effective topic overrides

```bash
bin/kafka-configs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --entity-type topics \
  --entity-name "<topic-name>"
```

Expected: dynamic topic overrides. Absence of an override is not absence of an
effective broker default. Source:
[topic configurations](https://kafka.apache.org/41/configuration/topic-configs/)
and [basic operations](https://kafka.apache.org/41/operations/basic-kafka-operations/).

### Create a topic (state-changing)

Prerequisites: cluster authorization for `CreateTopics`, an approved partition count,
replication factor, and retention/cleanup policy. A replication factor greater than
the available brokers fails or is otherwise not honored.

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --create \
  --topic "<topic-name>" \
  --partitions <partition-count> \
  --replication-factor <replication-factor> \
  --config <config-key>=<config-value>
```

Use only explicitly approved `--config` values. Verify:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --topic "<topic-name>"
```

Rollback: delete only with change approval; deletion destroys retained topic data
subject to cluster policy and deletion settings.

### Add partitions (state-changing)

Adding partitions does not redistribute existing keyed data. A key-based partitioner
can change future key-to-partition mapping and consumers relying on partition-level
key semantics may be affected.

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --alter \
  --topic "<topic-name>" \
  --partitions <new-total-partition-count>
```

Prerequisites: sufficient broker capacity and authorization. Verify partition count
and leaders with `--describe`. Kafka does not support reducing partition count.
Rollback is not a simple partition removal; reverse changes require a migration or
recreation plan with data-loss review.

### Add or remove a topic config (state-changing)

```bash
# Add/update an override
bin/kafka-configs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --alter \
  --entity-type topics \
  --entity-name "<topic-name>" \
  --add-config "<config-key>=<config-value>"

# Remove an override and return to broker default
bin/kafka-configs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --alter \
  --entity-type topics \
  --entity-name "<topic-name>" \
  --delete-config "<config-key>"
```

Verify with `--describe --entity-type topics --entity-name "<topic-name>"`.
Changing retention, cleanup, compaction, segment, or minimum ISR can alter storage
or write availability. Roll back by restoring the previous override or delete the
override with the inverse command.

### Delete a topic (destructive)

Prerequisites: explicit change approval, confirm that records and downstream
dependencies are not required, and confirm `delete.topic.enable` behavior with the
installed cluster. Data deletion may be asynchronous and may not be reversible.

```bash
bin/kafka-topics.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --delete \
  --topic "<topic-name>"
```

Verify it is absent from `--list` and no consumers or producers are still referencing
it. Recovery requires restoring from a tested backup or replaying upstream data;
Kafka CLI deletion itself has no restore command.

## Producers

These examples assume Bash on a Linux host or container with the Kafka 4.1
distribution under the current directory. The deployed Kafka and producer-client
versions are unknown; verify the installed CLI's `--help` and compatibility first.
All publish examples write **real records**. Use only a pre-existing, approved,
isolated test topic and synthetic, non-sensitive payloads; do not test against a
production topic or an unknown/shared topic.
Replace every angle-bracket placeholder before running a command; use a unique,
synthetic identifier in the payload examples.

The client-properties file must be access-restricted and contain the approved
`bootstrap.servers` and, when needed, TLS/SASL settings. Never put passwords,
tokens, or keys in command arguments or incident output. A producer principal
typically needs topic `WRITE` and metadata `DESCRIBE` authorization. Topic
auto-creation may also require `CREATE`; do not rely on auto-creation for a test.
See [authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/#command-line-interface).

### Check producer CLI availability (read-only)

```bash
bin/kafka-console-producer.sh --version
bin/kafka-console-producer.sh --help
bin/kafka-producer-perf-test.sh --help
```

Expected: local CLI version and supported options. This is not a broker-version
check. In Kafka 4.1.2, the console producer accepts `--producer.config` for producer
properties (not `--command-config`); its `--producer-property` option can override
file settings. Do not copy options from a different Kafka release without checking
the installed tool.

### Send one controlled synthetic record (state-changing)

Only use after confirming the isolated test topic exists and has the intended
partition/replica health. Topic creation is intentionally not included here. The
console producer reads standard input and publishes each input line as a record;
the following command **does publish one actual record**:

```bash
printf '%s\n' 'support-check-<unique-nonsecret-id>' |
  bin/kafka-console-producer.sh \
    --bootstrap-server "<bootstrap-host:port>" \
    --topic "<isolated-test-topic>" \
    --producer.config "<client-properties-file>" \
    --sync
```

`--sync` waits for each send result. Expected: exit status 0 indicates the
synchronous send completed without a reported error; this command does not print a
success receipt or prove consumer-side processing. A nonzero exit and stderr
exception are diagnostic evidence; preserve the error class/message without
including secrets or record contents. The producer uses byte-array serializers in
Kafka 4.1.2, so the example sends UTF-8-like text bytes and does not apply an
application-specific schema/serializer. Source:
[Kafka 4.1.2 ConsoleProducer](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/ConsoleProducer.java).

For an explicit key/value line, pass reader settings and make the separator part
of the input format:

```bash
printf '%s\n' 'support-check-key:<synthetic-value>' |
  bin/kafka-console-producer.sh \
    --bootstrap-server "<bootstrap-host:port>" \
    --topic "<isolated-test-topic>" \
    --producer.config "<client-properties-file>" \
    --property parse.key=true \
    --property key.separator=: \
    --sync
```

The default reader uses one line per record; with `parse.key=true`, the configured
separator separates key from value. Use only non-sensitive synthetic test values.
Do not pass extra producer configuration or alter application producer settings
for this test without approval. Producer errors commonly point to connectivity,
authentication/authorization, topic metadata/leadership, record-size limits,
insufficient ISR for the configured acknowledgments, or quota throttling; correlate
with the client exception, topic description, broker logs, and metrics rather than
assuming a single cause.

Prerequisites: approved test topic and write authorization, reachable bootstrap and
advertised broker addresses, correct listener security settings, and permission to
publish. The record remains subject to topic retention and may be seen by consumers.
Verify topic health with the existing
[topic description](#describe-one-topic) and
[partition health checks](#find-unhealthy-topic-partitions). For end-to-end
verification, use the application's approved test consumer against this isolated
topic; avoid dumping records from shared topics or exposing their contents. There
is no safe rollback for an individual published record; let an isolated test topic
expire data under its approved retention policy or remove the whole test topic only
through an approved destructive change.

### Run a small producer performance sample (state-changing)

Use only a dedicated isolated test topic and a reviewed producer-properties file.
This tool creates actual synthetic records; it is not a dry run. The example caps
the run at 100 records of 100 bytes and requests an approximate rate of one record
per second:

```bash
bin/kafka-producer-perf-test.sh \
  --topic "<isolated-test-topic>" \
  --num-records 100 \
  --record-size 100 \
  --throughput 1 \
  --producer.config "<client-properties-file>" \
  --print-metrics
```

The properties file must include `bootstrap.servers` plus approved security and
producer settings; do not use a shared production client configuration casually.
`--throughput` is approximate, not a hard rate guarantee. The tool reports test
throughput and latency and, with `--print-metrics`, producer metrics. In Kafka
4.1.2, `--record-size` creates synthetic payloads and `--num-records` bounds the
finite send count. The tool can create measurable broker traffic and consume
producer/network resources; obtain approval and choose a rate appropriate to the
test environment. Do not modify the application producer's config to make the
sample pass. Verify the summary and reported metrics, then correlate with test-topic
partition health and broker metrics. There is no per-record rollback; test data
remains until retention/deletion. Official source:
[Kafka 4.1.2 ProducerPerformance](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/ProducerPerformance.java).

### Diagnose producer failures and throttling (read-only)

1. Compare the producer's actual effective settings and error logs with the
   approved client configuration. Review `bootstrap.servers`, `client.id`,
   `security.protocol`, SASL/TLS settings, `acks`, `enable.idempotence`,
   `delivery.timeout.ms`, `request.timeout.ms`, `max.block.ms`, and
   `max.request.size` using a secret-safe configuration viewer. Do not print or
   attach the full properties file: it may contain credentials. Do not change
   deployed producer settings as a diagnostic step.
2. Check the target topic's leader, replicas, ISR, and effective topic overrides
   using [topic description](#describe-one-topic),
   [unhealthy partition checks](#find-unhealthy-topic-partitions), and
   [topic config inspection](#inspect-effective-topic-overrides). For `acks=all`,
   correlate failures with ISR and `min.insync.replicas`; the producer waits for
   the in-sync replicas to acknowledge. See [producer configs](https://kafka.apache.org/41/configuration/producer-configs/).
3. Check authorization using the existing
   [ACL diagnostics](#acl-diagnostics). A successful network connection does not
   establish that the producer principal is authorized for the topic.
4. Correlate time-aligned producer-client and broker metrics/logs. Kafka's
   monitoring docs identify producer-client `record-send-rate` and
   `record-error-rate`, plus broker `FailedProduceRequestsPerSec`,
   `ErrorsPerSec` (by request/error), and produce-request timing metrics. Quota
   throttling can be investigated through the broker Produce quota `throttle-time`
   and `byte-rate` metrics. These are exposed through the relevant client/broker
   monitoring stack, not by a generic Kafka CLI status command. Compare trends and
   the matching `client.id`, principal, topic, and time window:
   [Kafka monitoring](https://kafka.apache.org/41/operations/monitoring/).

Do not use the test producer to probe a production topic, change ACLs, loosen
acknowledgments, disable idempotence, or raise quotas/timeouts as a first response.
Such changes can weaken delivery guarantees, increase load, or affect other
clients; use the approved change process if a setting change is justified.

## Consumer Groups

The `kafka-consumer-groups.sh` tool manages consumer groups. Kafka 4.1 also has
separate tools for share and streams groups; do not use a consumer-group command
against a different group type.

### List groups

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --list
```

Expected: visible consumer group IDs. An empty or partial list can reflect ACL
visibility or no groups.

### Inspect offsets and lag

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --group "<consumer-group-id>"
```

Expected: topic, partition, current committed offset, log end offset, lag, consumer
ID, host, and client ID where active. Lag is `log-end-offset - committed-offset`;
run repeatedly to determine a trend. It is an offset distance, not necessarily an
exact count of deliverable records (for example, compacted or aborted records can
leave gaps). It is not elapsed processing delay and does not prove external side
effects completed.

### Interpret committed offsets (read-only)

`CURRENT-OFFSET` is the group's committed position: normally the next record offset
the consumer will resume from, not the offset of the last record it successfully
processed. A consumer's in-memory position can be ahead of its committed position.
Whether that gap causes replay or loss depends on the application's processing and
commit order. Kafka's default delivery behavior and offset-commit tradeoffs are
described in [Kafka design](https://kafka.apache.org/41/design/design/) and the
[consumer configuration reference](https://kafka.apache.org/41/configuration/consumer-configs/).

Use the existing [offset and lag inspection](#inspect-offsets-and-lag) repeatedly,
and compare the timestamps with application logs and downstream processing
telemetry. Interpret the result carefully:

- A rising lag can indicate production outpacing consumption, slow processing, a
  downstream dependency problem, or repeated reassignment; it is not itself proof
  that records are lost.
- An absent committed offset does not mean the topic is empty. The consumer may use
  `auto.offset.reset` when it has no valid committed offset or the committed offset
  is no longer available. That setting is not a way to move an existing valid
  checkpoint. Confirm the deployed client's effective setting before restart or
  replay; the Kafka 4.1 default is `latest`.
- Topic retention or compaction can make old offsets unavailable. A reset to
  earliest means the earliest offset still available, not necessarily offset zero
  or a complete historical replay.
- The displayed log-end offset is a broker log position, not proof of completed
  application work. Transactional consumers and downstream side effects need
  application-level checks as well.

### Inspect group state and assignments

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --group "<consumer-group-id>" --state

bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --group "<consumer-group-id>" --members

bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --group "<consumer-group-id>" --members --verbose
```

Expected: coordinator, assignment strategy, stable/empty/rebalancing state, member
count, and partition assignments. Repeated assignment changes, zero active members,
or an ownerless partition warrants application and broker investigation. Depending
on protocol, transient states can include `PreparingRebalance`,
`CompletingRebalance`, `Assigning`, or `Reconciling`; treat them in context with
repeated samples rather than as standalone evidence of a fault.

### Investigate recurring rebalances (read-only first)

A rebalance reallocates partitions after group membership, subscriptions, topic
metadata, or member liveness changes. Brief transitions can be normal; frequent
rebalances interrupt or move consumption and may increase lag. Use the existing
[group-state and assignment checks](#inspect-group-state-and-assignments) at
consistent intervals, and correlate the samples with consumer and broker logs for
the same time window. A single `Stable` or `Empty` snapshot cannot establish that
the group is stable over time.

Check, in order:

1. Whether the group is in a rebalance state and whether member IDs, assignments,
   or the coordinator change between samples. A member with zero partitions can
   simply mean there are more members than assigned partitions.
2. Consumer logs for repeated joins/leaves, failed heartbeats, poll timeouts,
   lost partitions, long processing pauses, JVM pauses, or network interruptions.
   Correlate with application processing duration and downstream latency.
3. The deployed consumer's `group.id`, subscription, and effective group protocol
   and timeout settings. In the Classic protocol, heartbeat/session settings are
   client/broker coordinated and `max.poll.interval.ms` is relevant to poll
   liveness. With the newer Consumer protocol, heartbeat/session controls and
   default assignors are broker-configured, while the client exposes different
   options such as `group.remote.assignor`. Do not copy Classic settings into a
   Consumer-protocol deployment or raise timeouts as a first response.

Where client JMX or the approved metrics pipeline is already available, correlate
consumer-coordinator `failed-rebalance-rate-per-hour` with the sampled group state
and application logs; a metric alone does not identify the cause. See
[Kafka monitoring](https://kafka.apache.org/41/operations/monitoring/).

Kafka 4.1 supports both group protocols. The newer protocol is not enabled just by
running Kafka 4.x: the consumer client selects it with `group.protocol=consumer`;
otherwise the default is `classic`. To inspect group type where supported, Kafka
4.1's consumer-group CLI accepts:

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --list \
  --type classic,consumer
```

Expected: group IDs and their `Classic` or `Consumer` type. This is a point-in-time
inventory, not a way to change or force a rebalance. These `--type` values are
version-dependent. See [consumer rebalance protocol](https://kafka.apache.org/41/operations/consumer-rebalance-protocol/),
[consumer configs](https://kafka.apache.org/41/configuration/consumer-configs/),
and [Kafka 4.1.2 consumer-group CLI source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/consumer/group/ConsumerGroupCommandOptions.java).

The CLI does not provide a safe general-purpose command to eliminate an ongoing
rebalance. Correct the identified application, client-configuration, or network
cause through the owning service's rollout process, then verify the group returns
to `Stable`, assignments stop changing, and lag/processing recover. Protocol
migration and assignor changes can themselves affect assignment and availability;
review the version-specific upgrade guidance before a rollout.

### Preview an offset reset (read-only)

An offset reset changes the group's recovery checkpoint; it does not edit topic
records. Plan it only after confirming the intended group, topic/partitions, target
offsets, and replay/skip consequences. Kafka requires consumer instances to be
inactive for a reset. Use `--dry-run` explicitly rather than relying on the current
default, which may change in a future release.

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --reset-offsets \
  --group "<consumer-group-id>" \
  --topic "<topic-name>" \
  --to-earliest \
  --dry-run
```

You can substitute `--to-latest`, `--to-current`, `--to-offset <offset>`,
`--to-datetime 'YYYY-MM-DDThh:mm:ss.sss'`, `--shift-by <positive-or-negative-n>`,
or `--by-duration 'PnDTnHnMnS'` with the 4.1 CLI. Exact option availability varies
in older releases. Add `--all-topics` instead of `--topic` to scope all topics
assigned to the group; for `--from-file`, the CLI does not require either scope.
The preview shows the proposed partition offsets. Review every row: requests
outside the available range can be adjusted to the available range (for example,
a requested offset beyond the log end is adjusted to the end), and
timestamp-based resets depend on record timestamps and the CLI's datetime format.
The documented datetime format is `YYYY-MM-DDThh:mm:ss.sss`; verify timezone and
timestamp interpretation for the deployed version before using it. KIP-122 states
that a datetime without a timezone uses UTC; use the documented format and an
unambiguous incident time when preparing the reset:
[KIP-122](https://cwiki.apache.org/confluence/display/KAFKA/KIP-122%3A+Add+Reset+Consumer+Group+Offsets+tooling).

For a restricted, auditable rollback point, export the current offsets before
changing them:

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --reset-offsets \
  --group "<consumer-group-id>" \
  --all-topics \
  --to-current \
  --export
```

This prints a CSV offset plan to standard output; store it only through the
organization's approved secure operational-data process. Validate that the export
covers the intended group/partitions and is readable by the operator who may need
to restore it. Do not include exported offset data in public tickets or logs.
Official reset scenarios and scope rules are in
[managing consumer groups](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups)
and the [4.1.2 CLI options source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/consumer/group/ConsumerGroupCommandOptions.java).

### Execute an offset reset (state-changing)

Impact: this replaces committed recovery checkpoints. Moving backward can replay
records and duplicate downstream side effects; moving forward can skip records.
Prerequisites: approved change, all consumers for the group stopped, group state
confirmed `Empty` (not merely a transient lack of assignments), a restricted
pre-change offset export, and a reviewed dry-run for the exact target. Coordinate
with application owners so no consumer restarts during the reset. Confirm that the
administrative principal is authorized to inspect the group and alter its offsets
under the cluster's authorizer policy. Reuse the exact reviewed command from
[preview an offset reset](#preview-an-offset-reset-read-only), replacing
`--dry-run` with `--execute`; do not change the group, scope, or target between
review and execution.

Example execution (only after the prerequisites and preview above are satisfied):

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --reset-offsets \
  --group "<consumer-group-id>" \
  --topic "<topic-name>" \
  --to-earliest \
  --execute
```

Expected: a list of topic, partition, and new offset. Verify the committed offsets
with the existing [offset and lag inspection](#inspect-offsets-and-lag) before
restarting consumers, then confirm application progress and downstream effects
after restart.

Rollback: if the pre-change CSV is complete and the old offsets remain meaningful,
review its contents and use it as the reset plan:

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --reset-offsets \
  --group "<consumer-group-id>" \
  --from-file "<restricted-offset-export.csv>" \
  --dry-run
```

If the preview is correct, execute with `--execute` instead of `--dry-run` and
verify again. This is not a true undo of records already replayed or skipped, and
the original offsets may no longer be valid after retention or compaction. Kafka
4.1.2 source confirms `--dry-run`, `--execute`, `--export`, and `--from-file`;
check the installed CLI help before applying this workflow to another release.

### Delete offsets or a consumer group (destructive)

Offsets can be deleted for a topic only when all active consumption is coordinated:

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --delete-offsets \
  --group "<consumer-group-id>" \
  --topic "<topic-name>"
```

To delete one or more inactive consumer groups:

```bash
bin/kafka-consumer-groups.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --delete \
  --group "<consumer-group-id>"
```

Manual consumer-group deletion requires no active members and is authorized for
Kafka 4.1. These actions remove recovery checkpoints or group metadata; verify there
are no active members with `--state` and `--members` first. Rollback requires
rebuilding or resetting offsets and can change replay behavior.

## Partitions And Replica Placement

### Interpret replication health (read-only)

Start with the existing [topic description](#describe-one-topic),
[unhealthy partition checks](#find-unhealthy-topic-partitions), and
[log-directory inspection](#inspect-broker-log-directories); these cover the
relevant CLI commands without repeating them here. For each partition, compare its
configured replica list with its in-sync replica (ISR) list and leader. A replica
listed in the assignment but absent from ISR is not currently caught up. An
under-replicated partition has fewer in-sync replicas than its assigned replication
factor; an unavailable partition lacks a usable leader. Treat each command as a
snapshot and correlate repeated results with broker reachability, disk health,
network/replication traffic, and broker logs.

Replication factor is a configured copy count, not a guarantee that every copy is
currently healthy or that each write has reached every copy. For producers using
`acks=all`, `min.insync.replicas` determines the minimum ISR required for a write to
be accepted; inspect the effective topic override using
[topic config inspection](#inspect-effective-topic-overrides), and check the
producer's actual `acks` setting. Do not lower minimum ISR or treat an ISR deficit
as a reason to force leader election before understanding the risk. A replication
factor of three does not mean every write has three acknowledged copies unless
producer acknowledgments and current ISR support that guarantee. See
[Kafka design](https://kafka.apache.org/41/design/design/),
[topic configuration](https://kafka.apache.org/41/configuration/topic-configs/),
and [basic Kafka operations](https://kafka.apache.org/41/operations/basic-kafka-operations/).

### Change a partition's replication factor (state-changing)

Kafka changes an existing partition's replication factor through a partition
reassignment, not by altering the topic's partition count. The reviewed
reassignment JSON must list the complete desired replica broker IDs for every
included partition. See the existing [reassignment generation and review](#generate-and-review-a-reassignment)
and [execution and verification workflow](#execute-a-partition-reassignment-state-changing);
for a replication-factor change, prepare a custom assignment file rather than
reusing a generated placement that preserves the current factor.

Prerequisites: approved change, correct cluster and partition inventory, sufficient
target-broker disk/network capacity, approved rack placement, and a reviewed
complete replica list. Confirm the operator's authorization for partition
reassignment; Kafka's ACL mapping uses `ALTER` on the `Cluster` resource for
`ALTER_PARTITION_REASSIGNMENTS` (see
[authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/)).
Increasing the factor adds replicas and triggers replication traffic until they
catch up. Decreasing it removes copies, reduces redundancy, and can leave less
fault tolerance; confirm the remaining ISR and producer `min.insync.replicas`
requirements first. Preserve the prior assignment file and the current topic/ISR
health snapshot in approved restricted change records.

The reassignment file uses the documented JSON structure (`version` and a
`partitions` array with each topic, partition, and full desired `replicas` list).
Use integer broker IDs and ensure the replica list contains the intended unique
brokers; do not copy a sample broker map from another cluster. Submit the reviewed
file using the existing execution workflow. Verify completion with that workflow's
`--verify` step, then confirm the new replica count, leader, and ISR through the
existing [topic description](#describe-one-topic) and
[partition health checks](#find-unhealthy-topic-partitions). Success from
`--verify` alone does not establish that the resulting placement meets rack,
capacity, or application durability objectives.

Rollback: submit a reviewed reassignment containing the saved prior replica list
using the same [execution workflow](#execute-a-partition-reassignment-state-changing).
This copies data again and is not instantaneous; it does not restore records lost
through unrelated retention or broker failures. On Kafka 4.1, the reassignment
tool's `--verify` can remove associated throttles when work completes, so review
the existing workflow's throttle-cleanup caveat. See
[basic Kafka operations](https://kafka.apache.org/41/operations/basic-kafka-operations/)
and the [Kafka 4.1.2 reassignment CLI source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/reassign/ReassignPartitionsCommandOptions.java).

### Generate and review a reassignment

Generate an assignment for a broker expansion or reduction. The tool needs broker
IDs and topic lists, and the exact forms are cluster-specific:

```bash
bin/kafka-reassign-partitions.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --generate \
  --broker-list "<broker-id-1>,<broker-id-2>,<broker-id-3>" \
  --topics-to-move-json-file "<topics-json-file>"
```

The topics JSON file must contain an approved list, for example:

```json
{
  "topics": [
    { "topic": "<topic-name>" }
  ],
  "version": 1
}
```

The generated proposal is not automatically executed. Review broker capacity, rack
awareness, replica placement, target replication factor, and throughput impact before
creating the reassignment JSON.

Official reassignment workflow:
[basic operations: expanding your cluster](https://kafka.apache.org/41/operations/basic-kafka-operations/#expanding-your-cluster).

### Execute a partition reassignment (state-changing)

Prepare `<reassignment-json-file>` with the reviewed and approved assignment.

```bash
bin/kafka-reassign-partitions.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --execute \
  --reassignment-json-file "<reassignment-json-file>"
```

Prerequisites: enough disk and network capacity, replicas in all target racks where
rack constraints apply, a tested reassignment plan, and approved throttles or
maintenance windows. Reassignment copies data and changes leader/replica placement;
it can increase disk and replication traffic and temporarily affect I/O.

Do not execute a reassignment immediately after generating it until the target JSON
has been reviewed. Verify progress:

```bash
bin/kafka-reassign-partitions.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --verify \
  --reassignment-json-file "<reassignment-json-file>"
```

Expected: each partition `completed` or `in progress`; failures require broker and
ISR investigation. Per Kafka 4.1 basic operations, `--verify` can remove reassignment
throttles after reassignment completes, so treat it as stateful cleanup rather than
only a read-only status check.

Confirm placement with:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --topic "<topic-name>"
```

Rollback: execute a reviewed reassignment with the previous replica placement. This
copies data again and is not guaranteed to be immediate.

### Restore preferred partition leadership (state-changing)

First confirm the under-balanced or unavailable situation with topic descriptions.
For one topic partition:

```bash
bin/kafka-leader-election.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --admin.config "<client-properties-file>" \
  --election-type preferred \
  --topic "<topic-name>" \
  --partition <partition-id>
```

To attempt preferred election for all partitions:

```bash
bin/kafka-leader-election.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --admin.config "<client-properties-file>" \
  --election-type preferred \
  --all-topic-partitions
```

Prerequisites: candidate replicas are alive and in sync. Preferred election moves
leadership and can affect client traffic distribution. Do not use for a partition
whose preferred/replica set is unavailable. Verify leaders and ISR afterward:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe --topic "<topic-name>"
```

For 4.1, `--admin.config` is the leader-election tool's client properties option.
This differs from `kafka-topics.sh` and `kafka-consumer-groups.sh`, which use
`--command-config`. Source:
[leader election source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/LeaderElectionCommand.java)
and [basic operations](https://kafka.apache.org/41/operations/basic-kafka-operations/#balancing-leadership).

## Brokers And Log Dirs

### Describe visible brokers

There is no single universal broker-status CLI across all Kafka releases. Combine
topic descriptions, API-version checks, cluster metadata/quorum checks, and log-directory
checks:

```bash
bin/kafka-broker-api-versions.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>"
```

Expected: each reachable broker and the supported API versions it reports. Errors
indicate reachability, authentication, or API negotiation issues. Source:
[broker API versions source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/BrokerApiVersionsCommand.java).

### Inspect broker log directories

```bash
bin/kafka-log-dirs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe
```

For one broker or broker set:

```bash
bin/kafka-log-dirs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --broker-list "<broker-id-1>,<broker-id-2>"
```

For selected topics:

```bash
bin/kafka-log-dirs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --topic-list "<topic-name-1>,<topic-name-2>"
```

Expected: JSON with broker, log directories, errors, partition replicas, size,
offset lag, and future-replica status. Treat a directory error or unexpected replica
set as disk or log-migration evidence, not as confirmation of data loss. Source:
[log directory source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/LogDirsCommand.java).

### Inspect broker overrides and throttles

```bash
bin/kafka-configs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --entity-type brokers \
  --entity-name "<broker-id>"
```

For all visible broker configs where supported:

```bash
bin/kafka-configs.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --describe \
  --entity-type brokers
```

Expected: dynamic broker overrides or reassignment throttle entries. Absence of an
override does not mean the broker's static server setting is absent. Broker-specific
dynamic configuration examples are in
[basic Kafka operations](https://kafka.apache.org/41/operations/basic-kafka-operations/).

Do not alter broker configs, delete broker data, or move log directories unless there
is an approved change plan. Those operations can affect storage, leadership,
reassignment throttles, or availability.

## KRaft Metadata Quorum

These commands apply only to a KRaft cluster. They do not apply to ZooKeeper mode.

### Quorum status

```bash
bin/kafka-metadata-quorum.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  describe --status
```

Expected: cluster ID, leader ID/epoch, high watermark, maximum follower lag,
current voters, and observers. Compare the cluster ID with approved inventory.
Loss of controller majority can prevent metadata changes and cluster availability.

### Quorum replication

```bash
bin/kafka-metadata-quorum.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  describe --replication --human-readable
```

Expected: node ID, directory ID, log end offset, lag, fetch time, caught-up time,
and leader/follower/observer status. Persistent lag or a missing voter warrants
controller logs and quorum investigation.

Official sources:
[KRaft](https://kafka.apache.org/41/operations/kraft/)
and [metadata quorum source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/MetadataQuorumCommand.java).

## ACL Diagnostics

List ACLs that match a topic:

```bash
bin/kafka-acls.sh \
  --bootstrap-server "<bootstrap-host:port>" \
  --command-config "<client-properties-file>" \
  --list \
  --topic "<topic-name>" \
  --resource-pattern-type match
```

Interpret principal, operation, allow/deny rule, host, and resource pattern together.
This does not prove effective access for every protocol or operation. Changing ACLs
is state-changing and should be done only through an approved authorization change.

Official reference:
[authorization and ACL CLI examples](https://kafka.apache.org/41/security/authorization-and-acls/#command-line-interface).

## Triage Sequence

1. Confirm cluster/CLI identity and reachability.
2. Run topic and partition health checks.
3. Check broker log directories and broker API reachability.
4. Check consumer group state, members, offsets, and lag.
5. For KRaft, check quorum status and replication.
6. Correlate with broker/controller logs and JMX or monitoring metrics.

Useful monitoring references:
[Kafka monitoring](https://kafka.apache.org/41/operations/monitoring/).
No CLI snapshot proves application-level delivery or end-to-end record processing.

## Change-Caution Summary

State-changing commands in this note include topic creation/deletion/config changes,
partition count changes, reassignment, leader election, consumer offset/group changes,
and metadata-quorum membership changes. Take and record:

- approved cluster, topic, group, or broker identifier;
- current state and a verification snapshot;
- maintenance/change authorization;
- impact and rollback plan;
- confirmation that consumers/producers are inactive or coordinated when required;
- post-change verification and follow-up monitoring.

This reference does not contain CLI commands for data deletion, broker shutdown,
broker storage formatting, KRaft controller membership changes, or offset replay
execution beyond the cautionary examples above. Such operations can destroy data,
remove quorum members, or interrupt service and must follow the installed release's
approved procedures.
