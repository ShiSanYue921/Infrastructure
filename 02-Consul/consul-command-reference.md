# Consul Command Reference

Practical, read-only first checks for technical support. Documentation baseline: HashiCorp's official Consul v2.1.x documentation, consulted 2026-12-11. The workspace's concept note mentions a 2.1.x documentation baseline, not a confirmed deployed version. The deployed Consul version, server operating system, and deployment model are unknown; verify compatibility against the installed CLI and matching server documentation before use.

## Before You Start

- Run these examples in a Bash-compatible shell (for example, an approved Bash environment on the Windows workstation or a server) with the Consul CLI and network access to the intended agent. The health API examples also require `curl`. The workstation OS is Windows; the Consul server OS and deployment model are unknown.
- First check the installed client with `consul version` and command help. Client and server versions can differ.
- Replace values in angle brackets, keeping the surrounding quotes. Configure the correct Consul agent address, datacenter, TLS certificates, and ACL token using your team's approved process. The CLI defaults to `http://127.0.0.1:8500` and the target agent's datacenter when not configured. Confirm the target before querying it.
- When ACLs are enabled, use a suitably scoped token: membership and node catalog queries require `node:read`; service catalog queries require `service:read`; the health API requires both `node:read` and `service:read`; KV reads require `key:read`. Other commands can require additional permissions. Results may be filtered by ACLs.
- Enterprise namespaces and partitions can affect which results are visible. Do not copy tokens, private keys, sensitive configuration, account data, or trade data into notes or incident reports.
- Diagnostics are read-only unless otherwise noted. Snapshot creation writes files, and the recovery procedures change state. Results are not proof that the application or its downstream dependencies are healthy.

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

## Production Server Outage And Quorum Loss

These are incident-response notes, not a substitute for the deployment's tested disaster-recovery plan. Examples use the Consul v2.1.x documentation. Confirm the installed server and CLI versions, Enterprise features, datacenter, current Raft peer set, and platform-specific service manager before acting. Run CLI queries from an approved admin host or a reachable Consul server, explicitly targeting the intended agent and using the team's TLS and ACL setup. The recovery procedures below apply to self-managed clusters; HashiCorp's outage tutorial excludes fully managed HCP clusters. For managed deployments, follow the provider's recovery procedure. Recovery steps are high impact and require incident authorization.

### Establish The Failure And Current Quorum

Raft quorum is a majority of the current voting Raft peers, not all peers, the LAN gossip membership list, or the configured `bootstrap_expect` value. For example, three voters need two voting servers; five voters need three. Without quorum, Consul cannot commit new Raft log entries. A node reported `alive` by gossip is not proof it is a healthy Raft voter. See [Consul consensus and quorum](https://developer.hashicorp.com/consul/docs/concept/consensus).

Check the installed client and the gossip view:

```bash
consul version
consul members -detailed
```

Expected: the CLI version/protocol and known members with `alive`, `failed`, or `left` states. Membership is only a gossip view; a network partition can make a live server appear failed. See [version](https://developer.hashicorp.com/consul/commands/version) and [members](https://developer.hashicorp.com/consul/commands/members).

Check Raft peers and local server diagnostics:

```bash
consul operator raft list-peers -stale
consul info
```

`-stale` allows a non-leader server to return peer information; it can still fail if the agent is unavailable. Compare voter membership, peer IDs and addresses, leader/follower states, commit indexes, and each server's `raft` state/term/index information. A peer list is not proof all peers can communicate or commit. `consul info` describes the agent receiving the request; compare results from reachable servers and review server logs and infrastructure/network health as well. See [Raft operator](https://developer.hashicorp.com/consul/commands/operator/raft) and [agent info](https://developer.hashicorp.com/consul/commands/info).

If the agent is reachable but no consistent snapshot or leader is available, a best-effort snapshot from a reachable server may preserve recoverable state:

```bash
consul snapshot save -stale "<snapshot-file>"
consul snapshot inspect "<snapshot-file>"
```

The stale snapshot may omit recent writes; it is not equivalent to a consistent leader snapshot and is not proof that a restore will succeed. Snapshot saving needs an ACL management token when ACLs are enabled. It writes the output file, a temporary file on the server, and a Raft snapshot under the server's data directory; check available disk space and use an approved destination. Treat the file as highly sensitive: HashiCorp warns that snapshots contain recoverable credentials. Store it encrypted with restricted access. A consistent snapshot cannot be obtained without quorum/a leader. See [snapshot save](https://developer.hashicorp.com/consul/commands/snapshot/save), [snapshot inspect](https://developer.hashicorp.com/consul/commands/snapshot/inspect), and [backup and restore](https://developer.hashicorp.com/consul/docs/manage/disaster-recovery/backup-restore).

### Recovery Decision: Bring Back Original Servers First

If all Consul servers appear down or no server agent is reachable, Consul CLI queries cannot establish Raft health. First use the platform's read-only infrastructure and process checks to distinguish stopped hosts/processes from a network partition or an agent/API outage. Restore original servers and their existing data through the approved platform runbook; do not initialize a new cluster as a shortcut. `bootstrap_expect` is for forming a cluster with empty data directories and does not make an existing server with persisted Raft state recover quorum.

If the original server processes or hosts are recoverable, restore connectivity and bring the original servers back with their existing Consul data, matching configuration, and compatible Consul versions. Do not delete, replace, or reinitialize their data directories, change `bootstrap_expect` to force a new cluster, or make simultaneous membership changes as a first response. Use the actual deployment's approved service manager/orchestrator; no service-control command is shown because the server OS and deployment model are unknown.

When quorum is still available, restore failed servers one at a time and verify membership and Raft health before proceeding to the next server. When quorum is lost, prioritize restoring enough of the original voters to regain a majority; do not use `force-leave` or `remove-peer` as a way to manufacture quorum. Stop and escalate if logs show storage corruption, incompatible versions, or conflicting/partitioned server groups. HashiCorp's [outage recovery tutorial](https://developer.hashicorp.com/consul/tutorials/operate-consul/recovery-outage) demonstrates recovery of failed servers and explains the possibility of data loss when quorum is lost.

After each server recovery, re-run the diagnostic commands above. Proceed only when the intended peers are present, one leader is reported, and the cluster is stable. A leader/peer check confirms Raft status, not application health or the completeness of data.

### Manual Raft Recovery From Surviving Server Data — Last Resort

Use this only when quorum cannot be restored by bringing original servers back, one or more servers with intact Consul data survive, and the incident commander approves a recovery with potential data loss. Prefer a tested snapshot restore or HashiCorp support guidance where appropriate. HashiCorp documents `peers.json` recovery for a cluster that has lost quorum; it manually replaces the Raft peer configuration with the listed servers and can implicitly commit outstanding log entries. Excluded peers are not part of the recovered configuration and must be handled through a deliberate replacement/rejoin plan. Data that was not replicated to surviving servers may be lost, and uncommitted entries may be committed. This is not a routine membership repair.

Prerequisites and safeguards:

- Confirm the exact Consul version, datacenter, current peer set, and which original servers have recoverable data. Fence or otherwise ensure the excluded/failed servers cannot rejoin during recovery. If those facts cannot be established, stop and escalate.
- Preserve the original server data and any available snapshots using the deployment's tested backup procedure. Do not overwrite or delete the only copy of a server's data. Do not use a snapshot restore and `peers.json` recovery as interchangeable steps.
- Identify each surviving server by its existing node ID and its reachable server RPC address/port (usually port `8300`, but use the configured port). The official tutorial identifies the node ID in the configured data directory's `node-id` file or server logs. Include all and only the surviving servers whose existing data is being retained. Do not invent IDs, addresses, or voter status.
- Coordinate a maintenance window and use the platform's approved way to stop the Consul server agent before placing the file. The actual `data_dir`, file owner, permissions, service name, and start/stop commands depend on the deployment and are not assumed here.

The recovery file is a JSON array at `<data_dir>/raft/peers.json`. For one surviving voter, its structure is:

```json
[
  {
    "id": "<existing-survivor-node-id>",
    "address": "<survivor-server-rpc-address>:<configured-rpc-port>",
    "non_voter": false
  }
]
```

For multiple surviving servers, HashiCorp says the list must include all survivors; the linked tutorial demonstrates recovery with only one. Do not extrapolate its single-node startup sequence to multiple survivors: obtain the version-specific procedure and specialist guidance for coordinating their recovery. The server reads the file during startup and deletes it after successful recovery, according to HashiCorp's [outage recovery tutorial](https://developer.hashicorp.com/consul/tutorials/operate-consul/recovery-outage#manual-recovery-using-peers-json). Use the file only on the intended surviving server data set, with the Consul process stopped; a mistaken peer list can make recovery worse.

After the platform operator starts the agent, check its logs for successful recovery and confirm the file was consumed. Then verify with:

```bash
consul operator raft list-peers
consul info
consul members -detailed
```

Expected: one leader, only the deliberately recovered peer set, and reachable members with consistent Raft status. Add replacement servers only through the normal, version-compatible deployment process, one at a time; verify the peer list and quorum after each join. There is no simple rollback for a successful peer-configuration rewrite. If recovery fails, stop rather than repeatedly restarting, changing the peer file, deleting data, or bootstrapping another cluster; preserve the data and follow the approved disaster-recovery plan or escalate to HashiCorp support.

### Snapshot Restore: Separate Disaster-Recovery Path

For complete loss of the server fleet, or when rebuilding a datacenter is the chosen recovery path, restore a verified snapshot to a newly deployed, stable Consul cluster with a leader. HashiCorp documents restoring into a fresh cluster running the same Consul version as the cluster that produced the snapshot. Confirm the target cluster, snapshot provenance, version, credentials, ACL implications, and federation requirements before proceeding. Snapshot restore is a potentially dangerous low-level Raft operation and is not designed to handle server failures during the restore; do not run it against an unstable or unintended production cluster.

Inspect the snapshot before the approved restore:

```bash
consul snapshot inspect "<snapshot-file>"
```

Only after the target cluster is stable, has a leader, matches the snapshot's source version, and the recovery is explicitly approved:

```bash
consul snapshot restore "<snapshot-file>"
```

Expected: the restore command reports completion; then verify the restored catalog, ACL behavior, and application-specific state using the approved checks. A successful command is not proof that all dependent systems or WAN federation have recovered. HashiCorp's primary-datacenter guide describes redeployment, snapshot restore, ACL agent-token setup, server/client restarts, and federation validation. See [snapshot restore](https://developer.hashicorp.com/consul/commands/snapshot/restore), [backup and restore](https://developer.hashicorp.com/consul/docs/manage/disaster-recovery/backup-restore), and [restore primary datacenter](https://developer.hashicorp.com/consul/docs/manage/disaster-recovery/restore/primary).

### Membership Cleanup Is Not Quorum Recovery

`consul force-leave <node>` changes a failed member to `left`; use it only when the target agent has permanently shut down and a healthy cluster can process the membership change. A returning agent may rejoin, and this command is not a method to restore a leader when quorum is already lost. `consul operator raft remove-peer -address="<server-rpc-address>:<port>"` is a rare cleanup for a stale Raft peer that is no longer present/known to the cluster; HashiCorp prefers `force-leave` when that server still appears in `consul members`. `remove-peer` requires `operator:write`. Both commands change membership; verify exact peer identity and current quorum first, and do not run them during a no-leader outage as a substitute for the documented recovery process. See [force-leave](https://developer.hashicorp.com/consul/commands/force-leave) and [Raft remove-peer](https://developer.hashicorp.com/consul/commands/operator/raft#remove-peer).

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

### Curl Authentication And TLS Prerequisites

The following queries use the HTTP API, not the Consul CLI. The recommended curl examples explicitly load the protected config below, even for endpoints that require no ACL capability; each has a direct-header alternative for illustration. Use a valid, individually issued, least-privilege token for the task and scope; registration and rollback need separately approved `service:write`, not a routine read-only token. The config must contain the token's **SecretID** in the `X-Consul-Token` header. Consul CLI settings such as `CONSUL_HTTP_TOKEN_FILE` are not automatically applied to curl. Curl has no `--token` option: Consul CLI's `-token` is a different program's flag and must not be put on the curl command line. Without the header, Consul may use a default or anonymous token, so apparent success does not prove the intended identity was used.

**Direct-header alternatives are illustrative only; protected config is recommended for production.** The actual curl syntax is `--header 'X-Consul-Token: <token-secret-id>'`; `--X-Consul-Token` is not a curl option. Replacing the placeholder with a real inline secret exposes it in command arguments and potentially process listings, shell history, transcripts and logs, even with shell tracing disabled. Do not type a real token into these examples. Choose **one** example from each pair, not both; the state-changing pairs are not additional approvals and must not be executed twice.

The alternatives replace the token-bearing `--config` with `--cacert "<path-to-trusted-consul-ca>"` and one token header, avoiding duplicate headers. They target the same explicit HTTPS origin and scope as their paired examples. If the protected config includes client authentication, add the equivalent `--cert "<path-to-client-certificate>" --key "<protected-path-to-client-private-key>"` to the alternative when mTLS is required; protect the key and do not put its passphrase on the command line. Use equivalent approved TLS settings for the deployment. Never combine an alternative with the token-bearing config. See curl's [header syntax](https://everything.curl.dev/http/modify/headers.html), [command-line leakage](https://everything.curl.dev/cmdline/passwords.html), and [client certificates](https://everything.curl.dev/usingcurl/tls/clientcert.html).

Have the approved credential-management process provision this illustrative curl config, replacing placeholders securely, not by typing a secret into a command, transcript, or shell history. It contains a plaintext secret; keep it and the private key out of the repository, tickets, logs, shared directories and backups not approved for secrets. Do not print them. Omit `cert` and `key` unless mutual TLS is required:

```text
header = "X-Consul-Token: <limited-token-secret-id>"
cacert = "<path-to-trusted-consul-ca>"
cert = "<path-to-client-certificate>"
key = "<protected-path-to-client-private-key>"
```

The config uses curl option names without leading dashes, one option and its argument per line. Use paths readable by the curl process; in quoted config values, follow curl's backslash escaping rules, particularly for Windows paths. Verify effective access without displaying contents: on POSIX, use an owner-only file mode such as `0600` and check extended ACLs and parent-directory access; on Windows, use an appropriate restricted file ACL and review inherited entries. Allow only the support identity and explicitly authorized system/administrative access under local policy. Protect the private key likewise. A readability check alone does not verify permissions.

In the examples, replace `<curl-config-file>` with the full path to that provisioned file and `<consul-agent-url>` with the intended agent's complete `https://` origin, including its configured API port and a hostname matching its certificate. No port, server OS, or deployment is assumed. The trust bundle must validate that server; do not disable certificate or hostname verification. `-q` must be the first curl option to skip the default curl config, while `--config` explicitly loads the protected file; it does not disable proxy environment settings. Use only the approved network/proxy path and do not add redirects that could disclose the token. Do not use verbose or trace output. URL-encode path and query values. For the later variable-based examples, define the non-secret `CURL_CONFIG` and `CONSUL_AGENT_URL` as shown in the addendum before use.

See HashiCorp's [API authentication](https://developer.hashicorp.com/consul/api-docs/api-structure#authentication) and [ACL token SecretID](https://developer.hashicorp.com/consul/docs/secure/acl/token), curl's [config syntax](https://everything.curl.dev/cmdline/configfile.html), [manual](https://curl.se/docs/manpage.html) and [TLS verification](https://curl.se/docs/sslcerts.html), and [Windows file ACL inheritance](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights). The curl manual consulted describes 8.24.1; the installed curl version, TLS backend and compatibility are unknown and must be checked.

Inspect checks for a service:

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/health/checks/<url-encoded-service-name>"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/health/checks/<url-encoded-service-name>"
```

Expected: HTTP headers and a JSON array with check status such as `passing`, `warning`, or `critical`, and check output when available.

Inspect service instances and their associated node and service checks:

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/health/service/<url-encoded-service-name>"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/health/service/<url-encoded-service-name>"
```

Expected: HTTP headers and JSON entries containing node, service, and checks. Review the `X-Consul-Results-Filtered-By-ACLs` response header when present; an empty response does not prove that no instances exist. Use the correct datacenter and, for Enterprise, namespace and partition. See [health API](https://developer.hashicorp.com/consul/api-docs/health).

### Curl: Compare Registration And Health

Run these read-only requests from an approved Bash host with access to the intended agent. `<consul-agent-url>` is its full HTTPS origin, including the configured port; for local-agent queries it must identify the agent that owns the instance, not just any server. Use the protected curl config and setup above containing the approved `X-Consul-Token` header and CA settings, plus client certificate and key settings if mutual TLS is required. Restrict access to that file and private keys; don't put tokens in URLs, shell history, command arguments, or incident output. Verify the TLS hostname and CA; do not disable certificate verification. See [API authentication](https://developer.hashicorp.com/consul/api-docs/api-structure#authentication) and the [curl manual](https://curl.se/docs/manpage.html).

Illustrative curl config content, provisioned securely by the approved credential process; omit the client certificate and key lines if mutual TLS is not required:

```text
header = "X-Consul-Token: <acl-token>"
cacert = "<ca-certificate-file>"
cert = "<client-certificate-file>"
key = "<client-private-key-file>"
```

Select the correct datacenter and, where applicable, Enterprise namespace and partition using the deployment's documented scope settings. Requests without an explicit datacenter use the queried agent's datacenter; namespace and partition use applicable token/default scope. URL-encode path and query values. ACL filtering can hide entries: the filtering header is only provided for a valid token and its absence does not prove complete visibility. A `403`, TLS error, or connection failure is not a service health result. The `--fail` examples suppress HTTP error bodies; inspect errors securely using the approved troubleshooting process.

Check registrations on the owning agent and inspect one instance by **ID**:

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/agent/services"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/agent/services"

curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/agent/service/<url-encoded-service-id>"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/agent/service/<url-encoded-service-id>"
```

Expected: a local ID-keyed service map and a single service definition, respectively. These need `service:read`; the single-service endpoint was added in Consul 1.3.0. Compare ID, name, address, and port with the approved deployment. The local view can differ from the catalog during a leader outage or synchronization delay. See [agent services](https://developer.hashicorp.com/consul/api-docs/agent/service#list-services) and [service configuration](https://developer.hashicorp.com/consul/api-docs/agent/service#get-service-configuration).

Check the catalog across nodes by **service name**, then request only instances whose checks are passing:

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/catalog/service/<url-encoded-service-name>?dc=<url-encoded-datacenter>"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/catalog/service/<url-encoded-service-name>?dc=<url-encoded-datacenter>"

curl -q --fail --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/health/service/<url-encoded-service-name>?dc=<url-encoded-datacenter>&passing=true"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/health/service/<url-encoded-service-name>?dc=<url-encoded-datacenter>&passing=true"
```

Expected: catalog entries in the first response and a potentially smaller health-filtered array with node, service, and check details in the second. Both need `node:read` and `service:read`. Compare the first response with the unfiltered health query above: an empty passing-only result may mean failed checks, absent registrations, wrong scope, or ACL filtering. An HTTP 200 on these list endpoints means the query succeeded, **not** that every service is healthy. Catalog registration is not itself a running check. See [catalog service](https://developer.hashicorp.com/consul/api-docs/catalog#list-nodes-for-service) and [health service](https://developer.hashicorp.com/consul/api-docs/health#list-service-instances-for-service).

For an aggregated status of one instance on its owning agent, use the service **ID**. This request deliberately omits `--fail` so that curl displays the response body for warning or critical statuses:

```bash
curl -q --silent --show-error --include --config "<curl-config-file>" "<consul-agent-url>/v1/agent/health/service/id/<url-encoded-service-id>"
# Alternative only; inline token exposure warning above applies:
curl -q --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' "<consul-agent-url>/v1/agent/health/service/id/<url-encoded-service-id>"
```

Expected: JSON with `AggregatedStatus`, `Service`, and `Checks`; `service:read` is required. HashiCorp documents HTTP 200 for passing, 429 for warning, 503 for critical, and 404 for an unknown service. Curl without `--fail` can exit successfully even for those HTTP error statuses: inspect the HTTP status **and** body; transport errors are separate. By-name local health aggregates the worst state across matching instances on that agent, not the cluster. An empty `Checks` list is not proof of application health; inspect configured service and node checks and test the actual caller-to-service path separately. Protect check output, which may contain sensitive details. See [local health by ID](https://developer.hashicorp.com/consul/api-docs/agent/service#get-local-service-health-by-id) and [local health by name and status codes](https://developer.hashicorp.com/consul/api-docs/agent/service#get-local-service-health).

## Register A Service — State-Changing, Approval Required

These examples apply to a service managed by a Consul agent in a VM-style deployment, not an assumed Kubernetes or managed-service integration. Confirm the deployment model and matching-version procedure first; use the existing orchestrator or configuration owner if it manages registration. Registration can change discovery and route client traffic. Obtain change approval, confirm the exact owning agent, datacenter, Enterprise scope, service name and unique per-agent ID, address, port, health endpoint and expected traffic impact. Compare the read-only local and catalog views above first; do not overwrite an existing ID unintentionally. Preserve the prior approved definition and checks securely for rollback. The agent must reach the check URL; clients must reach the advertised service address.

The agent API requires `service:write` for the service; a connect proxy additionally requires `service:write` for its destination service. Use least privilege, approved TLS and the protected curl config above. The agent runs the checks and synchronizes its local registrations with the catalog. Direct `/v1/catalog/register` is a low-level catalog operation and does **not** set up an active HTTP, TCP, or TTL check; do not substitute it for agent registration. See [agent registration](https://developer.hashicorp.com/consul/api-docs/agent/service#register-service), [catalog registration](https://developer.hashicorp.com/consul/api-docs/catalog#register-entity), and [VM registration methods](https://developer.hashicorp.com/consul/docs/register/service/vm).

Prepare an approved API payload in a protected file. This is a **template**, not valid JSON until placeholders are replaced; `<service-port>` must be an unquoted integer. The check URL must be a real, approved application endpoint, reachable from the agent, with an appropriate TLS trust configuration. The interval and timeout are examples requiring service-owner approval:

```json
{
  "ID": "<unique-service-id>",
  "Name": "<service-name>",
  "Address": "<client-reachable-service-address>",
  "Port": <service-port>,
  "Check": {
    "HTTP": "<approved-health-check-url>",
    "Interval": "10s",
    "Timeout": "1s"
  }
}
```

An HTTP check uses GET by default: 2xx is passing, 429 warning, and other responses critical. New checks start critical by default until evaluated; registration success is not a passing check. Choose an application-specific check and interval; do not enable remote script checks as a shortcut. Automatic deregistration after prolonged critical health is optional and can remove a service from discovery: configure it only under an approved lifecycle policy with a timeout longer than expected recoverable outages. See [health-check behavior](https://developer.hashicorp.com/consul/docs/register/health-check/vm) and [check fields](https://developer.hashicorp.com/consul/api-docs/agent/check#register-check).

After review and explicit approval, register the payload with the **owning** agent. The direct-header alternative has the same state-changing impact and approval requirements; choose one, not both, and observe the inline-secret warning above:

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" --request PUT --header "Content-Type: application/json" --data-binary "@<approved-api-payload-file>" "<consul-agent-url>/v1/agent/service/register"
```

Alternative only, not an additional request; same approval and impact:

```bash
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' --request PUT --header "Content-Type: application/json" --data-binary "@<approved-api-payload-file>" "<consul-agent-url>/v1/agent/service/register"
```

Expected: a successful HTTP response; then repeat the local ID, unfiltered health, and catalog checks above in the same scope. Allow time for the check and catalog synchronization; verify the intended address, port, check status, and actual application discovery/request path. Investigate ACLs, agent logs, check connectivity, TLS, and cluster leadership if views do not converge. No observation here is a guarantee of application availability.

Alternatively, an approved agent service-definition file may be registered with `consul services register "<approved-service-definition-file>"`, after configuring the CLI's agent address, ACL token file, and TLS settings. This is also state-changing and requires the same approval and checks. The CLI file format wraps definitions in `Service`, unlike the API payload above; do not pass the unwrapped API payload as that file. Dynamic registrations persist in the agent state directory across restarts if it is retained; losing that state requires re-registration. Configuration-directory registration has a separate lifecycle; coordinate file changes and reloads with its owner. See [CLI registration](https://developer.hashicorp.com/consul/commands/services/register) and [service definition](https://developer.hashicorp.com/consul/docs/reference/service).

### Roll Back A Newly Added Dynamic Registration — State-Changing

Only with approval, and only if the specific registration was newly created by this change, remove the exact service **ID** from the same owning agent and scope. This removes its associated checks and can remove the instance from discovery; existing traffic behavior depends on clients. Confirm the target and impact again, and coordinate with any registration controller before acting. Requires `service:write`. The direct-header alternative has the same state-changing impact and approval requirements; choose one, not both, and observe the inline-secret warning above.

```bash
curl -q --fail --silent --show-error --include --config "<curl-config-file>" --request PUT "<consul-agent-url>/v1/agent/service/deregister/<url-encoded-service-id>"
```

Alternative only, not an additional request; same approval and impact:

```bash
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' --request PUT "<consul-agent-url>/v1/agent/service/deregister/<url-encoded-service-id>"
```

Expected: a successful response; repeat the local and catalog queries to confirm the intended ID disappears after synchronization, while other instances remain. The endpoint also succeeds without action if the ID is absent, so success alone is not confirmation. For an update to an existing registration, do **not** deregister as a generic rollback: restore its prior approved definition and checks through the owning controller or approved registration process, then verify both views and application discovery. For configuration-file-managed services, coordinate the file/reload lifecycle; otherwise it may reappear. If the owner or prior state is unknown, stop and escalate. See [agent deregistration](https://developer.hashicorp.com/consul/api-docs/agent/service#deregister-service) and [CLI deregistration](https://developer.hashicorp.com/consul/commands/services/deregister).

## Key-Value Diagnostics

List key names below a known prefix without printing their values:

```bash
consul kv get -keys "<key-prefix>"
```

Expected: matching key names or prefixes. The default `/` separator limits how deeply keys are listed. Key names themselves may be sensitive; do not retrieve or share values unless required and authorized. See [KV get](https://developer.hashicorp.com/consul/commands/kv/get).

## Production Health Checks And Troubleshooting Addendum

This addendum supplements the cluster, service-health, and registration guidance above; it does not replace the existing outage or registration notes. The commands are illustrative templates only and were not run against production. The server OS, deployment model, listener addresses, Consul version, and Enterprise scope are unknown. Use a Bash-compatible shell on an approved admin host with an installed, compatible Consul CLI and `curl`; confirm the deployed version and the matching documentation before use. The official pages linked below resolve to Consul v2.1.x documentation, consulted 2026-12-11. Compatibility with an unknown deployed version is unverified.

### Safe ACL Token And TLS Setup

Use an individually issued, read-only support token limited to the requested checks and relevant datacenter/namespace/partition. Do not use a management token for routine health checks: the management token has unrestricted privileges and is intended for tightly controlled ACL administration and break-glass recovery. The agent's internal `acl.tokens.agent` token and its default token are not interchangeable with a support user's token. If no token is supplied, the CLI can fall back to the addressed agent's token and an HTTP request can use the configured default or anonymous token; explicitly configure the approved support token so results do not depend on implicit credentials.

Prepare the token file and (for curl) the curl config file using the approved credential-management process, with access restricted to the support identity. They contain secrets: do not create or inspect them in shell history, print them, commit them, attach them to tickets, or expose them in process arguments, shell tracing, or diagnostic logs. Apply the OS-appropriate owner-only file permissions/ACLs; Windows, Linux, and macOS permission mechanisms differ. Never put a token in a URL, `-token` argument, inline `CONSUL_HTTP_TOKEN` value, or a command transcript. Disable Bash tracing before handling credential paths. Use HTTPS with the trusted Consul CA; do not disable certificate or hostname verification. Configure a client certificate/key only when the deployment requires mutual TLS.

The CLI supports `CONSUL_HTTP_TOKEN_FILE` and the `CONSUL_CACERT`, `CONSUL_CLIENT_CERT`, and `CONSUL_CLIENT_KEY` connection settings. Example: the token file contains only the approved limited token's secret ID, and the paths below are placeholders. Run this from an approved Bash session; it does not expose the token as an argument or shell-history value:

```bash
set +x
export CONSUL_HTTP_ADDR="https://<consul-agent-dns-name>:<https-api-port>"
export CONSUL_CACERT="<path-to-trusted-consul-ca>"
export CONSUL_HTTP_TOKEN_FILE="<protected-path-to-limited-token-file>"
# Set these two only when mutual TLS is required:
export CONSUL_CLIENT_CERT="<path-to-client-certificate>"
export CONSUL_CLIENT_KEY="<protected-path-to-client-private-key>"
test -r "$CONSUL_HTTP_TOKEN_FILE" || {
  printf '%s\n' "ACL token file is not readable; stop and check the approved credential setup." >&2
  exit 1
}
consul members -detailed
```

Expected: a membership view from the selected agent. The token file must be readable by the operator running the CLI; if the request returns `403`, do not substitute a management token—request the missing narrowly scoped permission. Keep the token file and private key out of shared or world-readable locations. For HTTPS, the hostname in `CONSUL_HTTP_ADDR` must match the server certificate unless the approved Consul TLS configuration specifies a documented server name. CLI connection and token-file options are documented in [Explore the Consul CLI](https://developer.hashicorp.com/consul/docs/fundamentals/interface/cli), [members](https://developer.hashicorp.com/consul/commands/members), and the [Consul CLI options](https://developer.hashicorp.com/consul/commands).

For curl, use the same protected config and permission safeguards described under **Curl Authentication And TLS Prerequisites**. Have the credential process provision a protected config file like this; do not type or generate it in a command transcript. Curl's `--config` reads these options from a file, keeping the token out of command arguments and history. `cacert` establishes the trusted CA; HTTPS certificate verification remains enabled by default. Omit the client certificate and key lines unless mutual TLS is required.

```text
header = "X-Consul-Token: <limited-token-secret-id>"
cacert = "<path-to-trusted-consul-ca>"
cert = "<path-to-client-certificate>"
key = "<protected-path-to-client-private-key>"
```

Set these non-secret shell variables in each new Bash session before running this and the later variable-based curl examples. `CURL_CONFIG` names the same protected config as `<curl-config-file>` above; `CONSUL_AGENT_URL` is the same kind of full HTTPS origin as `<consul-agent-url>`. Re-select the correct owning agent when needed:

```bash
set +x
CONSUL_AGENT_URL="https://<consul-agent-dns-name>:<https-api-port>"
CURL_CONFIG="<protected-path-to-consul-curl-config>"
test -r "$CURL_CONFIG" || {
  printf '%s\n' "curl config is not readable; stop and check the approved credential setup." >&2
  exit 1
}
curl -q --fail --silent --show-error --config "$CURL_CONFIG" \
  "$CONSUL_AGENT_URL/v1/status/leader"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' \
  "$CONSUL_AGENT_URL/v1/status/leader"
```

Each example puts curl's `-q` option first to prevent an unreviewed user curl config from silently changing request behavior. The recommended examples then explicitly load the protected config; direct-header alternatives instead use the CA and header as described above. Do not use `curl -v`, `--trace`, or an insecure TLS option when handling Consul tokens. Restrict command output and captured logs as well: health-check `Output`, agent logs, and diagnostics can disclose internal addresses or operational details. For endpoint and token-header behavior, see [HTTP API authentication](https://developer.hashicorp.com/consul/api-docs/api-structure#authentication) and the [curl manual](https://curl.se/docs/manpage.html).

### Choose A Least-Privilege Token

Use the minimum permission set for the command, and scope the token to the services/nodes and Enterprise namespace or partition needed. These are endpoint/command requirements documented by HashiCorp; policies can impose narrower access, and ACL filtering can further limit list results.

| Read-only task | Required ACL capability |
| --- | --- |
| `consul members` / gossip membership | `node:read` |
| `GET /v1/health/state/:state` and service-health API queries | `node:read` and `service:read` |
| `GET /v1/agent/metrics` | `agent:read` |
| `consul monitor` | `agent:read` |
| `consul debug` data capture | `operator:read` |
| `GET /v1/status/leader`, `GET /v1/status/peers`, `consul operator raft list-peers` | No ACL capability required by the documented endpoints/command |

An agent-local endpoint (`/v1/agent/...`) reports the agent addressed by the URL; it is not a universal view of every agent. Membership is the addressed agent's gossip view. Status and health queries concern the selected datacenter's cluster state. Check the target agent, datacenter, and—where applicable—namespace/partition before interpreting results. A token that is valid but under-scoped can produce `403` responses or filtered/partial list results. Do not treat an empty response as proof that no resource exists. See [ACL tokens](https://developer.hashicorp.com/consul/docs/secure/acl/token), [ACL policies](https://developer.hashicorp.com/consul/docs/secure/acl/policy), [members ACL requirements](https://developer.hashicorp.com/consul/commands/members), [health API ACL requirements](https://developer.hashicorp.com/consul/api-docs/health), [agent metrics ACL requirements](https://developer.hashicorp.com/consul/api-docs/agent/metrics), and [Raft peer ACL requirements](https://developer.hashicorp.com/consul/commands/operator/raft#list-peers).

### Check Cluster Leader And Raft Peers

Using the protected curl config and `CONSUL_AGENT_URL` above, check for a reported leader and inspect the Raft peer list:

```bash
curl -q --fail --silent --show-error --config "$CURL_CONFIG" \
  "$CONSUL_AGENT_URL/v1/status/leader"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' \
  "$CONSUL_AGENT_URL/v1/status/leader"

curl -q --fail --silent --show-error --config "$CURL_CONFIG" \
  "$CONSUL_AGENT_URL/v1/status/peers"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' \
  "$CONSUL_AGENT_URL/v1/status/peers"
```

Expected: the leader endpoint returns a quoted server RPC address such as `"server-name:8300"`; peers returns a JSON array of server peer addresses. These example shapes are illustrative, not observed output. The endpoints require no ACL capability, although HTTPS access and network reachability are still required. Compare the peer list with the intended Raft peer set and confirm the leader and voter status using the existing `consul operator raft list-peers` guidance. An empty leader response, connection/API error, or unexpected peer set needs investigation; it is not authorization to remove peers or restart servers. A reachable leader does not by itself prove application health. See [Status API](https://developer.hashicorp.com/consul/api-docs/status) and [Raft list-peers](https://developer.hashicorp.com/consul/commands/operator/raft#list-peers).

### Find Critical Checks Across The Datacenter

List checks currently reported as critical in the selected datacenter:

```bash
curl -q --fail --silent --show-error --include --config "$CURL_CONFIG" \
  "$CONSUL_AGENT_URL/v1/health/state/critical?dc=<url-encoded-datacenter>"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --include --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' \
  "$CONSUL_AGENT_URL/v1/health/state/critical?dc=<url-encoded-datacenter>"
```

This GET requires `node:read` and `service:read`. Expected: a JSON array with check IDs, node/service association, status, and check output; an empty array means no critical checks were returned for the requested scope and caller's permissions, not that every service is healthy. Investigate each result's owning agent, configured check and target, recent logs, registration owner, and actual application path. A check can be absent, misconfigured, or unrepresentative of application health. Protect outputs and check details. The endpoint can return an ACL-filtering response header for a valid token when results are hidden; its absence is not proof of complete visibility. See [Health API: checks by state](https://developer.hashicorp.com/consul/api-docs/health#list-checks-in-state) and [HTTP API ACL filtering](https://developer.hashicorp.com/consul/api-docs/api-structure#results-filtered-by-acls).

### Inspect Agent Metrics

Query metrics from one specifically addressed agent; the read token needs `agent:read`. Prometheus export must already be enabled on that agent with `telemetry.prometheus_retention_time` greater than `0s`; do not change production configuration just to run this query. The default is `0s`, so use the deployment's existing monitoring when export is disabled.

```bash
curl -q --fail --silent --show-error --config "$CURL_CONFIG" \
  "$CONSUL_AGENT_URL/v1/agent/metrics?format=prometheus"
# Alternative only; inline token exposure warning above applies:
curl -q --fail --silent --show-error --cacert "<path-to-trusted-consul-ca>" --header 'X-Consul-Token: <token-secret-id>' \
  "$CONSUL_AGENT_URL/v1/agent/metrics?format=prometheus"
```

Expected: Prometheus text-format metrics when export is enabled. Use them to compare the affected agent and time window with the deployment's established monitoring and alert thresholds; do not infer a production threshold from this note. Missing or partial telemetry may be caused by scope, ACL filtering, endpoint configuration, or agent health. This is a read-only request but may return a large body; avoid pasting unreviewed output into tickets. See [Agent metrics API](https://developer.hashicorp.com/consul/api-docs/agent/metrics) and [telemetry configuration](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/telemetry#telemetry-prometheus_retention_time).

### Follow Agent Logs

Use the CLI from the approved Bash session configured above, targeting the specific agent whose logs are needed:

```bash
consul monitor -log-level warn
```

This follows the target agent's logs until interrupted (for example, press Ctrl-C to stop the local stream); it does not change agent configuration. The `/v1/agent/monitor` endpoint requires `agent:read`. Review the time window and symptoms with the incident lead first, and avoid forwarding or recording unredacted logs because they may contain sensitive environment details. If the command reports authorization failure, request the appropriate limited token rather than using management credentials. See [Consul monitor](https://developer.hashicorp.com/consul/commands/monitor) and [Agent HTTP API: stream logs and ACL requirement](https://developer.hashicorp.com/consul/api-docs/agent#stream-logs).

### Capture A Restricted Diagnostic Bundle

Only when requested by the incident lead and approved under the organization's evidence-handling process, capture a short, limited diagnostic set from the intended agent:

```bash
consul debug \
  -capture agent \
  -capture members \
  -capture metrics \
  -duration=30s \
  -interval=10s \
  -output="<approved-restricted-output-path>"
```

This command requires `operator:read` when ACLs are enabled, writes an archive and supporting data on the host running the CLI, performs its built-in port connectivity check from that host, and can disclose environment details. Store it only in an approved restricted location, inspect/redact before sharing, and transfer it securely. It is not a Consul configuration change, but does consume resources while collecting data. Verify the archive exists at the intended output location and that only approved captures are included; do not collect broader targets or profiling data unless separately justified and approved. See [Consul debug](https://developer.hashicorp.com/consul/commands/debug).

### Interpret Common Failures Safely

- **TLS validation or handshake error:** Confirm the HTTPS listener, hostname/SNI, trusted CA, clock, and—if configured—client certificate and key. Do not bypass certificate verification.
- **Connection refused, timeout, or DNS error:** Check the intended agent address/port and network path using the platform's approved diagnostics. This alone does not distinguish an agent failure from a listener, firewall, routing, or name-resolution problem.
- **HTTP `403` / CLI permission denied:** Confirm the token file is the intended support token and request only the documented missing ACL capability. Do not escalate to a management token as a troubleshooting shortcut.
- **HTTP `200` with empty/partial data:** Confirm datacenter and Enterprise namespace/partition, token policy, endpoint scope (agent-local versus cluster query), and `X-Consul-Results-Filtered-By-ACLs` when supported. A successful response proves the query was served, not that the workload is healthy or all entries were visible.
- **No leader or peer discrepancy:** Compare observations from more than one reachable server/agent, current Raft peer and voter information, gossip membership, server logs, and the expected topology. Membership and Raft are different views; do not run membership cleanup or recovery commands solely because one query failed.
- **Passing Consul checks but failing application calls:** Validate that the check is meaningful, then test the advertised address and port from an approved client-side vantage point. Consul's agent-local check cannot prove the caller's network path or application behavior.

No mutation or recovery command is introduced here. Any remediation remains subject to the existing incident-recovery guidance, version-specific procedures, explicit change/incident approval, and post-change verification.