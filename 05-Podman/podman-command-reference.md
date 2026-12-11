# Podman Command Reference

Read-only diagnostics for technical support. Documentation baseline: Podman's current `latest` online documentation, consulted 2026-12-10; this is not an installed-version claim. The installed version, operating system, and local or remote deployment model are unknown; the workspace's concept note does not identify them. Check the installed version's documentation and help before use.

The image section also includes explicitly marked, approval-only state-changing examples.

The run examples below also create containers and include approval-only cleanup; the troubleshooting workflow is read-only-first.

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

## Troubleshooting Workflow: Scope And Context

The workflow and run examples in the following sections use official **Podman 5.4.1** documentation, consulted 2026-12-11. This is not a deployment-version claim. The actual client/server versions, OS, shell, backend and deployment model are unknown; compatibility and results are **unverified**. Check `podman version`, installed subcommand `--help`, and documentation matching both client and server. Examples assume Bash on an authorized client targeting Linux containers; adapt quoting and exit-status handling for PowerShell or CMD. No production access is assumed.

Read-only queries can initialize Podman runtime state and may be audited. Use the authorized rootless owner's context or approved rootful context, without switching users or connections merely to find a workload. Record the incident time and exact container ID, image and symptoms through approved channels. Logs, inspect, image metadata, connection URIs, paths, network topology and even command arguments can contain secrets or business data; restrict access and redact before sharing.

### 1. Confirm Connection And Identity

```bash
podman version
podman system connection list
podman info
```

Expected: client/server versions when available, configured service destinations and default indicator, plus active engine host, security/rootless, storage and network information. A listed default is not proof of the active destination if an environment or command-line override is in use. A remote failure can prevent server information from appearing; check the approved connection, service reachability and permissions with its owner. On Windows or macOS, the service may be in a Linux VM or on another host. Separate rootful and rootless stores can yield different inventories. Sources: [version](https://docs.podman.io/en/v5.4.1/markdown/podman-version.1.html), [connections](https://docs.podman.io/en/v5.4.1/markdown/podman-system-connection-list.1.html), [info](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html).

### 2. Establish Container State And Evidence

```bash
podman ps --all
podman container inspect '<container-id-or-name>'
podman logs --tail 100 --timestamps '<container-id-or-name>'
```

Expected: visible running and stopped containers; inspect returns JSON with state, exit information, timestamps, configured command, image, mounts and networking. Compare the exit time and code with the incident and restart count. An exit code is meaningful only in context: successful completion may be expected for a batch job; a running process does not prove readiness. If absent, check the exact ID, context, replacement or prior `--rm` removal; absence alone is not proof of deletion. Logs show available recent output, not necessarily every application log; missing or delayed logs do not prove that nothing happened. Preserve relevant evidence securely before requesting any restart or cleanup. Sources: [ps](https://docs.podman.io/en/v5.4.1/markdown/podman-ps.1.html), [container inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-container-inspect.1.html), [logs](https://docs.podman.io/en/v5.4.1/markdown/podman-logs.1.html).

### 3. Follow The Symptom

- **Network:** `podman port '<container-id-or-name>'`, `podman network ls`, and, for an identified named network, `podman network inspect '<network-name-or-id>'` show configured mappings and network details. Compare container inspect's network mode, attachments and pod membership. A mapping does not prove a listener or end-to-end reachability; loopback bindings and remote VM forwarding require special attention. See the existing networking sections and [port](https://docs.podman.io/en/v5.4.1/markdown/podman-port.1.html), [network ls](https://docs.podman.io/en/v5.4.1/markdown/podman-network-ls.1.html), and [network inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-network-inspect.1.html).
- **Mount or permission:** compare inspect's source, destination, read/write mode, configured user and namespace with the error. For an identified named volume, `podman volume inspect '<volume-name>'` reports its configuration and applicable server-side mountpoint. On the actual Linux server, use the existing rootless mount diagnostics to check numeric ownership, path traversal, ACLs and SELinux labels as applicable. A read-only mount, rootless UID mapping or a policy denial can explain access failure; do not assume which without evidence. See [volume inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-volume-inspect.1.html) and the existing rootless sections.
- **Image or start:** compare the exact image ID, digest, architecture, configured entrypoint/command and user against the intended release:

  ```bash
  podman image inspect '<image-id-or-full-reference>'
  podman info
  ```

  Expected: locally visible image metadata and engine/storage details; inspect failure can mean the image is not in this context, not that it is absent from the registry. Correlate the original run error with image availability, registry authentication/TLS, architecture, executable/path permissions, bind sources, port conflicts and resource or storage limits. The existing image inventory and rootless storage sections provide further checks. Do not pull, restart, prune, relabel or escalate privileges as a diagnostic. See [image inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-image-inspect.1.html) and the [5.4.1 troubleshooting guide](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md).

If evidence remains inconclusive, hand off the redacted timeline and exact error to the service, platform or security owner. Any recovery requires separate authorization and a change/rollback plan.

## Run: Syntax, Scope And Safety

The [Podman 5.4.1 run reference](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html) documents:

```text
podman run [options] IMAGE [COMMAND [ARG...]]
```

Options precede the image; words after it are the container command and arguments, not Podman options. Without a command, image defaults apply. A command replaces the image's default command but can be passed as arguments to its configured ENTRYPOINT; it does not necessarily replace that entrypoint. `--entrypoint` explicitly overrides it. Inspect the approved image first, including its default user and startup behavior. Use a fully qualified approved image reference or digest. The default pull policy is `missing`; the examples use `--pull=never` to fail rather than pull if the image is absent from the selected store.

**All examples below change state:** they create a new container and start image code, consume resources, and may initialize storage/networking, create image-declared anonymous volumes, contact external systems or modify data. They are alternatives for an isolated, approved non-production test, not commands to run against an incident workload. Obtain permission, confirm the exact context and a unique unused test name with `podman ps --all`, review the image and its behavior, and ensure the image is already present. Do not put credentials in command lines or `--env`; they can appear in history and inspect output. The examples deliberately retain containers for verification; use the cleanup procedure below after capturing only approved evidence. A failed create/start can leave resources; inspect before cleaning.

### Foreground: Image And Command

Requires an approved local image containing `/bin/echo`. This explicitly replaces its entrypoint; it does not test the image's normal startup.

```bash
podman run --name '<unique-foreground-test-name>' --pull=never \
  --entrypoint /bin/echo '<approved-local-image>' 'support test'
```

Expected: `support test`, then the foreground command finishes. Check `podman ps --all` and inspect the named test container for state and exit code. For a foreground, non-pipeline invocation, capture `$?` immediately after `podman run` in Bash if needed; scripts using `set -e` must handle nonzero status. The [run reference](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html) documents 125 for a Podman error, 126 for a command that cannot be invoked, and 127 for a command not found; otherwise the contained command's exit code is returned. An application can itself return these numbers, so correlate stderr and inspect rather than treating the number alone as proof. Clean up the stopped test container as described below.

### Detached: Network And Published Port

Requires an approved, already existing named network and a local test service image whose default command listens on the selected container TCP port. Obtain permission for the service's possible network access; choose a free, approved host port and unique test name. Replace both port placeholders with numbers.

```bash
podman run --detach --name '<unique-service-test-name>' --pull=never \
  --network '<existing-network-name>' \
  --publish '127.0.0.1:<host-port>:<container-port>/tcp' \
  '<approved-local-service-image>'
```

Expected: a container ID, not proof that the service stayed up or is healthy. Use `podman ps --all`, `podman logs --tail 100 --timestamps '<unique-service-test-name>'`, and `podman port '<unique-service-test-name>'` to verify state, available startup logs and binding. The binding is to the Podman host's loopback; a remote client or VM may need separately approved forwarding. Publishing a port does not prove the application listens or is reachable. The test service can receive traffic and contact other systems; stop and remove only this confirmed test container after verification.

### Interactive: TTY And Shell

Only from an interactive terminal, with an approved local image that contains `/bin/sh` and permits the selected user to run it:

```bash
podman run --interactive --tty --name '<unique-interactive-test-name>' \
  --pull=never --entrypoint /bin/sh '<approved-local-image>'
```

Expected: an interactive shell. `--interactive` keeps stdin open; `--tty` allocates a pseudo-terminal. The shell is not inherently read-only; run only approved commands and type `exit` to end it, then check container state and clean up. Omit the TTY for pipelines or automation. Starting the shell and anything entered into it can have external effects that removing the container will not undo.

### Bind Mount, Environment And User

Use an approved, existing **absolute server-side** directory containing only non-sensitive test data, an approved numeric container UID/GID with access, and an image containing `/usr/bin/id`. The mount is read-only; the image and its default volumes may still have other effects. The environment value is deliberately non-secret.

```bash
podman run --name '<unique-mount-test-name>' --pull=never \
  --volume '<absolute-server-source>:<absolute-container-destination>:ro' \
  --env SUPPORT_MODE=example --user '<uid>:<gid>' \
  --entrypoint /usr/bin/id '<approved-local-image>'
```

Expected: `id` prints the selected process identity and the container exits. Inspect the test container to confirm configured user, environment and mount; this does **not** prove the user can read every mounted file. `--user` selects the container process identity, not the Podman host account; rootless namespace mappings can differ. The source must already exist and is resolved on the Podman service host, not necessarily the client. A named volume in place of a host path can be created if absent. Do not add `:z`, `:Z` or ownership-changing options casually: they can alter host data. Resolve access with the filesystem/security owner instead. Clean up the test container as below; its removal does not undo external effects.

### Verification And Cleanup Of Test Containers

Before cleanup, use `podman ps --all` and `podman container inspect '<exact-test-container-id>'` to confirm the exact ID, ownership, state, mounts and evidence retention approval. Do **not** act on an existing workload. For the detached example, stop only the confirmed running test; stopping disrupts it and can forcibly terminate it after the timeout. Check its state, then remove the stopped test:

```bash
podman stop '<exact-test-container-id>'
podman ps --all
podman rm '<exact-test-container-id>'
podman ps --all
```

For already stopped foreground, interactive or mount tests, omit `podman stop` and remove only the confirmed test ID. Expected: the test no longer appears in the same context. If creation failed or the container is absent, investigate rather than guessing another ID; if removal fails, stop and escalate, not `--force` or `--all`. Removal discards container writable-layer data and available container evidence, but does not undo external actions or remove the image. No volume deletion is included; identify and handle any anonymous or named volumes under separate approval. `--rm` is an alternative for disposable tests, but automatically removes the container and associated anonymous volumes on exit and can prevent later inspection or final log collection. See [stop](https://docs.podman.io/en/v5.4.1/markdown/podman-stop.1.html), [rm](https://docs.podman.io/en/v5.4.1/markdown/podman-rm.1.html), and [logs](https://docs.podman.io/en/v5.4.1/markdown/podman-logs.1.html).

## Exec: Scope And Prerequisites

The following examples use the official [Podman 5.4.1 exec reference](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html), consulted 2026-12-11. This is a documentation baseline, **not** the deployment version: client/server compatibility and actual behavior remain unverified. Check `podman version`, `podman exec --help`, and documentation matching both sides before use. Examples assume Bash on the authorized Podman client and a Linux container; the client may be remote from the Linux execution host. PowerShell, CMD, and other shells need different quoting and exit-status handling.

Obtain authorization and select the correct host, connection, rootless owner or rootful context, and exact container ID or name. Use the existing `podman ps --all`, `podman container inspect`, and `podman logs` checks first. Confirm the container is running and not paused, and that the required executable, directory, and permissions exist. State can change between the check and exec. Exec cannot inspect an exited container; investigate its state and logs instead of starting or restarting it just to run these examples. Inspect output and command results can contain sensitive data.

`podman exec [options] <container> <command> [args...]` starts a **new process** in an existing running container; `podman container exec` is the equivalent spelling. It is not a new container or an attachment to the application's existing process. Even a diagnostic consumes resources and can be logged; commands can change the container filesystem, mounted volumes, or external services. Use only approved, bounded checks; do not assume an interactive shell is read-only. There is no automatic rollback for effects caused by the command. Do not supply secrets in arguments, environment options, input, or shell history.

## Exec: Noninteractive Diagnostics

Run a single executable without a TTY, using the container's configured execution identity:

```bash
podman exec '<container-id-or-name>' id
podman exec '<container-id-or-name>' pwd
```

Expected: `id` reports the new process's identity and groups; `pwd` reports its working directory. These do not prove application health or the identity of an already-running application process. Both utilities must be present. The documented default working directory is `/` unless the image sets another one; verify the result rather than assuming it.

To check a specific approved existing directory, and to run as an explicitly approved user when needed:

```bash
podman exec --workdir '<existing-container-directory>' '<container-id-or-name>' pwd
podman exec --user '<approved-user-or-uid>' '<container-id-or-name>' id
```

Expected: the first prints the selected container directory; the second reports the requested identity if it can be resolved and used. `--user` accepts a name or UID and optionally a group name or GID (`user:group`); it changes the exec process identity, not the existing application process. Confirm authorization and access to the target directory or files. Root inside a rootless container is not host root: user-namespace mappings can make container and host IDs differ. Do not elevate or use `--privileged` to bypass a diagnostic failure; resolve permissions with the service owner.

Exec does not interpret shell operators by itself. If `/bin/sh` exists and a shell is necessary, explicitly invoke it; here the variable is expanded **inside** the container, not by the client shell:

```bash
podman exec --env SUPPORT_CHECK=example '<container-id-or-name>' /bin/sh -c 'printf "check=%s\n" "$SUPPORT_CHECK"'
```

Expected: `check=example`. `--env` sets a variable for this new process, not a persistent container configuration change or the existing application process. A variable specified without a value may be copied from the host environment; avoid accidental disclosure and never use this example for secrets. Shell quoting shown is Bash-specific. A shell, its startup behavior, and any commands it invokes may have side effects.

For finite input, use stdin without a TTY:

```bash
printf 'diagnostic input\n' | podman exec -i '<container-id-or-name>' /bin/sh -c 'IFS= read -r line; printf "received: %s\n" "$line"'
```

Expected: `received: diagnostic input`. `-i` keeps stdin available; without it stdin is closed. Podman may consume input as soon as it is available, even before the contained process requests it. Use only non-sensitive, approved input. Do not add `-t` for a pipe: a TTY combines stdout and stderr, may insert control characters, prevents stdout redirection, and can hang pipes in the 5.4.1 documentation.

## Exec: Interactive Shell

Only with an interactive terminal and authorization, and if `/bin/sh` exists in the image:

```bash
podman exec -it '<container-id-or-name>' /bin/sh
```

Expected: a shell session in the selected container. `-i` provides stdin and `-t` allocates a pseudo-TTY. Enter only approved diagnostics and use `exit` to end the shell; this does not undo changes made during the session. Avoid editing files, installing packages, or running application maintenance commands without a separate approved change and rollback plan. Minimal images may have no shell; use a known available executable directly instead. For scripts, captured output, or separate stdout/stderr, omit `-t`.

## Exec: Results And Troubleshooting

In Bash, capture the status immediately after a foreground, non-pipeline exec; this example requires `id` in the image:

```bash
podman exec '<container-id-or-name>' id
status=$?
printf 'exec exit status: %s\n' "$status"
```

Expected: identity output and status `0` on success. Run this in an interactive Bash session or a script that handles nonzero status rather than exiting early under `set -e`. This status is for the exec invocation, not the container's main process or its health. For pipelines, handle Bash pipeline status explicitly instead of assuming `$?` always identifies the desired command.

The [5.4.1 exec exit-status reference](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html) assigns **125** to a Podman error, **126** to a command that cannot be invoked, and **127** to a command not found; otherwise it returns the contained command's exit code. The contained command itself can also return these numbers, so interpret them with stderr and context, not in isolation.

- **Container not found or not running:** recheck the exact ID, connection, account, and `podman ps --all` / inspect state. A stopped, paused, replaced, or inaccessible container requires investigation; do not assume an empty listing means it does not exist in another context.
- **Command not found:** check the image's available executables and PATH; stripped-down images may lack shells or diagnostic tools. Use an approved available executable rather than installing software.
- **Permission denied or cannot invoke:** verify the selected user, executable permissions, directory and mount access, user-namespace mapping, and applicable security policy with the owner. Do not assume container root maps to host root or weaken confinement.
- **Unexpected output or hanging input:** confirm shell quoting and where expansion occurs; omit `-t` for pipes and automation. A successful exec only confirms that particular command completed, not application readiness.
- **Remote/version differences:** on Windows or macOS, the client can target a Linux VM or remote server; inspect the active connection and both versions. In 5.4.1, `--latest`, `--preserve-fd`, and `--preserve-fds` are unavailable with the remote client, including Mac and Windows clients except WSL2 as qualified by the docs. Prefer an explicit ID; do not rely on `--latest` selecting the intended workload. Detached exec returns a session ID immediately, not the completed command's result; avoid it for these short support checks.

## Container Networking: Context And Backend

The networking examples below were checked against the **Podman 5.4.1** documentation, consulted 2026-12-11, not against an installed deployment. They use Bash and the authorized Podman context described above. Check client and server versions and the matching documentation and `--help`: the deployed version, backend, OS, and local/remote model are unknown, and compatibility is unverified.

For a remote client, list configured destinations, then use the existing `podman version` and `podman info` checks:

```bash
podman system connection list
podman info --format '{{.Host.NetworkBackend}}'
```

Expected: configured destinations and default indicator; the backend query reports the server's network backend. The default listing alone does not prove which connection is active: command-line or environment overrides may select another. Connection URIs and identity paths are sensitive. In `podman info`, also check `host.security.rootless`, backend details, and any pasta or slirp4netns information. See [connection list](https://docs.podman.io/en/v5.4.1/markdown/podman-system-connection-list.1.html), [info](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html), and [network](https://docs.podman.io/en/v5.4.1/markdown/podman-network.1.html).

Netavark is the documented 5.4.1 default backend, introduced in Podman 4.0; older installations may use CNI. Backend and rootless networking tool are different things: 5.4.1 documents pasta as the default rootless tool, but configuration can select slirp4netns. Inspect the actual container mode rather than inferring it from a default or from `networkBackend`. The [6.2.1 network documentation](https://docs.podman.io/en/v6.2.1/markdown/podman-network.1.html) describes Netavark; do not assume CNI availability across releases. Do not change backend as a diagnostic: the 5.4.1 docs say the backends use different network configuration files.

## Container Networking: Choose And Troubleshoot A Mode

This section uses **Podman 5.4.1** documentation, consulted 2026-12-11, the upstream **slirp4netns v1.3.2** manual, and the live upstream `passt` manual/overview consulted 2026-12-11. This is a documentation baseline, not an installed-version claim. The deployed client/server versions, Linux host, rootless/rootful context, backend, configuration, helper releases, and local/remote model are unknown; compatibility and actual behavior are **unverified**. Examples use Bash on an authorized Podman client targeting Linux containers. On Windows or macOS, host/helper checks refer to the Linux Podman server or VM, not the client workstation. Verify both versions, installed subcommand help, active connection and server-side configuration before applying version-dependent guidance.

### Select a mode deliberately

For Podman 5.4.1, the rootless tutorial says `pasta` became the default in Podman 5.0; earlier releases used `slirp4netns` by default. This is only the unconfigured default: `[network].default_rootless_network_cmd` in `containers.conf` can select either tool, and an explicit per-container network option takes precedence. Podman 5.3 also changed pasta host-reachability handling. Do not infer a running container's mode from its Podman version, the network backend, or defaults documented for another release.

| Decision point | `pasta` | `slirp4netns` |
| --- | --- | --- |
| Explicit mode for a new rootless container (Podman 5.4.1 syntax) | `--network=pasta` | `--network=slirp4netns` |
| Addressing and routes | Podman 5.4.1 documents no NAT by default and copying host interface addresses/routes into the container namespace. Actual selection depends on host routes, helper options and configuration; multiple routed interfaces without a usable default route can prevent pasta selecting an interface. | Separate user-mode stack, normally a private address range. The upstream v1.3.2 helper manual's *bare helper* defaults are `10.0.2.0/24`, gateway/DNS `10.0.2.2`/`10.0.2.3`; Podman settings can override these. Never treat those values as the deployed container's actual configuration. |
| DNS | Inspect the container resolver and test name resolution. Host resolver contents and pasta options can affect what is passed or forwarded; a resolver address alone does not establish that queries succeed. | Inspect the container resolver and test name resolution. The helper's documented default DNS address is not proof that Podman selected it or that a lookup uses DNS rather than `/etc/hosts` or another NSS source. |
| Published inbound-port source address (Podman 5.4.1) | Podman's run reference documents pasta forwarding as preserving the original client source address. Verify what the application actually receives, especially across a VM, proxy or additional network hop. | Podman's 5.4.1 `slirp4netns` port-handler default is `rootlesskit`, which rewrites the source address. If preserving it is required, the documented alternative is `--network=slirp4netns:port_handler=slirp4netns`; Podman documents this handler as slower but source-preserving. User-defined networks may use a different handler path. Confirm the deployed-version help/docs and observed application peer address before relying on this. |
| Host reachability | From Podman 5.3, Podman configures pasta host-address mapping to improve host reachability. Prefer resolving `host.containers.internal` inside the container over hard-coding an address; verify the hostname entry, service bind address and actual connection. Pre-5.3 behavior differs. | Host gateway/loopback access is configuration-sensitive. The v1.3.2 helper manual describes host-loopback access in its default helper setup, but Podman's invocation/options may differ. Test only an approved host service; do not assume `127.0.0.1` inside the container is the host. |
| When to consider | Prefer when the deployment's address/route model, IPv6 needs, inbound source-address handling and host integration have been validated against its Podman/helper versions. | Consider when its isolated user-mode addressing or compatibility is needed, or where the application depends on known slirp behavior; validate CIDR/DNS and explicitly choose the port handler if source IP matters. |

`networkBackend` (`Netavark` or legacy `CNI`) manages Podman networks and is distinct from the rootless user-mode helper. A `bridge` network is not another spelling for either helper. Do not change backend, network mode or host routes as a diagnostic. The Podman 5.4.1 network reference documents `default_rootless_network_cmd`, pasta's host-route selection and the slirp settings; installed configuration can differ.

### Identify the actual mode, host and helper versions

Run read-only checks in the existing authorized context. They can still initialize Podman state or be audited. Do not switch account, connection, or rootless/rootful mode to search for a workload.

```bash
podman version
podman info
podman info --format '{{.Host.NetworkBackend}}'
podman container inspect '<container-id-or-name>'
podman port '<container-id-or-name>'
podman network ls
```

Expected: client/server versions when available; active host and `host.security.rootless`; backend; and, when reported by that build, `pasta` and `slirp4netns` executable, package and version fields. The 5.4.1 info schema is version-dependent; preserve the full output privately if helper details are missing. Inspect JSON contains the configured network mode, addresses, attachments and port bindings as available; compare `HostConfig.NetworkMode`, `NetworkSettings` and pod membership. `podman port` shows configured mappings, not a live listener. `network ls` lists managed networks, not the user-mode helpers. For a pod, inspect the pod/infra container because pod members share its network namespace. A missing conventional network attachment or IP can be normal for these modes.

Use the helper details reported by the **server's** `podman info` as the first source for the executable and version. If authorized shell access is available on that exact Linux server/VM and `podman info` omits a helper version, run the helper's documented `--version` option at the executable path reported by Podman:

```bash
'<helper-executable-path-reported-by-podman-info>' --version
```

Run this separately for the selected helper, not for a guessed binary name; `pasta` is commonly provided by the `passt` package. A client-side `command -v` or version check does not identify the remote server's helper. A missing helper, differing client/server versions, or an unreported version is an escalation/compatibility gap, not a reason to install or change helpers during diagnosis.

For a named Podman network, inspect its driver, DNS setting, subnet and gateway:

```bash
podman network inspect '<existing-network-name-or-id>'
```

This applies to a Podman-managed network; it does not describe the pasta/slirp helper's namespace. `--expose` documents a container port but does not publish it. Do not infer effective defaults from the `networkBackend` field.

### Focused read-only diagnostics

Run container commands only for the identified running container and with authorization; `podman exec` starts processes. Utilities inside an image are **not guaranteed**. If `ip`, `cat`, `getent`, `ss`, or `curl` is absent, record that and use an approved image-specific diagnostic or ask the workload owner—do not install tools or assume a shell exists.

**Address and routes:** compare the affected container's observed address/routes with the Linux Podman host/VM. These commands show configuration, not firewall permission or reachability.

```bash
podman exec '<container-id-or-name>' ip address
podman exec '<container-id-or-name>' ip route
podman exec '<container-id-or-name>' ip -6 route
```

On an authorized shell on the actual Linux server/VM, compare its routes separately:

```bash
ip address
ip route
ip -6 route
```

Expected: record interface names, addresses, default and relevant destination routes, address family and MTU. pasta can present host-derived addresses in the container; matching addresses do not mean the namespaces are the same or that traffic is reachable. A slirp address may be private and configurable. Compare the observed output with the specific mode, helper version and effective options; do not “correct” addresses or routes by changing them during diagnosis.

**DNS:** inspect resolver contents, then test an approved name only if the corresponding tools exist:

```bash
podman exec '<container-id-or-name>' cat /etc/resolv.conf
podman exec '<container-id-or-name>' getent hosts '<approved-hostname>'
```

Expected: resolver entries and, on success, one or more resolved addresses. `getent` uses the image's name-service configuration and may resolve `/etc/hosts`, not DNS. Compare `host.containers.internal` separately when testing host access. If lookup fails, capture the exact error and compare resolver contents, name, address family and network configuration. Do not print unrelated environment/configuration or assume the helper's standalone DNS default is effective.

**Listener and inbound published port:** first compare inspect and `podman port` with the intended protocol and host bind address. If `ss` is installed in the container, check the application listener:

```bash
podman exec '<container-id-or-name>' ss -lnt
```

For UDP, use `ss -lnu` only if available and applicable. On the actual Linux Podman host/VM, an authorized `ss -lnt` (or `ss -lnu`) can check the host listener/bind. Expected: the service is listening on the intended container interface/port, and the host mapping is the one approved. A service bound only to container loopback may not accept connections arriving through its network interface. A mapping, listener or successful local request each proves only that layer. Test from an approved client against a known safe, non-mutating endpoint only when authorized; a remote Podman client, Podman machine VM, firewall or proxy adds hops. Do not assume `curl` or `ss` exists inside an image.

**Source address:** the selected helper/port handler provides a version-specific expectation, not proof of what a remote application sees. For an approved test request, verify the peer address in the destination application's access log or another approved destination-side observation and correlate it with the originating client's address and each proxy/VM hop. Do not infer the observed source from `podman port`, container IP, or the requested mode. Redact logs and topology before sharing.

**Container-to-host reachability:** distinguish the container's own loopback from the host. Check the hostname mapping and resolve it in the affected container; then, only with approval and a safe existing listener, test that exact host service using an available client utility:

```bash
podman exec '<container-id-or-name>' getent hosts host.containers.internal
podman exec '<container-id-or-name>' curl --connect-timeout 5 --max-time 10 \
  --head 'http://host.containers.internal:<approved-port>/<safe-path>'
```

The second command is conditional on `curl` being present and the endpoint being explicitly approved; it generates network traffic and may be logged. Replace the URL with a known safe endpoint; do not include credentials. Expected: name resolution and an HTTP response appropriate to that endpoint. A timeout, refusal, resolution error and HTTP error are different evidence. Confirm the host service's actual bind address and whether it is reachable on the mapped host address; a service bound only to host loopback is not necessarily reachable through a host-gateway address. In a Podman machine, this checks the container-to-Linux-server path, not workstation-to-container access.

### Representative mode-selection runs

These are **state-changing test examples**, not diagnostics. Each creates a container and starts image code. `--rm` removes the container and associated anonymous volumes when it exits; it does not undo external effects, remove the image, or guarantee cleanup of every resource. Use only after approval in an isolated test context, with an approved local image already present that contains `/bin/echo`; confirm each test name is unused and check the installed `podman run --help`. `--pull=never` avoids an image pull. These verify only that the requested mode can start a simple process—not DNS, port forwarding, reachability or application health.

**Rootless slirp4netns:**

```bash
podman run --rm --pull=never --name '<unique-slirp-test-name>' \
  --network=slirp4netns --entrypoint /bin/echo \
  '<approved-local-image-with-echo>' 'slirp4netns mode test'
```

**Rootless pasta:**

```bash
podman run --rm --pull=never --name '<unique-pasta-test-name>' \
  --network=pasta --entrypoint /bin/echo \
  '<approved-local-image-with-echo>' 'pasta mode test'
```

Expected for each: the corresponding text is printed and the container exits. If a command fails or is interrupted, inspect `podman ps --all` and the exact test name/ID in the same context before cleanup; retain only approved evidence, confirm the exact test ID, then follow the existing [test-container cleanup procedure](#verification-and-cleanup-of-test-containers). Do not retry with another mode or elevated privileges without diagnosis and approval.

### Published-port test (approval required)

For an approved test service on `slirp4netns`, `pasta`, or an existing bridge network, use the following **state-changing** pattern. The image must start a reviewed service listening on the specified container port. Choose a free, approved host port and unique test name, confirm the local image is already present, and review its behavior. Binding to `127.0.0.1` limits the requested host bind to the Podman server's loopback; it does not bind to a remote client's workstation.

```bash
podman run --detach --name '<unique-network-test-name>' --pull=never \
  --network '<slirp4netns-pasta-or-existing-bridge-network>' \
  --publish '127.0.0.1:<host-port>:<container-port>/tcp' \
  '<approved-local-service-image>'
```

This starts image code, may expose a service to local clients on the server, and may make outbound connections or change data. Verify the exact test container, configured mapping and startup logs:

```bash
podman ps --all
podman port '<unique-network-test-name>'
podman logs --tail 100 --timestamps '<unique-network-test-name>'
```

Expected: container state, an actual binding for the requested protocol/port, and available startup logs. If it exits, the mapping is absent, or the service is not listening as expected, inspect before changing anything. Confirm listener and approved connectivity separately. Do not bind `0.0.0.0` or all interfaces without explicit exposure approval. Stop and remove only the confirmed test container via the existing cleanup procedure; capture approved evidence first. Removal loses the container writable layer but does not reverse external effects or justify deleting a named/shared volume.

For `--network=host`, do not use `--publish` to imply isolation: the process shares the server's network namespace, and its listener/port conflict must be checked on that server. Podman 5.4.1 documents host networking as insecure; do not select it for untrusted code.

### Troubleshooting by symptom

- **Unexpected or unknown mode:** inspect the container and pod/infra container; check `host.security.rootless`, versions and effective configuration with the server owner. Podman 5.4.1's default is pasta, but `default_rootless_network_cmd`, explicit options and release changes can select differently.
- **Helper missing or startup failure:** record the exact error and `podman info` helper executable/package/version from the actual server. For pasta, compare host routes and interface selection; the 5.4.1 network reference describes failure when multiple routed interfaces exist but no default route identifies one. For slirp, verify its actual server-side helper release and effective network options. Do not install packages, edit configuration, alter routes, or switch privilege mode during diagnosis.
- **Address/route/DNS differs:** use the container's actual `ip` and resolver output and compare with host routing and network configuration. Names can resolve through hosts/NSS rather than DNS. Do not infer fixed addresses from helper defaults, and do not assume a copied pasta address indicates direct namespace identity.
- **Published service unreachable:** establish, in order, actual mode and pod membership, published protocol/bind from `podman port`, the application listener and bind address, safe local-server result, then approved remote route/firewall/VM hops. `--expose` is not publishing; mapping is not listener health.
- **Host service unreachable from container:** resolve `host.containers.internal`, confirm the host-side service is bound to an address reachable through the configured host mapping, then test an approved endpoint. Podman 5.3's pasta mapping differs from earlier releases; do not hard-code its implementation address. For slirp, loopback access depends on the effective Podman/helper options.
- **Unexpected client address in application logs:** check the exact Podman version, mode and slirp port handler. In the 5.4.1 documentation, pasta forwarding and slirp4netns port handler preserve source IP; slirp's rootlesskit handler rewrites it. Verify at the destination and account for proxies/NAT/VMs before changing handler.
- **Exposure or port collision:** inspect exact host bind address, server-side listener, protocol, rootless/rootful context, and whether the container shares host or pod networking. Do not publish on all interfaces unless approved.
- **Backend/network overlap:** inspect `podman info` and any identified managed network; compare its subnet with authorized host, VPN and remote routes. Netavark/CNI is not the pasta/slirp selection. Do not change backend, prune, reconnect or reload networks as a diagnostic.

Documentation sources: official Podman 5.4.1 [`podman run`](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html), [`podman network`](https://docs.podman.io/en/v5.4.1/markdown/podman-network.1.html), [`podman info`](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html), [`podman version`](https://docs.podman.io/en/v5.4.1/markdown/podman-version.1.html), [`podman container inspect`](https://docs.podman.io/en/v5.4.1/markdown/podman-container-inspect.1.html), [`podman port`](https://docs.podman.io/en/v5.4.1/markdown/podman-port.1.html), and the [5.4.1 rootless tutorial](https://github.com/containers/podman/blob/v5.4.1/docs/tutorials/rootless_tutorial.md), consulted 2026-12-11. Helper sources: upstream [`slirp4netns` v1.3.2 manual](https://github.com/rootless-containers/slirp4netns/blob/v1.3.2/slirp4netns.1.md) and [README](https://github.com/rootless-containers/slirp4netns/blob/v1.3.2/README.md); upstream [`passt`/`pasta` overview](https://passt.top/passt/about/) and [manual](https://passt.top/builds/latest/web/passt.1.html), live upstream pages consulted 2026-12-11, **not pinned to a helper release**. Podman/helper compatibility with the unknown deployment remains unverified; compare the deployed server's reported helper version with its distribution package documentation and these sources.

## Container Networking: Attachments And Pods

Find networks and compare their configuration with the affected container:

```bash
podman network ls
podman network inspect '<network-name-or-id>'
podman ps --all --filter 'network=<network-name-or-id>'
podman container inspect '<container-id-or-name>'
```

Expected: network names and drivers; inspect JSON includes subnet, gateway, DNS-enabled and internal settings where applicable. Container inspect shows `HostConfig` and `NetworkSettings`; compare network mode, attachments, addresses, aliases and port bindings as available in that version. The filtered list identifies visible matching containers, not necessarily every workload on the host. A stopped container or host, none, container-shared, pasta or slirp4netns mode may not have a conventional named bridge attachment or address; an empty field alone is not proof of failure. Subnets can overlap host, VPN, or remote routes: compare with the authorized host's routing information below.

For a pod, inspect its membership and shared namespaces rather than assuming each member has its own network:

```bash
podman ps --all --pod
podman pod ps
podman pod inspect '<pod-id-or-name>'
```

Expected: pod membership and state; inspect shows shared namespaces and, when present, the infra container ID. If `net` is shared, check pod/infra networking and port configuration as well as the application container. Sources: [network list](https://docs.podman.io/en/v5.4.1/markdown/podman-network-ls.1.html), [network inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-network-inspect.1.html), [container list](https://docs.podman.io/en/v5.4.1/markdown/podman-ps.1.html), [container inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-container-inspect.1.html), and [pod inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-pod-inspect.1.html).

## Container Networking: Published Ports And Listeners

Check the actual mapping and protocol, substituting a real private port number:

```bash
podman port '<container-id-or-name>'
podman port '<container-id-or-name>' '<container-port>/tcp'
```

Expected: published container port/protocol and host address/port, or the matching public binding. An exposed port is not necessarily published. A loopback-only host binding is not a remote-client binding; `0.0.0.0` is an IPv4 wildcard, not an address to connect to. For a shared pod, check the infra container identified by pod inspect if the application container does not show the mapping. A mapping does not prove a listener or firewall reachability. See [podman port](https://docs.podman.io/en/v5.4.1/markdown/podman-port.1.html).

With permission, and only if `ss` exists in the running container, inspect TCP listeners:

```bash
podman exec '<container-id-or-name>' ss -lnt
```

Expected: compare the application port and bind address with the mapping. A listener restricted to container loopback may not accept traffic arriving via its container interface. This is a TCP check, not a UDP or application health test. `podman exec` starts a process in the running container; a missing utility is not a network failure. See [exec](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html) and [ss](https://man7.org/linux/man-pages/man8/ss.8.html).

## Container Networking: DNS, Routes, And Reachability

The following checks require authorization. `exec` starts processes; name lookups and HTTP requests generate traffic and may be logged or affect a service. Use only approved targets and a known safe, non-mutating HTTP endpoint; never put credentials in the URL. The examples require the named utilities inside the running container or on the stated host. They do not install tools or change configuration.

Check resolver configuration and name resolution from the affected container:

```bash
podman exec '<container-id-or-name>' cat /etc/resolv.conf
podman exec '<container-id-or-name>' getent hosts '<approved-hostname>'
```

Expected: resolver configuration and, for a successful lookup, address records. `getent` uses the image's name-service configuration and may resolve via hosts files or other sources, not just DNS. Check both peer container name and approved external name separately; resolution alone does not establish connectivity. For bridge networks, compare `dns_enabled` and attachment/alias details. The 5.4.1 [network-create reference](https://docs.podman.io/en/v5.4.1/markdown/podman-network-create.1.html) documents bridge DNS and internal-network restrictions; an internal network may intentionally lack external access. See also [run](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html), [exec](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html), and [getent](https://man7.org/linux/man-pages/man1/getent.1.html).

Inspect addresses and routes in the container; separately run the last two commands on the **Linux Podman server or VM**, not merely the remote client workstation:

```bash
podman exec '<container-id-or-name>' ip addr
podman exec '<container-id-or-name>' ip route
ip addr
ip route
```

Expected: compare interface addresses, IPv4 routes, and default route with the network inspection and the intended destination. These commands do not show IPv6 routes; use `ip -6 route` in the relevant namespace if IPv6 is involved. Internal networks or shared/host networking can legitimately differ from a bridge. A route entry is not proof that firewall policy or the destination allows traffic. See [ip](https://man7.org/linux/man-pages/man8/ip.8.html).

For rootless **Netavark bridge** networking only, an authorized local shell on the Linux server under the container-owning account can inspect the rootless network namespace:

```bash
podman unshare --rootless-netns ip addr
podman unshare --rootless-netns ip route
```

Expected: interfaces and IPv4 routes in the rootless network namespace, not necessarily the individual container namespace. In this setup a bridge container IP is not normally reachable directly from the host network namespace. The option is not a general pasta/slirp diagnostic, and `podman unshare` is unavailable through the remote client. See [unshare](https://docs.podman.io/en/v5.4.1/markdown/podman-unshare.1.html).

For an approved HTTP service, compare a request from the container with one from the relevant client or Linux server, using the appropriate reachable URL for each:

```bash
podman exec '<container-id-or-name>' curl --connect-timeout 5 --max-time 10 --head '<approved-container-reachable-http-url>'
curl --connect-timeout 5 --max-time 10 --head '<approved-published-http-url>'
```

Expected: HTTP response headers and a status appropriate for the endpoint; a response, including an error status, proves only that an HTTP responder was reached. HEAD may be unsupported, and a zero curl exit status alone is not application health. A name-resolution error, connection refusal, timeout, TLS error, and HTTP error point to different layers; compare address family, DNS, listener, published binding, routes, firewall policy, proxy settings, TLS name and the application's logs. HTTPS certificate verification remains enabled. See [curl options](https://curl.se/docs/manpage.html) and [exec](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html).

## Container Networking: Common Interpretation Traps

- **Works locally, not remotely:** verify the published address and protocol, then check the application listener and authorized firewall/routing policy between client and server. A Windows client, Podman machine VM, and Linux server can be different network hops; a VM's published port is not automatically proof of workstation or remote reachability.
- **Rootless differs from rootful:** check the account and actual network mode. In 5.4.1, pasta and slirp4netns are selectable and have different behavior; pasta may fail to select an interface on hosts with multiple routes and no default route. Do not assume a container's loopback is the host's loopback. Rootless macvlan/ipvlan lack access to host interfaces, and those drivers do not support port forwarding in the [5.4.1 network-create documentation](https://docs.podman.io/en/v5.4.1/markdown/podman-network-create.1.html).
- **Name works but service fails:** compare the resolved address to the expected peer and check port, listener, routes, and policy. **IP works but name fails:** inspect resolver and network DNS settings and the peer's network/alias; verify the image's name-service configuration. Neither observation alone identifies the root cause.
- **Connectivity lost after firewall changes:** the [5.4.1 network-reload reference](https://docs.podman.io/en/v5.4.1/markdown/podman-network-reload.1.html) describes restoring rootful connectivity when firewall rules were removed. Confirm the incident and involve the network owner; reload changes network configuration and can disrupt traffic. This read-only note deliberately omits recovery commands; use an approved, version-matched change and rollback plan rather than pruning, reconnecting, or reloading blindly.

## Rootless Diagnostics: Scope And Identity

The following rootless checks use the official **Podman 5.4.1** [manual](https://docs.podman.io/en/v5.4.1/markdown/podman.1.html), [rootless tutorial](https://github.com/containers/podman/blob/v5.4.1/docs/tutorials/rootless_tutorial.md), and [troubleshooting guide](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md), consulted 2026-12-11. This is a documentation baseline, not an installed-version claim. The deployment's OS, Podman client/server versions, kernel, configuration, and local or remote model are unknown; compatibility and actual behavior are **unverified**. Check installed-version help and documentation before use.

Examples use Bash. Unless marked as client commands, run them in an authorized **local Linux shell on the actual Podman server or VM**, as the non-root account that owns the workload, with its normal login environment. Host utilities and access are distribution-dependent. Do not use `sudo podman` as a substitute: it selects a different rootful context and store. On Windows or macOS, the client may target a VM or another server; host commands on the workstation do not inspect that server. A remote API connection may use a different service account from an interactive login: confirm the server-side identity with its administrator. The existing connection, `podman version`, and `podman info` checks above help identify the target.

Outputs may reveal usernames, subordinate ranges, hostnames, paths, network topology, mount labels, application configuration and credentials. Inspect, logs, connection URIs and environment values are particularly sensitive. Restrict collection and redact before sharing; do not print authentication files or secrets. These checks do not deliberately change configuration or workloads, but Podman may initialize runtime state; `podman unshare` creates a namespace/process and may start rootless pause infrastructure, and `exec` starts a process in a container. Do not run even these diagnostics without authorization.

On the Linux server, verify the shell identity and runtime environment, then inspect the Podman context:

```bash
id
printf 'HOME=%s\nXDG_RUNTIME_DIR=%s\n' "$HOME" "${XDG_RUNTIME_DIR:-<unset>}"
podman version
podman info
podman ps --all
```

Expected: `id` shows the intended nonzero UID, primary and supplementary groups; `podman info` reports `host.security.rootless: true` for that service context, plus host, ID mappings, cgroups and store details. An unset runtime directory, wrong home or session, inaccessible runtime directory, or rootful context can explain unexpected results; do not invent replacement environment values. `ps` only shows containers visible to that context. If Podman cannot initialize, preserve the error and use the host checks below. See [info](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html) and [container listing](https://docs.podman.io/en/v5.4.1/markdown/podman-ps.1.html).

## Rootless Diagnostics: Prerequisites And Subordinate IDs

This subsection uses official **Podman 5.4.1** documentation and the upstream **shadow-utils 4.19.0** manual pages consulted 2026-12-11, plus the linked live Linux man-pages `user_namespaces(7)` reference (not a claim about the deployed kernel build). This is a documentation baseline, not a deployed-version claim. The installed Podman, shadow-utils, kernel, NSS provider, and deployment model are unknown; compatibility and actual behavior are **unverified**. Examples are read-only Bash/Linux checks. Run Podman queries in the existing authorized rootless account/context. Host commands, `/etc` files, helper executables, and host paths must be checked on the actual Linux Podman server (or Podman machine), not assumed to be on a Windows/macOS client. `podman unshare` is local-only and is unavailable through the remote client. Do not switch account, host, or rootless/rootful context to compare results without authorization.

Subordinate UID and GID ranges are separate delegations used by rootless user namespaces. The invoking host UID and primary GID are commonly mapped to container ID 0; delegated ranges provide additional mapped IDs. A line in a local file has the form `login-or-UID:start:count`; multiple ranges can be assigned. The required size depends on the IDs the workload needs, so do not treat a familiar example range or fixed count as a universal requirement. Namespace root is not host root. Podman's 5.4.1 [rootless tutorial](https://github.com/containers/podman/blob/v5.4.1/docs/tutorials/rootless_tutorial.md), [troubleshooting guide](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md), and [`podman unshare`](https://docs.podman.io/en/v5.4.1/markdown/podman-unshare.1.html) describe the rootless mapping model.

### Confirm the execution identity and active Podman provider

As the account that owns the affected rootless workload, first record the identity and engine context:

```bash
id
podman version
podman info
podman ps --all
```

Expected: `id` shows the current numeric UID, primary GID, and supplementary groups; `podman version` identifies client/server versions when available; `podman info` describes the active engine, including `host.security.rootless` and `host.idMappings` where exposed; and `ps` lists only containers visible in this context. Check the user, host/remote service, and rootless status before interpreting an empty inventory. Podman info output and container listings can expose paths or operational details. See [Podman 5.4.1 info](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html), [version](https://docs.podman.io/en/v5.4.1/markdown/podman-version.1.html), and [ps](https://docs.podman.io/en/v5.4.1/markdown/podman-ps.1.html).

On the actual Linux host, the subordinate-ID source is not necessarily the local files. The shadow-utils 4.19.0 [`subuid(5)`](https://man7.org/linux/man-pages/man5/subuid.5.html) and [`subgid(5)`](https://man7.org/linux/man-pages/man5/subgid.5.html) manuals document the `subid` entry in `/etc/nsswitch.conf`: `files` selects `/etc/subuid` and `/etc/subgid`; another configured source can use a `libsubid_<name>.so` plugin. In that documented shadow-utils version, a missing or unavailable provider can fall back to files. Distribution packaging, older shadow-utils, and Podman/helper integration may differ; inspect the installed provider and consult its administrator rather than presuming fallback or that the local file is authoritative. Check the setting and effective shadow-utils lookups, if available:

```bash
grep -E '^[[:space:]]*subid[[:space:]]*:' /etc/nsswitch.conf
command -v getsubids
if command -v getsubids >/dev/null 2>&1; then
  getsubids "$(id -un)"
  getsubids -g "$(id -un)"
else
  printf '%s\n' 'getsubids unavailable; ask the Linux host administrator to verify the configured provider'
fi
```

Expected: the NSS line identifies the configured source (no matching line is not by itself proof of the effective provider); if installed and supported by the local shadow-utils, `getsubids USER` lists subordinate UID ranges and `getsubids -g USER` lists GID ranges. Output includes a row index, account, range start, and count. `getsubids` may be absent on older distributions; do not install it or assume its interpretation matches Podman's active helper without verifying. The exact syntax is documented in upstream shadow-utils 4.19.0 [`getsubids(1)`](https://man7.org/linux/man-pages/man1/getsubids.1.html); provider configuration is described in [`nsswitch.conf(5)`](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html).

Where local files are configured as the source, or to inspect them as one evidence source, read matching entries for the current host identity:

```bash
id -un
id -u
awk -F: -v name="$(id -un)" -v uid="$(id -u)" \
  '$1 == name || $1 == uid {print FILENAME ":" $0}' \
  /etc/subuid /etc/subgid
```

Expected: matching entries from readable local files in `name-or-UID:start:count` form, separately for UID and GID. No output, an unreadable/missing file, or disagreement with `getsubids` warrants checking the provider, account spelling/numeric identity, permissions, and installed shadow-utils behavior with the Linux host administrator. Do not conclude that no delegation exists solely from an empty local-file query. The command displays only matching rows, but those rows and account identifiers are still infrastructure-sensitive; restrict and redact support output.

### Check mapping helpers and namespace support

Run on the actual Linux server as the affected account (or have its administrator check packaging and security policy):

```bash
command -v newuidmap
command -v newgidmap
cat /proc/sys/user/max_user_namespaces
```

Expected: paths for the mapping helpers and a readable kernel namespace limit where the proc interface exists. A missing command can mean the helper is absent or not on this shell's `PATH`; a proc file may be absent or unreadable on some systems. Presence alone does not verify helper ownership/privilege, packaging, provider access, sufficient namespace capacity, or that unprivileged user namespaces are permitted. Ask the administrator to verify helper metadata and the distribution's supported configuration; helpers may be packaged or secured differently. Do not infer a required setuid mode from a generic example, install/replace helpers, or change kernel/sysctl/security settings during diagnosis. See Podman's [5.4.1 troubleshooting guide](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md), upstream shadow-utils [`newuidmap(1)`](https://man7.org/linux/man-pages/man1/newuidmap.1.html) and [`newgidmap(1)`](https://man7.org/linux/man-pages/man1/newgidmap.1.html), and Linux [`user_namespaces(7)`](https://man7.org/linux/man-pages/man7/user_namespaces.7.html).

### Compare effective Podman and kernel mappings

In the authorized local rootless context, compare Podman's engine mapping report with a fresh unshare namespace:

```bash
podman info
podman unshare id
podman unshare cat /proc/self/uid_map /proc/self/gid_map
```

Expected: info exposes the engine's UID/GID mapping when supported; `podman unshare id` normally shows UID 0 and GID 0 within that Podman user namespace; the proc files show effective map rows. Each row is `inside-ID parent-namespace-ID count`, representing a contiguous range. For example, `1 100000 65536` means inside IDs 1 through 65536 map to parent-namespace IDs 100000 through 165535; this is illustrative only, not a recommended or observed allocation. Compare UID and GID separately with `id`, the effective delegation lookup, and the error's requested IDs. The second column is relative to the reader/parent namespace: nested user namespaces mean it must not automatically be called a host ID. `podman unshare` can initialize runtime state; it does not edit the mappings, but use the approved account and context. See [`podman unshare`](https://docs.podman.io/en/v5.4.1/markdown/podman-unshare.1.html) and Linux [`user_namespaces(7)`](https://man7.org/linux/man-pages/man7/user_namespaces.7.html).

For an identified **running** container, inspect its effective configuration/state, then optionally inspect the maps of a newly exec'd process if `cat` exists in the image:

```bash
podman container inspect '<container-id-or-name>'
podman exec '<container-id-or-name>' cat /proc/self/uid_map /proc/self/gid_map
```

Expected: inspect returns JSON with available container state, configured user, namespace mode, and mount information; field names and mapping detail vary by version. The exec prints the maps visible to that process. This starts a diagnostic process and is not suitable for a stopped container; apply the existing [exec safety prerequisites](#exec-scope-and-prerequisites). `keep-id`, explicit user namespace options, pods, nested namespaces, or a container configured with a different namespace can mean the container maps differ from the generic `podman unshare` map. Kernel map columns depend on which namespace reads them. Inspect output may contain environment values, mounts, paths, and other sensitive configuration. See [container inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-container-inspect.1.html) and [exec](https://docs.podman.io/en/v5.4.1/markdown/podman-exec.1.html).

### Check host files and mapped ownership

Use the **server-side source path from inspect**, not a client workstation path. On the actual Linux server, check only the approved affected file or directory; numeric IDs avoid misleading name resolution:

```bash
stat -c 'uid=%u gid=%g mode=%a path=%n' -- '<server-side-path>'
namei -l -- '<server-side-path>'
```

Expected: numeric file UID/GID and mode, plus permissions on path components. The commands do not change ownership. `namei` may be unavailable; an error or top-level directory mode alone does not establish access to descendants. Paths and file metadata can be sensitive. Compare the host numeric owner/group with the effective namespace rows and the actual container process identity; also consider supplementary groups, ACLs, mount read-only status, path traversal, and SELinux/AppArmor policy. Use the existing [bind-mount permission checks](#rootless-diagnostics-bind-mounts-and-permissions) for ACLs and labels.

For a map row `inside-start parent-start count`, an inside ID maps to `parent-start + (inside-ID - inside-start)` when it falls within that row's range. Conversely, a host/parent ID maps only if it falls in a mapped parent range. Apply that arithmetic separately to UID and GID and only at the correct parent namespace level. An unmapped file owner may appear as an overflow/anonymous identity or fail ownership-related operations; do not assume one display symptom proves a specific cause. If useful and permitted for an accessible path, `podman unshare stat -c 'uid=%u gid=%g mode=%a path=%n' -- '<server-side-path>'` reports metadata as seen inside that Podman user namespace; it is not a universal host-to-container translation for nested mappings or remote paths.

### Diagnose insufficient ranges, overlap, and stale mappings

When startup/extraction reports `newuidmap`/`newgidmap` failures, `invalid argument`, unmapped IDs, or `lchown`/ownership errors, preserve the exact redacted error and compare, in order: (1) the actual host user and Podman server context; (2) effective UID and GID delegations through the configured provider; (3) helper presence and host policy; (4) `podman info` and `podman unshare` map rows; (5) the affected container's inspect data and (if safely available) its process map; and (6) numeric ownership of the exact server-side files. Check requested IDs against each map's boundaries and count; a range can be too short for an image/container's UID/GID requirements, and UID success does not imply GID success. Errors can also arise from disallowed user namespaces, stale namespace state, storage/filesystem/security policy, or an incorrect remote context. Do not diagnose from a generic error string alone.

An administrator must check the **complete effective allocation inventory**, including the configured NSS provider and active users/identities, before judging uniqueness. Compare UID allocations with UID allocations and GID with GID; range endpoints are `start` through `start + count - 1`. The per-user commands above cannot establish global non-overlap. Overlapping delegated ranges can cause different users/namespaces to map to the same underlying host IDs, enabling unintended access or ownership confusion and risking data corruption. Do not fix a collision by assigning an arbitrary range or by copying another account's allocation.

Existing namespaces and storage make allocation changes a migration, not a live diagnostic. Podman's 5.4.1 [`system migrate`](https://docs.podman.io/en/v5.4.1/markdown/podman-system-migrate.1.html) documentation states that rootless pause state can retain old mappings; applying changed mappings requires stopping all running containers for that user and stopping its pause process. That operation disrupts every such running container and is **not** a read-only refresh. Existing files in graphroot, volumes, bind mounts, and shared storage retain numeric ownership; changing mappings can make data appear owned by different IDs or inaccessible, and blind recursive `chown` can damage other users' data. Do not edit `/etc/subuid` or `/etc/subgid`, kill the pause process, run migration, chown, relabel, or recreate workloads as a support test. Escalate for an approved version-matched maintenance/migration plan: inventory dependencies and running workloads, back up relevant data and prior allocation/ownership records, validate globally unique allocations, schedule downtime, agree on verification and service restoration, and define recovery to the recorded prior configuration. Rollback may itself require remapping/restoring ownership and must be designed by the storage and service owners; reverting file entries alone does not undo changed ownership or effects.

## Rootless Diagnostics: Bind Mounts And Permissions

First use container inspect above to identify the **actual server-side** mount source, destination, read/write mode, configured user, user namespace, group settings, process and mount labels. For a named volume, inspect its driver and mountpoint from the authorized Podman client:

```bash
podman volume inspect '<volume-name>'
```

Expected: volume configuration and, where applicable, a server-side mountpoint; a remote or plugin-backed volume may not behave like a local bind mount. Output and paths are sensitive. See [volume inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-volume-inspect.1.html).

On the Linux server as the owning user, substitute an approved existing host source path; do not inspect unrelated files:

```bash
ls -ldn -- '<host-source-path>'
namei -l -- '<host-source-path>'
getfacl -p -- '<host-source-path>'
ls -Zd -- '<host-source-path>'
```

Expected: numeric owner/group and mode, path-component traversal permissions, ACL if supported, and SELinux label on systems with SELinux-capable tools. Utilities, access and filesystem ACL support vary; errors or an absent label are not themselves a diagnosis. Compare mapped IDs, supplementary groups, read-only mount flags, directory search permission, ACLs and applicable SELinux/AppArmor policy. The directory's mode alone cannot prove access to all descendants; the current exec identity may differ from the application's. Group-only access may behave differently inside rootless containers. See [5.4.1 troubleshooting: volume permissions](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md) and [run](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html).

If labels or ownership appear wrong, involve the filesystem and security owners. Do not recursively `chown`, relabel with `:z`/`:Z`, disable SELinux, add privileges, or recreate the container merely to test: those actions can affect shared data and other services. An approved correction requires an impact assessment, prior ownership/label records, verification, and a tested rollback.

## Rootless Diagnostics: Storage And Session

From the authorized Podman context, review store paths, backing filesystem and usage:

```bash
podman info
podman system df
```

Expected: `store` reports graph driver, graph root, run root, backing filesystem and available graph status fields; `system df` summarizes visible Podman image, container and volume usage. It is not a substitute for filesystem free space or quotas. Fields and remote support vary by version; confirm local help. See [info](https://docs.podman.io/en/v5.4.1/markdown/podman-info.1.html) and [system df](https://docs.podman.io/en/v5.4.1/markdown/podman-system-df.1.html).

On the Linux server as the owner, replace each placeholder with an existing path from `podman info`; inspect both graph root and run root separately, and the reported image temporary directory if pulls fail:

```bash
findmnt -T '<reported-existing-server-path>'
df -h '<reported-existing-server-path>'
df -i '<reported-existing-server-path>'
ls -ldn -- '<reported-existing-server-path>'
command -v fuse-overlayfs
```

Expected: filesystem type and mount options, free blocks and inodes, numeric ownership/mode, and a helper path if `fuse-overlayfs` is on this shell's PATH. A missing PATH entry does not prove that Podman cannot find a configured helper, and a found helper does not prove it is in use. Compare `noexec`/`nodev`, available space and inode exhaustion with the symptom; check quotas with the storage administrator. The 5.4.1 [rootless limitations](https://github.com/containers/podman/blob/v5.4.1/rootless.md) document problems with NFS/parallel filesystems and `noexec`/`nodev`, plus kernel/version dependencies for native overlay and `fuse-overlayfs`. Driver, helper availability and backing filesystem must be checked together; do not switch drivers, relocate storage, prune data or reset Podman during diagnosis. Custom storage paths and labels require a separate migration and rollback plan.

If containers disappear or stop after logout, on a systemd/logind Linux server, check the owner's session and linger state:

```bash
loginctl show-user "$(id -un)" --property=Name --property=State --property=Linger
```

Expected: available user properties including linger status; a missing logind service, unavailable property, or permission error makes the check inconclusive. Correlate with service-manager configuration and logs; linger alone does not prove a specific exit cause. Enabling linger changes host behavior and is outside this read-only note. See the [Podman 5.4.1 troubleshooting guide](https://github.com/containers/podman/blob/v5.4.1/troubleshooting.md) and [loginctl](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html).

## Rootless Diagnostics: Network And Resource Clues

Use the existing networking sections for mode, backend, published ports, listeners, DNS and routes. On the Linux server, read the current port threshold and ping group range without changing them:

```bash
cat /proc/sys/net/ipv4/ip_unprivileged_port_start
cat /proc/sys/net/ipv4/ping_group_range
```

Expected: the effective unprivileged port threshold and permitted ping group range in the shell's network namespace. A low published host port may fail for an unprivileged user; compare the port with the actual threshold and applicable privileges. Ping failure can reflect group policy, ICMP filtering or routing, not necessarily application connectivity. Host and container network namespaces may have different settings. The [5.4.1 rootless limitations](https://github.com/containers/podman/blob/v5.4.1/rootless.md) and [tutorial](https://github.com/containers/podman/blob/v5.4.1/docs/tutorials/rootless_tutorial.md) describe these constraints. Do not change sysctls or firewall rules as a test.

For resource-limit failures, inspect `cgroupVersion`, `cgroupManager`, and available controllers in `podman info`; rootless cgroup v1 and delegated v2 capabilities differ. Missing controllers or a permission error warrants service-manager/host administrator review, not a blanket privilege increase. The [5.4.1 manual](https://docs.podman.io/en/v5.4.1/markdown/podman.1.html) documents rootless cgroup-manager restrictions. For pasta versus slirp4netns, use the actual mode and helper information rather than assuming a default; behavior changes between releases, including 5.3 networking changes noted in the [5.4.1 tutorial](https://github.com/containers/podman/blob/v5.4.1/docs/tutorials/rootless_tutorial.md).

## Verification Limits

The following limits apply to the original diagnostic sections; the separately marked run examples above include test-container creation and cleanup.

Commands were checked against the linked documentation editions, not executed. Client/server compatibility, permissions, container storage, logging driver, network backend, installed utilities, and deployment-specific behavior remain unverified. No start, restart, cleanup, network reconfiguration, or healthcheck execution is included.

## Images: Scope And Read-Only Inventory

The image and build sections use official **Podman 5.4.1** documentation, consulted 2026-12-11. This is a documentation baseline, not the deployed version. The platform, client/server versions, registry policy and local versus remote model are unknown; compatibility and actual behavior are **unverified**. Check `podman version`, the relevant `--help`, and documentation matching both client and server. Examples use Bash on the authorized Podman client; PowerShell and CMD require different quoting. A remote client operates on the connected Linux service's image store, not necessarily the workstation's. Identify the connection and account using the existing checks. Rootful and each rootless user's stores are separate; do not switch to `sudo` to make an image appear.

Read-only Podman queries can initialize runtime state. Image metadata, build history, paths, labels, environment values and registry names can be sensitive; restrict and redact output. Run only authorized checks:

```bash
podman images --all --digests --no-trunc
podman images --filter 'reference=<registry>/<namespace>/<image>:<tag>'
podman system df
```

Expected: visible images, names, IDs and available digests; `--all` includes intermediate layers. The filter narrows the local list. `system df` summarizes visible Podman storage, not filesystem free space or quotas. A `<none>` name is not authorization to delete an image: layers, containers, other tools or recovery workflows may depend on it. Check the existing rootless storage diagnostics and consult the storage owner before cleanup. See [images](https://docs.podman.io/en/v5.4.1/markdown/podman-images.1.html) and [system df](https://docs.podman.io/en/v5.4.1/markdown/podman-system-df.1.html).

Check one exact local reference without pulling it. Capture the Bash status immediately; use a session or script that handles nonzero status rather than exiting early under `set -e`:

```bash
podman image exists '<registry>/<namespace>/<image>:<tag>'
status=$?
printf 'image exists status: %s\n' "$status"
```

Expected: `0` means present in this store, `1` absent, `125` a storage access problem. Other failures require investigation. Absence does not prove registry absence or absence in another user's store. See [image exists](https://docs.podman.io/en/v5.4.1/markdown/podman-image-exists.1.html).

## Images: Inspect Metadata And History

Use an exact visible name or ID, then compare the container's actual image with its intended release:

```bash
podman image inspect '<image-id-or-full-reference>'
podman image inspect --format 'id={{.Id}} os={{.Os}} arch={{.Architecture}} tags={{.RepoTags}} digests={{.RepoDigests}}' '<image-id-or-full-reference>'
podman history --no-trunc '<image-id-or-full-reference>'
podman container inspect '<container-id-or-name>'
```

Expected: image inspect returns JSON, including configuration, architecture, OS, tags, repository digests, layers and available default user/health metadata; the formatted line shows selected fields. History shows available layer creation commands, sizes and timestamps, not necessarily a complete original Dockerfile; `<missing>` layer IDs can occur. Container inspect shows the container's own image and configuration; compare actual IDs rather than assuming a mutable tag still refers to the same image. Image configuration is a default and can be overridden at container creation. A local image ID, a registry manifest digest, and a multi-platform index digest are different identifiers; do not assume they are interchangeable. An absent repository digest is not by itself corruption. These checks do not prove provenance, vulnerability status or application health. History and inspect can expose secrets inadvertently embedded at build time. Sources: [image inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-image-inspect.1.html), [history](https://docs.podman.io/en/v5.4.1/markdown/podman-history.1.html), and [container inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-container-inspect.1.html).

## Images: Registry Authentication And Trust

Before any network operation, obtain approval for the registry, repository, account and destination; check network, TLS trust, registry policy, storage capacity and quotas on the actual execution host. Prefer fully qualified names and explicit tags or approved digests: short names can resolve to an unintended registry, and an omitted tag defaults to `latest`. Registry mirrors and rewriting may affect the actual target. Do not disable TLS verification or bypass signature policy to fix a failure. A digest identifies content but does not independently establish publisher trust; use the organization's image verification policy.

If authentication is needed, use an approved, dedicated credential context. The following **changes credential state** and contacts the registry; it requires an interactive terminal. Enter credentials at prompts, not in command arguments or shell history:

```bash
podman login --tls-verify=true '<registry>'
podman login --get-login '<registry>'
```

Expected: login succeeds and the second command reports a configured username; the latter does not prove current registry access or repository permissions. Login may overwrite credentials for that registry in the selected auth file. Confirm that file and existing users first; do not disrupt shared automation. Podman 5.4.1 documents Linux's default runtime auth file as potentially ephemeral and Windows/macOS's default under the user's configuration directory; `REGISTRY_AUTH_FILE`, `--authfile`, Docker credential fallback and remote configuration can change the effective source. Auth entries may be base64-encoded, **not encrypted**; protect the file, never print or share it, and do not put it in a build context. Determine where credentials are read and stored for the actual client/server setup before use.

Recovery: if this operation created a dedicated login and no other workload needs it, an authorized owner may use `podman logout '<registry>'` in the same context/auth file; this removes cached credentials for that registry and may break other users of that file. Check `--get-login` afterward, accounting for fallback credential stores; revocation, compromise response and restoration of prior credentials require the registry owner. Do not use blanket logout. See [login](https://docs.podman.io/en/v5.4.1/markdown/podman-login.1.html), [logout](https://docs.podman.io/en/v5.4.1/markdown/podman-logout.1.html), and [pull and short names](https://docs.podman.io/en/v5.4.1/markdown/podman-pull.1.html).

## Images: Pull An Approved Image

**State-changing:** pull downloads layers and consumes network, temporary space and image-store capacity; an existing local tag may resolve to different content afterward. It does not update an already-created container. Before proceeding, record the prior local tag and image ID, confirm disk/inodes/quotas and approved source, platform and digest, and ensure the desired trust and authentication policy. Replace the digest placeholder with the complete approved `sha256:...` value:

```bash
podman pull --tls-verify=true '<registry>/<namespace>/<image>@sha256:<approved-digest>'
podman image inspect '<registry>/<namespace>/<image>@sha256:<approved-digest>'
podman images --digests --no-trunc
```

Expected: pull reports an image ID and inspect/list show locally available metadata. Compare the selected OS/architecture and repository digest with the approved artifact; for a multi-platform index, the selected platform manifest digest may differ from the index digest. Check registry records or the approved release metadata rather than comparing unlike identifiers. Pull by digest does not guarantee a corresponding mutable tag is created. If verification fails, stop and investigate; do not deploy it. Retain the prior image/reference for recovery and arrange any tag restoration or targeted removal through an approved plan after checking all dependent containers and shared storage. A failed pull can leave downloaded data; do not prune blindly. See [pull](https://docs.podman.io/en/v5.4.1/markdown/podman-pull.1.html).

## Builds: Context, Files, And Security

Podman 5.4.1 accepts `Containerfile` and `Dockerfile` with the same underlying syntax; that does **not** guarantee every Docker/BuildKit feature or Dockerfile frontend is supported. `podman buildx build` is an alias, not full Buildx feature parity. Files with additional extensions require `-f`; if `-f` specifies a local file and no context is supplied, its parent is the context. Specify both explicitly to avoid ambiguity. See [build](https://docs.podman.io/en/v5.4.1/markdown/podman-build.1.html).

- A **local primary context** is a directory supplied to the client; `COPY` sources refer to that context, not arbitrary paths on the server. In a remote build, treat the context as data sent to the service; builds and image storage are on the connected host. Do not assume a client path is a server bind-mount path. Confirm client/server path handling for the installed versions before use.
- A **URL context** is different from a remote Podman client: 5.4.1 documents HTTP(S) archive, Git repository, or Containerfile URLs. An archive is downloaded and extracted, a Git repository cloned, and a Containerfile URL downloaded to temporary context storage. Confirm fetch location, network access, trust, and remote-client support for the deployed version; do not assume a URL is fetched by the same side in every setup. Use only approved, immutable sources, without credentials or tokens in URLs. A standalone Containerfile URL does not supply an arbitrary local project's files for `COPY`.
- Additional named `--build-context` inputs are a separate feature. The 5.4.1 build reference says a local directory for that option is unavailable to the remote client and notes VM path considerations on Podman machine. Do not conflate this with the primary directory context. Other named-context types and supported features require version-matched checks.
- Put only approved, non-sensitive files in a minimal context. `.containerignore` and `.dockerignore` exclude context entries for `COPY`/`ADD`; if both exist, 5.4.1 uses `.containerignore`. Ignore rules are not a security boundary or a substitute for removing secrets before transfer. Review rules, symlinks, source and dependencies. `ARG`, `ENV`, layers, logs and build history must not contain credentials. The documented build `--secret`/secret mount can reduce persistence, but an untrusted build step can still copy or disclose the secret; use only reviewed instructions, approved secret handling, and version-matched remote support.

Illustrative **file contents**, not commands to run. Prepare them only in an approved, isolated context; substitute a real approved fully qualified base reference and complete digest before use:

`Containerfile` (the same example can be named `Dockerfile`):

```dockerfile
FROM <registry>/<namespace>/<base>@sha256:<approved-digest>
COPY message.txt /message.txt
```

`message.txt`:

```text
Support build example
```

`.containerignore` (illustrative only; keep secrets out of the directory regardless):

```text
.git
.env
```

## Builds: Build And Verify

**State-changing:** only build reviewed, trusted files with authorization. `RUN` instructions in a real build execute code, may contact external services or alter external data, and consume CPU, memory, network and storage. Base images may be pulled; intermediate images and build containers may be created. Check host capacity, context contents, trust, permissions, network policy and target tag first. Choose a new change-specific local tag; record any existing tag/ID and avoid overwriting shared release tags. This illustrative file has no `RUN` but still reads the context and may pull its base.

For a local Bash client, replace the context path with the approved directory containing the three example files:

```bash
podman build --tls-verify=true -f '<context-directory>/Containerfile' -t 'localhost/support-example:<change-id>' '<context-directory>'
podman image inspect 'localhost/support-example:<change-id>'
podman history --no-trunc 'localhost/support-example:<change-id>'
```

Expected: successful build reports an image ID; inspect shows the new tag, architecture and metadata, and history includes available build steps. Inspect is not proof of file content or safety. No container is started by these verification commands. Do not run an untrusted image merely to check it. For a `Dockerfile`, change the `-f` path accordingly. A remote client may transfer the primary context; confirm path, credentials and compatibility first. The default 5.4.1 base pull policy is `missing`, so a cached base can be used; pinning an approved digest reduces mutable-tag ambiguity. `--no-cache` rebuilds steps but is not itself a guarantee of a newly pulled base, and costs additional resources. Rebuild only with approval.

Alternatively, after the same approvals and capacity checks, build from a reviewed, immutable HTTPS archive containing a `Containerfile` at its root:

```bash
podman build --tls-verify=true -t 'localhost/support-archive:<change-id>' 'https://<approved-artifact-host>/<immutable-archive>.tar.gz'
podman image inspect 'localhost/support-archive:<change-id>'
```

Expected: Podman downloads and extracts the archive as the context, then the new local tag is inspectable. This contacts the artifact host as well as any base registry and runs any `RUN` instructions in the archive; `--tls-verify` addresses registry TLS and is not proof of archive provenance. Independently validate the archive's origin and integrity using the organization's approved process, and confirm URL-fetch and remote-client behavior before use. The same failure and rollback precautions apply; no local project files are implicitly added.

If a build fails or verification is wrong, stop; preserve redacted logs and the previous known-good image and tag. Builds may leave intermediate data, and interrupted builds can leave Buildah containers. Inspect, don't delete, external containers:

```bash
podman ps --all --external
```

Expected: visible Podman and external storage containers; an external entry may belong to another tool or active build, not necessarily this incident. Escalate for ownership, dependency checks and an approved targeted cleanup plan. There is no automatic rollback of external effects from `RUN`, or of already pulled images. See [build](https://docs.podman.io/en/v5.4.1/markdown/podman-build.1.html) and [container listing](https://docs.podman.io/en/v5.4.1/markdown/podman-ps.1.html).

## Containerfile Instructions: Scope And Prerequisites

These examples use the official [Podman 5.4.1 build reference](https://docs.podman.io/en/v5.4.1/markdown/podman-build.1.html) and [containers/common 0.62.1 Containerfile reference](https://github.com/containers/common/blob/v0.62.1/docs/Containerfile.5.md), consulted 2026-12-11. Podman's [5.4.1 dependencies](https://github.com/containers/podman/blob/v5.4.1/go.mod) identify Buildah 1.39.2 and containers/common 0.62.1. The [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) is Docker's rolling documentation, not a versioned Podman support guarantee. No deployed version is known; installed client/server compatibility, syntax and runtime behavior are unverified. Check matching documentation and `podman build --help` / `podman run --help`. Docker/BuildKit frontend features are not automatically supported by Podman.

The examples assume a Bash client, a Linux image and an authorized Linux Podman execution host; Windows PowerShell/CMD quoting differs. Identify the remote connection, server account and store as described above. No network, registry access or credentials are assumed. Use a reviewed base already present in that store under the exact approved digest reference; compare its platform and approved provenance. A digest identifies content, not trust. The sample requires `/bin/sh`, `/bin/cat`, `mkdir`, `cp`, `chmod`, shell `printf`, compatible architecture, and permission to build and use UID/GID 10001. The base's build user must be able to create and modify `/work` and `/out`, and the builder must be able to create `/opt/support`; these example paths must not conflict with inherited files or volumes. Validate those properties and inherited image configuration first. If unavailable, choose an approved base or adapt the example; do not install packages as a diagnostic.

Only approved non-sensitive inputs belong in the explicit primary context. A remote client can transfer it to the service; review the context, ignore rules and symlinks before transfer. Do not place credentials in the context, `ARG`, `ENV`, instructions, command lines or logs: values may persist in image configuration, build history, intermediate layers or caches. Deleting a secret in a later layer does not erase the earlier layer. A build secret mount is not a defense against a malicious step that logs, copies or transmits its contents.

## Containerfile Instructions: A Coherent Multi-Stage Example

The following are **illustrative file contents**, not commands. In an isolated approved context, create `Containerfile`, `support-show` and `message.txt`; replace the base placeholder with the same complete, locally available approved fully qualified digest reference in both `FROM` lines. Use a unique local tag later. The script must have LF line endings and be trusted; `chmod` in the build makes its copied version executable.

`Containerfile`:

```dockerfile
FROM <registry>/<namespace>/<base>@sha256:<approved-digest> AS prepare
ARG BUILD_FLAVOR=example
WORKDIR /work
COPY support-show message.txt ./
RUN mkdir -p /out/bin && cp support-show /out/bin/support-show && \
    cp message.txt /out/message.txt && \
    printf '%s\n' "$BUILD_FLAVOR" > /out/build-flavor.txt && \
    chmod 0755 /out /out/bin /out/bin/support-show && \
    chmod 0644 /out/message.txt /out/build-flavor.txt

FROM <registry>/<namespace>/<base>@sha256:<approved-digest> AS runtime
WORKDIR /opt/support
COPY --from=prepare /out/ /opt/support/
ENV PATH="/opt/support/bin:${PATH}"
USER 10001:10001
EXPOSE 8080/tcp
ENTRYPOINT ["/opt/support/bin/support-show"]
CMD ["message.txt"]
```

`support-show`:

```sh
#!/bin/sh
exec /bin/cat "$@"
```

`message.txt`:

```text
Support build example
```

The `prepare` stage makes a small output tree; the final stage copies that tree, not the whole build workspace. `BUILD_FLAVOR` is deliberately non-sensitive. The last stage is the default output. Both stages use the same local base; its existing files and metadata still remain in the final image. Multi-stage builds reduce what is copied from the build stage, but do not erase base-image contents, intermediate images, caches or logs, and do not prove the final image is secret-free.

## Containerfile Instructions: FROM, RUN, WORKDIR, USER, And EXPOSE

- `FROM` starts each stage. A fully qualified digest avoids relying on a mutable tag; the exact reference and chosen platform must be present for the no-pull example below. An `ARG` intended for `FROM` can precede it, but must be declared in a stage to use it there. Stage names can be referenced by `COPY --from=prepare`; the source is relative to that stage's filesystem root, not the client context. A new stage does not implicitly include the previous stage's filesystem.
- `RUN` executes **during build**, not container startup. Here the Linux shell creates and copies files in the build filesystem; its output can be cached. Shell form requires a shell and expands `$BUILD_FLAVOR`; exec form, for example `RUN ["/bin/cat", "/work/message.txt"]`, passes a JSON argument array without shell expansion, pipes or redirection. Build commands can execute arbitrary code, consume resources, access mounts or services and have external effects. Cache hits may skip execution; they are not proof a command was rerun.
- `WORKDIR /opt/support` sets the working directory for subsequent applicable instructions and the default container process; it creates the directory if needed. Relative destination paths and later relative working directories depend on it. Use absolute paths to avoid surprises from a base image. A runtime working-directory override can change where `message.txt` is resolved.
- `USER 10001:10001` selects the default numeric identity for subsequent `RUN` steps and container startup; it does not create an account or change ownership. Ensure those IDs are usable and can traverse/read the copied files, including under rootless mappings. The example writes its files before switching user. Runtime `--user` can override the default. Inspect actual permissions and mappings if access fails; do not escalate merely to make a test pass.
- `EXPOSE 8080/tcp` documents an intended container port; it does not open a listener or publish a host port. This demonstration program is **not a server**, so it listens on no port. A real application must listen and have an approved publication/network policy. See the existing networking sections and [Podman run](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html).

## Containerfile Instructions: COPY Versus ADD

Prefer `COPY` for ordinary local files: sources are relative to the explicit primary context, subject to ignore rules; the destination is inside the image. `COPY support-show message.txt ./` places both files in the current `WORKDIR`. `COPY --from=prepare` instead reads a named stage. Review ownership and modes: `USER` alone does not adjust them; `COPY --chown=<uid>:<gid>` is available in the versioned Containerfile reference when a specific owner is required. Check executable bits, directory traversal and rootless ID mappings.

Use `ADD` only when its extra behavior is intentional. These are **alternative fragments**, not additions to the sample; an approved, reviewed `assets.tar.gz` must exist in the context:

```dockerfile
COPY assets.tar.gz /opt/support/assets.tar.gz
ADD assets.tar.gz /opt/support/assets/
```

`COPY` retains the archive as a file; `ADD` extracts a recognized **local tar archive**, including supported compressed tar formats, into the destination. Confirm the archive format, contents, paths, links, ownership, size and trust before extraction; extraction can overwrite existing files or consume storage. A plain compressed file is not necessarily a tar archive. `ADD` can also fetch a remote URL, which requires separate approval, network access and integrity checks; a remote archive is downloaded rather than automatically extracted. These examples do not use a URL. Docker's `COPY` reference and the containers/common reference differ on remote URL sources; avoid relying on remote `COPY` for portability and verify the installed builder. See the [versioned Containerfile reference](https://github.com/containers/common/blob/v0.62.1/docs/Containerfile.5.md) and Docker's [ADD](https://docs.docker.com/reference/dockerfile/#add) / [COPY](https://docs.docker.com/reference/dockerfile/#copy) descriptions.

## Containerfile Instructions: ENV, PATH, And ARG

`PATH` is an environment variable, **not an instruction**. The sample's `ENV` prepends `/opt/support/bin` to the base image's existing `PATH` and persists the resulting value as an image default. Entries are searched in order when a program performs PATH lookup; a writable or untrusted earlier directory can shadow a trusted executable. The sample's absolute entrypoint avoids relying on that lookup. `ENV` also affects later build steps and can be overridden for a container. Do not blindly replace the base PATH or put secrets in `ENV`; inspect the effective value and access permissions.

`ARG BUILD_FLAVOR=example` is a build-time parameter, overridden below with `--build-arg`. It is not automatically a runtime environment variable, but the sample deliberately writes its value to `build-flavor.txt`. Even without that write, build arguments can leak through commands, history, logs or cache; never pass secrets. Arguments are stage-scoped: redeclare as needed after a new `FROM`, including a global argument you wish to use inside a stage. `ENV` of the same name can take precedence for subsequent instructions and persists; avoid mixing them inadvertently. Inspect metadata and test the resulting file rather than assuming an argument was consumed. Sources: [Containerfile ARG and ENV](https://github.com/containers/common/blob/v0.62.1/docs/Containerfile.5.md), [Podman build arguments](https://docs.podman.io/en/v5.4.1/markdown/podman-build.1.html), and Docker's [environment replacement](https://docs.docker.com/reference/dockerfile/#environment-replacement).

## Containerfile Instructions: ENTRYPOINT Versus CMD

The sample's exec-form `ENTRYPOINT` fixes the default executable and its exec-form `CMD` supplies default arguments. With no arguments the program reads `message.txt`; a command after the image replaces `CMD` and is passed to the entrypoint, so `build-flavor.txt` selects the other file. Podman options must precede the image; words after it are container command/arguments. `--entrypoint` can override the executable. If there is no entrypoint, `CMD` supplies the default command instead. Only the last `CMD` and last `ENTRYPOINT` in a stage take effect; check inherited defaults when changing a base.

Exec form uses a JSON array with double quotes; it does not expand `$PATH`, wildcards, pipes or redirections itself. The sample script explicitly invokes a shell via its shebang, then uses `exec` so `cat` replaces that shell. Shell-form `ENTRYPOINT /opt/support/bin/support-show message.txt` instead invokes `/bin/sh -c`; it requires a shell, has different argument handling and may leave the application behind a shell that does not forward signals. Shell-form entrypoints do not automatically forward `CMD` or runtime arguments to the program. Prefer the exec-form pair for predictable argument and signal handling; if a wrapper is necessary, explicitly forward arguments and use `exec` after approved setup. Docker's [ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#entrypoint) and [shell/exec forms](https://docs.docker.com/reference/dockerfile/#shell-and-exec-form) explain the general distinction; verify behavior with the installed Podman version.

## Containerfile Instructions: Build And Inspect

First, in the authorized Podman context, check the exact preloaded base and target tag using the existing image inventory and `podman image exists` checks. Inspect the base for OS/architecture, inherited `Config` including `Env`, `User`, `Entrypoint`, `Cmd` and volumes; examine the reviewed context and script. Image inspection can expose sensitive metadata. If the base is absent, stop rather than assuming registry access; have the owner arrange an approved offline supply process.

**State-changing:** after approval, sufficient storage and resource checks, and confirming a new unused tag, build the sample from a local context on the Bash client:

```bash
podman build --pull=never --network=none --build-arg BUILD_FLAVOR=offline-example -f '<context-directory>/Containerfile' -t 'localhost/support-instructions:<change-id>' '<context-directory>'
podman image inspect 'localhost/support-instructions:<change-id>'
podman history --no-trunc 'localhost/support-instructions:<change-id>'
```

Expected: build reports an image ID; inspect shows the selected architecture and final image defaults, including working directory, user, PATH, exposed port, entrypoint and CMD, where available. History shows available steps, not necessarily every original instruction or file content. `--pull=never` requires local base images and fails if unavailable; `--network=none` applies to build `RUN` networking, not a general guarantee that every build input or remote client connection is offline. This sample uses no remote `ADD`, URL context, remote cache or additional contexts. Even an isolated `RUN` can change its build filesystem and consume resources; remote context transfer, logs, caches and local storage remain. Review the file for other mounts or network-enabled instructions. Both flags and remote-client behavior must be checked for the deployed version. See [Podman build](https://docs.podman.io/en/v5.4.1/markdown/podman-build.1.html) and [image inspect](https://docs.podman.io/en/v5.4.1/markdown/podman-image-inspect.1.html).

For intermediate-stage diagnosis only, an approved separate build may select `--target prepare` and a **different unused tag**. This publishes that stage to the local image store and may retain more source material; inspect it for sensitive data and dependencies. `--target` does not verify the final stage. Do not overwrite an existing shared tag. Record resulting IDs and any prior mapping; on failure preserve redacted logs and the known-good image. There is no automatic rollback of external `RUN` effects or caches. Arrange only targeted cleanup or tag restoration with the owner after checking dependencies; never prune indiscriminately.

## Containerfile Instructions: Verify Runtime Defaults

**State-changing:** the following create and run short-lived containers. Only run the trusted sample after approval, with the exact new local image, no mounts, no published ports and a reviewed base including inherited volumes and startup configuration. `--pull=never` prevents an image pull; `--network=none` restricts container networking, not all side effects. `--rm` removes the test container on exit, not the image, build cache, all possible external effects or necessarily every inherited resource. If a test fails, inspect the error and resulting state; do not retry with elevated privileges.

```bash
podman run --rm --pull=never --network=none 'localhost/support-instructions:<change-id>'
podman run --rm --pull=never --network=none 'localhost/support-instructions:<change-id>' build-flavor.txt
podman run --rm --pull=never --network=none --entrypoint /bin/sh 'localhost/support-instructions:<change-id>' -c 'pwd; id; printf "PATH=%s\n" "$PATH"; command -v support-show; ls -l bin/support-show message.txt build-flavor.txt'
```

Expected for the sample: the first prints `Support build example`; the second prints `offline-example`; the third displays `/opt/support`, the selected identity, the PATH, the resolved `/opt/support/bin/support-show` and file permissions if `id` and `ls` are present. The third overrides the entrypoint solely for this test and assumes those utilities exist. The first two demonstrate CMD replacement, not application health. With `--entrypoint`, explicitly supply the desired command arguments; do not assume the image's CMD is retained. The test validates these particular files and defaults, not every layer, dependency, port, provenance or secret risk. Check actual container configuration separately for deployed workloads. See [Podman 5.4.1 run](https://docs.podman.io/en/v5.4.1/markdown/podman-run.1.html).

Documentation was consulted, but these examples were **not executed**. Actual base contents, runtime isolation, network controls, UID mappings, remote-client support and deployed-version compatibility remain unverified.

## Images: Tag And Push

**State-changing:** tagging adds a local name, not a registry copy. Approve the exact source ID and a new destination tag; check it is not already assigned, and record any prior mapping. Tagging can change which image a name identifies. For a reviewed image and an unused approved tag:

```bash
podman tag '<verified-local-image-id>' '<registry>/<namespace>/<image>:<new-tag>'
podman image inspect '<registry>/<namespace>/<image>:<new-tag>'
```

Expected: inspect shows the intended source ID and new name. To reverse only this new name, after confirming the ID and that nothing relies on the name, an authorized owner can run:

```bash
podman untag '<verified-local-image-id>' '<registry>/<namespace>/<image>:<new-tag>'
podman image inspect '<verified-local-image-id>'
```

Expected: the specified name is absent from that image's tags; other names remain. Never omit the name: 5.4.1 documents that omission removes **all** names. If a previous mapping was displaced, coordinate restoration from the recorded prior ID and verify consumers; do not assume untag alone restores it. See [tag](https://docs.podman.io/en/v5.4.1/markdown/podman-tag.1.html) and [untag](https://docs.podman.io/en/v5.4.1/markdown/podman-untag.1.html).

**Push changes the remote registry:** it uploads image contents and may publish sensitive data, consume bandwidth/storage, or move an existing tag used by deployments. Obtain repository owner approval, verify access controls, image contents, source ID, destination, existing tag/digest, retention and rollback plan. Use a new approved tag when possible:

```bash
podman push --tls-verify=true '<verified-local-image-id>' 'docker://<registry>/<namespace>/<image>:<new-tag>'
```

Expected: copy completes without error. Independently confirm the destination tag and manifest digest in the authorized registry's interface or tooling, and compare with the published artifact; registry-side conversion can make the resulting digest differ from a local image ID. A successful push does not update running containers or establish image trust. On failure, check registry state before retrying: uploads or a tag update may have partially occurred. For rollback, coordinate with the registry owner to restore the prior tag to its recorded digest or remove only the newly published tag under registry-specific policy; registry deletion can affect other tags and consumers. A push cannot be undone by local `untag`. See [push](https://docs.podman.io/en/v5.4.1/markdown/podman-push.1.html).

## Images And Builds: Troubleshooting

- **Image not found:** check exact reference, connection, account, rootless/rootful store and `image exists` status; `125` is not absence. Local inspect does not query the registry.
- **Pull/push denied or TLS failure:** distinguish authentication from repository authorization, expired credentials, DNS/proxy and certificate trust. Check effective registry/mirror and credential context without displaying secrets. Escalate certificate or policy issues; do not disable verification.
- **COPY fails or files missing:** check the explicit primary context, filename case, ignore rules and source relative to the context. A remote URL context is not the local project. Check client/server versions and remote-path limitations before changing paths.
- **Unexpected old base or step:** compare image IDs, approved digest and build history; the default base policy and build cache can reuse existing content. `--no-cache` and pulling are separate decisions and have resource/network effects.
- **Wrong architecture or exec-format error:** inspect image OS/architecture against the actual Linux server and intended platform; a client workstation's architecture may differ. Cross-platform builds may need additional support; do not assume emulation is installed.
- **No space, permissions or interrupted build:** use the existing storage and rootless diagnostics, including filesystem blocks, inodes and quotas. Review `podman ps --all --external` and error messages; do not prune, reset storage, increase privileges or remove another tool's containers as a quick fix.

These image commands were verified against the linked 5.4.1 documentation, not executed. Registry behavior, exact authentication and URL-fetch location, remote compatibility, installed features and the deployment's version and platform remain unverified.