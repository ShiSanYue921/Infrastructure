# Nomad Command Reference

Practical, read-only first checks for technical support. Documentation baseline: HashiCorp's current Nomad `v2.1.x` documentation source, consulted 2026-12-11. The deployed version is unknown; confirm compatibility with the server and installed CLI before use. The workspace's concept note does not identify a deployed version.

## Before You Start

- Run these examples in a Bash-compatible shell on a machine with the Nomad CLI installed and network access to the intended cluster. Replace values in angle brackets, retaining the surrounding quotes.
- Start with `nomad version` and the command-specific `-h` output. The CLI version does not prove that every server runs the same build.
- Configure the correct address, region, namespace, and TLS credentials using your team's approved process. If not configured, the CLI defaults to `http://127.0.0.1:4646` and the `default` namespace. Confirm the target environment before querying it.
- ACL-enabled clusters require an appropriately scoped token. Permissions vary by command; `nomad operator raft list-peers` requires a management token, node status requires `node:read`, and allocation logs require `read-logs`, `read-job`, and `list-jobs` in the relevant namespace. Job status requires `read-job`; a job prefix also requires `list-jobs`.
- For the incident runbooks below, `alloc exec` requires `alloc-exec`, `read-job`, and `list-jobs` (or `alloc-node-exec` instead of `alloc-exec` for tasks without filesystem isolation, such as `raw_exec`). `alloc restart` and `alloc stop` require `alloc-lifecycle`, `read-job`, and `list-jobs`; `job restart` requires `alloc-lifecycle` and `read-job`, plus `list-jobs` for a job prefix. `alloc checks` requires `read-job`, and a prefix requires `list-jobs`. Use the narrowest approved namespace-scoped token.
- Do not paste credentials into notes or share unredacted command output. Logs and job details may contain sensitive data. The incident runbooks below include state-changing commands; log streaming can continue until interrupted.

See [CLI connection settings](https://developer.hashicorp.com/nomad/commands).

## CLI Help

List commands or check the options supported by the installed CLI:

```bash
nomad version
nomad -h
nomad job status -h
```

Expected: available commands or command-specific usage and flags.

## Cluster And Nodes

Check server membership and the reported server build versions:

```bash
nomad server members
```

Expected: server members, gossip status, leader indication, and build version. With ACLs enabled, this requires `node:read`. See [server members](https://developer.hashicorp.com/nomad/commands/server/members).

Inspect the Raft peer configuration and identify the leader. This is a privileged operator query: with ACLs enabled, Nomad requires a management token. Use the approved operator identity; do not broaden permissions just for routine checks.

```bash
nomad operator raft list-peers
```

Expected: peer names, addresses, leader/follower state, and voter status. This reports the peer configuration; it is not by itself proof that every peer is healthy. See [Raft peers](https://developer.hashicorp.com/nomad/commands/operator/raft/list-peers).

List client nodes and inspect readiness, drain, and scheduling eligibility (requires `node:read` when ACLs are enabled):

```bash
nomad node status
nomad node status -allocs
```

Expected: a node list showing status, drain state, and eligibility; the second command also reports running allocation counts. Membership/status output is not proof that the workload or application is healthy.

Inspect a particular node, its driver health, events, resources, and allocations:

```bash
nomad node status "<node-id>"
nomad node status -stats "<node-id>"
```

Expected: node details; `-stats` adds detailed resource statistics. See [node status](https://developer.hashicorp.com/nomad/commands/node/status).

## Jobs And Scheduling

List jobs in the configured namespace:

```bash
nomad job status
```

Expected: job IDs and their status. An empty list can indicate the wrong namespace or insufficient access, not necessarily an empty cluster.

Inspect one job, including its task-group summary, latest deployment, and allocations:

```bash
nomad job status "<job-id>"
```

Check for queued or failed allocations and placement failures. A `running` job status alone does not establish that all desired allocations are healthy.

Inspect evaluations and older allocations when investigating scheduling or a previous instance:

```bash
nomad job status -evals "<job-id>"
nomad job status -all-allocs "<job-id>"
```

Expected: evaluation status and placement failures, or allocations from older job instances, respectively. See [job status](https://developer.hashicorp.com/nomad/commands/job/status).

Use the evaluation or deployment ID from the job status to inspect a scheduling failure or rollout:

```bash
nomad eval status "<evaluation-id>"
nomad deployment status "<deployment-id>"
```

Expected: placement failure reasons for the evaluation, or desired, placed, healthy, and unhealthy counts for the deployment. Deployment status requires `read-job` in the deployment's namespace when ACLs are enabled. See [evaluation status](https://developer.hashicorp.com/nomad/commands/eval/status) and [deployment status](https://developer.hashicorp.com/nomad/commands/deployment/status).

## Allocation Status

Inspect a specific allocation and its task events, restarts, and resources:

```bash
nomad alloc status "<allocation-id>"
nomad alloc status -verbose "<allocation-id>"
```

Expected: task state and recent events; `-verbose` also shows placement metrics. With ACLs enabled, this requires `read-job` and `list-jobs` in the allocation's namespace. See [allocation status](https://developer.hashicorp.com/nomad/commands/alloc/status).

## Allocation Logs

Obtain the allocation ID from the job status output. Use the relevant task name, particularly when an allocation contains multiple tasks:

```bash
nomad alloc logs "<allocation-id>" "<task-name>"
nomad alloc logs -stderr "<allocation-id>" "<task-name>"
```

Expected: task stdout and stderr, respectively. Logs can be empty, unavailable, or sensitive.

Show the most recent 100 lines, or follow new log output:

```bash
nomad alloc logs -tail -n 100 "<allocation-id>" "<task-name>"
nomad alloc logs -tail -f -n 100 "<allocation-id>" "<task-name>"
```

Expected: recent output; the second command keeps running until interrupted with Ctrl+C. See [allocation logs](https://developer.hashicorp.com/nomad/commands/alloc/logs).

## Client Drain Runbook

Use this sequence for planned maintenance or a suspected unhealthy client. These operations require a token with `node:write`; they change scheduling state and may stop or migrate workloads. First identify the exact node, check capacity for replacements, and inspect its allocations:

```bash
nomad node status -allocs
nomad node status "<node-id>"
```

Confirm the node ID, `Status`, `Drain`, `Eligibility`, running allocations, driver events, and available replacement capacity. Do not rely on a healthy client status alone to establish application health.

For one client, enable a normal drain only after assessing the deadline: the default is one hour, after which remaining allocations are stopped even if replacements are unhealthy. `-detach` returns immediately; it does not cancel the drain. Omit `-detach` when an operator should monitor until completion:

```bash
nomad node drain -enable -yes -detach -m "planned maintenance" "<node-id>"
nomad node drain -monitor "<node-id>"
```

Expected: the node becomes ineligible and allocations are marked for migration; `-monitor` eventually reports that all allocations have stopped. The default deadline is one hour. Service jobs follow their `migrate` stanza; batch jobs wait for completion or the deadline; system jobs are drained last and are stopped, not replaced. A drain command interrupted with Ctrl+C does not cancel the drain.

For multiple clients, disable eligibility on all targets **before** draining any of them so replacements cannot land on a client that is about to be drained:

```bash
nomad node eligibility -disable -yes "<node-id-1>"
nomad node eligibility -disable -yes "<node-id-2>"
nomad node drain -enable -yes -detach -m "maintenance" "<node-id-1>"
nomad node drain -enable -yes -detach -m "maintenance" "<node-id-2>"
```

Verify that each target is ineligible. A completed drain may show `Drain=false`; check that the intended allocations have stopped, and verify affected jobs and replacement health separately:

```bash
nomad node status -allocs
nomad job status "<job-id>"
nomad job status -all-allocs "<job-id>"
```

### Drain exceptions and cancellation

Use a deadline deliberately: once it expires, remaining allocations are stopped regardless of the job's `migrate` settings. `-force` is an immediate stop and can include system jobs and CSI plugins; it is unsafe for CSI node plugins if volumes are not detached externally. Prefer a normal drain:

```bash
nomad node drain -enable -yes -deadline "<duration>" -detach "<node-id>"
```

If a drain must be canceled, first decide whether the node is safe to receive work. `-disable` restores eligibility by default; retain ineligibility when investigating:

```bash
nomad node drain -disable -keep-ineligible "<node-id>"
# Only after validation:
nomad node eligibility -enable "<node-id>"
```

There is no rollback for allocations already stopped or migrated. Verify service health, allocation placement, and external dependencies before re-enabling a node. See [migrate workloads](https://developer.hashicorp.com/nomad/docs/manage/migrate-workloads), [node drain](https://developer.hashicorp.com/nomad/commands/node/drain), and [node eligibility](https://developer.hashicorp.com/nomad/commands/node/eligibility).

## Allocation Incident Runbook

Start with the job, evaluation, deployment, and allocation IDs; use the namespace in every command when it is not `default`:

```bash
nomad job status -namespace="<namespace>" "<job-id>"
nomad job status -evals -namespace="<namespace>" "<job-id>"
nomad job status -all-allocs -namespace="<namespace>" "<job-id>"
nomad alloc status -verbose -namespace="<namespace>" "<allocation-id>"
```

Expected: job status identifies degraded or unplaced work; evaluations show placement failures; allocation status shows task states, recent events, restart history, resource use, and (with `-verbose`) placement metrics. A Nomad allocation or task status of `running` is not proof that the service is healthy or serving traffic. Check configured Nomad service checks and application/service-level monitoring before and after any intervention:

```bash
nomad alloc checks -namespace="<namespace>" "<allocation-id>"
nomad alloc logs -stderr -tail -n 100 -namespace="<namespace>" "<allocation-id>" "<task-name>"
```

`alloc checks` reports the latest checks for services using the Nomad service discovery provider, not Consul service checks. Inspect Consul checks separately when applicable, and use application-level monitoring for health not covered by configured checks. Logs may contain secrets or personal data; inspect and redact them according to policy rather than copying raw output into tickets.

### Exec into a running task for diagnostics

Use the exact allocation ID and task name after reviewing job/allocation status. `alloc exec` executes the supplied process inside a running task; it is not inherently read-only. Restrict its use to approved diagnostic commands, and do not run shell commands that modify files, processes, data, or service configuration unless separately authorized. No SSH access is required.

```bash
# Example only: use a known, non-mutating executable that exists in this task.
nomad alloc exec -namespace="<namespace>" -task="<task-name>" "<allocation-id>" "<diagnostic-command>" "<argument>"
```

For an interactive shell, only if that shell exists in the task and the driver/OS supports it:

```bash
nomad alloc exec -i -t -namespace="<namespace>" -task="<task-name>" "<allocation-id>" "<shell-path>"
```

Expected: output from the process in the selected allocation/task, or a connection/driver/command error. `-job` selects a random allocation and is intentionally omitted here: prefer the known allocation ID for incident diagnosis. The target must be running; the selected driver must support remote exec, and remote exec can be disabled by the client configuration. For example, the documented `exec` task driver is Linux-only and requires Nomad to run as root with cgroups mounted; do not infer that this describes other drivers. With ACLs enabled, use `alloc-exec`, `read-job`, and `list-jobs`; tasks without filesystem isolation (for example `raw_exec`) require `alloc-node-exec`, `read-job`, and `list-jobs`. See [allocation exec](https://developer.hashicorp.com/nomad/commands/alloc/exec), [ACL policy](https://developer.hashicorp.com/nomad/docs/other-specifications/acl-policy), and [exec task driver requirements](https://developer.hashicorp.com/nomad/docs/deploy/task-driver/exec).

### Restart one task or one allocation in place

Prefer the narrowest scope that addresses the incident. Before restarting, capture the allocation status, recent task events and logs, current health checks, and any relevant metrics; verify the exact namespace, job, allocation, and task. Restarting interrupts the task and may drop in-flight work/connections. A restart can clear a transient symptom but does not diagnose or fix its root cause.

Restart a single currently running task in one allocation:

```bash
nomad alloc restart -namespace="<namespace>" -task="<task-name>" "<allocation-id>"
```

Or, to restart all currently running tasks in that allocation:

```bash
nomad alloc restart -namespace="<namespace>" "<allocation-id>"
```

The task argument is optional; by default only currently running tasks are restarted. `-all-tasks` also restarts tasks that have already run (such as non-sidecar prestart/poststart tasks) and cannot be combined with a task name. With ACLs enabled, `alloc restart` requires `alloc-lifecycle`, `read-job`, and `list-jobs`. See [allocation restart](https://developer.hashicorp.com/nomad/commands/alloc/restart).

After the command, inspect the same allocation and its checks, then validate the application using its normal monitoring and service-level tests:

```bash
nomad alloc status -namespace="<namespace>" "<allocation-id>"
nomad alloc checks -namespace="<namespace>" "<allocation-id>"
```

Task/allocation `running` confirms scheduler-reported state only, not service health. If the task fails again, preserve the new events/logs and investigate the cause rather than repeating restarts.

### Restart a job workload in cautious batches

`job restart` restarts currently running tasks in the job in place by default; it does not update the job specification. Scope to a group and/or task where possible. Review the job type, replicas, redundancy, restart behavior, dependencies, maintenance/change approval, and current health/capacity first. For service availability, use a small batch and retain an operator-controlled pause between batches:

```bash
nomad job restart -namespace="<namespace>" -group="<group-name>" -task="<task-name>" -batch-size=1 -batch-wait=ask -on-error=ask "<exact-job-id>"
```

Omit `-group` and/or `-task` only when intentionally widening the target. Without a task filter, the command restarts all running tasks by default; `-all-tasks` also includes tasks that have already run and cannot be combined with `-task`. `-batch-size` accepts a count or percentage; the default is one allocation per batch. Nomad waits for restarted allocations to be running again before proceeding, but does not check service health. With `-batch-wait=ask`, the CLI pauses between batches for operator input. At each pause, check the service's configured health checks and external application/service monitoring, confirm capacity and error rates have recovered, and only then answer to proceed; answer `n` to stop further batches if health is not acceptable. If a duration is entered at the prompt, it becomes the wait value for remaining batches.

Do not add `-yes` to this guarded rollout: official behavior says `-yes` automatically proceeds through remaining batches without waiting and ignores batch errors. It also automatically limits a multi-region restart to the region targeted by the command. The default `-on-error=ask` can prompt on batch errors; `-on-error=fail` exits immediately. Neither is a substitute for checking application health.

After each batch/pause, inspect the job and affected allocations; when available, inspect their checks and external health telemetry:

```bash
nomad job status -namespace="<namespace>" "<exact-job-id>"
nomad alloc status -namespace="<namespace>" "<allocation-id>"
nomad alloc checks -namespace="<namespace>" "<allocation-id>"
```

For a job with an active deployment, review its deployment status as well:

```bash
nomad deployment status -namespace="<namespace>" "<deployment-id>"
```

Nomad CLI job status can remain `running` while a job is degraded or deploying. Allocation/task state `running` and a restart command completing do not establish that the application is healthy; use the deployment's healthy counts where applicable, the configured checks, and the application's own service-level signals. A restart does not roll back a job version or undo its root cause. If health worsens, stop before the next batch; follow the service's approved mitigation or deployment rollback process, and investigate the failure. There is no generic rollback for tasks already restarted.

With ACLs enabled, `job restart` requires `alloc-lifecycle` and `read-job`; using a job prefix additionally requires `list-jobs`. See [job restart](https://developer.hashicorp.com/nomad/commands/job/restart), [job status](https://developer.hashicorp.com/nomad/commands/job/status), [deployment status](https://developer.hashicorp.com/nomad/commands/deployment/status), and [allocation checks](https://developer.hashicorp.com/nomad/commands/alloc/checks).

### `alloc stop` is not an in-place restart

`nomad alloc stop` stops the entire allocation; it is not the command for restarting one task, nor is it an in-place restart. For service and batch jobs, Nomad may create replacement allocations according to the job's reschedule policy; system allocations are not rescheduled by this operation. Replacement placement is not guaranteed. Stopping an allocation interrupts every task in its task group and can cause downtime or data/work loss, so prefer `alloc restart` for an intentional in-place task/allocation restart and use `alloc stop` only when stopping/migrating the allocation is intended.

If policy and workload behavior have been reviewed and stopping the allocation is the approved action, use the exact allocation ID. `-detach` returns an evaluation ID instead of monitoring interactively:

```bash
nomad alloc stop -detach -namespace="<namespace>" "<allocation-id>"
nomad eval status -namespace="<namespace>" "<evaluation-id-from-stop>"
nomad job status -all-allocs -namespace="<namespace>" "<exact-job-id>"
```

Verify the evaluation and identify the replacement allocation, if one is created; inspect its task state and health checks, then verify the service externally. Stop does not guarantee a healthy replacement, and an allocation already stopped cannot be rolled back. Do not use `-no-shutdown-delay` for routine recovery: it bypasses shutdown delay and can cause failed network connections. With ACLs enabled, this command requires `alloc-lifecycle`, `read-job`, and `list-jobs`. See [allocation stop](https://developer.hashicorp.com/nomad/commands/alloc/stop), [evaluation status](https://developer.hashicorp.com/nomad/commands/eval/status), and [job reschedule policy](https://developer.hashicorp.com/nomad/docs/job-specification/reschedule).

### `job restart -reschedule` caveat

The `-reschedule` option to `job restart` stops and migrates allocations instead of restarting in place. Despite its flag name, the official command reference explicitly says this operation migrates but does **not** reschedule allocations and ignores the job's `reschedule` block. Because it does not modify the group, it creates no new deployment and does not apply `update` settings such as `max_parallel`; supported job types are batch, service, and system. It cannot be combined with `-task`. Do not describe or use this as a way to invoke/follow the reschedule policy. Review its impact separately from `alloc stop` and ordinary policy-driven rescheduling. See [job restart options](https://developer.hashicorp.com/nomad/commands/job/restart#reschedule).

## Multiple Server Failure, Quorum, and Recovery

This section is for Nomad **servers**, not clients. Server membership and Raft peer membership are different views:

```bash
nomad server members
nomad operator raft list-peers
nomad operator raft list-peers -stale
```

`list-peers` normally needs a leader; `-stale` can read from a non-leader when the cluster has no leader. The result can be outdated and is not proof of quorum or current peer health. It requires a management token. Record the output, server data-directory locations, server IDs, RPC addresses, and the last known healthy snapshot/backup before changing membership.

Raft needs a majority of voters to commit log entries: a five-server peer set needs three, and a two-server peer set needs two. Without quorum, do not repeatedly retry membership changes or run recovery commands. A single failed server in a multi-server cluster should normally be restored or rebuilt with the same IP first. If quorum remains and the failed server will not return, verify it is truly stopped before:

```bash
nomad server force-leave "<server-name>"
nomad operator raft list-peers
```

Use `-prune` only when immediate removal from the Serf member list is required. If the server still appears in `server members`, `force-leave` is preferred; use `operator raft remove-peer` only for a stale Raft peer that is no longer a known server member:

```bash
nomad operator raft remove-peer -peer-id "<peer-id>"
nomad operator raft list-peers
```

These are disruptive membership changes. A live server may rejoin after force-leave/prune, and removing the wrong peer can reduce availability or lose the intended quorum. `remove-peer` requires a management token and an available quorum; the official recovery guide says to restore the server with the same IP when possible. Verify a leader, the intended voter set, and application/job health before rebuilding or adding servers. See [server force-leave](https://developer.hashicorp.com/nomad/commands/server/force-leave), [remove peer](https://developer.hashicorp.com/nomad/commands/operator/raft/remove-peer), and [consensus protocol](https://developer.hashicorp.com/nomad/docs/architecture/cluster/consensus).

### No quorum: manual `raft/peers.json` recovery

Use this only for a complete outage after confirming that quorum cannot be restored by bringing failed servers back. It is an offline, destructive recovery procedure, not a normal command-line fix:

1. Stop all remaining Nomad servers and preserve/copy their data directories. **Fence the failed servers** so they cannot start or reconnect with the old peer configuration. Confirm that every failed server is truly unavailable and is intentionally excluded from recovery; an accidentally returning server can create a conflicting/stale peer situation.
2. On **every remaining server**, in that server's configured `<data-dir>/raft/` directory, create the same `peers.json` containing only the remaining servers. The exact JSON schema depends on the Raft protocol version; do not infer IDs, addresses, RPC port, or `non_voter` values. Use the official [outage recovery guide](https://developer.hashicorp.com/nomad/docs/manage/outage-recovery) and validate the file offline before deployment.
3. Do not remove `raft/peers.info`. If the deployed Nomad version is **earlier than 1.9.0**, separately back up and preserve the Nomad keyring from at least one server's `<data-dir>/keystore/` directory; the official guide states that pre-1.9.0 snapshots did not include key material. For 1.9.0 and later, still follow the deployed-version key-management and backup guidance rather than assuming a peers file is a keyring backup.
4. Restart the remaining servers and inspect logs for successful ingestion and leadership. Nomad deletes `peers.json` after successful ingestion; do not recreate it automatically.
5. Verify the recovered cluster, then rejoin replacement servers with the documented `server join` process and restore client/job health.

The recovery file is final and causes a snapshot; it implicitly commits outstanding Raft log entries. Data loss or commitment of previously uncommitted entries is possible. A one-server recovery is an extreme last resort and does not restore lost data. `peers.json` is therefore a **documented last-resort outage procedure only**, never a routine quorum repair or a replacement for restoring failed servers. Do not apply this procedure from this note without an incident commander, an approved backup/data-directory and keyring plan, confirmed fencing/exclusion of failed servers, and a version-specific review. Verification after restart:

```bash
nomad server members
nomad operator raft list-peers
nomad job status
```

Expected: a leader is elected, the peer set contains only the intended survivors, and jobs/allocations can be inspected. See [Recover from an outage](https://developer.hashicorp.com/nomad/docs/manage/outage-recovery) and [server configuration](https://developer.hashicorp.com/nomad/docs/configuration/server).

## Networking and Connectivity Incident Runbook

Use this read-only sequence to separate Nomad control-plane connectivity from workload traffic and service-discovery problems. Documentation baseline: HashiCorp Nomad `v2.1.x` pages consulted 2026-12-11; the deployed version, port overrides, client operating systems, and network topology are unknown.

### Execution context and safe interpretation

- Run Nomad CLI queries from an approved operator host with the correct cluster address, region, namespace, TLS settings, and scoped ACL token. The workspace is Windows, but the client OS and the operator shell in the deployment are unknown; examples use Bash-compatible syntax and do not imply that clients run Linux.
- Test workload connectivity from the actual consumer/source network (or an approved diagnostic host in that same path), not only from the operator workstation. A successful CLI query checks the Nomad HTTP API path, not client RPC, server gossip, or application reachability.
- Confirm actual listener ports and advertised addresses in the deployed Nomad configuration. The following are documented defaults, not proof that a cluster uses them:

| Port / protocol | Nomad traffic | Expected direction and scope |
| --- | --- | --- |
| `4646/TCP` | HTTP API | Operator CLI to an API listener; Nomad clients and servers also use the API as configured. |
| `4647/TCP` | RPC | Clients to servers and server-to-server. Clients keep a persistent TCP connection to servers; clients do not need to reach the Serf WAN port for this connection. |
| `4648/TCP` and `4648/UDP` | Serf WAN gossip | Server-to-server gossip. Nomad clients do not normally need access to this port. |
| Workload ports | Application traffic | Consumer/source networks to the selected client host address and allocated port, subject to routing, host firewall/security policy, binding, and any port mapping. This is separate from the Nomad control-plane ports. |

Use the [production networking requirements](https://developer.hashicorp.com/nomad/docs/deploy/production/requirements) for the documented port purposes and defaults. Do not open these ports broadly as a troubleshooting shortcut; have the network/security owner verify the required source and destination ranges. ACL-enabled queries require only the permissions documented for each command; never put tokens in command examples or tickets.

### Separate API reachability, gossip membership, and Raft

From the approved operator host, check the server member view and Raft peer configuration independently:

```bash
nomad server members
nomad operator raft list-peers
```

`server members` reports Serf server membership, while `operator raft list-peers` reports Raft peers and leader/voter state; neither view alone proves workload connectivity. With ACLs enabled, `server members` requires `node:read`; `operator raft list-peers` requires a management token. Do not use a management token for routine checks if a narrower approved role is available. These commands are read-only; the existing [cluster and nodes](#cluster-and-nodes) and [quorum and recovery](#multiple-server-failure-quorum-and-recovery) sections explain interpretation and recovery safeguards.

Then check the client node and affected workload from the operator host:

```bash
nomad node status
nomad node status "<node-id>"
nomad job status -namespace="<namespace>" "<exact-job-id>"
nomad alloc status -verbose -namespace="<namespace>" "<allocation-id>"
```

Expected: node status indicates whether the client is known and ready; job/allocation status identifies placement, task events, the node ID, and allocation addresses/ports where reported. A ready client or running task is not proof that the application's port is listening or reachable. `node status` requires `node:read`; job and allocation queries require `read-job`, and allocation status requires `list-jobs` as documented in the earlier sections. See [server members](https://developer.hashicorp.com/nomad/commands/server/members), [Raft peers](https://developer.hashicorp.com/nomad/commands/operator/raft/list-peers), [node status](https://developer.hashicorp.com/nomad/commands/node/status), [job status](https://developer.hashicorp.com/nomad/commands/job/status), and [allocation status](https://developer.hashicorp.com/nomad/commands/alloc/status).

Interpret symptoms before changing network policy:

- If CLI/API requests fail, first verify the configured API address, `4646/TCP` listener (or configured replacement), TLS trust/SNI, region, and ACL authorization. A timeout, TLS error, and ACL denial indicate different layers; none demonstrates that the workload port is broken.
- If servers are absent from gossip membership, compare the Serf view and server-to-server reachability on the configured gossip port/protocol. If gossip is present but no Raft leader/peer agreement is reported, investigate Raft/server RPC separately. Do not change membership as a connectivity test.
- If clients are disconnected or allocations are lost, inspect the node status and its allocation/task events. Verify the client-to-server persistent RPC path on the configured RPC port and server advertised addresses. Do not infer this path from a successful operator API query.
- If only application requests fail, continue with the allocation's actual advertised address/port, listener binding, host firewall/routing, and source-to-destination policy. Nomad's control-plane ports are not substitutes for workload ports.

For an approved, single TCP connectivity test, run this from the affected client host toward its configured server RPC address, or from a server toward the peer's advertised Serf IP and RPC port. This example assumes OpenBSD-compatible `nc` is installed; check local help first. It opens a connection, so follow the site's diagnostic policy.

```bash
nc -z -v -w 3 "<destination-host>" "<configured-rpc-port>"
```

Expected: a TCP connection succeeds or the command reports a timeout, refusal, or name-resolution error. Success does not verify Nomad RPC, TLS authentication, quorum, or UDP gossip; failure does not by itself identify which network device is responsible. See [agent advertised addresses](https://developer.hashicorp.com/nomad/docs/configuration#advertise) and the [OpenBSD nc manual](https://man.openbsd.org/nc.1).

### Verify job network mode, port labels, and assigned addresses

Inspect the exact submitted job definition when the allocation's network mode, service port label, or mapping is unclear:

```bash
nomad job inspect -namespace="<namespace>" -hcl "<exact-job-id>"
```

Compare its group `network` settings and port label against the task's driver port configuration and service block. If original HCL is unavailable, omit `-hcl` to inspect the submitted JSON representation instead. Confirm whether the port is dynamic or static, the mapped `to` port when present, the selected `host_network` if configured, and the service's advertised address mode/provider. Use an exact job ID; a prefix also requires `list-jobs`. ACL-enabled inspection requires `read-job`. Job definitions can contain sensitive configuration or variable values: review locally and redact before sharing. Do not paste complete inspection output into tickets.

Nomad's documented default dynamic port range is `20000`–`32000`, but client configuration can change the range. A dynamic host port is selected for an allocation; in bridge mode, `to` is the port inside the allocation. In host mode, the task shares the host network namespace. A static port is a deliberate fixed reservation and can cause placement collisions; do not make a static port or range assumption without checking the submitted job and client configuration.

Use the allocation's reported address and port, rather than guessing a port from the jobspec or trying a default application port. Verify these items with the client/network owner and the application owner:

1. The endpoint points to the intended allocation's current client address and allocated host port, and is reachable from the consumer's network.
2. The process binds to an address appropriate for the network mode. In host mode, the process must listen on the scheduled host interface/port; in bridge mode, confirm the container/task listens on the mapped in-allocation port and the driver publishes the allocated host port. A process bound only to loopback is not externally reachable.
3. Host firewall/security policy and routing permit the **actual source-to-destination** flow and port. For dynamically allocated services, check the configured dynamic range on the client hosts, not just the Nomad API/RPC/gossip ports.
4. The application's own listening state and health are checked using approved, OS-appropriate host or task diagnostics and the known application endpoint. No host-specific shell command or endpoint is prescribed here because the client OS, task driver, executable, and application path are unknown.

The official [networking guide](https://developer.hashicorp.com/nomad/docs/networking) and [network block reference](https://developer.hashicorp.com/nomad/docs/job-specification/network) explain port allocation, environment variables, host versus bridge behavior, and binding addresses. The `nomad alloc status` command can report task resource addresses; its `-verbose` flag is for placement metrics, not a network probe.

### Check service registration and health signals

For Nomad's native service catalog, list registered services in the target namespace and inspect the exact service registration:

```bash
nomad service list -namespace="<namespace>"
nomad service info -verbose -namespace="<namespace>" "<service-name>"
nomad alloc checks -namespace="<namespace>" "<allocation-id>"
```

Expected: the list shows registered service names/tags; verbose service info shows registrations and their job, allocation, node, datacenter, and address/port details; allocation checks reports the latest checks configured for the Nomad service-discovery provider. These are read-only queries. `service list` and `service info` require `read-job` in the queried namespace; `alloc checks` requires `read-job` and a prefix requires `list-jobs`. See [service list](https://developer.hashicorp.com/nomad/commands/service/list), [service info](https://developer.hashicorp.com/nomad/commands/service/info), and [allocation checks](https://developer.hashicorp.com/nomad/commands/alloc/checks).

An empty result can mean a wrong namespace, filtered ACL visibility, a different discovery provider, or missing registration; it does not by itself prove the job is absent. `service info` reports registered endpoints; registration does not prove that the endpoint is routable or healthy. The native Nomad service catalog is distinct from Consul: if the job uses Consul service discovery, query the approved Consul catalog/check tooling instead. Confirm the provider in the job definition and compare the reported address/port with allocation status and the expected service check. Finally, test the exact known endpoint from a source on the same network path as the consumer and use application-level monitoring. Do not substitute `127.0.0.1`, an assumed static port, or the Nomad API address for a service endpoint.

For an approved, read-only HTTPS health endpoint that supports GET, test from the consumer's network using `curl`:

```bash
curl --connect-timeout 5 --max-time 10 --output /dev/null --write-out '%{http_code}\n' "<approved-health-url>"
```

Expected: the application's documented healthy HTTP status. Curl connection, DNS, and TLS errors require separate investigation; an HTTP error status is still an HTTP response and must not be interpreted as healthy. Use the approved trust and client-auth setup if required; do not disable certificate verification or place credentials in the URL. Proxy settings and the choice of source host may change the path tested. See the [curl manual](https://curl.se/docs/manpage.html).

### Bridge/CNI-specific evidence

Network modes such as `bridge` and `cni/*` are supported only on Linux clients; other operating systems use host networking. Do not diagnose a Windows client as though Nomad bridge networking or Linux CNI prerequisites applied. On the affected Linux client, have an authorized administrator verify the configured `cni_path` and `cni_config_dir`, required plugin availability/configuration, bridge and firewall/iptables behavior, and client task setup events. Use the actual configured paths and OS network policy; do not assume defaults or modify sysctls/firewall rules as an initial diagnostic.

If allocation events indicate a CNI/port-mapping setup failure, preserve the allocation events and relevant client agent logs, then compare them with the deployed Nomad version and official [CNI and bridge guidance](https://developer.hashicorp.com/nomad/docs/networking/cni). CNI plugin versions and custom network configurations must be checked for compatibility with the deployed Nomad version. Correcting CNI configuration, restarting a client, changing firewall rules, or modifying kernel networking can affect all allocations on that client; those are state-changing maintenance actions and are intentionally not included as commands in this read-only incident runbook.

## Service and Batch Jobs

These are complete illustrative jobspecs followed by an operator workflow. They assume the current HashiCorp documentation baseline (`v2.1.x`), a Bash-compatible shell on an approved operator host with the Nomad CLI installed, and an authorized connection to the intended Nomad region and namespace. This workspace is on Windows; the deployment's client OS, topology, Nomad version, ACL/TLS configuration, registry, and installed drivers are unknown. The examples assume Linux Nomad clients with the Docker driver and Docker daemon available. The service example additionally assumes the Nomad bridge/CNI prerequisites are configured on those clients. Adapt and validate all placeholders and application-specific behavior; these examples are not ready-to-deploy production configuration.

The examples use a Docker image placeholder, not a real image or secret. Replace it with an approved immutable image reference, verify the image's entrypoint/arguments, resource requirements, registry access, and application behavior. The namespace and datacenter must exist and match the target environment. Do not put credentials in the jobspec; configure registry authentication through the approved Nomad client/driver mechanism.

### Example: replicated service job

Save this example as `service.nomad.hcl`. It requests two allocations, a dynamically allocated host port mapped to container port 8080, a Nomad-provider service registration, and a `/health` check. The image must actually listen on port 8080 and serve that path; edit those values to match the application. The Nomad `http` check is intended as an application health signal, but should be supplemented by the service's normal end-to-end monitoring. Two allocations do not guarantee placement on different clients or failure domains; review placement constraints and capacity for the required availability.

```hcl
job "example-web" {
  datacenters = ["<datacenter>"]
  type        = "service"

  update {
    max_parallel     = 1
    min_healthy_time = "30s"
    healthy_deadline = "5m"
    auto_revert      = true
  }

  group "web" {
    count = 2

    network {
      mode = "bridge"

      port "http" {
        to = 8080
      }
    }

    service {
      name     = "example-web"
      provider = "nomad"
      port     = "http"

      check {
        name     = "http-health"
        type     = "http"
        path     = "/health"
        interval = "10s"
        timeout  = "2s"
      }
    }

    task "web" {
      driver = "docker"

      config {
        image = "<registry>/<service-image>:<immutable-tag>"
        ports = ["http"]
      }

      resources {
        cpu    = 500
        memory = 256
      }
    }
  }
}
```

The `network` bridge mode requires compatible Linux clients and the required CNI plugins; it is not a Windows-client example. The port label connects the group network, Docker task port mapping, and service registration. Nomad-provider checks support HTTP and TCP; this example does not assume Consul is installed or configured. See the [service block](https://developer.hashicorp.com/nomad/docs/job-specification/service), [network block](https://developer.hashicorp.com/nomad/docs/job-specification/network), [Docker task driver](https://developer.hashicorp.com/nomad/docs/deploy/task-driver/docker), [resources block](https://developer.hashicorp.com/nomad/docs/job-specification/resources), and [update block](https://developer.hashicorp.com/nomad/docs/job-specification/update).

The update strategy permits one destructive allocation update at a time and requires healthy status before proceeding; allow for spare placement capacity and validate the actual check behavior. `auto_revert = true` requests reversion to the last stable job after deployment failure; verify the deployment and resulting job version rather than treating automatic reversion as proof of application recovery.

### Example: single-run batch job

Save this example as `batch.nomad.hcl`. It schedules one finite task and explicitly disables automatic task restarts and policy-driven rescheduling. That is a deliberate conservative choice for a potentially non-idempotent job: after failure, investigate partial side effects before manually submitting another run. If the task is safely idempotent and automatic retries are desired, define a reviewed retry policy instead. The container's default entrypoint must perform the intended finite work; replace the illustrative argument with one the image actually supports.

```hcl
job "example-batch" {
  datacenters = ["<datacenter>"]
  type        = "batch"

  group "run" {
    count = 1

    restart {
      attempts = 0
      mode     = "fail"
    }

    reschedule {
      attempts  = 0
      unlimited = false
    }

    task "process" {
      driver = "docker"

      config {
        image = "<registry>/<batch-image>:<immutable-tag>"
        args  = ["<batch-argument>"]
      }

      resources {
        cpu    = 500
        memory = 512
      }
    }
  }
}
```

Batch tasks that do not listen for inbound traffic do not need a `network` block. The `restart` and `reschedule` settings disable those policy-driven retries; they do not prevent all repeated execution, such as replacement after a lost client or an operator submission. Choose policies based on the task's idempotence and recovery design. See the [job block](https://developer.hashicorp.com/nomad/docs/job-specification/job), [Docker task driver](https://developer.hashicorp.com/nomad/docs/deploy/task-driver/docker), [restart block](https://developer.hashicorp.com/nomad/docs/job-specification/restart), and [reschedule block](https://developer.hashicorp.com/nomad/docs/job-specification/reschedule).

### Validate and plan before registering either job

Run from the directory containing the reviewed jobspec files. Substitute the actual file and namespace. Check the target cluster and authorization first; validation and planning contact Nomad for applicable server-side checks. With ACLs enabled, `job validate` requires `read-job`; `job plan` requires `plan-job` or `submit-job` in the target namespace. Use an appropriately scoped token from the team's approved credential mechanism.

```bash
nomad job validate -namespace="<namespace>" "<jobspec-file.hcl>"
```

Only after validation succeeds and warnings are reviewed, request a scheduler dry run:

```bash
nomad job plan -namespace="<namespace>" "<jobspec-file.hcl>"
```

Validation exit code `0` means the specification passed validation; warnings still need review. A plan is a scheduler dry run and does not change cluster state, but it does not guarantee future capacity or application health. Read the full diff, placement result, resource implications, update behavior, and the reported job modify index before proceeding. **Plan exit status is not a conventional success/failure indicator:** `0` means no allocations would be created or destroyed, `1` means allocations would be created or destroyed (a proposed change, not by itself a plan error), and `255` means Nomad could not determine the plan. Do not suppress or misinterpret status `1`; in scripts that use `set -e`, handle that documented status explicitly. Do not proceed on a plan error, unexpected diff, incomplete placement, or an unexplained warning. See [job validate](https://developer.hashicorp.com/nomad/commands/job/validate) and [job plan](https://developer.hashicorp.com/nomad/commands/job/plan).

### Register an approved service or batch job

`job run` is the state-changing step: it registers a new job or updates the existing job with the same ID, which can create, replace, or alter allocations. Before use, obtain the required change approval, verify exact target region/namespace/job ID, review the plan and capacity, and confirm the image, runtime prerequisites, network, checks, restart/reschedule behavior, and rollback plan. With ACLs enabled, it requires `submit-job` or `register-job`; applicable volume mounts need their additional documented capabilities.

Use the modify index returned by the immediately reviewed plan. For a new job, the plan index is normally `0`; for an existing job, use the index from its plan. The check prevents submission if the server-side job changed since planning. If it conflicts, plan again and re-review rather than forcing the submission:

```bash
nomad job run -check-index "<job-modify-index>" -namespace="<namespace>" "<jobspec-file.hcl>"
```

The command normally monitors scheduling and, for service jobs, deployment progress. Batch jobs do not create deployments: a successful submission/scheduling response does **not** mean the batch task has completed. The documented `job run` exit codes are `0` for successful submission and scheduling, `2` for placement issues, and `1` for other errors including deployment failures. Review the evaluation/deployment outcome rather than treating submission alone as proof of health. The run command does not provide a generic rollback; for a service update, use the reviewed deployment/rollback process and verify the actual service after any recovery action. See [job run](https://developer.hashicorp.com/nomad/commands/job/run).

### Verify service rollout and health

After registration, check the exact job and its allocations. Use the evaluation/deployment IDs shown by the command or status output:

```bash
nomad job status -namespace="<namespace>" "<exact-service-job-id>"
nomad job status -evals -namespace="<namespace>" "<exact-service-job-id>"
nomad alloc status -namespace="<namespace>" "<allocation-id>"
nomad alloc checks -namespace="<namespace>" "<allocation-id>"
nomad alloc logs -stderr -tail -n 100 -namespace="<namespace>" "<allocation-id>" "<task-name>"
```

If `job status` reports a deployment ID, inspect it as well:

```bash
nomad deployment status -namespace="<namespace>" "<deployment-id>"
```

Expected: desired allocations are placed; the deployment (if present) reaches success with the expected healthy count; the task is running; and the configured Nomad service check is passing. Investigate evaluation placement failures, allocation events, failing checks, and logs if not. `alloc checks` reports Nomad-provider checks, not Consul checks. A job CLI status of `running` or a task in `running` state alone does not establish application health; verify the user-facing endpoint and normal service-level signals too. Logs may contain sensitive data. ACL-enabled checks require `read-job` for job status, deployment status, and `alloc checks`; prefix-based job status also needs `list-jobs`, and allocation logs require `read-logs`, `read-job`, and `list-jobs`. See [job status](https://developer.hashicorp.com/nomad/commands/job/status), [deployment status](https://developer.hashicorp.com/nomad/commands/deployment/status), [allocation status](https://developer.hashicorp.com/nomad/commands/alloc/status), [allocation checks](https://developer.hashicorp.com/nomad/commands/alloc/checks), and [allocation logs](https://developer.hashicorp.com/nomad/commands/alloc/logs).

### Verify batch completion or diagnose a failed run

Check the exact batch job first. When a job has prior instances, include all allocations to inspect older runs; identify the correct allocation and task rather than assuming the latest row is the intended execution:

```bash
nomad job status -namespace="<namespace>" "<exact-batch-job-id>"
nomad job status -all-allocs -namespace="<namespace>" "<exact-batch-job-id>"
nomad job status -evals -namespace="<namespace>" "<exact-batch-job-id>"
nomad alloc status -namespace="<namespace>" "<allocation-id>"
nomad alloc logs -namespace="<namespace>" "<allocation-id>" "<task-name>"
nomad alloc logs -stderr -namespace="<namespace>" "<allocation-id>" "<task-name>"
```

For the single-allocation example, verify that the expected allocation and task completed successfully and that the application produced the intended result. The CLI job status becomes `dead` when all evaluations and allocations are terminal; `dead` alone does not distinguish success from failure. The UI can show `Complete` for a successful batch job. A running task is still in progress. For multiple allocations, verify all expected work units have completed. A failed allocation/job requires review of task events, exit information, and logs, plus an application-specific check for partial side effects. Do not use another `job run` as a status check: another submission may schedule more batch work. Before a deliberate retry, confirm idempotence or reconcile partial effects, use the approved run identity/ID policy, and review/plan the submission. With ACLs enabled, `alloc status` and `alloc logs` require permissions described in the existing [allocation incident runbook](#allocation-incident-runbook); logs can contain sensitive data. See [job statuses](https://developer.hashicorp.com/nomad/docs/concepts/job#job-statuses), [job status](https://developer.hashicorp.com/nomad/commands/job/status), and [allocation logs](https://developer.hashicorp.com/nomad/commands/alloc/logs).

## Documentation and Limitations

- Official pages used for this update are linked inline; the pages currently identify the Nomad `v2.1.x` documentation source, while the deployed version is unknown.
- Command flags, ACL notes, and jobspec field placement were checked against the official documentation on 2026-12-11. The illustrative jobspecs were not submitted to a Nomad server or independently CLI-validated; run `nomad job validate` and `nomad job plan` against the intended environment before any approved registration. Confirm each installed CLI with `nomad <command> -h`; deployed-version compatibility, deployment topology, TLS/ACL setup, CSI usage, job policies, and data paths remain unverified.
- This workspace is on Windows, but the existing note uses Bash-compatible examples. Run from an approved operator host/shell, adapt quoting only as needed, and do not execute the examples against production without change approval.