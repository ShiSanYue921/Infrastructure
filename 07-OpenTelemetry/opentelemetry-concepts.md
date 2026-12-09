# OpenTelemetry Concepts and Architecture

This note uses the current OpenTelemetry project documentation. Deployed language SDKs, Collector distribution and version, protocols, and backends are unknown; compatibility and component availability are unverified.

## Purpose and Components

OpenTelemetry provides vendor-neutral specifications, APIs, SDKs, and tools for producing and exporting telemetry. **Signals** include traces, metrics, and logs. A **trace** relates units of work called spans; context propagation connects work across process boundaries. A **resource** identifies the entity producing telemetry. See [components](https://opentelemetry.io/docs/concepts/components/) and [concepts](https://opentelemetry.io/docs/concepts/signals/).

Instrumentation generates telemetry using an API and SDK. An exporter sends it to a backend, potentially through the optional **Collector**. The Collector is a processing and forwarding component, not itself the long-term storage backend.

## How It Fits Together

A Collector pipeline receives a particular signal through **receivers**, optionally transforms or filters it with **processors**, and forwards it via **exporters**. It can run close to workloads as an agent or as a shared gateway. See [Collector architecture](https://opentelemetry.io/docs/collector/architecture/).

## Support Perspective

Illustrative example: a trace can be missing or incomplete because it was not instrumented or sampled, context was not propagated, or a pipeline or backend failed. Investigate these stages independently; Collector availability alone does not establish end-to-end delivery. No pipeline has been inspected.

## Signals and Context

A span describes an operation; trace and span identifiers and parent relationships connect operations into a trace. **Context propagation** carries trace context across boundaries, but a broken propagation path may yield disconnected traces even when both services emit spans. Sampling deliberately limits recorded or exported telemetry according to the configured strategy; missing spans are not automatically a Collector failure. Metrics summarize measurements over time, while logs record events; they are complementary rather than interchangeable with traces. See [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/context-propagation/).

Resources describe the producing entity, while span or metric attributes describe individual telemetry. Attribute choices affect search and aggregation and may expose sensitive information or create high cardinality. Use approved redaction and avoid recording account, trade, or credential data in telemetry examples or support notes.

## Collector Delivery Boundaries

A receiver, processor, or exporter must support the signal in its pipeline. Processors run in configured order and may intentionally filter or sample data; configuring a component does not alone mean it is enabled in the relevant pipeline. OTLP is an OpenTelemetry transport protocol, not a storage backend. Collector components and protocol support vary by distribution and version. See [Collector architecture](https://opentelemetry.io/docs/collector/architecture/).

Export queues and retries can absorb transient downstream failures, but are bounded: an in-memory queue can fill or be lost on restart. Persistent queue storage, where configured and supported, improves restart resilience but is not an unlimited delivery guarantee. See [Collector resiliency](https://opentelemetry.io/docs/collector/resiliency/).

Illustrative triage: verify instrumented operation and sampling, propagated context, source-to-receiver connectivity and protocol, enabled signal pipeline, processor filtering, exporter failures and queue pressure, then backend tenant and query scope. A receiver accepting telemetry or an exporter retrying does not prove the backend stored every record.