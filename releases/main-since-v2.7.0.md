---
description: >-
  Changes merged after v2.7.0 and tagged in v2.8.0 — security fixes for
  :tsquery, jwt.key, JWT identity, the response cache, joins and field ACLs.
---

# Changes since v2.7.0 (in v2.8.0)

**Tagged as [v2.8.0](v2.8.0.md).** The commits below were merged after [v2.7.0](v2.7.0.md) and ship in that tag. Its images and binaries were not published; install [v2.8.2](v2.8.2.md), which includes it and also drops the 32-bit release targets (`d483697`, [#1171](https://github.com/prest/prest/pull/1171)). Compare: [v2.7.0...v2.8.0](https://github.com/prest/prest/compare/v2.7.0...v2.8.0).

Most of these commits are security fixes. Severities are in the [v2.8.0 release notes](v2.8.0.md#security-fixes).

| Commit | PR / advisory | Summary |
|--------|---------------|---------|
| `c3188d8` | [GHSA-r67c-j9x6-j893](https://github.com/prest/prest/security/advisories/GHSA-r67c-j9x6-j893) | Both operands of a `_join` ON clause must be readable columns, otherwise **403**, on Postgres, MySQL and TimescaleDB — [Permissions](../get-started/permissions.md) |
| `bcb64fc` | [GHSA-vcmj-hc24-8wfw](https://github.com/prest/prest/security/advisories/GHSA-vcmj-hc24-8wfw) | On a joined query, `_select` with `schema.table.column` is checked against that table's field ACL; a dotted entry that names none of the joined tables is refused — [Permissions](../get-started/permissions.md) |
| `5621bc6` | [GHSA-4w7f-9j4w-86gp](https://github.com/prest/prest/security/advisories/GHSA-4w7f-9j4w-86gp), [GHSA-34v5-xwf7-r2fm](https://github.com/prest/prest/security/advisories/GHSA-34v5-xwf7-r2fm), [GHSA-x4jm-m4h7-2vr9](https://github.com/prest/prest/security/advisories/GHSA-x4jm-m4h7-2vr9) | The field ACL reads filters the way the SQL builders do; a reference it cannot read as a column is refused with **403** instead of skipped, and every `_join` table must be readable — [Permissions](../get-started/permissions.md) |
| `fdf6e98` | [GHSA-85q4-xhmq-ghr6](https://github.com/prest/prest/security/advisories/GHSA-85q4-xhmq-ghr6) | `PUT`, `PATCH` and `DELETE` filters get the same read check as `GET` — [Permissions](../get-started/permissions.md) |
| `b611790` | [GHSA-wh3g-mwxc-6g7j](https://github.com/prest/prest/security/advisories/GHSA-wh3g-mwxc-6g7j) | The `jwt.default` middleware passes the verified user to `[[access.users]]` and `[[queries.users]]` (`username`, or `sub`), and the response cache runs after auth and the ACL — [Auth](../api-reference/auth.md), [Cache](../get-started/cache.md) |
| `3be18e5` | [GHSA-q225-rhqr-rx5r](https://github.com/prest/prest/security/advisories/GHSA-q225-rhqr-rx5r) | MySQL: a `_join` target qualified with another database is refused with **403** — [MySQL](../databases/mysql.md) |
| `74d62d4` | [GHSA-6rr5-r952-c2c2](https://github.com/prest/prest/security/advisories/GHSA-6rr5-r952-c2c2) | With `auth.enabled = true`, `prestd` refuses to start when `jwt.key` is empty or shorter than the HMAC minimum, instead of switching auth off — [Auth](../api-reference/auth.md) |
| `9916ccf` | [#1166](https://github.com/prest/prest/pull/1166) | Response cache key includes the request settings when `pg.request_settings` is on; long cache file names are hashed; `/{database}/{schema}` and `/show/...` answer **401** with `[expose] tables = false` — [Cache](../get-started/cache.md), [Request settings in SQL](../get-started/configuring-prest.md#request-settings-in-sql) |
| `1a18c77` | [GHSA-p3g9-5vc2-f2f9](https://github.com/prest/prest/security/advisories/GHSA-p3g9-5vc2-f2f9) | `_groupby` function arguments with an unbalanced quote are refused, so they cannot hide a column from the field ACL — [Permissions](../get-started/permissions.md) |
| `7915f3a` | [GHSA-cjh5-49mf-7224](https://github.com/prest/prest/security/advisories/GHSA-cjh5-49mf-7224) | `:tsquery` filter values and languages are bound parameters — [Full text search](../api-reference/advanced-queries.md#full-text-search-with-tsquery) |
| `c1c1334` | [GHSA-xj6f-2f2c-c73g](https://github.com/prest/prest/security/advisories/GHSA-xj6f-2f2c-c73g) | Errors for a missing or unreadable script no longer show the server path — [Custom queries](../api-reference/custom-queries.md#troubleshooting) |
| `bf0b990` | [GHSA-5j54-fcf8-r3ph](https://github.com/prest/prest/security/advisories/GHSA-5j54-fcf8-r3ph) | Write filters need read access to every column, even when the `write` or `delete` rule lists it — [Permissions](../get-started/permissions.md) |
| `86da03a` | [GHSA-qf67-3jm6-mqvv](https://github.com/prest/prest/security/advisories/GHSA-qf67-3jm6-mqvv) | `/show/{database}/{schema}/{table}` lists only the columns the caller may read — [Permissions](../get-started/permissions.md) |
| `9151d38` | [GHSA-69h6-wm35-gwfh](https://github.com/prest/prest/security/advisories/GHSA-69h6-wm35-gwfh) | A bare `_join` table is qualified with the schema in the URL; targets with three or more parts are refused — [JOIN](../api-reference/advanced-queries.md#join) |
| `4f844e9` | [#1158](https://github.com/prest/prest/pull/1158) | GitHub Actions and Studio dev dependency bumps |
| `63bf36a` | [#1159](https://github.com/prest/prest/pull/1159) | Agent instructions moved to `.agents` and `AGENTS.md` |
| `001b586` | [#1160](https://github.com/prest/prest/pull/1160) | Every check passes on a clean checkout |
| `9703a2b` | [#1163](https://github.com/prest/prest/pull/1163) | CI: integration tests in parallel, `prestd` built once per stack |
| `b746983` | [#1164](https://github.com/prest/prest/pull/1164) | Generated mocks move to `go.uber.org/mock` |
| `7df719f` | [#1165](https://github.com/prest/prest/pull/1165) | Go dependency upgrades, such as `golang.org/x/crypto` 0.62 |
| `fad643f` | [#1167](https://github.com/prest/prest/pull/1167) | README cut down to an overview and quickstart |

Details and upgrade steps: [v2.8.0 release notes](v2.8.0.md).

---

## Related

- [v2.8.1 release notes](v2.8.1.md)
- [v2.8.0 release notes](v2.8.0.md)
- [v2.7.0 release notes](v2.7.0.md)
- [Changes since v2.6.0 (in v2.7.0)](main-since-v2.6.0.md)
- [Releases](README.md)
