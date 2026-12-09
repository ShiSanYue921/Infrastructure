# Podman Command Reference

Read-only diagnostics for technical support. Documentation baseline: Podman's current `latest` online documentation, consulted 2026-12-10; this is not an installed-version claim. The installed version, operating system, and local or remote deployment model are unknown; the workspace's concept note does not identify them. Check the installed version's documentation and help before use.

## Before You Start

- Examples use Bash on a host with Podman installed. On Windows, Podman commonly uses a remote Linux service; use the approved client connection and adapt shell quoting as needed. Check both client and server versions when shown.
- Run as the authorized account owning the relevant rootless containers, or use the approved rootful context. Rootless and rootful stores are separate; an empty list in one context does not establish that no container exists elsewhere. Do not change user or connection without authorization.
- On Windows, establish which Linux host or Podman machine the client is connected to. `podman info` describes the active context; do not assume it is the editor or workstation's local runtime.
- Replace placeholders with approved container IDs or names. Inspect output and logs may contain environment variables, credentials, mounts, and business data; restrict access and redact before sharing.

## Runtime And Containers

Identify the client, server, host, and storage context:

```bash
podman version
podman info
```

Expected: version details and host, storage, and runtime information. A successful response does not prove that the application is healthy. See [version](https://docs.podman.io/en/latest/markdown/podman-version.1.html) and [info](https://docs.podman.io/en/latest/markdown/podman-info.1.html).

List all Podman-managed containers, including stopped ones:

```bash
podman ps --all
podman ps --all --filter status=exited
```

Expected: container names, images, and status; the second command narrows the list to exited containers. A missing container can reflect the wrong user, host, or remote connection. See [container listing](https://docs.podman.io/en/latest/markdown/podman-ps.1.html).

If health checks are configured, filter for containers reported as unhealthy:

```bash
podman ps --all --filter health=unhealthy
```

Expected: containers whose configured health status is `unhealthy`; an empty result may mean no such container was visible or no health status was configured. This is not a substitute for checking application behavior. The `health` filter is documented by the current [container listing reference](https://docs.podman.io/en/latest/markdown/podman-ps.1.html).

## Inspect An Affected Container

```bash
podman container inspect '<container-id-or-name>'
```

Expected: JSON configuration and state, including available exit and health details. Check the actual state and timestamps against the incident; a running process alone is not application health. Output can include sensitive environment variables. See [inspect](https://docs.podman.io/en/latest/markdown/podman-container-inspect.1.html).

## Recent Logs

```bash
podman logs --tail 100 --timestamps '<container-id-or-name>'
```

Expected: up to the latest 100 available log lines with timestamps. Logs may be unavailable, incomplete, or sensitive depending on the logging configuration and container lifecycle. See [logs](https://docs.podman.io/en/latest/markdown/podman-logs.1.html).

## Verification Limits

Commands were checked against the linked current docs, not executed. Client/server compatibility, permissions, container storage, logging driver, and deployment-specific behavior remain unverified. No start, restart, cleanup, or healthcheck execution is included.