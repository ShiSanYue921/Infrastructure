# Nomad Command Reference

Practical, read-only first checks for technical support. Documentation baseline: HashiCorp's current, unversioned Nomad command documentation, consulted 2026-12-10. The deployed version is unknown; confirm compatibility with the server and installed CLI before use. The workspace's concept note does not identify a deployed version.

## Before You Start

- Run these examples in a Bash-compatible shell on a machine with the Nomad CLI installed and network access to the intended cluster. Replace values in angle brackets, retaining the surrounding quotes.
- Start with `nomad version` and the command-specific `-h` output. The CLI version does not prove that every server runs the same build.
- Configure the correct address, region, namespace, and TLS credentials using your team's approved process. If not configured, the CLI defaults to `http://127.0.0.1:4646` and the `default` namespace. Confirm the target environment before querying it.
- ACL-enabled clusters require an appropriately scoped token. Permissions vary by command; `nomad operator raft list-peers` requires a management token, node status requires `node:read`, and allocation logs require `read-logs`, `read-job`, and `list-jobs` in the relevant namespace. Job status requires `read-job`; a job prefix also requires `list-jobs`.
- Do not paste credentials into notes or share unredacted command output. Logs and job details may contain sensitive trading data. These commands do not change Nomad cluster state, but log streaming can continue until interrupted.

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