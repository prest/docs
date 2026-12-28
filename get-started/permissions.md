---
description: How to manage tables read/writes
---

# Permissions

This guide will allow you to understand how `pREST` to understand and manage your table's permission management and how you can tailor it to your needs by using the  `prest.toml` file.&#x20;

## Restrict mode

The `prest.toml` file allows you to configure each table's read/write/delete permissions.

```toml
[access]
restrict = true  # can access only the tables listed below
```

`restrict = false`: (default) The pREST will serve in public mode. You can write/read/delete every data without configuring permissions.

`restrict = true`: you need to configure the permissions of all tables.

The same rules apply to `/show/{database}/{schema}/{table}` from v2.5.2: with `restrict = true`, a table not granted `read` is **401** there as it is on CRUD ([GHSA-fhf5-m388-4w4p](https://github.com/prest/prest/security/advisories/GHSA-fhf5-m388-4w4p)).

From [v2.8.2](../releases/v2.8.2.md), the other catalog routes list only what the caller may read. Before, they listed every table and schema. With `restrict = true`:

| Route | Response |
| --- | --- |
| `/tables`, `/{database}/{schema}` | **200**, listing only the tables the caller may read |
| `/schemas` | **200**, listing only the schemas that have at least one readable table |
| `/databases` | **200**, not filtered by table permissions |
| `/show/{database}/{schema}/{table}` | **200** with the permitted columns, or **401** `authorization required` for a table not granted `read` |

These listings also accept fewer columns in filters and `_order`, and answer **400** `unsupported listing filter` for the rest. See [Filters on catalog listings](../api-reference/parameters.md#filters-on-catalog-listings-v282).

See [Security fixes in v2.8.2](../releases/v2.8.2.md#security-fixes) for the advisory.

## Ignore table

If you need to ignore restricted access mode for some tables, you can use the `ignore_table` option, it receives a string list with the names of the tables to be _"ignored"_, by **default,** is an empty list `[]`.

```toml
[access]
restrict = true
ignore_table = ["news"]
```

## Unscoped writes (v2.5.3)

From v2.5.3 ([GHSA-r867-ghgv-mrp9](https://github.com/prest/prest/security/advisories/GHSA-r867-ghgv-mrp9)), `DELETE`, `PUT`, and `PATCH` on `/{database}/{schema}/{table}` need at least one filter in the query string. Without one there is no SQL `WHERE`, so the statement would hit every row in the table. The request is refused before it runs:

```
DELETE /db/public/orders
```

```json
{"error":"refusing DELETE without a WHERE condition: add a filter query parameter"}
```

- The status is **400**, with `PUT` or `PATCH` in the message for those methods.
- This applies whatever `restrict` is set to.
- Parameters such as `_returning` or `_page` are not filters. `DELETE /db/public/orders?_returning=id` is still refused.
- To change every row on purpose, use a filter that matches every row, for example `?id=$notnull`.

To allow writes with no filter again, as before v2.5.3:

```toml
[access]
allow_unscoped_writes = true  # env: PREST_ACCESS_ALLOW_UNSCOPED_WRITES=true
```

With this on, `DELETE /db/public/orders` with no filter deletes every row in `orders`.

## Reserved tables (v2.5.2)

pREST's own control-plane tables are never reachable through data routes, whatever `restrict`, `ignore_table`, or per-user rules say — and even when auth or database-backed queries are turned off ([GHSA-2x9q-r7j9-g85f](https://github.com/prest/prest/security/advisories/GHSA-2x9q-r7j9-g85f)). The names are matched case-insensitively, in any schema:

- `prest_queries` — stored [custom queries](../api-reference/custom-queries.md#database-backed-storage-v220)
- `prest_users` — [auth](../api-reference/auth.md) users
- the configured `queries.table`
- the configured `auth.table` (`PREST_AUTH_TABLE`)

| Request | Response |
|---------|----------|
| Any method on `/{database}/{schema}/{reserved}`, `/batch/...`, or `/show/...` | **401** `{"error":"authorization required"}`, even with an admin token |
| `_join` that targets a reserved table | **400** `{"error":"table is reserved for pREST internal use"}` |
| MCP `select_table` / `describe_table` | JSON-RPC permission error |

Manage stored queries through the [`/_QUERIES/registry` API](../api-reference/custom-queries.md#registry-api) and users with SQL or `prestd migrate`. There is no opt-out: if an application table has one of these names, rename it.

## Table permissions

Example:

```toml
[[access.tables]]
name = "test"
permissions = ["read", "write", "delete"]
fields = ["id", "name"]
```

One rule applies per table. When several `[[access.tables]]` entries name the same table, pREST uses the most specific match (`database` + `schema`, then `schema`, then name only). If two are equally specific, **the last one wins** and the earlier one is ignored: its permissions and fields are not merged in. Put every permission for a table in one entry:

```toml
[access]
restrict = true  # can access only the tables listed below

[[access.tables]]
name = "test"
permissions = ["read", "write"]
fields = ["id", "name"]
```

{% hint style="warning" %}
Splitting a table into one `read` entry and one `write` entry does not work. With the entries below, only the `write` entry applies: `GET /db/public/test` is **401** and only `name` can be written.

```toml
[[access.tables]]
name = "test"
permissions = ["read"]
fields = ["id", "name"]

[[access.tables]]
name = "test"
permissions = ["write"]
fields = ["name"]
```

To give different callers different columns, use [user-level permissions](#user-level-permissions).
{% endhint %}

| attribute   | description                                              |
| ----------- | -------------------------------------------------------- |
| name        | Table name                                               |
| database    | Optional. Database alias when using a registry ([#973](https://github.com/prest/prest/pull/973)) |
| schema      | Optional. Schema name (default matching applies when omitted) |
| permissions | Table permissions. Options: `read`, `write` and `delete` |
| fields      | Columns the rule allows for each operation it grants. See [Column permissions](#column-permissions-fields) |

## Column permissions (`fields`)

With `restrict = true`, a rule's `fields` applies to every operation listed in its `permissions`. `["*"]` allows every column. Leaving `fields` out behaves differently for reads and writes:

| Operation | `fields = ["id", "name"]` | `fields = ["*"]` | No `fields` |
|-----------|---------------------------|------------------|-------------|
| `read` | Only `id` and `name` can be selected, filtered, ordered, grouped, or counted | Every column | No column: `GET` is **400** `you don't have permission for this action, please check the permitted fields for this table` |
| `write` (`POST`, `PUT`, `PATCH`, `/batch`) | The body may set only `id` and `name` (v2.5.3) | Every column | Every column |
| `delete` | Not used: `delete` has no column list | — | — |

A matching [user-level rule](#user-level-permissions) that grants the operation replaces the table rule's `fields` for that user. With `restrict = false`, `fields` is not checked.

### Writes (v2.5.3)

From v2.5.3 ([#1072](https://github.com/prest/prest/pull/1072), [GHSA-h25q-9rmj-646h](https://github.com/prest/prest/security/advisories/GHSA-h25q-9rmj-646h)), a write body that sets a column outside `fields` is rejected before any SQL runs. Before v2.5.3, `fields` was not checked on writes at all, so a caller allowed to write `name` could also set `role` or `is_admin`.

```toml
[access]
restrict = true

[[access.tables]]
name = "accounts"
permissions = ["read", "write", "delete"]
fields = ["id", "name", "email"]
```

```
POST /db/public/accounts
{"name": "ana", "role": "admin"}
```

```json
{"error":"column \"role\" is not writable on this table"}
```

- The status is **400**. Every top-level key of the body is checked, and for `/batch` every key of every record. One disallowed key rejects the whole request, so nothing is written.
- A body that is not valid JSON is **400** `could not parse request body: ...`.
- The check applies to `POST`, `PUT`, `PATCH`, and `POST /batch/...`. The query string of a `PUT` or `PATCH` (its `WHERE` filter) is not checked against the write list. From v2.8.0 it is checked against what the caller may [read](#writes-and-joins-get-the-same-read-check-v280).

### What write responses show (v2.5.3)

A write response shows only the columns the caller may **read**, whichever list allowed the write. This covers the row a `POST` returns, `/batch` responses, and [`_returning`](../api-reference/parameters.md#returning-rows-from-writes-_returning) on `PUT`, `PATCH`, and `DELETE`:

- With `read` fields `["id", "name", "email"]`, an insert returns `{"id":3,"name":"ana","email":"ana@example.com"}`. Other columns, such as a `role` filled in by a column default, are left out.
- With `read` fields `["*"]`, every column is returned.
- A rule that grants `write` without `read` gets `{}` back, so a write-only caller cannot read back what the database filled in.

### Reads: every referenced column is checked (v2.5.3)

From v2.5.3 ([#1083](https://github.com/prest/prest/pull/1083), [GHSA-48r9-g6f9-x3gm](https://github.com/prest/prest/security/advisories/GHSA-48r9-g6f9-x3gm)), every column a read request names must be readable, not only the selected ones. Before, a caller could filter or sort on a hidden column, or `_count` it, and work out its values without ever selecting it.

These parameters are checked:

- Filters, including JSONB, full-text (`:tsquery`), and vector distance (`:vecdist`) filters, and [`_or`](../api-reference/parameters.md#or-clause-filtering)
- `_order`, and the column of `_korder`
- `_count`
- `_groupby`: the grouped columns, the `HAVING` aggregate's column, and the column arguments of functions such as `lower(name)`
- `_time_bucket` on TimescaleDB

```
GET /db/public/accounts?salary=$gt.1000
```

```json
{"error":"column \"salary\" is not readable on this table"}
```

- The status is **403**, and the request does not run.
- `_count=*` names no column, so it is allowed.
- On a [JOIN](#joins-and-restrict-v250), `table.column` is checked against that table's rule. If the queried table allows `["*"]`, a bare column name must also be readable on every joined table, because SQL resolves it to whichever joined table has that column.
- `_select` keeps its existing behavior: columns you may not read are dropped silently, and the request is **400** only when none are left.

### Writes and joins get the same read check (v2.8.0)

From [v2.8.0](../releases/v2.8.0.md), the read check above also covers the places it used to miss ([GHSA-85q4-xhmq-ghr6](https://github.com/prest/prest/security/advisories/GHSA-85q4-xhmq-ghr6), [GHSA-4w7f-9j4w-86gp](https://github.com/prest/prest/security/advisories/GHSA-4w7f-9j4w-86gp), [GHSA-r67c-j9x6-j893](https://github.com/prest/prest/security/advisories/GHSA-r67c-j9x6-j893), [GHSA-vcmj-hc24-8wfw](https://github.com/prest/prest/security/advisories/GHSA-vcmj-hc24-8wfw), [GHSA-p3g9-5vc2-f2f9](https://github.com/prest/prest/security/advisories/GHSA-p3g9-5vc2-f2f9), [GHSA-qf67-3jm6-mqvv](https://github.com/prest/prest/security/advisories/GHSA-qf67-3jm6-mqvv)):

- **Writes.** `PUT`, `PATCH`, and `DELETE` run the same check as `GET` on every filter and `_or` column. A column the caller cannot read is **403** `column "x" is not readable on this table`, so the number of affected rows cannot be used to probe a hidden column. A `write` or `delete` rule does not allow a filter, even on a column in its `fields`. See [Write-only and delete-only callers](#write-only-and-delete-only-callers-v280).
- **References pREST cannot parse.** A filter key or function argument that the check cannot read as a column name, such as a JSONB key with an extra suffix, the `col$config:tsquery` form, a leading `OR ` inside `_or`, an unbalanced quote in a `_groupby` function, or an aggregate in `_select`, is refused with **403** instead of skipped.
- **Every joined table.** Each `_join` table must be readable: a table permission plus at least one readable field. This includes a join used only with `_count`. Otherwise the request is **403** `table "<name>" is not readable`. This replaces the [v2.5.0 behavior](#joins-and-restrict-v250) where an unreadable joined table added no columns but still ran.
- **The `ON` clause.** Both operands of a `_join` `ON` clause must be readable columns, on PostgreSQL, MySQL, and TimescaleDB, even for a plain `$eq`. Otherwise **403**. A clause the SQL builder rejects keeps its **400**.
- **`_select` on a join.** `schema.table.column` is checked against that table's rule, and a dotted entry that names none of the joined tables is refused.
- **`/show/{database}/{schema}/{table}`.** The response lists only the columns the caller may read. With no readable column it is **400** `you don't have permission for this action, please check the permitted fields for this table`.

#### Write-only and delete-only callers (v2.8.0)

With `restrict = true`, a caller who can read no column of a table cannot filter it, and a write with no filter is **400** unless `allow_unscoped_writes` is on. `PUT`, `PATCH`, and `DELETE` therefore need at least one readable column. `POST` is unchanged.

Add `read` to the table's entry, with the filter columns in `fields`. Keep it one entry: [two entries for the same table are not merged](#table-permissions).

```toml
[[access.tables]]
name = "events"
permissions = ["read", "write", "delete"]
fields = ["id", "status"]
```

`DELETE /db/public/events?id=$eq.7` then works, and `?payload=$eq.x` is **403**. Every column in `fields` is now readable as well as writable, so leave out the ones the caller must not see.

### Per-database permissions

When a [database registry](multi-database.md) is active, scope permissions to a specific alias and schema:

```toml
[[access.tables]]
database = "tenant-a"
schema = "public"
name = "users"
permissions = ["read"]
fields = ["id", "name"]
```

Permissions are matched against **alias + schema + table name** when the registry is configured. When `database` is omitted, the rule applies to all aliases.

## JOINs and restrict (v2.5.0)

From v2.5.0 ([#1032](https://github.com/prest/prest/pull/1032), [#1033](https://github.com/prest/prest/pull/1033), fixes [#364](https://github.com/prest/prest/issues/364)), a [`_join`](../api-reference/advanced-queries.md#join) is checked table by table. With `restrict = true`:

- **The queried table** must be readable, or the request is **401** `{"error":"authorization required"}`.
- **Each joined table** goes through the same `[[access.tables]]` and `[[access.users.tables]]` rules for the operation. A readable table adds its permitted `fields`, qualified as `table.column`, or `table.*` when its fields are `["*"]` or it is listed in `ignore_table`.
- **A joined table you cannot read adds no columns, but the JOIN still runs** — it still filters which rows come back. From v2.8.0, the request is **403** `table "<name>" is not readable` instead: see [Writes and joins get the same read check](#writes-and-joins-get-the-same-read-check-v280).
- **Without `_select`**, the response carries the queried table's permitted fields plus every permitted joined table's fields.
- **With `_select`**, a bare name means the queried table; a joined column must be written `table.column` (or `table.*`). Entries you are not permitted to read are dropped silently. If none remain, the request is **400** `you don't have permission for this action, please check the permitted fields for this table`.

With `restrict = false`, `_select` passes through unchanged. In both modes, joining the queried table itself or the same table twice is **400**, and joining a [reserved table](#reserved-tables-v252) is **400**.

Example:

```toml
[access]
restrict = true

[[access.tables]]
name = "friends"
permissions = ["read"]
fields = ["id", "userid"]

[[access.tables]]
name = "users"
permissions = ["read"]
fields = ["id", "name"]

# no entry for "salaries"
```

```
GET /prest/public/friends?_join=inner:users:friends.userid:$eq:users.id&_join=inner:salaries:users.id:$eq:salaries.user_id
```

Returns `friends.id`, `friends.userid`, `users.id`, and `users.name` — only for friends whose user has a `salaries` row. No `salaries` column is returned. From v2.8.0, this request is **403** `table "salaries" is not readable`.

### A bare `_join` table belongs to the requested schema (v2.8.0)

From v2.8.0, `_join=inner:users:...` on `/{database}/{schema}/{table}` reads `{schema}.users`, the table the ACL checks. Before, the SQL left the name unqualified, so PostgreSQL could resolve it through `search_path` to a table of the same name in another schema ([GHSA-69h6-wm35-gwfh](https://github.com/prest/prest/security/advisories/GHSA-69h6-wm35-gwfh)). To join a table of another schema, write `other_schema.users`; with `restrict = true` it needs its own `read` rule. This applies with `restrict = false` too.

### MySQL `_join` across databases (v2.8.0)

In MySQL a schema is a database. A `_join` target qualified with another database, such as `other_db.orders`, is **403** `table "<name>" is not readable` before any SQL is built. Before, only the table rules were checked, so tables in databases pREST does not serve could be read. See [MySQL](../databases/mysql.md).

## User-level permissions

v2 supports per-user table permissions via `[[access.users]]`. The authenticated user's identity (from the JWT `sub` claim or username) is matched against `access.users.name`.

**From v2.8.0,** with `jwt.default = true`, the verified token reaches the ACLs. `access.users.name` matches the token's `UserInfo.username`, or its `sub` claim when `username` is empty. A numeric `sub` keeps its literal text, and any other non-string `sub` makes the token refused. `sub` is unique only per issuer, so trust a single issuer. Before, per-user rules never applied to a caller authenticated by the default JWT middleware ([GHSA-wh3g-mwxc-6g7j](https://github.com/prest/prest/security/advisories/GHSA-wh3g-mwxc-6g7j)). See [Auth](../api-reference/auth.md#jwt-identity-in-the-acls-v280).

User-level table permissions restrict or extend the global `access.tables` rules for that specific user.

Example:

```toml
[access]
restrict = true

[[access.tables]]
name = "read_table"
permissions = ["read"]
fields = ["id", "name", "age", "gender"]

[[access.users]]
name = "foo_read"
[[access.users.tables]]
name = "read_table"
permissions = ["read"]
fields = ["id", "name"]
```

In this example, user `foo_read` can only read the `id` and `name` fields on `read_table`, even if the global table permission allows more fields.

For a comprehensive example with multiple users and permission combinations, see [testdata/prest.toml](https://github.com/prest/prest/blob/main/testdata/prest.toml).

MCP (`/_mcp`, v2.1.0+) inherits the same ACL rules as REST table routes — read tools only see tables and fields your access config allows. See [MCP over HTTP](mcp-over-http.md).

## Example configuration

Configuration example: [prest.toml](https://github.com/prest/prest/blob/main/testdata/prest.toml)

```toml
[auth]
table = "prest_users"  # reserved: not reachable through REST, _join, or MCP (v2.5.2)
username = "username"
password = "password"
metadata = ["first_name", "last_name", "last_login"]

[http]
port = 3000

[cache]
enabled = true

    [[cache.endpoints]]
    endpoint = "/prest/public/test"
    time = 5

[access]
restrict = true  # can access only the tables listed below

    [[access.tables]]
    name = "Reply"
    permissions = ["read", "write", "delete"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "test"
    permissions = ["read", "write", "delete"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "testarray"
    permissions = ["read", "write", "delete"]
    fields = ["id", "data"]

    [[access.tables]]
    name = "test2"
    permissions = ["read", "write", "delete"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "test3"
    permissions = ["read", "write", "delete"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "test4"
    permissions = ["read", "write", "delete"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "test5"
    permissions = ["read", "write", "delete"]
    fields = ["*"]

    [[access.tables]]
    name = "test_readonly_access"
    permissions = ["read"]
    fields = ["id", "name"]

    [[access.tables]]
    name = "test_write_and_delete_access"
    permissions = ["write", "delete"]

    [[access.tables]]
    name = "test_list_only_id"
    permissions = ["read"]
    fields = ["id"]

    [[access.tables]]
    name = "test6"
    permissions = ["read", "write", "delete"]
    fields = ["nuveo", "name"]

    [[access.tables]]
    name = "view_test"
    permissions = ["read"]
    fields = ["player"]

    [[access.tables]]
    name = "test_group_by_table"
    permissions = ["read"]
    fields = ["id", "name", "age", "salary"]
```

## Responses

| Situation | Response |
|-----------|----------|
| Table not granted for the operation (`restrict = true`) | **401** `{"error":"authorization required"}` |
| Reserved table on CRUD, `/batch`, or `/show` (v2.5.2) | **401** `{"error":"authorization required"}` |
| `_join` to a reserved table (v2.5.2) | **400** `{"error":"table is reserved for pREST internal use"}` |
| `_select` with no permitted column left, or no `read` fields configured | **400** `you don't have permission for this action, please check the permitted fields for this table` |
| Filter, `_or`, `_order`, `_count`, or `_groupby` on a column you may not read (v2.5.3) | **403** `{"error":"column \"<name>\" is not readable on this table"}` |
| Filter or `_or` column on `PUT`, `PATCH`, or `DELETE` you may not read; a `_join` `ON` column you may not read; or a filter or function argument that cannot be parsed as a column (v2.8.0) | **403** `{"error":"column \"<name>\" is not readable on this table"}` |
| `_join` to a table you may not read, including with `_count`, or a MySQL `_join` qualified with another database (v2.8.0) | **403** `table "<name>" is not readable` |
| Write body sets a column outside the `write` fields (v2.5.3) | **400** `{"error":"column \"<name>\" is not writable on this table"}` |
| `DELETE`, `PUT`, or `PATCH` with no filter (v2.5.3) | **400** `{"error":"refusing DELETE without a WHERE condition: add a filter query parameter"}` |
| `_join` target with three or more parts (v2.8.0) | **400** `invalid join target`, or **403** `table "<name>" is not readable` when the ACL or MySQL refuses it first |
| Same table joined twice, or joined to itself | **400** `table "<name>" is joined more than once: invalid join clause` |

### `/show` column defaults (v2.8.2)

From [v2.8.2](../releases/v2.8.2.md), `/show` redacts column defaults that are not literals or known keywords and functions. A default such as `now()` is kept. A default such as `nextval(...)` or `md5(...)` comes back as `"redacted"`. A column with no default shows `null`.

## Related

- [Advanced queries — JOIN](../api-reference/advanced-queries.md#join)
- [v2.8.0 release notes](../releases/v2.8.0.md)
- [v2.5.3 release notes](../releases/v2.5.3.md)
- [v2.5.2 release notes](../releases/v2.5.2.md)
- [Multi-database](multi-database.md)
- [MCP over HTTP](mcp-over-http.md)
- [Auth](../api-reference/auth.md)
- [Acronyms](../prestd/acronyms.md) · [ACL](../prestd/acronyms.md#acl) · [MCP](../prestd/acronyms.md#mcp)
