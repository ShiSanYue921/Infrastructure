# Elasticsearch Concepts and Architecture

This note uses Elastic's current unversioned Elasticsearch documentation, consistent with the existing query reference. The deployed version, edition, hosting model, mappings, and cluster topology are unknown; deployment compatibility is unverified.

## Purpose and Components

Elasticsearch indexes and searches documents. A **document** contains fields; an **index** groups documents; a **mapping** defines how fields are stored and indexed and their data types. Mappings may be dynamic or explicit. A field suitable for full-text search is not necessarily suitable for exact matching or aggregation. See [mapping](https://www.elastic.co/docs/manage-data/data-store/mapping).

In the documented cluster model, a **node** participates in a **cluster**. An index is divided into **primary shards**; **replica shards** are copies that provide redundancy and can serve reads. Managed and serverless offerings can hide some infrastructure details. See [clusters, nodes, and shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards).

## How It Fits Together

Documents are indexed into primary shards and replicated when replicas are configured. Searches can span shards and return combined results. Field mapping determines how values are interpreted and queried; the existence of a particular keyword subfield must not be assumed.

## Support Perspective

Illustrative example: an empty search can reflect the wrong index, time range, mapping, or query rather than missing data. Shard failures can also make a response incomplete; check response status and failed shards before treating counts as authoritative. No cluster or query was inspected.

## Indexing, Mapping, and Search Visibility

An index groups JSON documents, while its mapping assigns field types and indexing behavior. A **text** field is commonly analyzed for full-text search; a **keyword** field is intended for exact values and is commonly used for aggregations. The deployed mapping, analyzer and query determine matching; a guessed field name or assumed keyword subfield can produce misleading results. See [mapping](https://www.elastic.co/docs/manage-data/data-store/mapping).

Search is near real time: a successful indexing operation and visibility in search are separated by a refresh. Refresh timing depends on settings and activity, so an immediately empty search alone does not prove that indexing failed. An alias or data stream can also direct a query to a different set of backing indices than expected; confirm the target and time range. See [near real-time search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search).

## Shards, Health, and Triage

A primary shard handles writes for its shard and replicas hold copies when configured. Replicas add redundancy and read capacity, but a replica is not a backup. Cluster health summarizes shard allocation: green means all shards are assigned, yellow means all primaries but not all replicas are assigned, and red means at least one primary is unassigned. Green does not establish ingestion freshness or application correctness. See [shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards) and [cluster health](https://www.elastic.co/docs/api/elasticsearch/operation/operation-cluster-health).

Illustrative triage for a missing event: check the intended index or data stream, time window and field mapping; distinguish ingestion and refresh delay from query mismatch. Examine failed shards and timeout indicators before trusting aggregate counts. Managed or serverless deployments can hide or restrict infrastructure details. Do not copy document contents containing sensitive business data into support notes; see the separate [query reference](elasticsearch-query-reference.md) for examples.