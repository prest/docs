---
description: >-
  pREST API reference — REST (Representational State Transfer) HTTP endpoints
  that map to SQL on the native PostgreSQL adapter (and certified engines).
---

# API Reference

**pREST** generates HTTP APIs from your database catalog. Today the **native** dialect is PostgreSQL (and Postgres-compatible engines documented under [Databases](../databases/README.md)). This reference covers endpoints, parameters, auth, and advanced query patterns.

## What is REST?

**REST (Representational State Transfer)** is an [architectural style](https://developer.mozilla.org/en-US/docs/Glossary/REST) for building APIs over HTTP. pREST exposes your SQL tables as REST resources at `/{database}/{schema}/{table}`, mapping standard verbs to CRUD on the same server as MCP.

Application backends, mobile and web clients, and any HTTP client that needs CRUD on SQL tables use that surface. This reference documents the endpoints below; see also [Parameters](parameters.md) and [Auth](auth.md).

_**prestd**_ implements HTTP verbs that map to SQL data operations on the connected engine.

### GET

> SQL `SELECT` (PostgreSQL dialect mapping)

| Endpoints                           | Description                                               |
| ----------------------------------- | --------------------------------------------------------- |
| `/_health`                          | Liveness probe — pings default database                 |
| `/_ready`                           | Readiness probe — pings default database and all registered aliases |
| `/_mcp`                             | MCP discovery — server metadata and available read-only tools ([guide](../get-started/mcp-over-http.md), [stdio adapter](../ai/install-prest-mcp.md)) |
| `/databases`                        | List served databases (registry aliases, or `pg.database` + `pg.allowed_databases`) |
| `/schemas`                          | List all schemas                                          |
| `/tables`                           | List all tables                                           |
| `/show/{DATABASE}/{SCHEMA}/{TABLE}` | Lists table structure: the table's fields, or only those you may read with `[access] restrict = true` (v2.8.0) |
| `/{DATABASE}/{SCHEMA}`              | Lists table tables - find by schema                       |
| `/{DATABASE}/{SCHEMA}/{TABLE}`      | List rows, up to `http.max_rows` (default `10000`, v2.8.2). Use `_page` and `_page_size` to get the rest. See [Parameters](parameters.md#paging-v282) |
| `/{DATABASE}/{SCHEMA}/{VIEW}`       | List rows, up to `http.max_rows` (default `10000`, v2.8.2), find by database, schema and view |

With `auth.enabled = true`, the catalog routes (`/databases`, `/schemas`, `/tables`, `/{DATABASE}/{SCHEMA}`) and `/show/...` require a bearer token and follow table ACL, like CRUD (v2.5.2). pREST's own `prest_users` and `prest_queries` tables are never served. See [Auth — Routes that require auth](auth.md#routes-that-require-auth-v252) and [Permissions — Reserved tables](../get-started/permissions.md#reserved-tables-v252).

### POST

| Endpoints | Description |
| --------- | ----------- |
| `/_mcp` | MCP JSON-RPC — `initialize`, `tools/list`, `tools/call` ([guide](../get-started/mcp-over-http.md), [stdio adapter](../ai/install-prest-mcp.md)) |

> SQL `INSERT` (PostgreSQL dialect mapping)

```
/{DATABASE}/{SCHEMA}/{TABLE}
```

**JSON DATA:**

```
{
    "FIELD1": "string value",
    "FIELD2": 1234567890
}
```

With `[access] restrict = true`, the body may set only the columns in the table's `fields`, and the response shows only the columns you may read (v2.5.3). See [Permissions — Column permissions](../get-started/permissions.md#column-permissions-fields).

### PATCH and PUT

> SQL `UPDATE` (PostgreSQL dialect mapping)

Using query string to make filter (WHERE), example:

```
/{DATABASE}/{SCHEMA}/{TABLE}?{FIELD NAME}={VALUE}
```

JSON DATA:

```
{
    "FIELD1": "string value",
    "FIELD2": 1234567890,
    "ARRAYFIELD": ["value 1","value 2"]
}
```

From v2.5.3, a `PUT` or `PATCH` with no filter is **400** `refusing PATCH without a WHERE condition: add a filter query parameter`, because it would update every row. See [Permissions — Unscoped writes](../get-started/permissions.md#unscoped-writes-v253).

### DELETE

> SQL `DELETE` (PostgreSQL dialect mapping)

Using query string to make filter (WHERE), example:

```
/{DATABASE}/{SCHEMA}/{TABLE}?{FIELD NAME}={VALUE}
```

From v2.5.3, a `DELETE` with no filter is **400** `refusing DELETE without a WHERE condition: add a filter query parameter`, because it would delete every row. Set `[access] allow_unscoped_writes = true` to allow it. See [Permissions — Unscoped writes](../get-started/permissions.md#unscoped-writes-v253).

### Related

- [Databases](../databases/README.md)
- [Acronyms](../prestd/acronyms.md) ([REST](../prestd/acronyms.md#rest), [MCP](../prestd/acronyms.md#mcp))
- [Parameters](parameters.md)
- [MCP over HTTP](../get-started/mcp-over-http.md)
- [Auth](auth.md)
- [Permissions](../get-started/permissions.md)
