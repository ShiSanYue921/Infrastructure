# Nomad Concepts and Architecture

This note uses HashiCorp's current Nomad documentation pages, whose source identifies the documentation edition as Nomad 2.1.x. The existing command reference also uses a 2.1.x baseline. The deployed version, edition, topology, and integrations are unknown; compatibility and applicability to the deployment are therefore unverified. Version-sensitive details should be checked against the deployed release before an incident change.

## Purpose and Components

Nomad schedules and runs workloads across machines. A **job** describes desired work; a **task** is a unit of work, and an **allocation** assigns a task group to a client. Jobs specify requirements such as resources and placement constraints. See the [architecture](https://developer.hashicorp.com/nomad/docs/architecture) and [glossary](https://developer.hashicorp.com/nomad/docs/glossary).

- **Servers** accept jobs, manage cluster state, and make scheduling decisions. Servers in a region form a consensus group with an elected leader.
- **Clients** register resources and task drivers, receive allocations, run workloads, and report status to servers.
- A **region** can contain clients in multiple datacenters. Federated regions keep job and client state separate, while selected global objects, such as ACL policies and namespaces, replicate from the authoritative region.

## How It Fits Together

A user submits a desired job to a server. Servers evaluate the job and available client resources and constraints, then create allocations for suitable clients. Clients run the assigned tasks and report their state. The desired job, the scheduling decision, the allocation, and the task's application health are distinct things.

## Support Perspective

Illustrative example: a job may be accepted but have no suitable placement because its constraints or resource requests cannot be satisfied. Investigate the evaluation and placement context separately from whether an already running application is healthy. Server membership alone does not establish consensus health or workload health. No such condition has been observed in the deployment.

## Scheduling and Workload Lifecycle

A **task group** is the unit of placement: its tasks run together in an allocation on one client. An **evaluation** is Nomad's work item for reconciling desired and actual state; the scheduler turns it into a plan to create, update, or stop allocations. Evaluation completion means the scheduling work finished, not that the workload itself completed or is healthy. A task driver is the client-side mechanism used to run a task. See [how scheduling works](https://developer.hashicorp.com/nomad/docs/concepts/scheduling/how-scheduling-works) and the [glossary](https://developer.hashicorp.com/nomad/docs/glossary).

### Service jobs and batch jobs

Choose the job type by the intended end state, not just by how long a task usually runs.

| Type | Intended outcome | Practical interpretation |
| --- | --- | --- |
| **Service** | Keep the requested workload running until it is explicitly stopped or changed. | A task exit is treated as a failure. Nomad applies the restart policy and, if its restart handling is exhausted, may reschedule the allocation according to its reschedule policy. A running allocation is not proof that the application is ready or healthy. |
| **Batch** | Run work to successful completion. | A task that exits successfully is normally finished, not a failed service needing to be brought back. A failed task can be retried under the restart policy and may be rescheduled under the reschedule policy. Task-group count controls the requested number of instances; it does not by itself establish that work is safe to run more than once. |

The service scheduler is optimized for long-lived workloads and uses broader candidate-node ranking. The batch scheduler makes placement optimizations for short-lived work. Both still have to satisfy constraints and resource needs, and neither guarantees placement when capacity or eligible clients are unavailable. Use a service job for something that should remain available; use a batch job for finite work such as a report, migration, or data-processing run. These examples are illustrative, not deployment observations. See [job schedulers](https://developer.hashicorp.com/nomad/docs/concepts/scheduling/schedulers).

### State and completion are different signals

There are several separate milestones: the job is registered, an evaluation is processed, allocations are placed, tasks start, and the application performs its intended work. A successful evaluation or accepted job registration does not prove that tasks have started. Likewise, a task in `running` state does not establish application readiness, correctness, or successful completion of a batch operation.

For batch and system-batch jobs, Nomad's UI status **Complete** means all expected allocations are complete; **Running** means all expected allocations are running. The CLI's more rigid `running` status means the job has non-terminal allocations, while `dead` means all evaluations and allocations are terminal. A CLI `dead` status does not establish successful completion; failed allocations can also be terminal. `dead (stopped)` specifically indicates a manual stop. Inspect allocation/task results and events to determine the outcome. A successfully completed batch allocation is an expected terminal state, not a reason to restart it automatically. See [job statuses](https://developer.hashicorp.com/nomad/docs/concepts/job).

### Restart, reschedule, and repeated work

These policies act at different stages:

- **Restart** is task-level recovery on the client already running the allocation. It applies the configured attempts, interval, and delay after task failure.
- **Reschedule** is a scheduler action for a failed allocation after restart handling is exhausted (or when allocation setup fails); it attempts placement elsewhere according to policy and available capacity.
- **Migration** during a client drain and replacement after a lost client are distinct paths; Nomad documents that they do not use the job's reschedule policy.

Do not treat any of these recovery paths as an exactly-once execution guarantee. A task can perform an external side effect and then fail before Nomad records successful completion; a subsequent restart or replacement can run the work again. Batch applications should therefore use idempotent operations, deduplication keys, transactions, or other application-level safeguards appropriate to the side effect. Review retry and reschedule limits with the job's behavior in mind: retries are useful for transient faults but can repeat expensive or non-repeatable operations. Service startup routines also need to tolerate retries. See the [restart policy](https://developer.hashicorp.com/nomad/docs/job-specification/restart) and [reschedule policy](https://developer.hashicorp.com/nomad/docs/job-specification/reschedule).

### Periodic batch jobs

Use a periodic job when finite work should be launched on a schedule, rather than making a long-running service imitate a scheduler. The documented periodic scheduler is available for `batch` and `sysbatch` jobs. Scheduling uses UTC unless a time zone is configured. By default, `prohibit_overlap` is false; enabling it makes that periodic job wait for its previous instance to complete, but does not prevent other jobs from overlapping. If runs can take longer than the interval, decide explicitly whether overlap is safe and whether a maximum run duration is appropriate.

Periodic scheduling does not make the work exactly once. Plan for retries, operational re-launches, and overlap if permitted; make side effects idempotent or deduplicated. Prefer UTC for predictable schedules. If a local time zone is required, account for daylight-saving changes: a scheduled time in a skipped spring-forward hour may be skipped, while a duplicated fall-back hour may run twice. The periodic block cannot be added by updating an existing non-periodic job; check the version-matched documentation and migration process before changing job type. See the [periodic block reference](https://developer.hashicorp.com/nomad/docs/job-specification/periodic).

### Dependencies within and between jobs

Nomad's `lifecycle` hooks express task ordering inside a task group. A non-sidecar `prestart` task must finish successfully before the group's main tasks start, making it suitable for finite initialization or a readiness gate. A `poststart` task begins after main tasks are running; that does not prove they are application-ready. `poststop` runs after main tasks have stopped or exhausted their failure retries. Sidecar lifecycle tasks are intended to live alongside the main tasks. These hooks are task-group lifecycle controls, not a general transaction or dependency manager for unrelated jobs.

If one job depends on an external service or another job, explicitly verify the dependency's required readiness condition, or coordinate sequencing through the deployment process. HashiCorp's task-dependency guide demonstrates a prestart task waiting for an advertised service; it does not make service registration alone proof that the dependency can handle the intended workload. Avoid relying on fixed sleeps as readiness checks. See [task lifecycle](https://developer.hashicorp.com/nomad/docs/job-specification/lifecycle) and [configure task dependencies](https://developer.hashicorp.com/nomad/docs/job-declare/task-dependencies).

These concepts and policy defaults are documented against the Nomad 2.1.x documentation edition noted above. The deployment version, job specifications, service checks, integrations, and topology are unknown; confirm version-specific defaults and the actual job policies before diagnosing or changing production workloads.

## Allocation Exec and Restart Scope

Nomad offers operator actions at different scopes. An allocation is one placement of a task group on a client, and can contain multiple tasks. Choose the narrowest action that fits the diagnosed problem; a larger scope can interrupt more workload than intended.

### Exec is access to a running workload

`nomad alloc exec` runs a supplied process in a task of a running allocation. It is an interactive troubleshooting mechanism, not a restart or a new allocation. If the allocation has multiple tasks, identify the intended task explicitly; selecting by job can choose a random allocation, so it is a poor choice when investigating one specific instance. Commands run in the task context and can change application or filesystem state: “exec” is not inherently read-only. Prefer approved diagnostic actions, an exact allocation/task target, and the least-privileged authorized operator identity. Avoid exposing command output that may contain application data or secrets.

With ACLs enabled, exec requires `alloc-exec`, `read-job`, and `list-jobs`; workloads without filesystem isolation (for example, `raw_exec`) require the more sensitive `alloc-node-exec` capability instead. The client setting `disable_remote_exec` can disable this feature. These controls matter because exec is powerful access into a live workload, not just a status query. See the [allocation exec reference](https://developer.hashicorp.com/nomad/commands/alloc/exec), [ACL capabilities](https://developer.hashicorp.com/nomad/docs/other-specifications/acl-policy), and [client `disable_remote_exec` setting](https://developer.hashicorp.com/nomad/docs/configuration/client#disable_remote_exec).

### Restart one task, one allocation, or a job's allocations

| Scope | What the operator action targets | Practical impact |
| --- | --- | --- |
| **Task** | `nomad alloc restart` with a task selected restarts that task in its existing allocation. | Narrowest restart scope; other tasks in that allocation are not the selected restart target. |
| **Allocation** | `nomad alloc restart` without a task selection restarts all currently running tasks in that one allocation, in place. | Affects the task group placement on that client, not every allocation of the job. |
| **Job workload** | `nomad job restart` defaults to restarting running tasks in the job's allocations in place, one allocation per batch. It can be narrowed to groups or tasks and batched differently. | Can affect many instances over time. It does not update the job specification or create a deployment. |

These are operator-initiated actions, distinct from Nomad's **automatic restart policy**. The job's `restart` stanza governs task failures and local restart attempts; once the configured attempts are exhausted, the `mode` and `reschedule` policy determine subsequent behavior. An in-place operator restart is not the same as stopping an allocation so the scheduler can place a replacement. See the [`alloc restart` reference](https://developer.hashicorp.com/nomad/commands/alloc/restart), [`job restart` reference](https://developer.hashicorp.com/nomad/commands/job/restart), and [restart policy](https://developer.hashicorp.com/nomad/docs/job-specification/restart).

With ACLs enabled, both restart commands require `alloc-lifecycle` and `read-job`; `alloc restart` also requires `list-jobs`, and `job restart` requires `list-jobs` when using a job prefix rather than an exact ID. Use a narrowly scoped operator token, not broader permissions by default.

The `job restart` name refers to the allocations belonging to a Nomad workload job. It does **not** mean restarting Nomad's server/control-plane job or the Nomad agents. The command's `-reschedule` option changes scope: it stops and migrates allocations so the scheduler can make new placements; the official reference notes that this operation ignores the job's `reschedule` block. It is not equivalent to an in-place restart or an ordinary policy-driven reschedule.

### Production distinctions and checks

- Start with status and task events. Confirm the exact namespace, job ID, allocation ID, task group, task name, allocation's client, job type, and whether tasks are running or already completed. Inspect the job's restart, reschedule, update, and migration policies before selecting an action.
- If one task is the problem, prefer its task-level restart over restarting the whole allocation. If the client or placement itself is suspected, an in-place restart may not address that cause; assess the replacement-placement path and available capacity instead.
- A job-wide restart is potentially service-impacting even when it proceeds in batches. The default batch size of one limits concurrency, but does not guarantee application availability or successful recovery. Check redundancy and application health between batches; stop if capacity or service health degrades. The command's reported allocation/task state is not proof of application readiness.
- The `-all-tasks` option includes tasks that have already run, such as non-sidecar lifecycle tasks. For batch work, explicitly consider duplicate or non-idempotent effects before rerunning completed work; a completed batch task is not automatically a task that needs restarting.
- Validate recovery independently: confirm the intended task or allocation returned to an appropriate state, the expected number of instances is present, and application-level health and dependencies are good. A successful command response alone does not establish service health.

These are operational cautions, not observations about this deployment. Exact CLI syntax, authorization, behavior and defaults must be checked against the installed release and job configuration before a production action. The official command pages consulted are from the Nomad `v2.1.x` documentation source; the deployed version is unknown, so compatibility is unverified.

## Networking and Service Connectivity

Nomad networking involves three separate concerns: **agent/control-plane communication**, **network access for allocations**, and **service discovery**. Nomad schedules work and provides address/port information; it does not, by itself, create a general overlay network, application load balancer, or DNS service for every workload. A task being scheduled or registered therefore does not prove that a caller can route to it. See [Nomad networking](https://developer.hashicorp.com/nomad/docs/networking) and [service discovery](https://developer.hashicorp.com/nomad/docs/networking/service-discovery).

### Agent traffic, addresses, regions, and firewalls

The default Nomad agent ports are:

| Port | Protocol | Purpose and usual reachability |
| ---: | --- | --- |
| `4646` | TCP | HTTP API, served by clients and servers. Permit access from the approved CLI/API users and systems that need the API. |
| `4647` | TCP | Internal RPC for client-to-server and server-to-server communication. Clients need to reach their regional servers; servers need to reach their peers. |
| `4648` | TCP and UDP | Serf gossip between servers, including LAN and WAN gossip. Nomad's production requirements say clients do not need to reach this port. |

These are defaults, not immutable values; agent configuration can change addresses and ports. Firewalls should permit the required source-to-destination flows for the actual topology, not expose all agent ports indiscriminately. Workload ports are separate from these agent ports. See [production network requirements](https://developer.hashicorp.com/nomad/docs/deploy/production/requirements#ports-used) and [agent networking configuration](https://developer.hashicorp.com/nomad/docs/configuration#ports).

`bind_addr` (or per-service `addresses`) controls where an agent listens. `advertise` controls which address peers or API clients are told to use. A wildcard listener such as `0.0.0.0` is not itself a usable remote destination; Nomad selects an address to advertise unless one is specified. An advertised address must be routable from the relevant peers or clients. Check the advertised HTTP address from operator/API networks and the advertised RPC address from Nomad clients. For server-to-server RPC, Nomad uses the advertised Serf IP with the advertised RPC port; servers must also reach each other's advertised Serf addresses for gossip. NAT or multihomed hosts may require explicit advertise addresses; incorrect advertisements can cause failures even when a local listener is healthy. See the [bind and advertise settings](https://developer.hashicorp.com/nomad/docs/configuration#bind_addr), [advertise settings](https://developer.hashicorp.com/nomad/docs/configuration#advertise), and [addresses settings](https://developer.hashicorp.com/nomad/docs/configuration#addresses).

A **region** is served by one Nomad server cluster; a **datacenter** is a grouping of clients within a region. A client must join servers in the same region, but it can be in a different datacenter. Separate regions are independent and do not share jobs, clients, or ordinary state; federation uses WAN gossip and is not state replication. Plan firewall rules and server placement for the real region/datacenter design, and keep inter-server latency within the production requirements. See [architecture](https://developer.hashicorp.com/nomad/docs/architecture), [datacenter configuration](https://developer.hashicorp.com/nomad/docs/configuration#datacenter), and [production reference architecture](https://developer.hashicorp.com/nomad/docs/deploy/production/reference-architecture).

### Allocation network modes and ports

A task group's [`network` block](https://developer.hashicorp.com/nomad/docs/job-specification/network) declares the network namespace/mode and ports its tasks need. The default mode is `host`. In host mode, tasks use the client's network namespace; port allocation reserves a host port, and the task must listen on the assigned address/port as appropriate. In `bridge` mode, tasks in the group share an isolated network namespace and Nomad can map a host port to a port inside that namespace. `none` provides no network interfaces. `cni/<name>` uses a configured CNI network. These workload modes are distinct from Nomad's own agent-to-agent control-plane traffic.

Most listening services should request **dynamic ports**: Nomad selects an unreserved port from the client's configured dynamic range (documented defaults are `20000`–`32000`) and makes the chosen port available to the task, commonly through `NOMAD_PORT_<label>`. The application must actually use the assigned port; hard-coding its usual port can leave it listening elsewhere. With bridge mode, a `to` value expresses the destination port inside the allocation while the host-side port can remain dynamic. Some drivers provide their own port mapping, so verify how the selected task driver consumes the network block and port label.

A **static port** asks for a particular host port. Use it only when the workload genuinely requires a fixed port (HashiCorp calls out system jobs and specialized workloads such as load balancers); it can constrain placement, cause collisions, and complicate parallel instances. A static reservation is not a firewall rule and does not guarantee that the application is bound correctly or reachable. The documented dynamic range should also be checked against the operating system's ephemeral-port range to avoid overlap. See [port allocation and mapping](https://developer.hashicorp.com/nomad/docs/job-specification/network#port-parameters), [dynamic ports](https://developer.hashicorp.com/nomad/docs/job-specification/network#dynamic-ports), and [static ports](https://developer.hashicorp.com/nomad/docs/job-specification/network#static-ports).

Binding address and allocated address/port are separate decisions: the `network` block reserves or maps a port, but the application chooses its listening address. `0.0.0.0` means all addresses in that task's network namespace; it is not equivalent to “private.” In bridge mode, a loopback-only listener is confined to the allocation, while a listener on a general interface can be reachable more broadly when port forwarding is configured. Conversely, an application bound to `127.0.0.1` will not accept remote connections through a host port mapping. Confirm the mode, `host_network`, mapping, bind address, and route together before changing firewall rules. See [binding addresses](https://developer.hashicorp.com/nomad/docs/job-specification/network#binding-to-0-0-0-0) and [bridge networking](https://developer.hashicorp.com/nomad/docs/networking#bridge-networking).

**Platform and driver limits matter.** The current job-specification documentation says network modes such as `bridge`, `none`, and `cni/*` are supported only on Linux clients; other operating systems use host networking. Bridge mode also depends on installed CNI reference plugins and is documented as supported for the Docker, exec, raw_exec, and Java task drivers. Docker has its own networking behavior; mixing task-level Docker `network_mode` with the group-level Nomad mode can produce unexpected results. CNI plugin compatibility, Linux bridge/kernel and firewall behavior, and driver support must be verified for the deployed OS and Nomad release. See [network-mode requirements](https://developer.hashicorp.com/nomad/docs/job-specification/network#network-modes), [bridge networking with Docker](https://developer.hashicorp.com/nomad/docs/networking#bridge-networking-with-docker), and [CNI setup](https://developer.hashicorp.com/nomad/docs/job-networking/cni).

### Service registration and health checks

Port allocation and service registration are related but not interchangeable. A job's [`service` block](https://developer.hashicorp.com/nomad/docs/job-specification/service) can register an endpoint with either Nomad's native provider or Consul. The service's address mode and port label determine what endpoint is advertised; the `check` block specifies a separate health probe and its address mode. For host networking, the host address and allocated host port are common. For bridge/CNI allocation addresses, the chosen address mode must match what the consumer or checker can reach. In particular, Consul must be able to reach the address used for its HTTP/TCP checks. See [service address modes](https://developer.hashicorp.com/nomad/docs/job-specification/service#address_mode) and [check address modes](https://developer.hashicorp.com/nomad/docs/job-specification/check#address_mode).

Nomad-native service discovery is a lightweight option using Nomad's service information and templates; the official comparison says it has no health-based filtering. Consul is a separate product/integration: it provides a service catalog, DNS, and health-aware discovery features, and requires the Consul components and connectivity appropriate to that design. Do not infer that Nomad's native service registry, Consul registration, Consul DNS, or Consul service mesh is enabled merely because Nomad schedules the workload. Nor does a healthy check establish that every caller can route to the endpoint. See the [service discovery comparison](https://developer.hashicorp.com/nomad/docs/networking/service-discovery) and [Consul service mesh integration](https://developer.hashicorp.com/nomad/docs/networking/consul).

### Production troubleshooting distinctions

- **Client cannot connect to servers or reports lost connectivity:** check its configured region, target server list, RPC address advertisement, TCP reachability to the configured RPC port, and relevant TLS settings. For server membership or inter-server issues, separately assess RPC and Serf connectivity among the server peers. A reachable HTTP API does not prove RPC or gossip is reachable.
- **Job is pending or placement fails:** verify eligible clients have the required network mode, driver, host network and unreserved port capacity. A requested static port or missing Linux/CNI/driver capability can narrow placement; this is a scheduling/network-resource issue, not necessarily an application outage.
- **Allocation is running but callers cannot connect:** confirm the allocation's actual client and address/port, the task's effective bind address, the `NOMAD_PORT_<label>` value or driver mapping, host firewall/security rules for that workload port, and the route from the caller. Check host versus allocation address mode and whether the port is exposed through the selected mode.
- **Discovery returns an unusable endpoint or a check fails:** compare the service's advertised address/port and address mode with the check's target and the consumer's route. A check may originate from a Nomad client or Consul agent with a different network path from the real caller. Confirm the actual registration provider and service-discovery consumer; do not treat a registration, passing check, or running task as an end-to-end request test.

These are diagnostic paths, not findings about this workspace's deployment. Exact port ranges, listeners, advertised addresses, firewall policy, operating systems, task drivers, service provider, Consul topology, and network integrations are unknown. Verify them against the running Nomad configuration and the documentation for the installed version before making production changes.

## Practical Triage

- For missing instances, compare desired group count, evaluation and placement failures, client eligibility and available resources. A registered job does not guarantee placement.
- For an existing allocation, separate task startup or exit events from placement issues; examine driver availability and workload dependencies in the relevant client context.
- For an update, distinguish the desired job version and deployment progress from the status of each allocation and its application checks. A running task is not automatically ready to serve.

These are investigation paths, not observations. Consult the matching deployed-version documentation before interpreting policy defaults or integrating Nomad status with another product.

## Draining Allocations Safely

**Drain is a client-node operation, not a server-failure recovery operation.** It makes a client ineligible for new scheduling and progressively moves suitable allocations to other eligible clients. Use it for planned maintenance, decommissioning, or a reachable client that should be emptied. A server may run workloads only if it is also configured as a client; in that case, drain the client identity and separately assess the server's Raft role.

For service groups with more than one allocation, the job's `migrate` strategy controls the migration batch size and the conditions for considering a replacement healthy. `max_parallel` limits how many allocations are stopped for migration at once; `min_healthy_time` sets how long a replacement must remain healthy, while `healthy_deadline` marks it unhealthy if it does not become healthy in time. A node's drain deadline overrides the migration strategy. This is a workload-level availability control, not a guarantee that replacement placement will succeed. It depends on spare capacity, constraints, drivers, networking, and any service checks.

Important distinctions during support triage:

- A planned drain migrates eligible service allocations using the `migrate` policy; batch and system allocations have different behavior. When a client is lost, Nomad's replacement behavior does not use the `migrate` policy.
- A task or allocation failure can cause a **restart** in place and, when restart handling is exhausted, a **reschedule** elsewhere. These are different from migration.
- Batch allocations are normally allowed to finish; a drain without a deadline can wait for them. System jobs are treated specially and normally remain until other allocations have exited. A drain deadline can force remaining allocations to stop, so it is an operational cut-off rather than proof of a healthy migration.
- When draining several clients, make all target clients ineligible before starting migrations. Otherwise replacement allocations can land on a client that is about to be drained, creating avoidable churn and capacity pressure.

Before a production drain, confirm that the remaining eligible clients can satisfy the jobs' resource requests and placement constraints, and that service discovery or health checks will remove old instances and admit replacements as intended. During the drain, distinguish “allocation stopped on the old client” from “replacement allocation healthy.” Afterward, keep the drained client ineligible until it is ready to receive work again. The exact drain flags, deadlines, and output belong in the command reference; this note intentionally does not duplicate them.

Official references: [Migrate workloads](https://developer.hashicorp.com/nomad/docs/manage/migrate-workloads), [`migrate` block](https://developer.hashicorp.com/nomad/docs/job-specification/migrate), [restart and reschedule distinction](https://developer.hashicorp.com/nomad/docs/job-specification/reschedule), and [disconnect/lost-client behavior](https://developer.hashicorp.com/nomad/docs/job-specification/disconnect).

## Server Failures, Quorum, and Availability

Nomad servers in one region form one Raft peer set; clients do not participate in that server consensus group. The leader replicates state to followers. A **quorum** is a majority, `floor(n/2) + 1`, of the Raft voters. A committed entry must be durably stored on a quorum. Without quorum, Nomad cannot commit new Raft log entries or safely change peer membership, so control-plane operations become unavailable even though this is not the same as every already-running task immediately stopping.

Use the following failure model when all listed servers are voters:

| Regional servers | Quorum | Server failures tolerated without losing quorum |
| ---: | ---: | ---: |
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

Three or five servers per region are the documented recommended sizes. Adding servers does not mean “one more failure is always safe”: the peer-set size changes the majority required. Also, regions have independent consensus groups; a healthy region does not provide Raft quorum for another region, and Nomad does not replicate regional data between regions.

For a single failed server in a multi-server cluster:

1. First determine whether it is recoverable and whether the cluster still has quorum. Restoring it, or rebuilding it with the same IP address as documented, is the least invasive path.
2. If it is permanently gone and quorum remains, remove the stale member through the documented membership-recovery process, then verify the Raft peer list and leader. Do not remove a server merely because it is temporarily unreachable if it may later return with its old identity.
3. If quorum is already lost, ordinary membership changes cannot repair the peer set because those changes themselves require committed Raft writes. Restoring enough failed servers may restore quorum; a client drain cannot.

These are decision points, not observations about this deployment. A server membership view, leader status, or client registration status must be collected from the actual cluster before choosing a recovery path.

Official references: [Nomad architecture](https://developer.hashicorp.com/nomad/docs/architecture) and [Raft consensus and failure tolerance](https://developer.hashicorp.com/nomad/docs/architecture/cluster/consensus).

## Recovery After Loss of Quorum

HashiCorp documents two materially different recovery cases:

- **Quorum preserved:** recover or replace the failed server, or remove a permanently failed member using the supported online procedure. Verify the resulting peer set. The goal is to restore a healthy replicated group without rewriting its history.
- **Quorum lost:** this is a complete control-plane outage requiring an outage-recovery procedure. The documented recovery uses a `raft/peers.json` file containing the remaining servers, deployed identically to all remaining servers before restart. The excluded servers must be confirmed failed and unable to rejoin; otherwise two incompatible peer configurations could be brought online.

The quorum-loss procedure is a last-resort recovery, not routine scaling. HashiCorp warns that ingesting `peers.json` can implicitly commit outstanding, previously uncommitted Raft entries, so committed state may be incomplete and data loss is possible. The remaining servers should be stopped for the recovery procedure, and the recovered cluster should be checked for a leader and a correct peer set before introducing fresh replacement servers. Later replacement servers can be joined with clean data directories according to the supported joining process.

Do not delete the documented `raft/peers.info` file. Do not invent peer IDs, addresses, or protocol formats: the recovery file format depends on the Raft protocol version and the server data directory. In particular, do not apply a single-server recovery simply because it is convenient; it changes the peer set and carries the documented risk of committing entries that were not previously committed. Preserve backups and key material as required by the deployed version before attempting recovery.

Operationally, separate recovery of the **control plane** (leader, quorum, peer membership, and state) from recovery of **workloads** (client availability, allocations, replacement capacity, and application health). Once the server quorum is restored, re-check evaluations and allocations; a recovered control plane does not by itself prove that every allocation is healthy or that the application has regained capacity.

Official reference: [Recover from an outage](https://developer.hashicorp.com/nomad/docs/manage/outage-recovery). This page explicitly documents the recovery trade-offs and the `peers.json` process; follow the deployed release's procedure rather than treating this concept note as a substitute for an incident runbook.

## Production Support Checklist

Classify the event before acting:

1. **Planned client maintenance:** make the target client ineligible, drain it, watch replacement health and capacity, then keep it ineligible until maintenance is complete.
2. **Lost client:** investigate client reachability and allocation replacement; do not expect a drain migration policy to apply.
3. **One failed server with quorum:** restore or replace it, or remove it only through the supported membership path.
4. **Several failed servers without quorum:** stop routine membership changes and use the documented outage-recovery decision path with backups, identity, peer-set, and data-loss review.

The workspace does not identify the deployed Nomad version, server count, region layout, client/server co-location, storage backup policy, or whether ACL, Consul, or service checks are integrated. Those gaps prevent a deployment-specific recovery recommendation. No outage or observed cluster state is asserted here.