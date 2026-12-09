# Traefik Concepts and Architecture

This note describes Traefik Proxy v3.6, the baseline of the existing reference. The deployed version, providers, routes, and TLS configuration are unknown; compatibility is unverified. The [v3.6 overview](https://doc.traefik.io/traefik/v3.6/) and the versioned configuration references were consulted.

## Purpose and Request Flow

Traefik is a reverse proxy that routes incoming traffic to backend services. In an illustrative HTTP flow, traffic arrives at an **entry point**; an HTTP **router** matches a rule and forwards the request through any configured **middlewares** to a Traefik **service**. A load-balancer service selects a backend server. See the [HTTP router](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/routing/router/) and [service](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/load-balancing/service/) references.

- A router's rule determines whether a request matches; its configured middlewares are applied in order.
- A Traefik service is routing configuration, not necessarily an operating-system service or a single application instance.
- A backend health check, when configured, can remove unhealthy servers from load balancing. Providers supply routing configuration; the provider used in the deployment is unknown.

## Support Perspective

Illustrative example: a live Traefik process may still return an error because a request does not match the intended router, middleware rejects it, or the selected backend is unavailable. Distinguish process liveness, route selection, and backend health; an HTTP response alone does not prove that the intended backend handled it. No such condition has been observed.

## Configuration and Routing Decisions

**Install configuration** establishes entry points and provider connections; **routing configuration** defines routers, middleware, and services. Providers supply routing configuration, which Traefik can update dynamically. A configuration object being present in a provider is not by itself proof that Traefik loaded and is using the intended route. See [configuration overview](https://doc.traefik.io/traefik/v3.6/getting-started/configuration-overview/).

An entry point is a listener, not a backend. HTTP router rules can match request properties such as host and path. When rules overlap, v3.6 normally orders them by rule length unless a priority is specified; do not assume the apparently most specific path necessarily wins. Middleware can modify or reject a request before forwarding. The ordered chain matters, and HTTP, TCP, and UDP routing have different configuration objects; the HTTP flow above must not be generalized to all protocols. See [HTTP routers](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/routing/router/).

## TLS and Support Boundaries

For an HTTPS request, listener reachability and TLS negotiation precede successful HTTP routing. Certificate selection and trust, router TLS configuration, and any separate TLS connection to the backend are different concerns; working TLS at the edge does not establish backend availability or encryption. See the [router TLS reference](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/routing/router/) and [HTTP services](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/load-balancing/service/).

Illustrative triage: identify the actual entry point, host and path; compare matching router rules and priorities, then middleware decisions and the service's backend addresses and health. Check the relevant provider and TLS configuration before attributing an error to an application. Do not infer the source of a response solely from its status code. No route or certificate was inspected.