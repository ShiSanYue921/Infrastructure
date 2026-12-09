# Elasticsearch Query Reference

Read-only queries for technical support, based on Elastic's current, unversioned Elasticsearch and Kibana documentation. The deployed Elasticsearch version, operating system, deployment model, and field mappings are unknown; compatibility with the deployed version is unverified. Consult the documentation for that version before use.

## Before You Start

- Run each example in **Kibana Dev Tools > Console**, connected to the intended Elasticsearch deployment. These are Console HTTP requests, not shell commands; the client operating system and shell do not affect their syntax. Confirm the target deployment before running a request.
- Replace every angle-bracket placeholder with a valid value. In request paths, replace the entire placeholder with the index, alias, or data stream name. In JSON, keep quotes around string values and escape special characters as JSON requires. Field names and values are examples, not claims about the deployed schema.
- When security is enabled, searches and counts require the `read` index privilege; mapping requests require `view_index_metadata`. Kibana access also requires appropriate access to Dev Tools. Use the team's approved authentication and TLS configuration.
- Start with a narrow index and time range. Read-only searches and aggregations still consume cluster resources; large result windows, broad searches, and high-cardinality aggregations can affect production performance.
- Search results can contain sensitive logs or business data. Limit returned fields and do not paste credentials, tokens, private keys, account data, or trade data into notes or incident reports.
- Check `timed_out` and `_shards.failed` in search responses. A successful response may be partial. For `hits.total`, `relation: "gte"` means the value is a lower bound, while `"eq"` means it is exact. Search results are near-real-time and may not immediately include newly indexed changes.

See [Console](https://www.elastic.co/docs/explore-analyze/query-filter/tools/console), [Search API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-search), and [Query DSL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/querydsl).

## Check Field Mappings

Inspect the target mapping before selecting fields, sorts, or aggregations:

```console
GET /<index-or-alias>/_mapping
```

Expected: mappings for the target indices. Confirm the field names and types, such as `text`, `keyword`, `date`, and numeric fields. A `.keyword` subfield is not guaranteed to exist. For a data stream, the response describes its backing indices. See [get mapping](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-get-mapping).

## Find Documents

### Sample documents

Inspect a small set of documents and only the selected source fields:

```console
GET /<index-or-alias>/_search
{
  "size": 10,
  "_source": ["<field-one>", "<field-two>"],
  "query": { "match_all": {} }
}
```

Expected: up to 10 hits in `hits.hits`, with the requested `_source` fields when available. Without an explicit sort, this is not necessarily the newest set of documents.

### Search analyzed text

Find documents containing matching analyzed text:

```console
GET /<index-or-alias>/_search
{
  "size": 10,
  "query": {
    "match": {
      "<text-field>": {
        "query": "<search-text>",
        "operator": "and"
      }
    }
  }
}
```

Expected: hits matching all analyzed query terms, subject to the field's analyzer. This is not a literal substring search. See [match query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-match-query).

### Match an exact value

Find a specific value in a mapped keyword field:

```console
GET /<index-or-alias>/_search
{
  "size": 10,
  "query": {
    "term": { "<keyword-field>": "<exact-value>" }
  }
}
```

Expected: hits containing the exact indexed term. Check the field mapping and any normalizer; avoid `term` on analyzed `text` fields. See [term query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-term-query).

### Combine text, exact value, and time

Investigate matching messages for one service within the last hour:

```console
GET /<index-or-alias>/_search
{
  "size": 20,
  "sort": [{ "<timestamp-field>": "desc" }],
  "query": {
    "bool": {
      "must": [{ "match": { "<text-field>": "<search-text>" } }],
      "filter": [
        { "term": { "<service-keyword-field>": "<service-value>" } },
        { "range": { "<timestamp-field>": { "gte": "now-1h", "lte": "now" } } }
      ]
    }
  }
}
```

Expected: up to 20 matching hits, newest first. The timestamp field must be a sortable date field. `filter` clauses are required but do not contribute to relevance scoring; `now` is evaluated in UTC. See [bool query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-bool-query) and [range query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-range-query).

### Find missing indexed values

Identify documents without an indexed value for a field:

```console
GET /<index-or-alias>/_search
{
  "size": 10,
  "query": {
    "bool": {
      "must_not": { "exists": { "field": "<field-name>" } }
    }
  }
}
```

Expected: hits without an indexed value for the field. This does not necessarily mean the field is absent from `_source`: nulls, ignored values, and mapping settings can also prevent an indexed value. Empty strings can count as existing. See [exists query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-exists-query).

## Count And Paginate

### Count matching documents

Count documents for an exact value without retrieving hits:

```console
POST /<index-or-alias>/_count
{
  "query": { "term": { "<keyword-field>": "<exact-value>" } }
}
```

Expected: `count` and shard information. Check `_shards.failed` before relying on the count. See [count API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-count).

### Request a small page

Skip the first 10 hits and return the next 10, sorted by a date field and a unique sortable tie-breaker field:

```console
GET /<index-or-alias>/_search
{
  "from": 10,
  "size": 10,
  "sort": [
    { "<timestamp-field>": "desc" },
    { "<unique-sortable-field>": "asc" }
  ],
  "query": { "match_all": {} }
}
```

Expected: up to 10 hits after the first page. The tie-breaker must have a unique sortable value per document. Changes between requests can still cause missed or repeated hits. Deep `from`/`size` pages consume resources and are limited to 10,000 hits by default; for larger, consistent result sets use `search_after` with a point in time, following the [pagination guide](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results).

## Summarize Results

### Most frequent values

Find the most frequent values of a keyword field during the last hour:

```console
GET /<index-or-alias>/_search
{
  "size": 0,
  "query": { "range": { "<timestamp-field>": { "gte": "now-1h", "lte": "now" } } },
  "aggs": {
    "top_values": { "terms": { "field": "<keyword-field>", "size": 10 } }
  }
}
```

Expected: `aggregations.top_values.buckets` with terms and document counts, without document hits. Counts can be approximate across shards; check `doc_count_error_upper_bound` and `sum_other_doc_count`. This returns top values, not necessarily every value. See [terms aggregation](https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-terms-aggregation).

### Activity over time

Count documents per five-minute interval over the last hour:

```console
GET /<index-or-alias>/_search
{
  "size": 0,
  "query": { "range": { "<timestamp-field>": { "gte": "now-1h", "lte": "now" } } },
  "aggs": {
    "events_over_time": {
      "date_histogram": { "field": "<timestamp-field>", "fixed_interval": "5m" }
    }
  }
}
```

Expected: timestamp buckets and `doc_count` in `aggregations.events_over_time.buckets`. Buckets default to UTC; boundary buckets may cover only part of the selected hour. Empty buckets outside the first and last matching bucket are not guaranteed. Verify `fixed_interval` support in the deployed version. See [date histogram](https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-datehistogram-aggregation).

### Numeric statistics

Summarize a numeric field over the last hour:

```console
GET /<index-or-alias>/_search
{
  "size": 0,
  "query": { "range": { "<timestamp-field>": { "gte": "now-1h", "lte": "now" } } },
  "aggs": {
    "field_stats": { "stats": { "field": "<numeric-field>" } }
  }
}
```

Expected: `count`, `min`, `max`, `avg`, and `sum` under `aggregations.field_stats`. Missing field values are excluded; the count is of numeric values, not necessarily documents. See [stats aggregation](https://www.elastic.co/docs/reference/aggregations/search-aggregations-metrics-stats-aggregation).