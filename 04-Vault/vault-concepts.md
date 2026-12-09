# Vault Concepts and Architecture

This note uses HashiCorp's current unversioned Vault documentation; the existing command reference cites a 2.x baseline. The linked pages were not independently verified against a pinned 2.x edition. The deployed Vault version, edition, seal mechanism, storage backend, and integrations are unknown; deployment compatibility is unverified.

## Purpose and Components

Vault centralizes secrets and privileged access management. Clients authenticate through an **authentication method** and receive a token associated with policies. **Policies** authorize operations on paths. **Secrets engines** provide capabilities such as storing secrets or issuing dynamic credentials. Vault stores protected data using a configured storage backend. See [What is Vault?](https://developer.hashicorp.com/vault/docs/about-vault/what-is-vault).

## How It Fits Together

A client authenticates, then makes a request to a mounted path. Vault evaluates the token's policies before allowing or denying the operation. Depending on the engine, a successful request may return stored data or generate a credential; do not assume a particular engine or lease is configured.

A **sealed** Vault node cannot decrypt its stored data. With Shamir seal, a threshold of key shares is needed to unseal; auto-unseal instead depends on its configured external mechanism. Recovery keys cannot replace an unavailable auto-unseal mechanism. See [seal and unseal](https://developer.hashicorp.com/vault/docs/concepts/seal).

## Support Perspective

Illustrative example: a client may fail because the node is sealed, authentication fails, or the token lacks permission for a path. These are distinct failure points. Confirm the configured seal and auth model with the responsible team; never collect or record key shares, tokens, or secret values in notes. No incident is implied.

## Authentication, Authorization, and Leases

An auth method verifies a client identity; the resulting token is then used for requests. Authentication success does not imply authorization to every path: policies attach capabilities to paths. An engine's mount path is part of the requested path, so the engine type, mount, and API operation all matter when diagnosing an access denial. Multiple auth methods and mounts can coexist. See [authentication](https://developer.hashicorp.com/vault/docs/concepts/auth) and [Vault overview](https://developer.hashicorp.com/vault/docs/about-vault/what-is-vault).

Dynamic secrets and service-type tokens have **leases**, including a time to live and renewability information. Expiry or revocation affects subsequent use; renewability and maximum lifetime depend on the actual configuration. A stored static value should not be assumed to have the same lifecycle as a dynamically issued credential. A valid Vault token is also not proof that a previously issued external credential is still usable. See [lease, renew, and revoke](https://developer.hashicorp.com/vault/docs/concepts/lease).

## Availability and Support

In the documented HA model, one node holds the active lock and other nodes are standbys; standby request forwarding or redirection depends on configuration and cluster state. HA requires an appropriate storage arrangement. A reachable standby, an unsealed node, and an available active path are different observations. Edition-specific capabilities and the actual storage or seal architecture must be confirmed. See [high availability](https://developer.hashicorp.com/vault/docs/concepts/ha) and [seal](https://developer.hashicorp.com/vault/docs/concepts/seal).

Illustrative investigation: for an application unable to obtain a credential, separate node/seal availability, the auth method's identity validation, token lifetime and policy, the requested engine path, and the engine's external dependency. Use approved redacted diagnostics; do not request secret values or perform unseal, revocation, or rotation as a diagnostic shortcut.