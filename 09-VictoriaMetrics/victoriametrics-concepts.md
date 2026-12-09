# VictoriaMetrics Concepts and Architecture

This note uses the current VictoriaMetrics documentation. The deployed version, edition, single-node or cluster mode, retention, and ingest path are unknown; compatibility is unverified.

## Purpose and Components

VictoriaMetrics stores and queries time-series metrics. It supports the Prometheus querying API and **MetricsQL**, a PromQL-like language; API compatibility does not mean every query or configuration behaves identically. See [overview](https://docs.victoriametrics.com/victoriametrics/) and [MetricsQL](https://docs.victoriametrics.com/victoriametrics/metricsql/).

In **single-node** mode, one process handles ingestion, storage, and queries. In **cluster** mode, `vminsert` receives and distributes samples, `vmstorage` stores them, and `vmselect` retrieves data for queries. Optional ecosystem components include vmagent for collecting and forwarding metrics and vmalert for evaluating rules. See [cluster architecture](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/#architecture-overview).

## How It Fits Together

Illustrative flow: a configured metrics source sends samples to a VictoriaMetrics ingest path; a query client reads stored series. Cluster mode separates ingest and query components, whereas single-node mode does not. Retention and replication are deployment choices, not guarantees inferred from the product name.

## Support Perspective

If a graph has gaps, distinguish collection, ingestion, storage, query time range, and labels. In cluster mode, a query may return partial results when storage nodes are unavailable, depending on configuration and replication assumptions. A successful query does not by itself prove completeness. No deployment or data was inspected. See [cluster availability](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/#cluster-availability).

## Ingestion, Query, and Tenancy

A time series is identified by its metric name and labels; each sample has a timestamp and value. Sources can use supported ingestion protocols, including Prometheus remote write. vmagent is an optional collector and forwarder, not a required part of every deployment; vmalert evaluates rules against a configured data source and can send alerts to a notifier. Verify the actual components before assigning responsibility for a gap. See [vmagent](https://docs.victoriametrics.com/victoriametrics/vmagent/) and [vmalert](https://docs.victoriametrics.com/victoriametrics/vmalert/).

Cluster requests are tenant-scoped; the ingest and query tenant must correspond to the intended data. A wrong tenant or label selector can look like missing ingestion. MetricsQL extends PromQL, so confirm query semantics and supported functions before copying expressions between products. See [cluster documentation](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/) and [MetricsQL](https://docs.victoriametrics.com/victoriametrics/metricsql/).

## Replication and Completeness

Cluster replication is a configured ingest behavior, not an automatic consequence of running multiple storage nodes. With replication, multiple copies of a sample require appropriate deduplication at query time; replication increases resource consumption. Deduplication of replicated copies is distinct from handling samples sent by multiple collectors, whose timestamps and intervals matter. See [cluster replication](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/#replication-and-data-safety).

Illustrative triage: follow the source through collection and forwarding, ingest component and tenant, storage availability, and query component and time range. Check whether a response is marked partial and whether configured replication assumptions match reality. A successful write or HTTP query alone does not establish that every expected series is present. No configuration or data was inspected.