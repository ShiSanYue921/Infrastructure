# PromQL Reference

Practical read-only PromQL examples for technical support. These are expressions for the Prometheus expression browser or a compatible dashboard, not shell commands. Use an authorized account against the intended environment; select an instant query for current values or a graph for trends.

The deployed Prometheus version and application instrumentation are unknown. These examples follow the official **latest** documentation consulted on 2026-12-09; compatibility with your server is unverified. Replace `<job-name>` and `<instance-id>` inside the quotes with actual label values. The `up` and `scrape_*` examples use Prometheus-generated scrape metrics. The `http_*` examples are illustrative: verify that your application exports the named counter or classic histogram and labels before using them.

Start with a specific job and a short time range to limit query load. Read-only queries can still consume significant resources; aggregating a large input does not make the input cheap. Do not copy sensitive label values, account data, or trade data into shared notes.

## Target Health

**Inspect scrape status for a job.** A value of `1` means the last scrape succeeded; `0` means it failed. A successful scrape does not prove that the application or trading workflow is healthy.

```promql
up{job="<job-name>"}
```

**Find currently failing targets.** The result contains only series whose latest value is `0`; an empty result does not prove all expected targets exist.

```promql
up{job="<job-name>"} == 0
```

**Count failing targets by job.** A result is the number of currently visible failed scrapes. A job with no failing series may be absent from the result rather than reporting zero.

```promql
count by (job) (up{job="<job-name>"} == 0)
```

**Detect a target with no samples for 10 minutes.** The result is `1` only if no matching `up` samples exist in that window; it does not identify a target whose `up` samples are present but equal to `0`.

```promql
absent_over_time(up{job="<job-name>", instance="<instance-id>"}[10m])
```

**Review scrape success over an hour.** This is the fraction of observed `up` samples equal to `1`, not a guaranteed wall-clock availability percentage. Missing samples are not counted as failures.

```promql
avg_over_time(up{job="<job-name>"}[1h])
```

See [jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/) and [query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/).

## Scrape Diagnostics

**Find slow scrapes.** Results are the latest scrape duration in seconds, ranked in an instant query.

```promql
topk(5, scrape_duration_seconds{job="<job-name>"})
```

**Inspect samples scraped per target.** Compare with the post-relabeling count to investigate changes in scrape volume or metric relabeling.

```promql
scrape_samples_scraped{job="<job-name>"}
```

```promql
scrape_samples_post_metric_relabeling{job="<job-name>"}
```

These are counts from each scrape, not counters. See [automatically generated scrape series](https://prometheus.io/docs/concepts/jobs_instances/#automatically-generated-labels-and-time-series).

## Request Traffic And Errors

The following examples assume `http_requests_total` is a counter with `job` and `status` labels. Metric names and label conventions vary by application.

**Calculate request throughput.** The result is the average requests per second over five minutes, summed across instances of the selected job.

```promql
sum by (job) (rate(http_requests_total{job="<job-name>"}[5m]))
```

**Estimate the number of requests over an hour.** `increase` handles counter resets and extrapolates, so the result can be fractional.

```promql
sum by (job) (increase(http_requests_total{job="<job-name>"}[1h]))
```

**Calculate the HTTP 5xx percentage.** This assumes the `status` label contains HTTP codes and the denominator covers the same request population as the numerator.

```promql
100 * sum by (job) (rate(http_requests_total{job="<job-name>", status=~"5.."}[5m]))
  / sum by (job) (rate(http_requests_total{job="<job-name>"}[5m]))
```

Expected: estimated percentage per job. A missing 5xx series can produce no result, not zero; no traffic can produce `NaN`. Check the underlying series and traffic before interpreting either case as healthy.

**Detect counter resets.** Results indicate resets per matching series over one hour; a restart is one possible cause, but a reset does not prove a restart occurred.

```promql
resets(http_requests_total{job="<job-name>"}[1h])
```

Use `rate` and `increase` only with counters, and calculate the rate before aggregation so resets can be detected per series. See [query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/) and [query examples](https://prometheus.io/docs/prometheus/latest/querying/examples/).

## Request Latency

These examples assume a **classic histogram** named `http_request_duration_seconds` with compatible bucket boundaries across instances. Verify your instrumentation and units first; native histograms use different expressions.

**Estimate the 95th percentile latency per job over five minutes.** The result is in seconds and is an estimate based on histogram buckets.

```promql
histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket{job="<job-name>"}[5m])))
```

**Calculate average request latency per job.** The result is in seconds; no observations can yield `NaN`.

```promql
sum by (job) (rate(http_request_duration_seconds_sum{job="<job-name>"}[5m]))
  / sum by (job) (rate(http_request_duration_seconds_count{job="<job-name>"}[5m]))
```

Keep the `le` label when aggregating classic histogram buckets for quantiles. Do not average precomputed summary quantiles across instances. See [histograms and summaries](https://prometheus.io/docs/practices/histograms/) and [histogram_quantile](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile).

## Reading Results

- An empty result can mean absent or stale series, a label mismatch, no samples in the window, or a filtering comparison; it is not automatically a healthy result or zero.
- Choose a range long enough to contain at least two samples for `rate` and `increase`; adjust it to the scrape interval and incident context.
- Vector arithmetic matches labels. Aggregating both sides to the same dimensions helps avoid unmatched results. Consult the [operator and vector-matching reference](https://prometheus.io/docs/prometheus/latest/querying/operators/).
- Check the relevant dashboard, target configuration, scrape errors, and application health alongside these queries. No example output above was observed from your environment.