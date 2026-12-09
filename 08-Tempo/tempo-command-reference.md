# Tempo Command Reference

Read-only diagnostics for technical support. Documentation baseline: Grafana Tempo **latest** documentation, consulted 2026-12-10; this is not a deployed-version claim. The deployed Tempo version, OS, shell, tenant configuration, and monolithic or microservices deployment are unknown; the workspace's concept note does not identify them. Compatibility and endpoint availability are unverified.

## Before You Start

- Examples use curl in a Bash-compatible shell on an authorized client. Adapt for the client OS and shell; Windows PowerShell users can use `curl.exe`. Use the intended instance, proxy prefix, scheme, port, and query frontend when applicable.
- Replace placeholders while retaining shell quotes. Use an existing protected curl configuration file for approved authentication, TLS trust, and, where required, the `X-Scope-OrgID` tenant header. Confirm tenant and target before reading data; do not put credentials in the command line or disable TLS verification.
- Requests may affect access logs and metrics; trace content and attributes can contain sensitive data. Limit access and redact output. Searches can consume significant resources even when result limits are small.

## Component Readiness And Version

`<component-base-url>` identifies the intended Tempo component's HTTP endpoint and includes any proxy prefix, with no trailing slash:

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<component-base-url>/ready'
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<component-base-url>/status/version'
```

Expected: `/ready` returns HTTP `200` when that component is ready to serve traffic; the version endpoint reports version information. Repeat for relevant components as permitted. Readiness is not proof of end-to-end trace delivery. Check HTTP status explicitly: curl without `--fail` can exit successfully for HTTP errors. See [Tempo HTTP API](https://grafana.com/docs/tempo/latest/api_docs/#readiness-probe) and [status endpoints](https://grafana.com/docs/tempo/latest/api_docs/#status).

## Find A Trace By ID

Use the query frontend in a microservices deployment or the Tempo HTTP endpoint in monolithic mode. `<query-base-url>` includes the approved proxy prefix; `<trace-id>` is the known hexadecimal trace ID. Start and end are Unix epoch seconds enclosing the complete trace. Confirm the tenant and time window; do not widen a search without considering backend query cost.

```bash
curl --get --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<query-base-url>/api/traces/<trace-id>' --data-urlencode 'start=<start-epoch-seconds>' --data-urlencode 'end=<end-epoch-seconds>'
```

Expected: a successful response contains trace data. A narrow or incorrect time range can miss or return only part of a trace; omitting the range can search all backend blocks and be expensive. A missing trace can also reflect tenant, sampling, retention, ingestion, or query issues. See [query by ID](https://grafana.com/docs/tempo/latest/api_docs/#query).

## Search For Error Spans

Use a narrow incident time range; replace the service name with an actual recorded `service.name` value, escaping TraceQL string characters and shell-sensitive characters as needed:

```bash
curl --get --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<query-base-url>/api/search' --data-urlencode 'q={ resource.service.name="<service-name>" && status = error }' --data-urlencode 'start=<start-epoch-seconds>' --data-urlencode 'end=<end-epoch-seconds>' --data-urlencode 'limit=20'
```

Expected: matching trace summaries, subject to recorded attributes, sampling, retention, permissions, and the result limit. Tempo returns the first matching results found, not necessarily the newest or a complete set. An empty result is not proof of no errors. Time bounds are necessary to search backend data as well as recent data. See [search API](https://grafana.com/docs/tempo/latest/api_docs/#search) and [TraceQL examples](https://grafana.com/docs/tempo/latest/traceql/construct-traceql-queries/).

## Verification Limits

Examples were checked against linked documentation but not executed. Tenant routing, auth, endpoint exposure, trace completeness, deployed version, and instrumentation are unverified. No ingestion, ring changes, or recovery operations are included.