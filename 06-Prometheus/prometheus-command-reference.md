# Prometheus Command Reference

Read-only operational checks for technical support. Documentation baseline: Prometheus **latest** official documentation, consulted 2026-12-10; this does not establish the deployed version. The deployed version, server OS, deployment model, and agent/server mode are unknown; the workspace's concept note does not identify them. Check version-specific documentation and endpoint availability before use.

## Before You Start

- Examples assume `curl` in a Bash-compatible shell on a trusted client host, including Bash on Windows if available. They are not PowerShell syntax. Confirm network access and the intended server; a load balancer may route consecutive requests to different replicas.
- Replace `<prometheus-base-url>` with the approved HTTPS URL for the intended Prometheus instance, including any proxy path prefix and without a trailing slash. Proxy routing, endpoint exposure, and authentication are deployment-specific. Confirm that the proxy forwards these paths to Prometheus.
- Replace `<curl-config-file>` with a securely permissioned, approved curl configuration file containing only the required client authentication and TLS settings. Verify the server certificate and use an approved CA and client certificate when needed; never disable TLS verification or place secrets in URLs, commands, or shared output. Prometheus supports basic authentication and TLS; a proxy may enforce other access controls. Use the least-privileged access the deployment permits. See [HTTPS and authentication](https://prometheus.io/docs/prometheus/latest/configuration/https/).
- All examples use GET. Check the HTTP status as well as the response body; curl without `--fail` can exit successfully for HTTP errors. JSON API responses contain `status`, and may contain `error`, `warnings`, or `infos`. Timeouts or authorization errors are not evidence of healthy operation. Diagnostics may consume resources and reveal internal addresses, labels, alert details, or configuration: restrict access and redact output.

## Health And Readiness

These are management endpoints; confirm that the URL resolves to the intended Prometheus instance rather than a proxy-generated response. Use both checks to distinguish process liveness from readiness to answer queries.

```bash
curl --disable --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<prometheus-base-url>/-/healthy'
curl --disable --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<prometheus-base-url>/-/ready'
```

Expected: `/-/healthy` returns HTTP 200 when handled by Prometheus; `/-/ready` returns 200 when ready to serve queries. Neither proves targets, alerting, or downstream systems are healthy. A proxy-generated response is not proof of Prometheus health. See [management API](https://prometheus.io/docs/prometheus/latest/management_api/).

## Version And Runtime

```bash
curl --disable --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/status/buildinfo'
curl --disable --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/status/runtimeinfo'
```

Expected: successful JSON with build information including `version`, and runtime information such as `reloadConfigSuccess` and `lastConfigTime` where available. Both endpoints were introduced in v2.14; exact properties may change. Inspect each intended replica separately when possible. See [build information](https://prometheus.io/docs/prometheus/latest/querying/api/#build-information) and [runtime information](https://prometheus.io/docs/prometheus/latest/querying/api/#runtime-information).

## Scrape Targets

Inspect current target discovery, including active and dropped targets:

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/targets'
```

Expected: `activeTargets` and `droppedTargets`. For an active target inspect `health`, `lastError`, `lastScrape`, and `lastScrapeDuration`; compare `discoveredLabels` with `labels` to investigate relabeling. Dropped targets can be limited by configuration, so the list may not be exhaustive. A successful scrape does not prove application health. See [targets](https://prometheus.io/docs/prometheus/latest/querying/api/#targets).

## Rules And Alerts

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/rules'
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/alerts'
curl --disable --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<prometheus-base-url>/api/v1/alertmanagers'
```

Expected: loaded rule groups and rule health, active alerts, and discovered active or dropped Alertmanagers, respectively. An empty alert list does not prove that rules exist, evaluate successfully, or deliver notifications. These are Prometheus' view, not Alertmanager delivery status; the rules and alerts endpoints have weaker stability guarantees than the overall v1 API. See [rules](https://prometheus.io/docs/prometheus/latest/querying/api/#rules), [alerts](https://prometheus.io/docs/prometheus/latest/querying/api/#alerts), and [Alertmanagers](https://prometheus.io/docs/prometheus/latest/querying/api/#alertmanagers).

## Verification Limits

Official latest documentation was consulted for the endpoints and response semantics above; the deployed version, operating system, routing, access permissions, authentication, and agent-mode compatibility remain unverified. Examples were not executed and no environment was inspected. For PromQL expressions, see the existing [PromQL reference](promql-reference.md).