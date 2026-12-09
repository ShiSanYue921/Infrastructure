# OpenTelemetry Collector Command Reference

Read-only diagnostics for technical support, scoped to the **Collector**, not every OpenTelemetry SDK or backend. Documentation baseline: the current, unversioned OpenTelemetry Collector documentation, consulted 2026-12-10; no Collector product version is inferred. The deployed distribution, version, OS, configuration, and deployment model are unknown; compatibility is unverified.

## Before You Start

- Examples assume a Bash-compatible shell on an authorized host with the relevant Collector binary and curl. `otelcol` is the documented core distribution binary; substitute the actual distribution's binary only after checking its help. A local binary may differ from the running instance.
- Confirm the target instance, permissions, actual configuration sources, environment substitutions, and network context. A container or remote instance may have different files and environment variables. Never print secrets or unredacted telemetry into incident notes.
- For HTTP checks, use an already exposed, approved endpoint and a protected curl configuration file for authentication and TLS if needed. Verify certificates. Requests can affect access logs and metrics; do not enable or expose an endpoint solely for these checks.

## Distribution And Configuration

List components included in the installed distribution:

```bash
otelcol components
```

Expected: build information and available receivers, processors, exporters, and extensions. Availability does not imply a component is enabled. Output and subcommand availability vary by version. See [Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/#check-collector-components).

Validate the actual configuration with the same distribution and version used by the running instance. Include all configuration sources and required environment substitutions; the example validates one local file only:

```bash
otelcol validate --config='<config-file>'
```

Expected: validation succeeds or reports configuration errors. Resolution can access referenced files or remote providers. Validation does not prove that the running process loaded this configuration, that endpoints are reachable, or that telemetry is delivered. See [configuration location and validation](https://opentelemetry.io/docs/collector/configuration/#location).

## Internal Metrics

Query the complete configured internal metrics URL from a permitted network location:

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<collector-metrics-url>'
```

Expected: when a Prometheus reader is enabled and reachable, a successful response contains metrics in exposition format. Examine receiver accepted/refused counts, exporter send/enqueue failures, and queue size/capacity where emitted. Names, suffixes, labels, and availability depend on version and configuration. Compare counters over time; export failures can be retried and are not by themselves proof of loss. An empty or inaccessible endpoint does not prove health. Inspect HTTP status separately; curl without `--fail` can succeed on HTTP errors. See [internal telemetry](https://opentelemetry.io/docs/collector/internal-telemetry/).

## Logs And Delivery

Use the approved runtime or log aggregation tool for the running instance. Collector logs default to stderr but can be redirected. Correlate receiver, processor, and exporter messages with the incident window; logs may contain sensitive telemetry. Check the downstream backend for actual visibility: a running process or successful export alone does not establish durable delivery. See [troubleshooting pipelines](https://opentelemetry.io/docs/collector/troubleshooting/) and [internal logs](https://opentelemetry.io/docs/collector/internal-telemetry/#configure-internal-logs).

## Verification Limits

Examples were checked against the linked documentation but not executed. Distribution-specific commands, actual endpoint exposure, configuration providers, credentials, and destination behavior remain unverified. No telemetry injection, debug exporter changes, or restarts are included.