# Consul Linux VM or Bare-Metal Deployment

## Scope and Release

For a **new**, self-managed, single-datacenter Consul Community cluster on Linux VMs or bare metal; no existing cluster migration, federation, service mesh, or Enterprise licensing. The target distribution, architecture, infrastructure, and deployed version are not known. This is a deployment design, not an observed installation. Confirm these assumptions and the security and recovery plan with the platform owner before production use.

On 2026-12-11, HashiCorp's [install page](https://developer.hashicorp.com/consul/install) listed **2.1.1**; its [release notes](https://github.com/hashicorp/consul/releases/tag/v2.1.1) date it **2026-11-30**. The official documentation consulted resolves to **2.1.x**. Recheck the latest supported release, advisories, license, OS/architecture support and upgrade notes at deployment time. Compatibility with another version, edition or actual environment is unverified. Record `<approved-consul-version>` as an explicit version in the change record; the commands below pin **2.1.1** as an example, not an automatic latest-version selection. Do not auto-upgrade.

Examples assume a systemd-based Linux distribution, Bash, IPv4, private routable addresses, fixed DNS/IPs, and three servers on separate failure domains plus client agents on application hosts. HashiCorp's [reference architecture](https://developer.hashicorp.com/consul/tutorials/production-vms/reference-architecture) recommends **five** servers across three availability zones for higher resilience. With three voters, quorum is two and one failure is tolerable; with five, quorum is three and two failures are tolerable. Place voters so loss of any chosen failure domain leaves a majority. Gossip membership alone does not establish Raft quorum.

The reference architecture's production starting point **per server** is 8–16 cores, 32–64 GB RAM, 200+ GB durable disk, 7,500+ IOPS and 250+ MB/s; size and test for actual load. Its gossip network guidance is average RTT below 50 ms and 99th percentile below 100 ms. Use persistent, low-latency storage; monitor capacity and latency.

## 1. Pre-change Checks and Network

Obtain change approval, maintenance and backout windows, ownership, monitoring, and a tested backup/restore plan. Inventory unique node names, private bind addresses, three server seed addresses, datacenter and domain, firewall flows, certificate lifecycle and a secure secrets delivery mechanism. Confirm no existing Consul installation, service, occupied ports or data directories will be overwritten. Do not initialize over existing state. Check time synchronization, DNS, SELinux/AppArmor policy, OS resource limits and `network-online.target` behavior on the chosen distribution. Reserve server capacity and stable addresses.

Read-only, on **each target**, as an ordinary user:

```bash
uname -m
systemctl --version
id consul
consul version
ss -lntup
df -h
```

`id` or `consul version` may fail on a new host; investigate any existing account, binary, listeners or data before proceeding. Check the actual OS release and support policy separately. Map `x86_64` to `amd64` and `aarch64` to `arm64`; do not infer architecture from the Windows workspace.

Restrict both directions and stateful return traffic to approved peers; validate rules before startup. Defaults from the [ports reference](https://developer.hashicorp.com/consul/docs/reference/architecture/ports) and reference architecture:

| Purpose | Default | Required path |
| --- | --- | --- |
| Server RPC | TCP 8300 | Every agent to every server |
| LAN gossip | TCP and UDP 8301 | Every agent to every other agent |
| WAN gossip | TCP and UDP 8302 | Server-to-server for WAN federation; not needed in this single-datacenter design |
| Local API | TCP 8501 | Loopback only, HTTPS/mTLS in this design; no remote firewall opening |
| Local DNS | TCP and UDP 8600 | Loopback only; not automatically integrated with OS DNS |

This design disables plaintext HTTP on 8500. Do not expose the API, DNS, gossip, or RPC to the public Internet. DNS and gossip are not protected by API TLS; local DNS access needs OS isolation. If remotely accessible API, DNS forwarding, WAN federation, UI, or mesh is needed, design its authentication, encryption, firewall and additional ports separately. Ensure DNS seeds resolve before Consul starts and do not depend on Consul DNS itself.

## 2. Acquire and Verify the Pinned Binary

On each target or a trusted staging host, as an unprivileged user, obtain `curl`, `unzip`, GnuPG and `sha256sum` through the approved OS process. Pick the exact approved Linux archive from the [official release directory](https://releases.hashicorp.com/consul/2.1.1/) and [install page](https://developer.hashicorp.com/consul/install). The following is the **2.1.1 amd64 example**; for ARM64 select the official `linux_arm64` archive instead. Do not change only the version variable without checking the new release's filenames, signing key and compatibility.

In a new, private staging directory:

```bash
curl --fail --location --remote-name https://releases.hashicorp.com/consul/2.1.1/consul_2.1.1_linux_amd64.zip
curl --fail --location --remote-name https://releases.hashicorp.com/consul/2.1.1/consul_2.1.1_SHA256SUMS
curl --fail --location --remote-name https://releases.hashicorp.com/consul/2.1.1/consul_2.1.1_SHA256SUMS.sig
```

Follow HashiCorp's [binary verification procedure](https://developer.hashicorp.com/well-architected-framework/verify-hashicorp-binary): obtain its public signing key and **independently authenticate the full fingerprint** against the current [HashiCorp security information](https://www.hashicorp.com/security) through an approved trusted channel before trusting/importing it. Use a dedicated GPG keyring and configure `GNUPGHOME` to select it for the commands below. Key rotation or an unverifiable fingerprint is a stop condition, not a reason to skip verification. After importing the authenticated key into that keyring:

```bash
gpg --verify consul_2.1.1_SHA256SUMS.sig consul_2.1.1_SHA256SUMS
grep -F '  consul_2.1.1_linux_amd64.zip' consul_2.1.1_SHA256SUMS | sha256sum --check
```

Proceed only if the signature is good **and its signing key is the authenticated key**, exactly the intended archive is checked, and its result is `OK`. Do not trust a checksum fetched without a verified signature. The actual archive, signature and fingerprint were not tested in this workspace; repeat verification on staged artifacts and after any transfer under the approved chain of custody.

After verification, on **each new target**, in its private staging directory, as the deployment operator with `sudo`:

```bash
unzip consul_2.1.1_linux_amd64.zip
sudo install -o root -g root -m 0755 consul /usr/bin/consul
/usr/bin/consul version
```

Expect the pinned version and Linux architecture. `/usr/bin/consul` is the path in HashiCorp's [VM service example](https://developer.hashicorp.com/consul/tutorials/production-vms/deployment-guide#configure-systemd); confirm it does not overwrite another installation. The raw archive does **not** create an account, directories, or service.

## 3. Identities, Certificates and Gossip Key

Provision a dedicated non-login `consul` system user and group using the target distribution's approved account procedure. On **each new host**, as root or via `sudo`, after confirming paths are unused:

```bash
sudo install -d -o root -g consul -m 0750 /etc/consul.d
sudo install -d -o root -g consul -m 0750 /etc/consul.d/certs
sudo install -d -o consul -g consul -m 0700 /opt/consul
```

`/opt/consul` is persistent agent state, not a disposable installation directory. The agent must be able to read configuration and its private key and write its own data directory. Store private keys and secret-bearing HCL as `root:consul` mode `0640`, with only authorized processes in the group. Restrict backups, logs, core dumps, and host administrative access. Protect the entire data directory, including persisted ACL tokens and snapshots.

On a **secured, non-recorded administrator/CA host**, with the pinned CLI, create one gossip key using `consul keygen`; securely capture its output without terminal recording or shell tracing. Distribute the same key confidentially to all intended agents. It authenticates and encrypts gossip, not application traffic.

Use a **dedicated private Consul agent CA**, not a public or shared CA. Have the approved PKI issue a separate server certificate/key per server and a separate client certificate/key per client agent. Server certificates must contain `server.<datacenter>.<domain>`; use matching datacenter and domain everywhere. Client and server certificates must chain to that CA and support their intended roles. An example HashiCorp-documented CA and certificate generation procedure, including `consul tls ca create`, `consul tls cert create -server -dc <datacenter> -domain <domain>`, and `consul tls cert create -client`, is in the [deployment guide](https://developer.hashicorp.com/consul/tutorials/production-vms/deployment-guide#prepare-the-security-credentials) and [certificate reference](https://developer.hashicorp.com/consul/commands/tls/cert). Run CA operations only in a protected working directory with restrictive umask; arrange secure backup, rotation and expiry alerts. Do not distribute the CA private key to agents. Server certificates grant server-level authority: never distribute them to clients or general administrators.

Deliver the CA certificate and only the appropriate host-specific certificate/private key to each agent via the approved confidential provisioning channel. The illustrative fixed paths below are local choices; ensure the delivered files match them. Issue a separate CLI certificate/key for each authorized operator, with localhost/IP SANs matching the local HTTPS endpoint. Never paste secrets into tickets, shell history, process arguments, logs or this document. This guide cannot verify the site's PKI or secret-delivery implementation; test issuance, ownership, expiry and rotation before production.

## 4. Configure All Agents

On **each host**, as an authorized administrator, securely render `/etc/consul.d/consul.hcl` with the following template. Replace every placeholder, including the gossip key, using the approved secrets mechanism. Do not check the rendered file into source control. Use one unique `node_name` per host and the same datacenter, domain and key throughout. Replace each seed with a reachable server's **LAN gossip** address or independently resolvable DNS name. On each server, list its two other servers, not itself; on clients list all three servers. During formation, start the first two promptly so they can join each other.

```hcl
datacenter = "<datacenter>"
domain = "<consul-domain>"
node_name = "<unique-node-name>"
data_dir = "/opt/consul"
bind_addr = "<this-host-private-ip>"
client_addr = "127.0.0.1"
retry_join = ["<peer-server-1-private-ip>", "<peer-server-2-private-ip>"]
encrypt = "<securely-provisioned-gossip-key>"

ports {
  http  = -1
  https = 8501
}

tls {
  defaults {
    ca_file = "/etc/consul.d/certs/agent-ca.pem"
    cert_file = "/etc/consul.d/certs/agent.pem"
    key_file = "/etc/consul.d/certs/agent-key.pem"
    verify_incoming = true
    verify_outgoing = true
  }
  internal_rpc {
    verify_server_hostname = true
  }
}

acl {
  enabled = true
  default_policy = "deny"
  enable_token_persistence = true
}
```

On **servers only**, create `/etc/consul.d/server.hcl`, also `root:consul` mode `0640`:

```hcl
server = true
bootstrap_expect = 3
```

The common template shows two seeds for a server; add the third server address to the client configuration. For a five-server design set `bootstrap_expect = 5` consistently on every server and select appropriate peer seeds. It is an initial formation expectation, **not** the current quorum and not a recovery override. Do not put `server.hcl` on clients. `bind_addr` must be a real local address routable from peers; if bind and advertised addresses differ, design and verify [`advertise_addr`](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/general) and routing before proceeding. The examples intentionally use manually provisioned client certificates rather than auto-encrypt.

These settings enforce mTLS for internal RPC and the enabled HTTPS API; they do not encrypt DNS, gossip without its separate key, application traffic, or service mesh traffic. `client_addr` keeps HTTPS/DNS on loopback; a local untrusted user may still connect to the listener, so rely on mTLS, ACLs and host isolation. Do not disable certificate verification. See [TLS settings](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/tls), [ACL settings](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/acl), [join settings](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/join), and [agent configuration](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/general).

## 5. systemd and Initial Server Formation

On **each host**, as root, install the following example at `/etc/systemd/system/consul.service`. It follows HashiCorp's [raw-binary systemd example](https://developer.hashicorp.com/consul/tutorials/production-vms/deployment-guide#configure-systemd); adapt only after reviewing the target OS and site hardening. Ensure network-online actually waits for the required interface and DNS.

```ini
[Unit]
Description=HashiCorp Consul
Documentation=https://developer.hashicorp.com/consul/
Requires=network-online.target
After=network-online.target
ConditionFileNotEmpty=/etc/consul.d/consul.hcl

[Service]
User=consul
Group=consul
ExecStart=/usr/bin/consul agent -config-dir=/etc/consul.d/
ExecReload=/bin/kill --signal HUP $MAINPID
KillMode=process
KillSignal=SIGTERM
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

On each server, as root or via `sudo`, validate the final configuration **after** secret provisioning; validity is not proof of connectivity or security. Reload systemd and enable boot startup:

```bash
sudo consul validate /etc/consul.d/
sudo systemctl daemon-reload
sudo systemctl enable consul
```

Start the first server, then the second and third in quick succession, checking each service locally. The first cannot elect a leader alone; do not wait for quorum before starting the other initial servers. `retry_join` retries until it joins; monitor for DNS, network and certificate failures. Starting agents changes cluster state.

```bash
sudo systemctl start consul
sudo systemctl status consul --no-pager
sudo journalctl -u consul -n 100 --no-pager
```

After all three start, configure the local mTLS CLI connection in a protected administrator session on a server. Select the operator's separate CLI certificate and key. Clear any inherited token or TLS-verification override; no ACL token is needed for this Raft query:

```bash
unset CONSUL_HTTP_TOKEN CONSUL_HTTP_TOKEN_FILE CONSUL_HTTP_SSL_VERIFY
export CONSUL_HTTP_ADDR="https://127.0.0.1:8501"
export CONSUL_CACERT="/etc/consul.d/certs/agent-ca.pem"
export CONSUL_CLIENT_CERT="<operator-cli-certificate-path>"
export CONSUL_CLIENT_KEY="<operator-cli-private-key-path>"
consul operator raft list-peers
```

Expect one Raft leader and three voting peers, not merely three running processes. The [Raft peer query](https://developer.hashicorp.com/consul/commands/operator/raft#list-peers) requires no ACL capability. A new cluster can be unavailable until quorum forms and agent tokens are installed; do not onboard workloads yet. If formation fails, stop and diagnose before changing bootstrap settings or data.

After initial formation, HashiCorp recommends removing `bootstrap_expect` from server configurations and reloading agents to avoid accidental re-bootstrap after a failure. Schedule this change after ACL bootstrap and agent-token provisioning, with the permissions required to reload; validate each configuration and follow the approved procedure one server at a time. See [bootstrap next steps](https://developer.hashicorp.com/consul/docs/deploy/server/vm/bootstrap#next-steps). Never use this as a quorum-recovery procedure.

## 6. Bootstrap ACLs and Join Clients

**Once only**, on one server after leader election, an authorized ACL administrator uses the protected, non-recorded terminal and local mTLS CLI settings from section 5, **without an ACL token**. `consul acl bootstrap` changes cluster state and prints a global-management SecretID. Securely capture and escrow it immediately in the approved secret manager; do not paste it into a command, history, ticket, or recorded session. This command can be run only once in normal operation:

```bash
consul acl bootstrap
```

If bootstrap fails or its result is lost, do not repeatedly bootstrap or reset the cluster; follow the [ACL bootstrap](https://developer.hashicorp.com/consul/docs/secure/acl/bootstrap) and [ACL recovery](https://developer.hashicorp.com/consul/tutorials/security/access-control-troubleshoot) procedures with the security owner. Use a management-token file readable only by the ACL administrator for subsequent ACL operations; the file contains only the SecretID and is securely provisioned from the secret manager. Set `CONSUL_HTTP_TOKEN_FILE` to its path, not its contents. Avoid passing token values as CLI arguments or environment variables.

Create a **distinct node-identity token** for every server and client. From the protected administrator session, target the appropriate datacenter and use the management token file:

```bash
consul acl token create -description "<node-name> agent token" -node-identity "<node-name>:<datacenter>"
```

The command prints a SecretID: capture and deliver it securely. Use the exact configured node name. For each **server first**, then each client, securely render a separate `/etc/consul.d/agent-token.hcl` as `root:consul` mode `0640`, not in a repository:

```hcl
acl {
  tokens {
    agent = "<securely-provisioned-node-token-secret-id>"
  }
}
```

Validate, then apply using the [documented ACL procedure](https://developer.hashicorp.com/consul/docs/secure/acl/bootstrap#add-token-to-agents). For an existing running server, perform an approved **one-at-a-time** restart after confirming quorum; see section 9. On a new client, provision its individual token before first start, then validate, enable and start its service as in section 5. The client joins through `retry_join`; verify its agent and catalog registration before adding the next client. Node tokens are not service registration tokens. Do not put the bootstrap token into an agent config.

`enable_token_persistence` also allows API-set tokens to persist in the data directory. Protect and back up those files. For configuration-managed tokens, use the protected HCL as the source of truth; do not assume its replacement revokes the old token. Assign separately scoped service, discovery and operational tokens, and remove temporary management credentials from hosts after use. This site's secure token capture and delivery mechanism is not specified here and must be validated before rollout.

## 7. Verify Cluster, Client and Functional Registration

On an **approved server or client**, use Bash and an operator-readable CLI certificate and key issued by the dedicated CA, plus a least-privilege read token provisioned to a protected file. The shown loopback HTTPS connection requires the agent certificate to contain `127.0.0.1` as a SAN; the documented Consul certificate helper includes it. Do not reuse a server private key as an operator credential.

```bash
export CONSUL_HTTP_ADDR="https://127.0.0.1:8501"
export CONSUL_CACERT="/etc/consul.d/certs/agent-ca.pem"
export CONSUL_CLIENT_CERT="<operator-cli-certificate-path>"
export CONSUL_CLIENT_KEY="<operator-cli-private-key-path>"
export CONSUL_HTTP_TOKEN_FILE="<protected-read-token-file>"
unset CONSUL_HTTP_TOKEN CONSUL_HTTP_SSL_VERIFY
consul version
consul members -detailed
consul operator raft list-peers
consul info
```

Use a token with appropriate `node:read` and `service:read` where required; ACL-filtered results can be incomplete. Expect all intended members alive and, on the three-server design, three voting Raft peers with one leader and advancing/converged state. Compare across servers; an alive gossip member is not proof of quorum or a successful write. `consul info` is for the contacted agent. Consult the [members](https://developer.hashicorp.com/consul/commands/members), [Raft](https://developer.hashicorp.com/consul/commands/operator/raft), and [CLI authentication](https://developer.hashicorp.com/consul/commands) references. Never bypass TLS verification to make a check pass.

**Functional test**, on a joined client, only after test approval: select a unique temporary service name and ID, a reachable test application address and port, and a separately issued service-identity token permitting that service's registration. Configure `CONSUL_HTTP_TOKEN_FILE` to that token's protected file, while retaining the mTLS variables above. Registration changes catalog state and persists in the local agent data directory; it does not start the application or create a health check:

```bash
consul services register -name="<test-service-name>" -id="<test-service-id>" -address="<test-application-ip>" -port="<test-application-port>"
```

Using a suitably scoped **read** token file, query from a second approved agent:

```bash
consul catalog services
consul catalog nodes -service="<test-service-name>"
```

Expect the named service and intended client node; also test the real application endpoint from a permitted consumer using the application's approved check. This proves neither a Consul service health check nor DNS. To test Consul DNS, first configure a scoped [DNS token](https://developer.hashicorp.com/consul/docs/secure/acl/token/dns) and approved local resolver/forwarding, then query the specific service and compare with its registered address. DNS results can be ACL-filtered or cached. Never place the management token in the default agent token to make DNS work.

Remove only the temporary registration, on the **same client**, with its service-write token:

```bash
consul services deregister -id="<test-service-id>"
```

Requery the catalog and confirm removal. If a separate automation owner recreates the service, coordinate with that owner. See [service registration](https://developer.hashicorp.com/consul/commands/services/register) and [deregistration](https://developer.hashicorp.com/consul/commands/services/deregister). Production services require individually scoped tokens and meaningful checks; registration alone is not a health check.

## 8. Troubleshooting and Operations

* **No leader / missing peer:** check service logs, stable names, seed DNS, TCP 8300, TCP/UDP 8301, matching datacenter/key, disk latency and server certificates. Verify every expected server is running and `bootstrap_expect` matches. Do not force a new cluster or delete Raft state.
* **TLS failure:** check CA, certificate expiry, EKU, server `server.<datacenter>.<domain>` SAN, local HTTPS SAN, clock, permissions, and correct server/client certificate roles. Do not disable hostname or certificate verification.
* **Permission denied / missing catalog data:** check the correct token file, token identity and scope, and ACL-filtered responses; check the agent's node token and logs. A service identity is separate from a node identity. Protect logs from accidental secret disclosure.
* **Client cannot join:** check its unique node name, reachable `retry_join` seeds, gossip key, both gossip protocols, RPC access to servers, CA chain and token provisioning. A successful join is not proof of service health.
* **Restart or boot failure:** inspect `systemctl status` and `journalctl`, config validation, persistent mounts, permissions, resource limits and network-online behavior. `enable` only arranges startup; it does not prove a successful boot.

Monitor quorum/leader changes, peer health, disk usage and latency, node and service health, certificate expiry, ACL failures, logs and backup success. Test boot behavior, failure-domain loss and restore in a nonproduction environment. Schedule [snapshots](https://developer.hashicorp.com/consul/docs/manage/disaster-recovery/backup-restore) and restore drills; snapshots can contain sensitive state and credentials, so encrypt and restrict them. Configure separate service checks and alerting before onboarding workloads.

## 9. Rolling Changes, Recovery and Removal

For a running cluster, take and verify an encrypted snapshot and confirm the current voting peer set, a stable leader, enough healthy voters, compatible versions and a tested restore plan before any change. Change or restart **one server at a time**; wait for its service, Raft peer and replication to recover before moving on. If quorum or health is uncertain, stop. Restarting a three-voter cluster while another voter is unavailable risks loss of quorum. Do not use the initial formation sequence as an upgrade procedure.

Use the [upgrade guidance](https://developer.hashicorp.com/consul/docs/upgrade) and release notes for the exact source and target versions, including any intermediate versions and mixed-version restrictions. Retain the verified previous binary and configuration, but **do not assume binary downgrade or snapshot restore is supported or lossless**. Confirm version-specific rollback compatibility before changes. A restore replaces cluster state and can discard writes since the snapshot; obtain incident approval and follow the tested vendor procedure.

For a failed new deployment before onboarding, isolate it and follow the approved decommission plan. For an active cluster, do not stop multiple voters, delete `/opt/consul`, force-leave members, or rebootstrap as a rollback shortcut. Restore original servers and data where possible; if quorum is lost follow [outage recovery](https://developer.hashicorp.com/consul/tutorials/operate-consul/recovery-outage) with specialist support. Revoke no-longer-needed tokens and certificates, securely retire gossip keys and secret copies, and preserve required backups and audit records. No deployment commands were executed for this note.
