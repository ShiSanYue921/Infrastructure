# Podman Concepts and Architecture

This note uses the current Podman documentation. The installed version, host operating system, container storage, and rootless or rootful mode are unknown; compatibility is unverified.

## Purpose and Components

Podman is a daemonless, Linux-native tool for building, running, and managing OCI containers and images. An **image** is a reusable package; a **container** is an instance created from an image. A **pod** groups containers, and **volumes** provide storage managed separately from a container's writable layer. See [Podman overview](https://docs.podman.io/en/latest/) and [introduction](https://docs.podman.io/en/latest/Introduction.html).

Podman supports both rootful and rootless containers. Its optional remote client communicates with a Podman API service on Linux; daemonless operation does not mean that a remote API service can never be used.

## How It Fits Together

An image can be obtained from a registry or built locally, then used to create containers. A pod may group related containers; mounts, networking, and user permissions affect what a workload can access. On Windows or macOS, verify the actual Linux execution host and remote connection rather than assuming the editor's operating system is the container host.

## Support Perspective

Illustrative example: an image being present does not prove its container is running or that the application is ready. A rootless user's containers and permissions may differ from those of another user or root. Confirm the host, user context, container state, and application behavior separately. No local runtime was inspected.

## Runtime, Isolation, and Storage

The container uses an image plus its own runtime configuration and writable layer. Removing or replacing a container is not the same as removing its image or a separately managed volume. A **bind mount** exposes a host path; a **volume** is managed separately by the container engine. In either case, host permissions and user-ID mappings can affect access. A mount's presence alone does not establish that the application can read or write it. See the [Podman introduction](https://docs.podman.io/en/latest/Introduction.html).

Rootless Podman runs under a regular user's context and uses user namespaces; a user ID inside a container need not correspond to the same host identity. Rootful and different rootless users can have separate container and storage views. A pod groups related containers with shared namespaces according to its configuration; do not assume all containers on a host share networking or storage. See the [Podman manual](https://docs.podman.io/en/latest/markdown/podman.1.html).

## Network and Host Context

An application listening inside a container is not necessarily reachable from the host or a remote client: its bind address, container network, port publishing, and host network policy all matter. Container state is distinct from application readiness. On Windows or macOS, Podman's documented local machine uses a Linux VM; a remote connection can instead target a separate Linux host. The workspace's Windows editor does not establish where the deployment's containers run. See [Podman machine](https://docs.podman.io/en/latest/markdown/podman-machine.1.html).

Illustrative investigation: for a running container with failed access, identify the actual execution host and user, then distinguish a process exit or application error from an inaccessible mount or network path. Do not assume Docker daemon semantics, a particular network backend, or a specific restart mechanism merely because the CLI resembles Docker.