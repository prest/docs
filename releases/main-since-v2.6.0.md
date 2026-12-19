---
description: >-
  Changes merged after v2.6.0 and tagged in v2.7.0 — [guard] request security,
  csv renderer, pg.request_settings, MCP ping and connection fixes.
---

# Changes since v2.6.0 (in v2.7.0)

**Tagged as [v2.7.0](v2.7.0.md).** The commits below were merged after [v2.6.0](v2.6.0.md) and ship in that tag. Its images and binaries were not published; install [v2.8.0](v2.8.0.md), which includes it. Compare: [v2.6.0...v2.7.0](https://github.com/prest/prest/compare/v2.6.0...v2.7.0).

| Commit | PR | Summary |
|--------|----|---------|
| `6ffd49e` | [#1122](https://github.com/prest/prest/pull/1122) | Studio fixes found by a new end-to-end test harness, such as the Copy URL, MCP form arguments, large-number precision, and sequences listed as tables — [pREST Studio](../get-started/prest-studio.md) |
| `0039e5b` | [#1113](https://github.com/prest/prest/pull/1113) | `csv` renderer — [CSV](../api-reference/parameters.md#csv) |
| `621edc5` | [#1044](https://github.com/prest/prest/pull/1044) | Opt-in `[guard]` request security middleware: per-client rate limits, payload inspection, IP allow and block lists, auto-ban, cloud range blocking and shared Redis state — [Request security](../get-started/request-security.md) |
| `a9a3fb5` | [#1129](https://github.com/prest/prest/pull/1129) | MCP `ping` answers with an empty result — [MCP over HTTP](../get-started/mcp-over-http.md) |
| `376222a` | [#1132](https://github.com/prest/prest/pull/1132) | OpenTelemetry logs bridge on the stable logger-provider API |
| `5a84e84` | [#1134](https://github.com/prest/prest/pull/1134) | Postgres connection values with a space, quote or backslash are quoted, instead of failing startup |
| `c4eb175` | [#1136](https://github.com/prest/prest/pull/1136) | Booleans and `null` elements kept when a JSON array is written to a Postgres array column |
| `6aae028` | [#1140](https://github.com/prest/prest/pull/1140) | `pg.request_settings` exposes request headers and verified JWT claims to SQL — [Request settings in SQL](../get-started/configuring-prest.md#request-settings-in-sql) |
| `17a815b` | [#1144](https://github.com/prest/prest/pull/1144) | Studio build dependencies: `cross-spawn` and `minimatch` overrides |
| `c832c0f` | [#1146](https://github.com/prest/prest/pull/1146) | CI: coverage comment finds fork PRs |
| `46c2268` | [#1147](https://github.com/prest/prest/pull/1147) | Credentials redacted in Postgres adapter logs |
| `584ac72` | [#1148](https://github.com/prest/prest/pull/1148) | `[guard]` integers outside the `int` range are invalid, so the guard fails closed |
| `14561a2` | [#1149](https://github.com/prest/prest/pull/1149) | CI: GitHub Actions pinned to commit SHAs |
| `9fa9f75` | [#1141](https://github.com/prest/prest/pull/1141) | `/_QUERIES` without a database in the path works when a PostgreSQL alias differs from the database name |
| `d450cef` | [#1154](https://github.com/prest/prest/pull/1154) | Go and Studio dependency upgrades; HTTP body-size metrics kept on through `OTEL_GO_X_HTTP_METRICS_OPTIN` |

Details: [v2.7.0 release notes](v2.7.0.md).

---

## Related

- [v2.7.0 release notes](v2.7.0.md)
- [v2.6.0 release notes](v2.6.0.md)
- [Changes since v2.7.0 (in v2.8.0)](main-since-v2.7.0.md)
- [Releases](README.md)
