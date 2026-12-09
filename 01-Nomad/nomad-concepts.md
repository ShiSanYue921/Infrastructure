# Nomad Concepts and Architecture

This note uses HashiCorp's current unversioned Nomad documentation; the existing command reference uses a 2.1.x baseline. The linked pages were not independently verified against a pinned 2.1.x edition. The deployed version, edition, topology, and integrations are unknown; compatibility and applicability to the deployment are unverified.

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

A **task group** is the unit of placement: its tasks run together in an allocation on one client. An **evaluation** is Nomad's work item for deciding whether the desired state needs scheduling changes; the scheduler produces a plan to create, update, or stop allocations. An evaluation is therefore not itself an allocation or a task execution. A task driver is the client-side mechanism used to run a task. See [scheduling](https://developer.hashicorp.com/nomad/docs/concepts/scheduling/how-scheduling-works) and the [glossary](https://developer.hashicorp.com/nomad/docs/glossary).

Job type changes what success means: a **service** job is intended to keep running, a **batch** job is intended to complete, and a **system** job targets every eligible client. A completed batch task is not necessarily a failure. Restart and reschedule policies are also distinct: restarting acts on the task in its allocation, whereas rescheduling creates a replacement allocation subject to the applicable policy and placement constraints. System jobs do not have rescheduling. See [job schedulers](https://developer.hashicorp.com/nomad/docs/concepts/scheduling/schedulers).

## Practical Triage

- For missing instances, compare desired group count, evaluation and placement failures, client eligibility and available resources. A registered job does not guarantee placement.
- For an existing allocation, separate task startup or exit events from placement issues; examine driver availability and workload dependencies in the relevant client context.
- For an update, distinguish the desired job version and deployment progress from the status of each allocation and its application checks. A running task is not automatically ready to serve.

These are investigation paths, not observations. Consult the matching deployed-version documentation before interpreting policy defaults or integrating Nomad status with another product.