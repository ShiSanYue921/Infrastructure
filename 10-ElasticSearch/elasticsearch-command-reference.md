# Elasticsearch Command Reference

Read-only operational checks for technical support. Documentation baseline: Elastic's **current unversioned Elasticsearch API documentation**, consulted 2026-12-10; this does not establish the deployed Elasticsearch version. The deployed version, edition, server OS, hosting model, and cluster topology are unknown; the workspace's concept note does not identify them. Verify the deployed version's documentation and endpoint availability before use. Managed and serverless deployments may restrict infrastructure APIs.

## Before You Start

- Examples assume `curl` in a Bash-compatible shell on a trusted client host, including Bash on Windows if available. They are not PowerShell syntax. Confirm the intended deployment and connectivity before use.
- Replace `<elasticsearch-base-url>` with the approved HTTPS Elasticsearch API URL, including any proxy path prefix and without a trailing slash. Confirm proxy routing and URL-encode any path placeholder as appropriate. Do not assume the Kibana URL is the Elasticsearch API URL.
- Replace `<curl-config-file>` with a securely permissioned, approved curl configuration file containing only the required client authentication and TLS settings. Verify the server certificate; use the approved CA and client certificate when required. Never disable TLS verification or place credentials in URLs, commands, or shared output. Elastic supports API key, basic, and bearer authentication; use the method approved for the deployment. See [API authentication](https://www.elastic.co/docs/api/elasticsearch/authentication).
- When security is enabled, use the least-privileged documented access for each API and confirm proxy permissions. The current API references list `monitor` and/or `manage` cluster privileges for cluster-health and node-information operations; CAT shard inspection also requires monitoring access to the relevant indices. Do not grant `manage` solely for routine reads.
- Check HTTP status and JSON errors; curl without `--fail` can exit successfully for HTTP errors. These checks can consume resources and reveal topology, index names, or configuration. Limit scope and frequency and redact output. A 401 or 403 is an access problem, not a health result.

## Cluster Health

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<elasticsearch-base-url>/_cluster/health'
```

Expected: JSON with `status`, `timed_out`, node counts, and shard counts. Green means all shards are assigned; yellow means primaries are assigned but at least one replica is not; red means at least one primary is unassigned and some data is unavailable. Check `timed_out` and compare node counts with the expected deployment. Green does not prove application or ingestion health. See [cluster health](https://www.elastic.co/docs/api/elasticsearch/operation/operation-cluster-health).

## Node Versions And Configuration

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<elasticsearch-base-url>/_nodes/_all/jvm'
```

Expected: node information including per-node Elasticsearch `version`, roles, and JVM details. Compare returned nodes and versions with the expected inventory; check `_nodes.failed` and failure details before treating the list as complete. Node details can expose internal information. See [node information](https://www.elastic.co/docs/api/elasticsearch/operation/operation-nodes-info).

## Cluster Resource Summary

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<elasticsearch-base-url>/_cluster/stats'
```

Expected: aggregate node and index statistics, including shard counts, storage and JVM information. Check `_nodes.failed` for incomplete results; aggregates can conceal pressure on an individual node. This request collects cluster-wide statistics, so avoid frequent polling on a busy cluster. See [cluster statistics](https://www.elastic.co/docs/api/elasticsearch/operation/operation-cluster-stats).

## Inspect Shard Allocation

Replace `<index-or-data-stream>` with one known, authorized target, encoded for a URL path:

```bash
curl --disable --silent --show-error --include --max-time 30 --config '<curl-config-file>' '<elasticsearch-base-url>/_cat/shards/<index-or-data-stream>?v=true&h=index,shard,prirep,state,node,unassigned.reason'
```

Expected: a human-readable table of shard copies and states such as `STARTED`, `INITIALIZING`, `RELOCATING`, or `UNASSIGNED`. For data streams, rows describe backing indices. `unassigned.reason` describes the last change to an unassigned shard, not necessarily why allocation is currently blocked. CAT APIs are intended for human use, not application integration. See [CAT shards](https://www.elastic.co/docs/api/elasticsearch/operation/operation-cat-shards).

## Verification Limits

Official current documentation was consulted for the endpoints, parameters, privileges, and response semantics above; deployed version, hosting model, routing, permissions, and authentication remain unverified. Examples were not executed and no environment was inspected. For document searches and mappings, see the existing [Elasticsearch query reference](elasticsearch-query-reference.md).