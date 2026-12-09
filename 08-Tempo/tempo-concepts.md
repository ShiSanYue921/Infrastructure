# Tempo Concepts and Architecture

This note uses Grafana Tempo's current **latest** documentation. The deployed Tempo version, mode, storage, and trace pipeline are unknown; compatibility is unverified. In particular, component names and the Kafka-based microservices write path described below are version-sensitive and must not be assumed for an older deployment.

## Purpose and Components

Tempo is a distributed tracing backend that ingests and retrieves traces. A **trace** represents a request journey; a **span** records one unit of work, including timing and attributes. A trace ID relates spans, but a retrieved trace need not contain every expected span. See [tracing introduction](https://grafana.com/docs/tempo/latest/introduction/) and [Tempo architecture](https://grafana.com/docs/tempo/latest/introduction/architecture/).

## How It Fits Together

In the current documented microservices mode, a **distributor** receives spans and writes them to a Kafka-compatible queue. **Live-stores** serve recent traces; **block-builders** consume data and write blocks to object storage. The **query frontend** distributes work to **queriers**, which read recent and stored data. A metrics-generator is optional.

In the current documented monolithic mode, components run in one process and the distributor sends data in-process; Kafka is not required. A local filesystem backend is available for development and testing. Neither mode is confirmed for the deployment.

## Support Perspective

Illustrative example: an incomplete trace can result from instrumentation, sampling, context propagation, ingestion, retention, or query scope. A successful write acknowledgment does not alone establish that all expected spans can already be queried. Confirm version and actual data path before interpreting component health. No deployment behavior has been observed.

## Write and Read Boundaries

The linked latest architecture describes the Tempo 3.0 generation: in microservices mode, distributors write incoming data to Kafka, and live-stores and block-builders consume independently. Live-stores make recent data searchable and use a local write-ahead log; block-builders produce long-term blocks in object storage. Queriers read recent data from live-stores and historical data from object storage, coordinated by the query frontend. Backend workers enforce retention. A healthy distributor alone therefore does not prove that recent or historical reads are complete. See [Tempo architecture reference](https://grafana.com/docs/tempo/latest/reference-tempo-architecture/about-tempo-architecture/).

This is not a generic description of all Tempo releases: older deployments can have different write-path components. In current monolithic mode the live-store receives spans directly and flushes blocks; do not infer a Kafka dependency merely from the product name. Object-storage connectivity and retention remain relevant where that storage is configured.

## Trace Retrieval and Support

A trace ID identifies a particular trace; search using attributes or TraceQL is a different query path and is affected by the available data and search scope. A span's duration is not necessarily the total transaction duration, and child spans may overlap. The telemetry producer, Collector and Tempo are separate stages; Tempo cannot reconstruct spans never emitted or retained. See [Tempo introduction](https://grafana.com/docs/tempo/latest/introduction/) and [architecture](https://grafana.com/docs/tempo/latest/introduction/architecture/).

Illustrative triage: distinguish no result from an incomplete result. Confirm the trace ID or search criteria, time range and tenant if applicable, then examine ingestion, recent-data and historical-storage paths and retention. Investigate upstream sampling and propagation separately. Avoid recording real trace attributes containing sensitive account or trade data. No query or deployment was inspected.