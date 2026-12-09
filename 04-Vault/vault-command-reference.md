# Vault Command Reference

Read-only diagnostics for technical support. Documentation baseline: HashiCorp Vault's current, unversioned command and API documentation, consulted 2026-12-10. This is not a Vault product-version claim. The deployed Vault and CLI versions, operating system, storage backend, and deployment model are unknown; the workspace's concept note does not identify them. Check the corresponding version's documentation and installed CLI help before use.

## Before You Start

- Examples use a Bash-compatible shell on an authorized host with the Vault CLI and network access to the intended node. HTTP examples additionally require curl. Adapt for the actual client OS and shell; Windows PowerShell users can use `curl.exe`.
- Configure the intended address, TLS trust, namespace, and authentication through the approved process. Confirm the target before querying. Use a least-privilege token with the required read access for Raft operations; exact policies depend on the deployment. Never paste credentials or unseal keys into commands or notes.
- Begin with `vault version` and `vault status`; the CLI version can differ from the server version reported by status. A sealed or uninitialized result is status information, not authorization to initialize or unseal the node.
- Replace angle-bracketed placeholders, retaining quotes. For curl, use an existing protected configuration file containing any required authentication and TLS settings; the Vault CLI's environment settings are not automatically used by curl. Verify certificates; do not disable TLS verification.
- These checks can expose cluster identifiers and configuration, and HTTP requests can be logged. Redact output before sharing. They do not prove that applications can authenticate or retrieve secrets.

## Version And Node Status

Check installed CLI usage and the target node's seal and HA state:

```bash
vault version
vault status -h
vault status
```

Expected: local CLI version and help, followed by server status including initialization, seal status, server version, storage type, and HA information when available. The local CLI version does not prove the server version. For `vault status`, exit `0` means unsealed, `1` error, and `2` sealed; do not interpret a nonzero exit as a generic connection failure. See [status](https://developer.hashicorp.com/vault/docs/commands/status) and [CLI settings](https://developer.hashicorp.com/vault/docs/commands).

## HTTP Health

Query a specific node's health endpoint from an authorized client. `<vault-base-url>` includes the scheme, host, port, and any approved proxy prefix, but not `/v1`. The health endpoint is restricted to the root namespace; do not send a non-root namespace header.

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<vault-base-url>/v1/sys/health'
```

Expected: inspect the HTTP status and JSON fields. Default codes include `200` for initialized, unsealed active; `429` for unsealed standby; `501` for uninitialized; and `503` for sealed. Other codes apply to replication and HA states, and codes can be customized. A `429` is not automatically a failure. Curl without `--fail` can exit successfully for HTTP errors. See [health API and all status codes](https://developer.hashicorp.com/vault/api-docs/system/health).

## Integrated Storage

Only for integrated Raft storage and an authorized operator, inspect the peer configuration and Autopilot's view. These are reads, but expose cluster topology. Do not use Raft join, peer removal, snapshots, or unseal operations as ad hoc diagnostics.

```bash
vault operator raft list-peers
vault operator raft autopilot state
```

Expected: peer IDs, leader and voter status; Autopilot reports cluster and node health, failure tolerance, and applied indexes where supported. A peer list alone does not establish quorum health. Autopilot availability and output depend on version, edition, and storage configuration; confirm the installed CLI's help. See [Raft operator commands](https://developer.hashicorp.com/vault/docs/commands/operator/raft) and [Autopilot](https://developer.hashicorp.com/vault/docs/commands/operator/raft#autopilot-state).

## Verification Limits

These commands were checked against the linked documentation, not run against a deployment. Actual permissions, endpoint access, node versions, and compatibility remain unverified. No unseal, initialization, recovery, secret reads, or configuration changes are included.