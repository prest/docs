---
description: >-
  pREST or PostgREST? Compare databases, auth, joins, OpenAPI, MCP and request
  syntax, with reasons to choose each. Checked against v2.8.2 and v18.0.
---

# pREST vs PostgREST

Choose **PostgREST** if you run PostgreSQL 15 or newer and want database roles, grants and row level security to decide what each caller can do, with OpenAPI output and nested JSON built from foreign keys. Choose **pREST** if you need MySQL or PostgreSQL 13 and older, several databases behind one server, or a built-in MCP endpoint for AI clients, and you are happy to keep access rules in a config file.

Both are MIT-licensed servers that turn an existing database into a REST API without backend code.

*Last updated: January 1, 2027* · **Versions compared:** pREST v2.8.2 and PostgREST v18.0

The pREST project maintains this page. If something about either project is wrong or out of date, [open an issue](https://github.com/prest/docs/issues).

---

## How do pREST and PostgREST compare?

| | pREST v2.8.2 | PostgREST v18.0 |
|---|---|---|
| Released | December 28, 2026 | December 25, 2026 |
| Language and license | Go, MIT | Haskell, MIT |
| GitHub stars (January 1, 2027) | 4,645 | 27,814 |
| Databases | PostgreSQL 9.5+, TimescaleDB, MySQL 8.0.19+ ([support labels](../databases/README.md)) | PostgreSQL 15+, including extensions such as TimescaleDB. [v16](https://docs.postgrest.org/en/v16/) also supports PostgreSQL 14 |
| Databases per server | [One or many](../get-started/multi-database.md), including PostgreSQL and MySQL together | One. Run one server per database |
| URL shape | `/{database}/{schema}/{table}` | `/{table}`. With several schemas, a header picks the schema |
| Where access rules live | `prest.toml`: [per table, column and user](../get-started/permissions.md) | The database: [roles, grants and row level security](https://docs.postgrest.org/en/v18/explanations/db_authz.html) |
| Row level security | Opt-in: with token checks and [`pg.request_settings`](../get-started/configuring-prest.md#request-settings-in-sql) on, policies can read the token claims. The database role stays the same for every caller | Policies can read the token claims, and each request runs as the database role named in the token |
| Access with default settings | Auth and table restrictions are off, so callers can read and write every table that pREST's database user can, except a few [reserved names](../get-started/permissions.md#reserved-tables-v252) such as `prest_users` | Requests without a token are refused until you set an anonymous role. That role's grants then apply |
| Tokens | Verifies JWTs, and can [issue them](../api-reference/auth.md) from a users table | Verifies JWTs. You issue them from a SQL function or an external service |
| Related tables | [`_join`](../api-reference/advanced-queries.md#join) with explicit columns, flat rows | [Resource embedding](https://docs.postgrest.org/en/v18/references/api/resource_embedding.html) from foreign keys, nested JSON |
| Custom SQL | [SQL template files](../api-reference/custom-queries.md) served at `/_QUERIES` | [Database functions](https://docs.postgrest.org/en/v18/references/api/functions.html) served at `/rpc`, and views |
| Upsert | Needs a custom SQL route | Built in, for one row or many |
| `UPDATE` or `DELETE` without a filter | [Refused](../get-started/permissions.md#unscoped-writes-v253) unless you allow it | Runs if the role has the privilege, unless you load [pg-safeupdate](https://docs.postgrest.org/en/v18/integrations/pg-safeupdate.html) |
| Aggregates | On, with `GROUP BY` and `HAVING` | Off by default. Automatic `GROUP BY`, no `HAVING` |
| Vector search (pgvector) | [Query parameters](../api-reference/parameters.md#pgvector-knn-ordering-and-distance-filtering-v240) for nearest-neighbor order and distance filters | Through a database function |
| Rows per read by default | Up to 10,000 | No limit until you set `db-max-rows` |
| After a schema change | New tables are served right away. With `access.restrict` on, add them to `prest.toml` first | Needs a [schema cache reload](https://docs.postgrest.org/en/v18/references/schema_cache.html), which a database trigger can automate |
| OpenAPI | No ([#426](https://github.com/prest/prest/issues/426) is open) | [Built in](https://docs.postgrest.org/en/v18/references/api/openapi.html) (OpenAPI 2.0), served at `/` |
| MCP for AI clients | Built in, [read-only, at `/_mcp`](../get-started/mcp-over-http.md) | Not built in. Separate MCP servers exist, such as [mcp-server-postgrest](https://github.com/supabase-community/supabase-mcp/tree/main/packages/mcp-server-postgrest) |
| Web UI | [Studio](../get-started/prest-studio.md), read-only, in the binary | Not built in. The OpenAPI output works with Swagger UI |
| Response formats | JSON, XML, CSV, MessagePack | JSON, CSV, GeoJSON (with PostGIS), and custom types you define in SQL |
| Metrics | OpenTelemetry (opt-in) | Prometheus endpoint (opt-in) |
| Extending the server | Go plugins | SQL functions, including one that runs before each request |

---

## Choose PostgREST if

- **You want the database to be the authority on access.** [PostgREST's documentation](https://docs.postgrest.org/en/v18/) puts it this way: "The structural constraints and permissions in the database determine the API endpoints and operations." Each request runs as the database role in the caller's token, so the same grants and policies protect the API and every other client of that database.
- **You need an OpenAPI description.** PostgREST generates it from your schema and your SQL comments, limited to what the caller's role can use. You can feed it to Swagger UI or a client generator.
- **You read nested data.** One request can return authors with their books as nested JSON. PostgREST works out the join from the foreign key.
- **You keep logic in PostgreSQL functions.** Each function in the exposed schema that the role can execute becomes an endpoint, with the same filters as a table when it returns rows.
- **You need upserts or a wider set of filters.** Upserts, regular expressions, range operators and nested `and`/`or` logic are built in.
- **You want a larger ecosystem.** PostgREST has about six times as many GitHub stars, and its documentation lists [client libraries](https://docs.postgrest.org/en/v18/ecosystem.html#client-side-libraries) for JavaScript, Python, Go, Swift, Kotlin, Rust and other languages.

## Choose pREST if

- **You use MySQL, or PostgreSQL 13 and older.** pREST runs on MySQL 8.0.19+ and PostgreSQL 9.5+. For PostgreSQL 14, PostgREST v16 is also an option. Some features differ on [MySQL](../databases/mysql.md).
- **You have several databases.** One pREST server can route to many databases by alias, each with its own host and credentials, and can mix PostgreSQL and MySQL.
- **You want AI clients to read your data.** The [MCP endpoint](../get-started/mcp-over-http.md) is part of the server and follows the same token and table rules as the REST API. It can list tables, describe columns and read rows. It can't write.
- **You can't, or don't want to, change the database.** Access rules sit in `prest.toml` and custom SQL sits in files, so you don't have to create roles, views or functions.
- **You want login and a UI included.** pREST can issue tokens from an existing users table, and Studio lets you browse tables and try requests.
- **Your team writes Go.** You can add endpoints and middleware as [plugins](../plugins/README.md).

---

## What do the same requests look like?

These examples use a database named `shop` with two tables in the `public` schema: `authors` and `books`, where `books.author_id` references `authors.id`. We ran each pair against the same PostgreSQL 17 database with pREST v2.8.2 and PostgREST v18.0.

### Filter, sort and limit

Books from 1970 onwards, newest first, two rows:

```http
# pREST
GET /shop/public/books?year=$gte.1970&_select=id,title&_order=-year&_page_size=2

# PostgREST
GET /books?year=gte.1970&select=id,title&order=year.desc&limit=2
```

### Read related rows

Each book with its author's name:

```http
# pREST
GET /shop/public/books?_join=left:authors:books.author_id:$eq:authors.id&_select=books.title,authors.name

# PostgREST
GET /books?select=title,authors(name)
```

The responses have different shapes. This is one row from each:

```json
[{"name": "Octavia E. Butler", "title": "Kindred"}]
```

```json
[{"title": "Kindred", "authors": {"name": "Octavia E. Butler"}}]
```

The first is pREST and the second is PostgREST. PostgREST can also go the other way, `GET /authors?select=name,books(title)`, and return each author with a list of books. In pREST, that shape needs a [custom query](../api-reference/custom-queries.md).

### Insert a row

```http
# pREST: returns the new row
POST /shop/public/books
Content-Type: application/json

{"title": "Fledgling", "year": 2005, "author_id": 2}

# PostgREST: returns the new row because of the Prefer header
POST /books
Content-Type: application/json
Prefer: return=representation

{"title": "Fledgling", "year": 2005, "author_id": 2}
```

### Update a row and return it

```http
# pREST
PATCH /shop/public/books?id=$eq.1&_returning=*
Content-Type: application/json

{"price": 9.99}

# PostgREST
PATCH /books?id=eq.1
Content-Type: application/json
Prefer: return=representation

{"price": 9.99}
```

### Run your own SQL

In pREST, save a file named `reports/books_since.read.sql` in the [queries folder](../api-reference/custom-queries.md):

```sql
SELECT * FROM books WHERE year >= {{sqlVal "since"}}::int ORDER BY year
```

In PostgREST, create a function in the database:

```sql
CREATE FUNCTION books_since(since int) RETURNS SETOF books
LANGUAGE sql STABLE
AS $$ SELECT * FROM books WHERE year >= since ORDER BY year $$;
```

Then call it:

```http
# pREST
GET /_QUERIES/reports/books_since?since=1975

# PostgREST
GET /rpc/books_since?since=1975
```

---

## What are the limitations of pREST?

- **It starts open.** Auth is off and `access.restrict` is `false` by default. Before you expose pREST on a network, turn on [auth](../api-reference/auth.md) and [table permissions](../get-started/permissions.md), and connect with a database user that has limited privileges.
- **It doesn't switch database roles.** Every request to a database uses the same database user. Policies that read token claims work on PostgreSQL and TimescaleDB, once you turn on token checks and `pg.request_settings`. Connect as a role that isn't a superuser, doesn't have `BYPASSRLS` and doesn't own the tables, or PostgreSQL skips the policies. It can't keep policies for different roles apart: if its user belongs to several roles, their policies combine for every caller. MCP requests don't carry the claims, so a policy that depends on them won't recognize the caller there.
- **It has no OpenAPI output.** You write API descriptions and typed clients yourself.
- **It has no realtime subscriptions.** Clients have to poll. PostgREST doesn't include them either.
- **It has no nested embedding, upsert or function endpoints.** Each of these needs a custom SQL route.
- **MySQL has fewer features than PostgreSQL.** For example, there is no `FULL` join, full-text filter or array operator. See the [MySQL limitations](../databases/mysql.md#known-limitations).
- **Large reads stop at 10,000 rows without saying so.** Page through the table, or raise `http.max_rows`. See [Paging](../api-reference/parameters.md#paging-v282).

## What about security advisories?

As of January 1, 2027, pREST has 40 [published security advisories](https://github.com/prest/prest/security/advisories) on GitHub. Five are critical, and 38 of the 40 were published since July 2026. GitHub's API returned none for [PostgREST](https://github.com/PostgREST/postgrest/security/advisories).

These counts don't show that either project is safer. They also depend on how much review each project gets and how it reports what it finds. Read the pREST advisories before you choose it, run the [latest release](../releases/README.md), and follow the setup steps in [Request security](../get-started/request-security.md).

---

## FAQ

### Is pREST a fork or a port of PostgREST?

No. They are separate projects with separate code, pREST in Go and PostgREST in Haskell. Their URLs and parameters differ, so a client written for one doesn't work with the other unchanged. To move, see [Migrate from PostgREST to pREST](../tutorials/migrate-from-postgrest.md).

### Does PostgREST support MySQL?

No. PostgREST is built for PostgreSQL. pREST supports MySQL 8.0.19+ through a [separate adapter](../databases/mysql.md).

### Does pREST or PostgREST have an MCP server?

pREST includes a read-only MCP endpoint at `/_mcp`. PostgREST doesn't include one, but you can run a separate MCP server in front of it.

### Which one is faster?

We have no benchmark that compares them, so this page makes no speed claim. PostgREST publishes [its own benchmarks](https://github.com/PostgREST/postgrest-benchmark). Test both with your own schema and queries.

### Can I run both on the same database?

Yes, on PostgreSQL 15 or newer. They are separate processes and can serve the same tables. Each applies its own access rules, so a table you restrict in `prest.toml` can still be open through PostgREST if its role has the grant. The reverse also applies: if pREST connects as a superuser, a role with `BYPASSRLS` or the table owner, it skips row level security policies that PostgREST's roles obey.

---

## Related

- [Migrate from PostgREST to pREST](../tutorials/migrate-from-postgrest.md)
- [Databases](../databases/README.md)
- [Key features](prestd-key-features.md)
- [Get pREST](../get-prest/README.md)
- [API Reference](../api-reference/README.md)
- [Permissions](../get-started/permissions.md)
- [MCP over HTTP](../get-started/mcp-over-http.md)
- [Acronyms](acronyms.md) ([REST](acronyms.md#rest), [MCP](acronyms.md#mcp), [JWT](acronyms.md#jwt), [SQL](acronyms.md#sql))
- [PostgREST documentation](https://docs.postgrest.org/en/v18/)
