# Kafka Command Reference

Read-only diagnostics for technical support. Documentation baseline: Apache Kafka **4.1** official documentation and 4.1.2 CLI source references, consulted 2026-12-10; 4.1 is an older documentation release, not a deployed-version claim. The deployed Kafka version, operating system, and deployment model are unknown; the workspace's concept note also uses 4.1 as a documentation baseline, not deployment evidence. Kafka 4.x uses KRaft, while older deployments may use ZooKeeper.

## Before You Start

- Examples assume a Linux host or container with a Bash-compatible shell and the Apache Kafka distribution. Run them from its installation directory, where `bin/` contains the CLI scripts; check the Java requirement for the installed Kafka release rather than assuming it. For other environments, use the appropriate installed tools and version-specific documentation.
- Replace angle-bracketed placeholders, retaining quotes. `<bootstrap-host:port>` is an approved broker listener reachable from the execution host. Brokers may advertise other addresses; those must also be reachable. Confirm the target cluster before querying it.
- `<client-properties-file>` is an existing, access-restricted Admin client properties file configured through the approved process for the listener's TLS and SASL requirements. For a plaintext cluster that needs no client properties, omit `--command-config` and its argument. Do not put credentials in command arguments or incident reports.
- Use a suitably scoped principal. Topic inspection may require topic `Describe` and `DescribeConfigs`; group inspection requires group and topic `Describe`; quorum and ACL inspection require cluster `Describe`. Exact authorization depends on the operation, protocol, and configured authorizer. In particular, consumer-protocol group descriptions require `Describe` on all subscribed topics. Listings may be filtered; an empty result alone does not establish that a resource is absent. See [authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/).
- These commands query metadata, not record contents. Output can still contain sensitive topic names, configuration, client IDs, or hosts. Redact before sharing. They do not prove end-to-end application health.

## Version And Help

Check the installed tools and options without contacting a cluster:

```bash
bin/kafka-topics.sh --version
bin/kafka-topics.sh --help
bin/kafka-consumer-groups.sh --help
bin/kafka-metadata-quorum.sh --help
```

Expected: local CLI version and usage information. The CLI version does not establish the version of every broker. Check the installed tool's help before using these examples. See the [quick start](https://kafka.apache.org/41/getting-started/quickstart/).

## Topics And Replication

List visible topics, including internal topics by default:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --list
```

Expected: topic names, possibly filtered by authorization. See the [topic tool source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/TopicCommand.java).

Inspect a topic's partitions, leaders, replicas, in-sync replicas (ISR), and non-default configuration. The `--topic` argument accepts a regular expression; use an exact topic name where possible, and verify any expression's matched names before drawing conclusions:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --topic "<topic-name-or-regex>"
```

Expected: topic summary and partition rows. Compare `Replicas` and `Isr`; a missing leader or a smaller ISR warrants investigation. Escape regex metacharacters, such as a literal dot. See [topic descriptions](https://kafka.apache.org/41/getting-started/quickstart/).

Find partitions that are under-replicated, have no available leader, or fall below the configured minimum ISR:

```bash
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --under-replicated-partitions
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --unavailable-partitions
bin/kafka-topics.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --under-min-isr-partitions
```

Expected: matching partition rows, or no rows when none are found within the visible scope. A below-minimum ISR can prevent writes requiring all in-sync replicas. Check replication and broker metrics as well; these snapshots do not establish overall health. See [topic tool options](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/TopicCommand.java) and [monitoring](https://kafka.apache.org/41/operations/monitoring/).

## Consumer Groups

List visible consumer groups:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --list
```

Expected: consumer group IDs. An empty list can reflect authorization or no groups. This tool is for consumer groups; Kafka 4.1 also has separate tools for other group types. See [basic operations](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups).

Inspect committed offsets and lag for a group:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --group "<consumer-group-id>"
```

Expected: per-partition current committed offset, log end offset, lag, and assigned consumer where available. Repeat to assess the trend; a missing offset or lag is not the same as zero. Lag is an offset difference, not a measure of processing time or proof that downstream processing succeeded.

Check group state and active member assignments:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --group "<consumer-group-id>" --state
bin/kafka-consumer-groups.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --group "<consumer-group-id>" --members --verbose
```

Expected: coordinator, state, member count, and active members with their assignments. Repeated rebalancing or an unexpectedly empty group merits investigation. See [managing consumer groups](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups).

## KRaft Metadata Quorum

For KRaft clusters only, inspect the controller quorum through a broker listener:

```bash
bin/kafka-metadata-quorum.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" describe --status
bin/kafka-metadata-quorum.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" describe --replication
```

Expected: cluster ID, leader, voter membership and follower lag, followed by per-node replication details. Compare the cluster ID with your approved inventory and investigate an unavailable leader or persistent follower lag. A majority of voting controllers is needed for quorum; these snapshots alone do not prove availability. These commands do not apply to ZooKeeper-mode clusters. See [KRaft debugging](https://kafka.apache.org/41/operations/kraft/#debugging) and [metadata quorum tool source](https://github.com/apache/kafka/blob/4.1.2/tools/src/main/java/org/apache/kafka/tools/MetadataQuorumCommand.java).

## Configuration And Authorization

Inspect configured topic overrides, useful for investigating retention or replication settings:

```bash
bin/kafka-configs.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --describe --entity-type topics --entity-name "<topic-name>"
```

Expected: configured overrides, if any; absence of an override does not mean the effective setting is absent because broker defaults can apply. Output may contain sensitive configuration. See [basic operations](https://github.com/apache/kafka/blob/4.1.2/core/src/main/scala/kafka/admin/ConfigCommand.scala).

Inspect ACLs affecting a topic, including matching literal, wildcard, and prefixed resource patterns:

```bash
bin/kafka-acls.sh --bootstrap-server "<bootstrap-host:port>" --command-config "<client-properties-file>" --list --topic "<topic-name>" --resource-pattern-type match
```

Expected: matching ACL entries, if any. Interpret principal, host, operation, allow and deny rules together with the configured authorizer and defaults; this list alone does not prove effective access. See [ACL listing](https://kafka.apache.org/41/security/authorization-and-acls/#examples).

## Operational Caution

This reference intentionally omits producer, consumer, reset, deletion, restart, and recovery commands. Those may expose records, affect consumer groups, alter data, or interrupt service. Follow an approved change procedure for such actions. In particular, `kafka-reassign-partitions.sh --verify` can remove reassignment throttles after completion; it is not always a read-only check. See [reassignment throttles](https://kafka.apache.org/41/operations/basic-kafka-operations/#limiting-bandwidth-usage-during-data-migration).