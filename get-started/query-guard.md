---
description: >-
  Query Guard rejects expensive reads before PostgreSQL runs them: it inspects
  the execution plan and refuses sequential scans, high cost or row estimates,
  too many joins and reads with no index.
---

# Query Guard

Turn on `[query_guard]` to refuse expensive reads before the database runs them. Query Guard inspects the **execution plan** of each generated read and answers `422` when the plan breaks a rule you configured. It is off by default.

{% hint style="warning" %}
**Requires prest `main` (unreleased).** Query Guard ships with [#1012](https://github.com/prest/prest/pull/1012), which is not merged yet. No release tag has it.
{% endhint %}

## Why

[Permissions](permissions.md) answer *who* may read a table. They say nothing about *how expensive* the read is.

When you expose _**prestd**_ to third parties (vendors, BI tools, [AI agents](../ai/README.md)), a client filtering an unindexed column over a table with millions of rows produces repeated sequential scans and real database load. Without Query Guard the only defence is hand-writing [custom queries](../api-reference/custom-queries.md) for every endpoint.

## How it works

1. _**prestd**_ generates the SQL for the request as usual.
2. Before running it, the statement is planned with `EXPLAIN (FORMAT JSON, VERBOSE)`.
3. The plan is matched against the policy of the database the request targets.
4. A violation answers `422 Unprocessable Entity`. Anything else runs unchanged.

`EXPLAIN ANALYZE` is never used, so the statement is planned but **not executed** during the check.

Accepted reads pay one extra planning round trip. A database whose policy has no rule is not planned at all.

With [`pg.request_settings`](configuring-prest.md#request-settings-in-sql) on, the `EXPLAIN` runs in a transaction that applies the request settings first, so the plan is checked under the same row-level security context as the read.

## Rejection response

```json
{
  "error": "query rejected by Query Guard",
  "reason": "Sequential Scan detected.",
  "rule": "reject_seq_scan"
}
```

`422` is used deliberately: the request is well-formed and authorized (otherwise it would be `400` or `403`), but its execution plan is not acceptable.

The `reason` never names a table. The plan reports the relation that is actually scanned, which for a view is the base table behind it, so the relation goes to the [server log](#observability) instead. Use `rule` to tell which limit was hit.

On [MCP](mcp-over-http.md), a rejected `prest.select_table` call answers HTTP `422` with a JSON-RPC error whose `data` is the same object.

## Configuration

### TOML

```toml
[query_guard]
enabled = true                    # master switch, default false

reject_seq_scan = true            # refuse sequential scans
reject_parallel_seq_scan = true   # refuse parallel sequential scans
max_cost = 50000                  # estimated total cost ceiling (0 = no limit)
max_rows = 100000                 # estimated returned rows ceiling (0 = no limit)
require_index_usage = true        # plan must contain at least one index scan
max_joins = 3                     # join nodes ceiling (0 = no limit)
allow_tables = ["lookup", "public.countries"]
```

### Environment variables

| var | default | description |
| --- | ------- | ----------- |
| `PREST_QUERY_GUARD_ENABLED` | `false` | master switch |
| `PREST_QUERY_GUARD_REJECT_SEQ_SCAN` | `false` | refuse plans containing a sequential scan |
| `PREST_QUERY_GUARD_REJECT_PARALLEL_SEQ_SCAN` | `false` | refuse parallel sequential scans |
| `PREST_QUERY_GUARD_MAX_COST` | `0` | ceiling on the estimated total cost (`0` disables) |
| `PREST_QUERY_GUARD_MAX_ROWS` | `0` | ceiling on the estimated returned rows (`0` disables) |
| `PREST_QUERY_GUARD_REQUIRE_INDEX_USAGE` | `false` | plan must contain at least one index scan |
| `PREST_QUERY_GUARD_MAX_JOINS` | `0` | ceiling on join nodes in the plan (`0` disables) |
| `PREST_QUERY_GUARD_ALLOW_TABLES` | empty | comma-separated relations exempt from the scan rules, for example `lookup,public.countries` |

A negative limit logs a warning and is treated as "no limit" instead of rejecting every query. A limit that is not a finite number logs a warning and is ignored, so the limit keeps the value it inherits. Enabling the guard with no rule logs a warning and rejects nothing.

[Per-database policies](#per-database-policies) are set in TOML only.

## Rules

| Rule | Refuses |
| ---- | ------- |
| `reject_seq_scan` | Any sequential scan, parallel ones included |
| `reject_parallel_seq_scan` | Parallel sequential scans specifically |
| `max_cost` | Plans whose **root** estimated total cost exceeds the ceiling |
| `max_rows` | Plans whose **root** estimated row count exceeds the ceiling |
| `require_index_usage` | Plans with no index scan at all |
| `max_joins` | Plans with more join nodes than allowed |

Scan rules are evaluated before cost rules, so the reported `rule` points at the actual cause.

### What the rules do not cover

- **`max_cost` and `max_rows` read the top plan node.** `max_rows` is the number of rows the query *returns*, not the rows it examines. A `_count` returns one row and never trips it, and the `LIMIT` added by `_page_size` lowers both estimates. Use `reject_seq_scan` to refuse the scan itself.
- **`require_index_usage` is satisfied by one index scan anywhere in the plan.** A join with one indexed side and one full scan passes. To refuse every full scan, set `reject_seq_scan` and `reject_parallel_seq_scan`.
- **Estimates come from the planner's statistics.** Stale statistics give wrong costs and row counts, so keep `ANALYZE` running on guarded tables.

### allow_tables

Relations listed in `allow_tables` are exempt from the **scan rules** (`reject_seq_scan`, `reject_parallel_seq_scan`, `require_index_usage`). Use it for small lookup tables where a full scan is cheaper than an index:

```toml
allow_tables = ["currencies", "public.countries"]
```

| Entry | Matches |
| ----- | ------- |
| `currencies` | a relation named `currencies` in **every** schema |
| `public.countries` | `countries` in the `public` schema only |

Names are matched case-insensitively. Prefer the `schema.table` form when the same name exists in several schemas.

Cost, row and join ceilings still apply to allowed tables: they are properties of the whole query, not of one table.

{% hint style="info" %}
The entry is matched against the relation the plan scans. A partitioned table appears as its partitions and a TimescaleDB hypertable as its chunks, so listing the parent does not exempt them. Tracked in [#1195](https://github.com/prest/prest/issues/1195).
{% endhint %}

## Per-database policies

With [multi-database](multi-database.md) deployments, each alias can relax or tighten the default policy. An override **starts from the settings above and replaces only the keys it declares**:

```toml
[query_guard]
enabled = true
reject_seq_scan = true
max_cost = 50000

# analytics keeps the other settings from above,
# but allows sequential scans and a higher cost ceiling
[query_guard.databases.analytics]
reject_seq_scan = false
max_cost = 200000
```

Alias names are matched case-insensitively. For that reason _**prestd**_ refuses to start with the guard on when two served aliases differ only by case, such as `analytics` and `Analytics`: they would share one override. Per-schema and per-table policies are not available; see [#1196](https://github.com/prest/prest/issues/1196).

## What is checked

| Path | Guarded |
| ---- | ------- |
| `GET /{database}/{schema}/{table}`, including views and `_count` | ✅ |
| MCP `prest.select_table` tool ([MCP over HTTP](mcp-over-http.md)) | ✅ |
| `POST` / `PUT` / `PATCH` / `DELETE` on tables | ❌ |
| `/auth` | ❌ |
| Catalog and listing endpoints (`/databases`, `/schemas`, `/tables`) | ❌ |
| [Custom queries](../api-reference/custom-queries.md) (`/_QUERIES`) | ❌ |

Only reads generated from a client request are checked. Auth, catalog and custom-query SQL is written by _**prestd**_ or by you, not by API clients. Checking it would, for example, break login on a `prest_users` table without an index.

{% hint style="warning" %}
Writes are not planned. That includes `PUT`, `PATCH` and `DELETE`, whose filter comes from the client and can scan a whole table. Tracked in [#1194](https://github.com/prest/prest/issues/1194).
{% endhint %}

## Requirements and startup behavior

Query Guard needs an adapter that can produce execution plans. The [PostgreSQL](../databases/postgresql.md) and [TimescaleDB](../databases/timescaledb.md) adapters can. The [MySQL](../databases/mysql.md) adapter cannot.

Other engines that run on the PostgreSQL adapter pass the startup check, but Query Guard is not tested on them. If the engine cannot answer `EXPLAIN (FORMAT JSON, VERBOSE)`, every guarded read is blocked.

{% hint style="info" %}
_**prestd**_ **fails to start** when Query Guard is enabled and a served database has at least one rule but its adapter cannot plan queries. The error names the database. This is deliberate: it is safer than serving an installation that believes it is protected, and it is an exception to [configuration resilience](configuring-prest.md#configuration-resilience).
{% endhint %}

To serve such a database next to guarded ones, turn every rule off for its alias:

```toml
[query_guard.databases.legacy-mysql]
reject_seq_scan = false
reject_parallel_seq_scan = false
require_index_usage = false
max_cost = 0
max_rows = 0
max_joins = 0
```

When planning itself fails, for example because the relation does not exist, the read is blocked and answered as a database error, not as `422`: nothing was matched against the policy.

## Observability

Each rejection is logged once at `warn` level with the rule, the reason, the schema-qualified relation, the plan estimates and a compact plan shape:

```json
{"level":"WARN","msg":"query rejected by Query Guard","database":"analytics","rule":"reject_seq_scan","reason":"Sequential Scan detected.","relation":"public.orders","estimated_cost":18342.5,"estimated_rows":981230,"plan":"Limit -> Seq Scan(public.orders)"}
```

The SQL text is **not** logged: it carries user-supplied values. See [Logging](configuring-prest.md#logging) for the log level. Metrics are not exported yet; see [#1197](https://github.com/prest/prest/issues/1197).

## Tuning the policy

Start permissive and tighten:

1. Enable with `max_cost` only, set generously, and watch the rejection logs.
2. Lower `max_cost` until it matches what your database can absorb.
3. Add `reject_seq_scan` once you know which tables legitimately need full scans, and list those in `allow_tables`.
4. Add `max_joins` if clients can use `_join`.

To see the plan Query Guard evaluates for a read your clients run today, ask PostgreSQL directly:

```sql
EXPLAIN (FORMAT JSON, VERBOSE) SELECT "id", "name" FROM "public"."orders" WHERE "status" = 'open';
```

The `Total Cost` and `Plan Rows` of the top node are the values `max_cost` and `max_rows` compare against. `Schema` and `Relation Name` are what `allow_tables` matches.

## Related

- [Configuring pREST](configuring-prest.md)
- [Permissions](permissions.md)
- [Request security](request-security.md): rate limits and payload inspection with `[guard]`, a separate feature
- [Multi-database](multi-database.md)
- [MCP over HTTP](mcp-over-http.md)
- [Read-only PostgreSQL for AI](../ai/read-only-postgres.md)
- [Custom Queries](../api-reference/custom-queries.md)
- [Acronyms](../prestd/acronyms.md)
