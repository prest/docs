---
description: >-
  Changes merged to prest main after v2.7.0 — not in a tagged release yet.
  Security fixes for jwt.key, JWT identity, the response cache and field ACLs.
---

# Changes since v2.7.0 (unreleased)

[v2.7.0](v2.7.0.md) is the latest tag. This page tracks work merged to `main` **after** it, ahead of the next release. None of it is in v2.7.0 or in `prest/prest:v2.6.0`. Compare: [v2.7.0...main](https://github.com/prest/prest/compare/v2.7.0...main).

Most of these commits are security fixes. Their advisories are not published yet; the IDs below are the ones named in the commits.

| Commit | PR / advisory | Summary |
|--------|---------------|---------|
| `c3188d8` | GHSA-r67c-j9x6-j893 | Both operands of a `_join` ON clause must be readable columns, otherwise **403**, on Postgres, MySQL and TimescaleDB — [Permissions](../get-started/permissions.md) |
| `bcb64fc` | GHSA-vcmj-hc24-8wfw | On a joined query, `_select` with `schema.table.column` is checked against that table's field ACL; a dotted entry that names none of the joined tables is refused — [Permissions](../get-started/permissions.md) |
| `5621bc6` | GHSA-4w7f-9j4w-86gp | The field ACL reads filters the way the SQL builders do; a reference it cannot read as a column is refused with **403** instead of skipped, and every `_join` table must be readable — [Permissions](../get-started/permissions.md) |
| `fdf6e98` | GHSA-85q4-xhmq-ghr6 | `PUT`, `PATCH` and `DELETE` filters and joins get the same read check as `GET` — [Permissions](../get-started/permissions.md) |
| `b611790` | GHSA-wh3g-mwxc-6g7j | The `jwt.default` middleware passes the verified user to `[[access.users]]` and `[[queries.users]]` (`username`, or `sub`), and the response cache runs after auth and the ACL — [Auth](../api-reference/auth.md), [Cache](../get-started/cache.md) |
| `3be18e5` | — | MySQL: a `_join` target qualified with another database is refused with **403** — [MySQL](../databases/mysql.md) |
| `74d62d4` | GHSA-6rr5-r952-c2c2 | With `auth.enabled = true`, `prestd` refuses to start when `jwt.key` is empty or shorter than the HMAC minimum, instead of switching auth off — [Auth](../api-reference/auth.md) |
| `9916ccf` | [#1166](https://github.com/prest/prest/pull/1166) | Response cache key includes the request settings when `pg.request_settings` is on; long cache file names are hashed; `/{database}/{schema}` and `/show/...` answer **401** with `[expose] tables = false` — [Cache](../get-started/cache.md), [Request settings in SQL](../get-started/configuring-prest.md#request-settings-in-sql) |
| `4f844e9` | [#1158](https://github.com/prest/prest/pull/1158) | GitHub Actions and Studio dev dependency bumps |
| `63bf36a` | [#1159](https://github.com/prest/prest/pull/1159) | Agent instructions moved to `.agents` and `AGENTS.md` |
| `001b586` | [#1160](https://github.com/prest/prest/pull/1160) | Every check passes on a clean checkout |
| `9703a2b` | [#1163](https://github.com/prest/prest/pull/1163) | CI: integration tests in parallel, `prestd` built once per stack |
| `b746983` | [#1164](https://github.com/prest/prest/pull/1164) | Generated mocks move to `go.uber.org/mock` |
| `7df719f` | [#1165](https://github.com/prest/prest/pull/1165) | Go dependency upgrades, such as `golang.org/x/crypto` 0.62 |

---

## Security fixes

### `jwt.key` is required when auth is on

With `auth.enabled = true`, `prestd` now exits at startup when `jwt.key` cannot sign and verify tokens:

| `jwt.key` | Startup error |
|-----------|---------------|
| Empty or unset | `auth.enabled is true but jwt.key is empty (required to verify HS256 tokens)` |
| Shorter than the HMAC minimum (32 bytes for HS256, 48 for HS384, 64 for HS512) | `jwt.key is shorter than the minimum required for the configured HMAC algorithm (algo HS256: got 6 bytes, want 32)` |

Debug mode does not skip the check, and `jwks` or `wellknownurl` does not replace `jwt.key` for `[auth]`, because `/auth` signs its tokens with it. From v2.4.2 through v2.7.0, pREST logged an error, switched auth off and served every data route without authentication.

With auth off and only `jwt.default = true`, nothing changes: a short key is discarded and, without `jwks` or `wellknownurl`, the default JWT middleware is disabled with an error log.

### JWT identity and the response cache

The `jwt.default` middleware now hands the verified user to the ACLs. A name in `[[access.users]]` or `[[queries.users]]` matches the token's `UserInfo.username`, or its `sub` claim when that is empty. A numeric `sub` keeps its literal text, and a `sub` of any other non-string type makes the token invalid. `sub` is unique only per issuer, so trust a single issuer. Before, per-user rules never applied to a `jwt.default` caller, and the per-user cache key saw an empty name.

The response cache now runs after auth and the ACL on each route. Before, it ran first and could answer a request without a token with rows cached for another caller. A blank entry in `queries.register_admins` is ignored.

### Field ACL

Requests that reference columns the caller cannot read now get **403** in these cases:

- **Writes.** `PUT`, `PATCH` and `DELETE` check their filter, `_or` and `_join` columns as `GET` does: `column "x" is not readable on this table`. When the caller can read no column of the table, the `fields` of the write or delete rule decide instead, so a delete-only rule's `fields` list now applies.
- **References the check cannot parse.** A filter key or function argument the check cannot read as a column, such as a JSONB key with an extra suffix, the `column$config:tsquery` form, a leading `OR ` in `_or`, or a `_select` aggregate, is refused instead of skipped.
- **Joined tables.** Every `_join` table must be readable, with `_count` too: `table "t" is not readable`.
- **`_join` ON clauses.** Both columns of the ON clause must be readable, even with `$eq`. Clauses the SQL builders reject still get **400**.
- **`_select` on joins.** `schema.table.column` is checked against the table it names; a dotted entry that names none of the joined tables is refused.
- **MySQL cross-database joins.** A `_join` target qualified with another database gets `table "x" is not readable` before any SQL runs.

See [Permissions](../get-started/permissions.md).

---

## Other changes

- **Cache key with request settings** ([#1166](https://github.com/prest/prest/pull/1166)). With `pg.request_settings` on, the cache key includes a SHA-256 of the settings SQL sees (method, path, headers without credentials, verified claims), leaving out the request-ID header. A response filtered by row-level security is never served to another tenant. With the setting off, the key is unchanged.
- **Long cache keys** ([#1166](https://github.com/prest/prest/pull/1166)). A cache file name that would pass 255 bytes uses a SHA-256 of the name. Before, such a request was never cached.
- **Catalog listings with `[expose] tables = false`** ([#1166](https://github.com/prest/prest/pull/1166)). `GET /{database}/{schema}` and `GET /show/{database}/{schema}/{table}` answer **401** `unauthorized listing`, as `/tables` does.

---

## Before you upgrade to the next release

1. **Check `jwt.key` wherever `auth.enabled = true`.** `printf '%s' "$PREST_JWT_KEY" | wc -c` must print at least 32 for HS256, 48 for HS384 or 64 for HS512. A deployment that ran with auth silently switched off will stop at startup instead.
2. **Check `[[access.users]]` and `[[queries.users]]` with `jwt.default` tokens.** Per-user rules now apply to those callers. Name users as the token's `username`, or its `sub` when it has no username.
3. **Check clients that write, join or filter on hidden columns.** Requests that used to pass now get **403**.
4. **Check clients that list catalogs with `[expose] tables = false`.** `/{database}/{schema}` and `/show/...` now answer **401**.

---

## Related

- [v2.7.0 release notes](v2.7.0.md)
- [Changes since v2.6.0 (in v2.7.0)](main-since-v2.6.0.md)
- [Releases](README.md)
