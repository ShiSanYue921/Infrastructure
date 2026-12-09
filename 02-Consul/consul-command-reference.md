# Consul Command Reference

Practical, read-only first checks for technical support. Documentation baseline: HashiCorp's current, unversioned Consul command and API documentation, consulted 2026-12-10. The deployed Consul version, operating system, and deployment model are unknown; the workspace's concept note does not identify them. Verify compatibility against the installed CLI and matching server documentation.

## Before You Start

- Run these examples in a Bash-compatible shell on a machine with the Consul CLI and network access to the intended agent. The health API examples also require `curl`.
- First check the installed client with `consul version` and command help. Client and server versions can differ.
- Replace values in angle brackets, keeping the surrounding quotes. Configure the correct Consul agent address, datacenter, TLS certificates, and ACL token using your team's approved process. The CLI defaults to `http://127.0.0.1:8500` and the target agent's datacenter when not configured. Confirm the target before querying it.
- When ACLs are enabled, use a suitably scoped token: membership and node catalog queries require `node:read`; service catalog queries require `service:read`; the health API requires both `node:read` and `service:read`; KV reads require `key:read`. Other commands can require additional permissions. Results may be filtered by ACLs.
- Enterprise namespaces and partitions can affect which results are visible. Do not copy tokens, private keys, sensitive configuration, account data, or trade data into notes or incident reports.
- All examples below query state without changing the cluster. Results are not proof that the application or its downstream dependencies are healthy.

See [CLI connection and authentication settings](https://developer.hashicorp.com/consul/commands).

## Version And Help

Check the installed CLI version and supported options:

```bash
consul version
consul -h
consul catalog nodes -h
```

Expected: local CLI version, available commands, and node catalog options. The CLI version does not necessarily match every server version. See [version](https://developer.hashicorp.com/consul/commands/version).

## Cluster And Agent

List the members known to the target agent and their gossip state:

```bash
consul members
consul members -detailed
```

Expected: members with `alive`, `left`, or `failed` states; the detailed view adds information. Membership is the agent's gossip view and does not by itself establish Raft quorum or application health. See [members](https://developer.hashicorp.com/consul/commands/members).

Inspect the Raft server peer configuration. Consul documents `list-peers` as requiring no ACL capability; confirm network/TLS access and do not confuse this view with gossip membership.

```bash
consul operator raft list-peers
```

Expected: server peers, leader or follower state, voter status, and commit information. This shows the configuration, not a complete health assessment or application health. See [Raft operator](https://developer.hashicorp.com/consul/commands/operator/raft#list-peers).

Inspect the target agent's diagnostic statistics:

```bash
consul info
```

Expected: agent and gossip statistics, plus server-specific information where applicable. See [agent info](https://developer.hashicorp.com/consul/commands/info).

## Service Discovery

List registered services and optionally their tags:

```bash
consul catalog services
consul catalog services -tags
```

Expected: visible service names and, with `-tags`, their tags. Registration alone does not establish that a service is healthy. See [catalog services](https://developer.hashicorp.com/consul/commands/catalog/services).

List catalog nodes and identify nodes providing a service:

```bash
consul catalog nodes
consul catalog nodes -service="<service-name>"
```

Expected: registered nodes and addresses, or nodes matching the given service. An empty result can reflect the wrong datacenter, ACL filtering, or no matching registration. See [catalog nodes](https://developer.hashicorp.com/consul/commands/catalog/nodes).

## Service Health

The following queries use the HTTP API, not the Consul CLI. Prepare a protected curl configuration file with the approved `X-Consul-Token` header when needed and the appropriate CA and client certificate settings; do not put a real token in these examples. Consul CLI environment variables are not automatically applied to curl. Set the agent URL explicitly, including `https://` when TLS is required. URL-encode service names used in the path.

Inspect checks for a service:

```bash
curl --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/health/checks/<url-encoded-service-name>"
```

Expected: HTTP headers and a JSON array with check status such as `passing`, `warning`, or `critical`, and check output when available.

Inspect service instances and their associated node and service checks:

```bash
curl --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/health/service/<url-encoded-service-name>"
```

Expected: HTTP headers and JSON entries containing node, service, and checks. Review the `X-Consul-Results-Filtered-By-ACLs` response header when present; an empty response does not prove that no instances exist. Use the correct datacenter and, for Enterprise, namespace and partition. See [health API](https://developer.hashicorp.com/consul/api-docs/health).

## Key-Value Diagnostics

List key names below a known prefix without printing their values:

```bash
consul kv get -keys "<key-prefix>"
```

Expected: matching key names or prefixes. The default `/` separator limits how deeply keys are listed. Key names themselves may be sensitive; do not retrieve or share values unless required and authorized. See [KV get](https://developer.hashicorp.com/consul/commands/kv/get).