# Traefik Health Checks and Troubleshooting

## Scope and prerequisites

- Documentation baseline: Traefik Proxy **v3.6** official documentation, consulted 2026-12-10. The deployed version, operating system, shell, deployment model, and configuration are unknown; the workspace's concept note also uses v3.6 as a documentation baseline, not as evidence of the deployed version. Verify compatibility against the installed version before use.
- Examples use Bash on a trusted host with network access and `curl` installed. The CLI example requires the Traefik binary and access to the relevant instance's network and configuration context. Windows PowerShell users can use `curl.exe` for HTTP examples after adapting placeholders.
- Replace every `<...>` placeholder with an approved value. Use the actual scheme, hostname, port, paths, and API base path; no endpoint exposure is assumed. Use a URL hostname matching the TLS certificate and the intended routing rule.
- Establish whether a check targets a particular instance or a load balancer first. A load balancer can hide an unhealthy replica or send successive requests to different instances.
- Use approved authentication and authorization where required. For HTTPS, use the system trust store or `--cacert <ca-file>` with a trusted PEM CA bundle; provide a client certificate if required. Do not disable certificate verification or put credentials in command lines, URLs, or shell history.
- These examples are diagnostic reads, but requests may appear in access logs and affect metrics. Use only a known safe, read-only application endpoint. Review and redact sensitive headers, URLs, configuration, and logs before sharing output.
- For `curl` examples, inspect the HTTP status as well as any transfer errors. Without `--fail`, curl can exit successfully for an HTTP error response. `--max-time 10` limits each request to 10 seconds.

## Identify the Traefik version

If the API is already enabled and accessible, query its version endpoint. Run from an authorized client; the API may require authentication and a custom base path. `<api-base-url>` includes the scheme, host, port, and configured base path, with no trailing slash; it does not include `/api`.

```bash
curl --silent --show-error --include --max-time 10 '<api-base-url>/api/version'
```

**Expected:** A successful response contains Traefik version information. If the API is unavailable, obtain the running instance's version from the approved deployment inventory or runtime tooling; a different local binary may not represent the running instance. Check the matching version's documentation before proceeding.

Source: [Traefik v3.6 API endpoints](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/api-dashboard/#endpoints).

## Check Traefik process liveness

When ping is enabled and reachable, use its configured URL. The default route is `/ping`, but manual routing may change how it is exposed. Use the actual URL for this instance.

```bash
curl --silent --show-error --include --max-time 10 '<ping-url>'
```

**Expected:** The standard ping handler responds with HTTP `200` and body `OK` when healthy. During graceful shutdown its default response is `503`, but `ping.terminatingStatusCode` can change this. An unreachable endpoint or another response can also indicate a network, routing, TLS, or access problem. Ping checks process liveness, not application or backend health.

Alternatively, run the documented CLI in the relevant instance's network and configuration context, with ping enabled and the matching entry point reachable:

```bash
traefik healthcheck
```

**Expected:** Exit status `0` indicates a healthy response; `1` indicates otherwise. A failure is not by itself proof that the process is down: check the command's configuration and endpoint reachability as well.

Source: [Traefik v3.6 CLI and ping](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/observability/healthcheck/).

## Check an application route

From an authorized client, request a known safe application health URL through Traefik. Use the real hostname and protocol so that host routing, TLS, and SNI match the intended route. Do not guess the application's health path.

```bash
curl --silent --show-error --include --max-time 10 '<application-health-url>'
```

**Expected:** Compare the status and body with the application's documented healthy response. An HTTP response alone does not establish that the request reached the intended backend. Correlate with the router, service, and access logs. For a Traefik-generated error, the [v3.6 FAQ](https://doc.traefik.io/traefik/v3.6/getting-started/faq/#why-is-traefik-answering-xxx-http-response-status-code) describes these common cases:

- `404`: no matching router, including protocol, entry point, host, or path mismatches.
- `502`: an error occurred while contacting the upstream service.
- `503`: a router matched but no servers were ready, including when all health-checked servers are unhealthy.

An upstream, middleware, or another proxy can also produce an error response; use logs and configuration to establish its origin.

## Inspect routing and configuration errors

Use only an **already enabled**, appropriately secured API from an authorized network. Traefik warns that API data can include sensitive configuration; do not enable or expose it solely for these checks without the appropriate approval. These GET requests may return substantial or sensitive output.

```bash
curl --silent --show-error --include --max-time 10 '<api-base-url>/api/rawdata'
```

**Expected:** A successful response contains dynamic configuration, errors, status, and dependency information. Look for errors related to the affected provider, router, middleware, or service; do not assume an empty error list proves end-to-end health.

```bash
curl --silent --show-error --include --max-time 10 '<api-base-url>/api/entrypoints'
curl --silent --show-error --include --max-time 10 '<api-base-url>/api/http/routers'
curl --silent --show-error --include --max-time 10 '<api-base-url>/api/http/services'
```

**Expected:** Successful responses list the configured entry points and HTTP routers and services. Compare the relevant entry point, router rule, TLS settings, service, and provider with the expected request. These are HTTP-specific router and service views; TCP and UDP have separate API endpoints. API paths can be prefixed by `api.basePath`.

Source: [Traefik v3.6 API security, options, and endpoints](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/api-dashboard/).

## Inspect backend health metrics

If Prometheus metrics are enabled and an authorized metrics endpoint is reachable, fetch the **complete configured metrics URL**. Run from a trusted host and apply the deployment's authentication and TLS requirements.

```bash
curl --silent --show-error --include --max-time 10 '<metrics-url>'
```

**Expected:** A successful Prometheus endpoint returns text-formatted metrics. Look for `traefik_service_server_up` for relevant servers: `1` means up and `0` means down. This metric applies to services configured with health checks; an absent series is not proof of health. Also inspect `traefik_config_last_reload_success`, `traefik_config_reloads_total`, and request counters when available. Metrics depend on configuration and labels; compare values over time and per instance.

For configured HTTP service health checks, Traefik removes unhealthy servers from load balancing. Compare the configured health-check path, method, port, hostname, timeout, and expected status with the backend's behavior; the default HTTP success range is 2xx-3xx unless a status is configured. A healthy `/ping` does not replace this check.

Sources: [Traefik v3.6 metrics reference](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/observability/metrics/) and [HTTP service health checks](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/http/load-balancing/service/#health-check).

## Review logs

Traefik's own logs cover startup, configuration, and events. Access logs record handled requests when enabled. Logs default to standard output unless a file is configured; use the approved runtime or log aggregation tool when logs are not in a local file. Access logging and filters may omit the request.

For a known readable log file on a Unix-like host, inspect the latest lines:

```bash
tail -n 100 -- '<traefik-log-file>'
```

**Expected:** Recent entries, subject to the configured format and log level. Check the incident time and instance for provider, configuration, TLS, and upstream errors. For JSON access logs, correlate `RouterName`, `ServiceName`, `DownstreamStatus`, `OriginStatus`, and durations when present. `OriginStatus` can also reflect proxy-generated errors, so it is not conclusive proof of an upstream response.

Source: [Traefik v3.6 logs and access logs](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/observability/logs-and-accesslogs/).

## Verification limits

Commands were checked against the linked v3.6 documentation and the [curl manual](https://curl.se/docs/manpage.html); they were not run against a Traefik deployment. Endpoint availability, permissions, actual version, TLS configuration, and backend behavior remain unverified. No configuration changes or recovery actions are included.