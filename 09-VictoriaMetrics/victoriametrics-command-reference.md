# VictoriaMetrics Command Reference

Read-only diagnostics for technical support. Documentation baseline: VictoriaMetrics **current unversioned documentation**, consulted 2026-12-10; this is not a deployed-version claim. The deployed version, operating system, shell, tenant, and single-node or cluster deployment are unknown; the workspace's concept note does not identify them. Verify compatibility and routing first.

## Before You Start

- Run curl from a trusted host in a Bash-compatible shell; adapt for the actual client OS and shell. Use a protected curl configuration file with approved authentication and TLS settings. Verify certificates; do not put credentials in URLs or commands. Replace placeholders, retaining quotes.
- Confirm the target and tenant. `<component-base-url>` is the specific component's HTTP base URL including any proxy prefix, with no trailing slash. `<query-base-url>` is the approved query base with no trailing slash: for direct single-node access it is the server base; for direct cluster access it includes `/select/<accountID>/prometheus`. A proxy may rewrite paths. Do not assume a default tenant or that a vmselect URL and single-node URL are interchangeable. Official API examples identify the supported component for each endpoint.
- Diagnostic reads can consume CPU and memory and can expose metric labels, queries, and client addresses. Start with a narrow selector and short interval; redact output. HTTP status and JSON status both matter. Without `--fail`, curl can succeed on HTTP error responses.

## Component Health And Metrics

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<component-base-url>/health'
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<component-base-url>/metrics'
```

Expected: a successful health response and, where permitted, Prometheus-format component metrics. `/health` can return non-OK during shutdown. Check each relevant component; healthy HTTP responses alone do not prove ingestion or complete query results. Confirm endpoint support for the exact component in the [API examples](https://docs.victoriametrics.com/victoriametrics/url-examples/) and review [metrics](https://docs.victoriametrics.com/victoriametrics/url-examples/#metrics).

## Query A Target's Scrape Status

Use a known job label collected by the scraper, not an assumed label. The query URL differs between single-node and cluster as described above.

```bash
curl --get --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<query-base-url>/api/v1/query' --data-urlencode 'query=up{job="<job-name>"}'
```

Expected: JSON with `status`, result series, and their evaluated values. `1` indicates a successful last scrape and `0` a failed scrape; absent data is not proof that all expected targets are healthy. A cluster response may include `isPartial: true` when storage nodes are unavailable. Recent ingestion and query latency can delay visibility. See [instant queries](https://docs.victoriametrics.com/victoriametrics/keyconcepts/#instant-query), [cluster URL format and partial responses](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/#cluster-availability), and [query latency](https://docs.victoriametrics.com/victoriametrics/keyconcepts/#query-latency).

## Investigate Query Load

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<query-base-url>/api/v1/status/active_queries'
curl --get --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<query-base-url>/api/v1/status/top_queries' --data-urlencode 'topN=5' --data-urlencode 'maxLifetime=30s'
```

Expected: active queries and tracked recent top-query lists, respectively. Tracking thresholds and capacity affect what appears; an empty list does not prove no expensive queries occurred. In a cluster each vmselect maintains its own active-query list, so inspect the intended node. See [active queries](https://docs.victoriametrics.com/victoriametrics/url-examples/#apiv1statusactive_queries) and [top queries](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/#prometheus-querying-api-enhancements).

## Scrape Target Details

Only when the selected component is a single-node VictoriaMetrics instance or vmagent configured for scraping:

```bash
curl --silent --show-error --include --max-time 10 --config '<curl-config-file>' '<component-base-url>/api/v1/targets'
```

Expected: Prometheus-compatible JSON describing visible scrape targets and their status. This endpoint is not a general vmselect cluster target inventory. See [targets API](https://docs.victoriametrics.com/victoriametrics/url-examples/#apiv1targets).

## Verification Limits

Examples were checked against linked current documentation but not executed. Actual deployment, tenant routing, auth, scraping, query semantics, and version compatibility are unverified. MetricsQL and PromQL can differ in calculation details; check the deployed version. No flush, reload, deletion, or recovery actions are included.