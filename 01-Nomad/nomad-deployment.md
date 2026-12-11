# Nomad Linux Deployment

## Scope and change gate

This is an **illustrative new cluster**, not a description of an existing deployment: one region, three voting servers on separate failure domains and separate Linux clients, with static server discovery. It assumes systemd, a private network and the Community binary; the service-unit example is adapted from HashiCorp's Enterprise VM deployment guide. Actual Linux distribution, architecture, Nomad version and edition, topology, TLS/ACL and service-discovery design, and network addresses are **unknown**. The Windows workspace is not the target.

Documentation baseline: HashiCorp Nomad **2.1.x** documentation, consulted 2026-12-11. The Enterprise tutorial includes older example versions. Actual-release compatibility, artifact availability, and platform support are unverified. **Before deployment, obtain** the target OS/architecture and exact version/edition, new versus existing cluster, region/datacenter and server count, network/advertise addresses, PKI and ACL ownership, discovery choice, workload drivers and maintenance window. Adapt and review against the matching release; do not apply this new-cluster bootstrap to an existing cluster.

Commands are examples, not observed results. Use Bash on the stated Linux host. Replace every `<...>` placeholder before use; paths shown are example paths from the vendor tutorial. Do not copy secrets or unredacted logs into tickets. No deployment commands have been executed.

## 1. Pre-change checks and prerequisites

- Confirm hosts, existing agents and service units, ports, addresses, storage, backup and recovery ownership, available capacity, and authorization. Do not overwrite an existing binary, unit, configuration, or data directory. On an existing cluster, check membership, Raft quorum, clients and workloads first; stop if unhealthy.
- Three servers require two voters for quorum and tolerate one server failure. Use independent failure domains and low-latency links; HashiCorp recommends sub-10 ms between servers. Size CPU, memory and fast persistent disk for the workload, and monitor them. Server data contains cluster state; plan encrypted backups, snapshot restoration and key recovery before go-live.
- On clients, check cgroup controllers, selected task-driver/runtime, resource reservations, workload network and image access. The [Linux install guide](https://developer.hashicorp.com/nomad/docs/deploy) documents CNI plugins for bridge/network namespaces and optional Consul CNI; install and verify only when needed. Review kernel/firewall changes separately. Nomad clients normally run as root; a server should run as an unprivileged user. Rootless clients and clients inside user namespaces are not supported configurations in the [requirements](https://developer.hashicorp.com/nomad/docs/deploy/production/requirements).
- On each target host, as an ordinary user, inspect architecture and installed tooling:

```bash
uname -m
nomad version
```

`nomad version` may report command not found on a new host; an existing version is not proof of the cluster's version. Select the vendor's exact Linux artifact for the approved release and architecture; do not infer `amd64` for every non-ARM machine. Enterprise artifacts and licensing follow the [Enterprise deployment guide](https://developer.hashicorp.com/nomad/tutorials/enterprise/production-deployment-guide-vm-with-consul).

## 2. Acquire and verify the binary

On each Linux host or an approved controlled staging host, as a non-root user in an empty private working directory, obtain the approved Community Linux ZIP and its matching checksum and signature from [HashiCorp releases](https://releases.hashicorp.com/nomad/). The [install guide](https://developer.hashicorp.com/nomad/docs/deploy) documents the precompiled binary. For Enterprise, use the customer's official download channel and its verification instructions; the commands below are not verified for Enterprise filenames.

Example for a release whose listing confirms these names; set the version and vendor architecture, such as `amd64` or `arm64`, only after checking the listing:

```bash
VERSION="<approved-version>"
ARCH="<vendor-linux-architecture>"
ARCHIVE="nomad_${VERSION}_linux_${ARCH}.zip"
SUMS="nomad_${VERSION}_SHA256SUMS"
curl --fail --location --remote-name "https://releases.hashicorp.com/nomad/${VERSION}/${ARCHIVE}"
curl --fail --location --remote-name "https://releases.hashicorp.com/nomad/${VERSION}/${SUMS}"
curl --fail --location --remote-name "https://releases.hashicorp.com/nomad/${VERSION}/${SUMS}.sig"
```

Stop on any failed download. Using the [binary-verification guide](https://developer.hashicorp.com/well-architected-framework/verify-hashicorp-binary), import HashiCorp's public key into an approved GPG keyring and independently verify its current full fingerprint, signing subkey, validity and revocation status against [HashiCorp security](https://www.hashicorp.com/security). Do not rely on an old fingerprint in a tutorial. Then, in the same directory:

```bash
gpg --verify "${SUMS}.sig" "${SUMS}"
```

Proceed only if the signature is good and the signer is the independently authenticated current key. Select the **exact** archive's line from the authenticated checksum file and check it:

```bash
set -o pipefail
awk -v file="${ARCHIVE}" '$2 == file { print; count++ } END { if (count != 1) exit 1 }' "${SUMS}" | sha256sum --check
```

Require the exact intended archive to report `OK` and the pipeline to succeed. Stop on missing files, key/signature failure, ambiguity, or mismatch; a checksum downloaded without an authenticated signature does not establish provenance. Verification of any particular version, key or artifact has not been performed here.

## 3. Install and prepare directories

On **each new host**, after verification, extract in the private staging directory and install as root. The following vendor-documented path is an example, not permission to replace a live installation:

```bash
unzip "${ARCHIVE}"
sudo chown root:root nomad
sudo mv nomad /usr/local/bin/
nomad version
```

Confirm the reported version is the approved one. `mv` can overwrite an existing binary; check first. Use a protected, persistent data directory and config directory. On **each new server**, create the `nomad` service account according to the host's account policy, then create `/opt/nomad` owned by `nomad` with mode `0700`. On **each new client**, make `/opt/nomad` root-owned with mode `0700`. Make `/etc/nomad.d` and its files accessible only to root and the server's `nomad` account as necessary; clients run as root. Ensure the running account can read its certificate and private key, while other users cannot. Never store the CA private key on Nomad hosts.

The [vendor systemd and directory procedure](https://developer.hashicorp.com/nomad/tutorials/enterprise/production-deployment-guide-vm-with-consul#configure-systemd) uses `/etc/nomad.d` and `/opt/nomad`. Account creation, permission changes and directory reuse must be reviewed for the actual host; do not recursively change ownership of existing data.

## 4. Network and configuration

Allow only approved source-to-destination flows, using configured ports rather than assuming defaults:

| Default | Allowed purpose |
| --- | --- |
| TCP 4646 | Operator/API clients to the appropriate server or client HTTP API; client-to-client only if a feature such as ephemeral disk migration needs it. |
| TCP 4647 | Clients to regional servers and server-to-server RPC. |
| TCP and UDP 4648 | Server-to-server gossip; clients do not need this port. |

Workload ports are separate; the default dynamic range is 20000–32000. Check for overlap with OS ephemeral ports and plan only the necessary workload flows. Do not expose Nomad APIs publicly. See [production ports](https://developer.hashicorp.com/nomad/docs/deploy/production/requirements#ports-used).

Provision a private CA's role- and region-appropriate server, client and CLI certificates, and securely distribute the public CA certificate and corresponding private keys. Certificates must meet Nomad's role/region identity and HTTP endpoint SAN requirements. The same CA must authenticate the agents. Follow [TLS setup](https://developer.hashicorp.com/nomad/docs/secure/traffic/tls); agree certificate rotation and restricted key access first. API mTLS requires certificates for CLI and other API consumers; account for UI and health-check integration.

The following are **templates**, not runnable until all placeholders and secrets have been supplied through an approved protected process. Set `bind_addr` to a host-specific private address, not a public or wildcard address. For NAT or multihomed hosts, configure suitable routable `advertise` addresses for HTTP, RPC and Serf as needed; verify the different peer reachability rules in [agent configuration](https://developer.hashicorp.com/nomad/docs/configuration#advertise).

On **every new host**, create `/etc/nomad.d/nomad.hcl`, owned and protected as above:

```hcl
region     = "<region>"
datacenter = "<datacenter>"
data_dir   = "/opt/nomad"
bind_addr  = "<this-host-private-bind-address>"

acl {
  enabled = true
}

tls {
  http                   = true
  rpc                    = true
  ca_file                = "<absolute-path-to-ca-certificate>"
  cert_file              = "<absolute-path-to-role-certificate>"
  key_file               = "<absolute-path-to-role-private-key>"
  verify_server_hostname = true
  verify_https_client    = true
}

# This example uses explicit Nomad addresses, not Consul auto-join.
consul {
  auto_advertise   = false
  server_auto_join = false
  client_auto_join = false
}
```

These Consul settings disable auto-advertisement and automatic joining, not necessarily every Consul integration. Nomad otherwise merges a default Consul configuration and may discover a local agent. If Consul or another discovery mechanism is required, design and secure it separately; do not silently use the example settings. See [Consul configuration](https://developer.hashicorp.com/nomad/docs/configuration/consul) and [connecting nodes](https://developer.hashicorp.com/nomad/docs/deploy/clusters/connect-nodes).

On **each of the three servers**, add `/etc/nomad.d/server.hcl`. Supply the same region and `bootstrap_expect` on all servers, and the other servers' reachable Serf addresses; use the actual configured port if changed.

```hcl
server {
  enabled          = true
  bootstrap_expect = 3
  encrypt          = "<same-protected-gossip-key-on-each-server>"
  server_join {
    retry_join = ["<other-server-1>:4648", "<other-server-2>:4648"]
  }
}
```

Gossip encryption is separate from TLS. Generate and distribute one key securely before first startup, without placing it in shell history or shared logs; restrict the configuration file. Nomad persists the key in the server data directory and ignores a subsequently supplied initial key; use the documented rotation procedure, not a configuration overwrite. The 2.1.x [server reference](https://developer.hashicorp.com/nomad/docs/configuration/server#encrypt) specifies 32 URL-safe base64-encoded bytes and links [`nomad operator gossip keyring generate`](https://developer.hashicorp.com/nomad/commands/operator/gossip/keyring-generate); the [gossip guide](https://developer.hashicorp.com/nomad/docs/secure/traffic/gossip-encryption) describes older generator output differently. Confirm the exact approved release's key length and encoding before use.

On **each separate client**, add `/etc/nomad.d/client.hcl` with the reachable server RPC addresses:

```hcl
client {
  enabled = true
  servers = ["<server-1>:4647", "<server-2>:4647", "<server-3>:4647"]
}
```

Clients and servers must use the same region; choose datacenters according to the actual design. Server join uses gossip port 4648; client discovery uses RPC port 4647. The seed list is for initial discovery, not a substitute for checking actual membership. See [server](https://developer.hashicorp.com/nomad/docs/configuration/server), [client](https://developer.hashicorp.com/nomad/docs/configuration/client), and [ACL bootstrap](https://developer.hashicorp.com/nomad/docs/secure/acl/bootstrap) references.

## 5. Validate and start

On each host, as root or an authorized user able to read the complete config, validate **after** replacing placeholders and installing certificates:

```bash
sudo /usr/local/bin/nomad config validate /etc/nomad.d
```

Expected: validation succeeds. It does not prove connectivity, certificate identity, discovery, authorization or workload health. See [config validate](https://developer.hashicorp.com/nomad/commands/config/validate).

For these new, dedicated systemd hosts, create `/etc/systemd/system/nomad.service` as root using the vendor unit below, after checking the local systemd version and paths. On **servers**, keep `User=nomad` and `Group=nomad`; on **clients**, replace both with `root`. Starting clients can begin scheduling workloads once joined.

```ini
[Unit]
Description=Nomad
Documentation=https://developer.hashicorp.com/nomad/docs
Wants=network-online.target
After=network-online.target

[Service]
User=nomad
Group=nomad
ExecReload=/bin/kill -HUP $MAINPID
ExecStart=/usr/local/bin/nomad agent -config /etc/nomad.d
KillMode=process
KillSignal=SIGINT
LimitNOFILE=65536
LimitNPROC=infinity
Restart=on-failure
RestartSec=2
TasksMax=infinity
OOMScoreAdjust=-1000

[Install]
WantedBy=multi-user.target
```

Source: [HashiCorp's systemd example](https://developer.hashicorp.com/nomad/tutorials/enterprise/production-deployment-guide-vm-with-consul#configure-systemd). Review resource limits and OS security policy; do not assume reload applies every setting.

On each **new server**, as an administrator, load the unit, enable and start it. The first server waits for the expected peers; start the remaining two using the same procedure. These commands change persistent startup state and start a service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable nomad
sudo systemctl start nomad
sudo systemctl status nomad
```

Expected: each service is active; a leader can be elected after the three servers discover one another. Service activity alone does not establish quorum. Diagnose configuration, permissions, certificates, gossip and firewall before proceeding. A new cluster must remain on the restricted network: ACL bootstrap has not yet established default-deny enforcement.

From an approved operator host with the matching CLI and network access, configure `NOMAD_ADDR` to the approved HTTPS API address and `NOMAD_CACERT`, `NOMAD_CLIENT_CERT`, and `NOMAD_CLIENT_KEY` to protected local credential paths per the [TLS guide](https://developer.hashicorp.com/nomad/docs/secure/traffic/tls#running-with-tls). Verify the intended region and certificate identity; never use TLS-skip-verify.

Before bootstrap, check the protected server logs for discovery and leadership. If the deployment's pre-bootstrap ACL policy permits it, also query:

```bash
nomad server members
```

Expect the three intended servers and a leader. A permission denial does not prove a cluster failure; use the protected server logs to investigate. Confirm Raft peer configuration with an authorized management identity after bootstrap.

Bootstrap ACLs **once only**, after the new cluster has a leader, via the authorized secure operator session:

```bash
nomad acl bootstrap
```

This prints a highly privileged management Secret ID. Prevent terminal/session recording or log collection from capturing it; transfer it directly to the approved secret store and protect recovery access. Bootstrap activates default-deny and can interrupt access. Prepare least-privilege policies and operator credentials in advance; do not create an overly permissive anonymous policy as a shortcut. Provision scoped tokens and configure the CLI securely without putting token values in commands or shell history. Do not repeat bootstrap if it has already occurred; lost-token recovery is a separate [documented procedure](https://developer.hashicorp.com/nomad/docs/secure/acl/bootstrap#re-bootstrap-acl-system).

Only after server quorum, ACL setup and security checks, start each **new client** with the same systemctl sequence and the root client unit. Confirm it registers and the intended driver is healthy before enabling workload submissions. Existing clusters require a separately approved rollout: server restarts one at a time while preserving quorum; client maintenance can affect allocations.

## 6. Verify cluster and a controlled workload

From the authorized operator host using the correct HTTPS endpoint, CA, client certificate and scoped ACL token:

```bash
nomad server members
nomad operator raft list-peers
nomad node status
```

Expected for this example: three intended server members, one Raft leader and three voting peers, plus the intended clients `ready`. Membership is not by itself proof of Raft or application health. With ACLs, membership and node status need `node:read`; Raft peer listing needs a management token. Use a separately authorized operator session for the latter. Inspect service status and protected logs on the affected host if checks fail.

For an approved **non-production-impacting functional test**, agree a unique job ID, namespace, resources, driver, runtime/image, network and cleanup beforehand. The file must contain no secrets and must be reviewed for side effects. On the operator host, with an appropriately scoped token:

```bash
nomad job run -check-index=0 "<approved-test-job-file>"
nomad job status "<unique-test-job-id>"
nomad alloc status "<test-allocation-id>"
```

Submission changes cluster state and starts work; `-check-index=0` prevents replacing an existing job of the same ID. Check placement, task events and the test's independent application-level result, not just job acceptance. [Job run](https://developer.hashicorp.com/nomad/commands/job/run) requires `submit-job` or `register-job` in the namespace; status and allocation inspection need the appropriate read permissions. Select the namespace explicitly if not using `default`.

When approved, stop **only** the exact test job; this deregisters it and stops its allocations:

```bash
nomad job stop "<unique-test-job-id>"
nomad job status "<unique-test-job-id>"
```

Confirm allocations have stopped and test resources and external effects are cleaned up. See [job stop](https://developer.hashicorp.com/nomad/commands/job/stop) and the neighboring [command reference](./nomad-command-reference.md).

## 7. Recovery and repeatability

- These steps are not blindly idempotent: installation may overwrite binaries; enabling services changes boot state; starting clients may place jobs; bootstrap is a one-time state change. Inspect existing state and obtain a new change plan before rerunning.
- For a failed **new** deployment, stop further rollout, preserve logs and data, isolate access, and use the approved cleanup plan. Do not delete data directories, reset ACLs or remove Raft peers as a generic rollback. For an existing cluster, a server restart can lose quorum; drain clients only after assessing capacity and workload impact.
- Capture and test protected [snapshots](https://developer.hashicorp.com/nomad/commands/operator/snapshot/save) and required key material according to the matching release. Snapshots can contain sensitive keyring material. Follow the [upgrade guide](https://developer.hashicorp.com/nomad/docs/upgrade) and its version-specific notes; the 2.1.x guide says downgrades are unsupported, and rolling back a binary alone is not a state rollback. Downgrading clients requires draining and removing client state; safe server downgrade requires re-provisioning.
- For quorum loss, stop changes and follow the version-matched [outage recovery guide](https://developer.hashicorp.com/nomad/docs/manage/outage-recovery); recovery may lose or commit state. Do not invent peer files or re-bootstrap an existing cluster.

**Verification limits:** No target host, network, artifact, certificate, configuration, service, cluster, or workload was inspected or tested. Integration-specific setup, platform support and the real release's upgrade and recovery path require confirmation before deployment.
