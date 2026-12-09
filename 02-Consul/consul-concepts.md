# Consul Concepts and Architecture

This note uses HashiCorp's current unversioned Consul documentation; the existing command reference uses a 2.1.x baseline. The linked pages were not independently verified against a pinned 2.1.x edition. The deployed version, edition, topology, and enabled features are unknown; deployment compatibility is unverified.

## Purpose and Components

Consul provides a service registry and can support service discovery and service mesh. Its [architecture](https://developer.hashicorp.com/consul/docs/architecture) separates the **control plane**, which maintains service information and configuration, from the **data plane**, where application traffic flows.

- **Agents** participate in a Consul datacenter and can register services and checks.
- **Servers** maintain control-plane state using Raft consensus. Gossip provides a membership view; membership is not the same as Raft quorum.
- A **service catalog** records registered services and their instances. Health checks provide separate information about their condition.
- When service mesh is configured, **proxies and gateways** can handle application traffic in the data plane. Mesh is optional; the catalog alone does not imply proxies are deployed.

## How It Fits Together

Services register with Consul; clients can discover their addresses and health information. In a mesh-enabled design, proxies use control-plane information to manage connections between workloads. Registration, a passing health check, and a successful end-to-end request answer different questions.

## Support Perspective

Illustrative example: a service may appear in the catalog while its health check fails or its endpoint cannot be reached by a caller. Compare catalog entries, check status, discovery scope, and the actual network path. No deployment behavior has been observed. See [Consul architecture](https://developer.hashicorp.com/consul/docs/architecture) and [gossip](https://developer.hashicorp.com/consul/docs/concept/gossip).

## Discovery, Health, and Membership

A service name can represent multiple registered **instances**, each with an address and port. Discovery consumers can use Consul's DNS or API; the response and health filtering depend on the interface and request. Registration is an assertion about an endpoint, not proof that the endpoint is reachable from every caller. Checks can describe node or service health; a check result is only as meaningful as the configured check. See [Consul documentation](https://developer.hashicorp.com/consul/docs/discover) and [architecture](https://developer.hashicorp.com/consul/docs/architecture).

Datacenters are administrative and network scopes; check the target datacenter when comparing a caller's discovery result with a catalog view. The gossip membership view tracks agents; Raft quorum among servers commits control-plane state. Seeing agents in membership does not establish that the server quorum can commit changes, nor that service endpoints are healthy. Federation and cross-datacenter connectivity must be confirmed rather than inferred.

## Mesh and Security Boundaries

When mesh is enabled, service-side proxies receive configuration from Consul and mediate traffic between services. Service **intentions** express mesh access rules; Consul **ACLs** control access to Consul resources and APIs. Neither a catalog registration nor an ACL grant alone establishes that a mesh connection is allowed. TLS, intentions, proxy configuration, and network reachability are separate checks. See [Consul service networking](https://developer.hashicorp.com/consul/docs/secure-mesh/intention).

Illustrative investigation: if a caller gets an address but requests fail, first compare the selected instance and port with its check, then follow the caller-to-endpoint path. If mesh is actually present, also examine proxy and intention context. If discovery itself differs between callers, compare their datacenter, query method, permissions, and DNS path. Do not assume mesh, a particular health filter, or federation is enabled in the deployment.