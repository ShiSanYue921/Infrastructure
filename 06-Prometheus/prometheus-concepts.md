# Prometheus Concepts and Architecture

This note uses the current Prometheus documentation, consistent with the existing PromQL reference. The deployed version, scrape configuration, storage, and alerting setup are unknown; deployment compatibility is unverified.

## Purpose and Components

Prometheus collects numerical metrics as **time series**, identified by metric name and labels. A **target** is a scrape endpoint; an **instance** is an endpoint, and a **job** groups instances with a common purpose. See [overview](https://prometheus.io/docs/introduction/overview/) and [jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/).

The Prometheus server discovers or is configured with targets, scrapes them, stores samples locally, evaluates rules, and serves PromQL queries. Exporters expose metrics for systems that do not directly expose them. Alertmanager is a separate, optional component for handling alerts.

## How It Fits Together

Instrumented applications or exporters expose metrics; Prometheus pulls samples and applies labels. Users query the stored series, while recording rules produce derived series and alerting rules can generate alerts. Remote storage and other integrations are optional and must be confirmed for the deployment.

## Support Perspective

Illustrative example: a successful scrape, represented by `up`, establishes scrape success, not business transaction health. Missing data can also result from target discovery, labeling, scrape failures, or query selection; an empty graph alone does not identify the cause. No deployed metrics or alert state were inspected.

## Metric Types and Series

Each distinct combination of metric name and labels is a separate series. Adding unbounded identifiers as labels can create high cardinality and increase resource use; do not put sensitive identifiers into labels. A **counter** increases or resets, typically on restart; a **gauge** may rise or fall. A histogram records observations in buckets and provides count and sum; classic and native histograms have different representations and version-dependent support. A summary can expose calculated quantiles, which should not be treated as interchangeable with aggregatable histogram buckets. See [metric types](https://prometheus.io/docs/concepts/metric_types/).

For an illustrative request counter, a raw value describes accumulated observations, not the current request rate. A restart can reset it, so rate calculations must account for resets. Scrape interval and query window affect what can be seen; no sample or absent series is not automatically a zero. The [PromQL reference](promql-reference.md) provides separate query examples; their metric names and deployment applicability must be verified.

## Rules, Alerts, and Investigation

Recording rules periodically store derived series. Alerting rules evaluate an expression per label set; an optional waiting period leaves a continuing condition **pending** before it becomes **firing**. Alertmanager, if configured, handles notifications including grouping, routing, silencing, and inhibition. A firing rule and a delivered notification are different stages. See [alerting rules](https://prometheus.io/docs/prometheus/3.16/configuration/alerting_rules/) and [Alertmanager](https://prometheus.io/docs/alerting/0.35/alertmanager/); these two linked pages are versioned and their compatibility is unverified.

Illustrative triage for a missing graph: compare the target's discovery and scrape status, the exposed metric and labels, the query's selected time range and window, and any remote-storage path. For a missing notification, additionally check rule state and the configured Alertmanager route and silences. Avoid treating a successful query or scrape as proof of complete business coverage.