# Configuring pREST

The _**prestd**_ configuration is via an _environment variable_ or _toml_ file. Starting from version [`v1.2.0`](https://github.com/prest/prest/releases/tag/v1.2.0) it will be possible to use `prestd` without any _environment variable_ or the _toml_ file, but the configurations used will be the described in the default column bellow.

### Environment variables

From v2.5.0 every `PREST_PG_<KEY>` connection variable can also be set as `PREST_DB_<KEY>` (for example `PREST_DB_URL`, `PREST_DB_DATABASE`); when both are set, `PREST_DB_*` wins. The `PREST_PG_*` names below keep working.

| var                                  | default          | description                                                                                                                              |
| ------------------------------------ | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `PREST_VERSION`                      | `1`              | version used for environment variables. Set to `2` for v2 deployments (recommended). v2 uses `PREST_PG_SSL_*` for PostgreSQL SSL. |
| `PREST_CONF`                         | `./prest.toml`   | path to the TOML configuration file                                                                                                      |
| `PREST_CONFIG_JSON`                  |                  | v2.6.0: application config (auth, JWT, ACL, queries, cache, CORS, …) as one JSON document, merged over the TOML file. See [Configuration as JSON](#configuration-as-json) |
| `PREST_CONFIG_JSON_B64`              |                  | v2.6.0: the same document base64-encoded, for platforms that mangle multi-line values. Read only when `PREST_CONFIG_JSON` is unset |
| `PREST_MIGRATIONS`                   | `./migrations`   |                                                                                                                                          |
| `PREST_QUERIES_LOCATION`             | `./queries`      |                                                                                                                                          |
| `PREST_HTTP_HOST`                    | `0.0.0.0`        |                                                                                                                                          |
| `PREST_HTTP_PORT` **or** `PORT`      | `3000`           | `PORT` is for cloud factor, _when declared this variable overwrittes_ `PREST_HTTP_PORT`                                                  |
| `PREST_HTTP_ALLOWED_HOSTS`           |                  | v2.6.0: comma-separated host names pREST answers; any other `Host` header gets **400**. Unset serves every host. See [Allowed hosts](#allowed-hosts) |
| `PREST_HTTP_REQUEST_ID_HEADER`       |                  | v2.6.0: response and request header that carries a request ID, such as `X-Request-Id`. Unset adds no request ID. See [Request IDs](#request-ids) |
| `PREST_HTTP_MAX_ROWS`                | `10000`          | v2.8.2: most rows one read returns and the largest `_page_size`. See [HTTP limits](#http-limits-v282)                                     |
| `PREST_HTTP_MAX_BODY_BYTES`          | `10485760`       | v2.8.2: largest request body, 10 MiB. See [HTTP limits](#http-limits-v282)                                                              |
| `PREST_HTTP_MAX_INFLIGHT_BODY_BYTES` | `536870912`      | v2.8.2: memory for all request bodies at once, 512 MiB. See [HTTP limits](#http-limits-v282)                                            |
| `PREST_HTTP_READ_TIMEOUT`            | `60`             | v2.8.2: seconds to receive a whole request. See [HTTP limits](#http-limits-v282)                                                        |
| `PREST_HTTP_MAX_BATCH_RECORDS`       | `10000`          | v2.8.2: records in one batch insert. See [HTTP limits](#http-limits-v282)                                                               |
| `PREST_HTTPS_MODE`                   | `false`          | `true` serves HTTPS on the HTTP host and port instead of plain HTTP. See [Serving over HTTPS](../deployment/serving-over-https.md)        |
| `PREST_HTTPS_CERT`                   | `/etc/certs/cert.crt` | PEM certificate (full chain) for HTTPS                                                                                              |
| `PREST_HTTPS_KEY`                    | `/etc/certs/cert.key` | PEM private key for HTTPS                                                                                                           |
| `PREST_CORS_ALLOWORIGIN`             | `*`              | origins allowed to read responses from the browser. **Space-separated**, not comma-separated. See [CORS Support](cors-support.md) |
| `PREST_CORS_ALLOWHEADERS`            | `Content-Type`   | space-separated request headers a preflight may ask for. Add `Authorization` for browser apps that send a JWT                       |
| `PREST_CORS_ALLOWMETHODS`            | `GET HEAD POST PUT DELETE OPTIONS` | space-separated methods a preflight may ask for. `PATCH` is not in the default                                    |
| `PREST_CORS_ALLOWCREDENTIALS`        | `true`           | send `Access-Control-Allow-Credentials: true`. See [CORS Support — Credentials](cors-support.md#credentials)                       |
| `PREST_GUARD_ENABLED`                | `false`          | v2.7.0: turn on request security (rate limits, payload inspection, IP lists). See [Request security](request-security.md) |
| `PREST_GUARD_PASSIVE`                | `false`          | v2.7.0: log what the guard would refuse, refuse nothing. See [Passive mode](request-security.md#passive-mode) |
| `PREST_GUARD_RATE_LIMIT`             | `0`              | v2.7.0: requests each client IP may send per window; `0` turns rate limiting off. See [Rate limits](request-security.md#rate-limits) |
| `PREST_GUARD_RATE_LIMIT_WINDOW`      | `60`             | v2.7.0: rate limit window in seconds |
| `PREST_GUARD_PENETRATION_DETECTION`  | `true`           | v2.7.0: inspect the path, query, headers and body for attack payloads. See [Payload inspection](request-security.md#payload-inspection) |
| `PREST_GUARD_MAX_BODY_BYTES`         | `8192`           | v2.7.0: leading bytes of a request body that are inspected. A value that is not a whole number that fits an `int` (fractional, overflowing) is invalid ([#1148](https://github.com/prest/prest/pull/1148)) |
| `PREST_GUARD_BLACKLIST`              |                  | v2.7.0: **comma-separated** IP addresses and CIDR ranges refused with 403 |
| `PREST_GUARD_WHITELIST`              |                  | v2.7.0: comma-separated allowlist; when set, every other client gets 403. See [IP allow and block lists](request-security.md#ip-allow-and-block-lists) |
| `PREST_GUARD_EXCLUDE_PATHS`          |                  | v2.7.0: comma-separated paths, with everything below them, that skip every guard check |
| `PREST_GUARD_TRUSTED_PROXIES`        |                  | v2.7.0: comma-separated proxy IPs or CIDR ranges whose `X-Forwarded-For` names the client. See [Clients behind a proxy](request-security.md#clients-behind-a-proxy) |
| `PREST_GUARD_AUTO_BAN`               | `false`          | v2.7.0: ban a client for an hour after 10 attack detections of any kind. See [Auto-ban](request-security.md#auto-ban) |
| `PREST_GUARD_BLOCK_CLOUD_PROVIDERS`  |                  | v2.7.0: comma-separated providers whose ranges are refused: `AWS`, `GCP`, `Azure`, `DigitalOcean`, `Linode`, `Vultr` |
| `PREST_GUARD_REDIS_URL`              |                  | v2.7.0: older name of `PREST_GUARD_CACHE_URL`, still accepted |
| `PREST_GUARD_REDIS_PREFIX`           | `prest_guard`    | v2.7.0: older name of `PREST_GUARD_CACHE_PREFIX`, still accepted |
| `PREST_GUARD_REDIS_FAIL_OPEN`        | `true`           | v2.7.0: older name of `PREST_GUARD_CACHE_FAIL_OPEN`, still accepted |
| `PREST_GUARD_CACHE_URL`              |                  | v2.8.2: Redis URL that shares rate-limit and ban state across instances; empty keeps it in memory. See [Several instances](request-security.md#several-instances) |
| `PREST_GUARD_CACHE_PREFIX`           | `prest_guard`    | v2.8.2: prefix of the guard's Redis keys |
| `PREST_GUARD_CACHE_FAIL_OPEN`        | `true`           | v2.8.2: keep serving on per-instance state when Redis does not answer; `false` answers 503 instead |
| `PREST_GUARD_EXCLUDED_RULES`         |                  | v2.8.2: comma-separated OWASP Core Rule Set rule IDs to turn off. See [Payload inspection](request-security.md#payload-inspection) |
| `PREST_PG_HOST`                      | `127.0.0.1`      | host used to connect                                                                                                                     |
| `PREST_PG_USER`                      | `postgres`       | user used to connect                                                                                                                     |
| `PREST_PG_PASS`                      | `postgres`       | password used to connect                                                                                                                 |
| `PREST_PG_DATABASE`                  | `prest`          | database name used to connect                                                                                                            |
| `PREST_PG_PORT`                      | `5432`           |                                                                                                                                          |
| `PREST_PG_URL` **or** `DATABASE_URL` |                  | cloud factor, _when declaring this variable all the previous connection fields are overwritten_                                          |
| `PREST_PG_SSL_MODE`                  | `disable`        | Postgres connection SSL mode (`disable`, `require`, `verify-ca`, `verify-full`). Sample default matches `[pg.ssl]` when no config is set. |
| `PREST_PG_SSL_CERT`                  |                  | Postgres connection SSL certificate                                                                                                      |
| `PREST_PG_SSL_KEY`                   |                  | Postgres connection SSL key                                                                                                              |
| `PREST_PG_SSL_ROOTCERT`              |                  | Postgres connection SSL root certificate                                                                                                 |
| `PREST_PG_TIMEZONE`                  |                  | v2.6.0: PostgreSQL session time zone, an IANA name such as `America/Sao_Paulo`. Also `PREST_DB_TIMEZONE`. See [Session time zone](#session-time-zone) |
| `PREST_PG_APPLICATION_NAME`          | `prestd`         | v2.6.0: name pREST's PostgreSQL connections report in `pg_stat_activity`. Also `PREST_DB_APPLICATION_NAME`, which wins. An empty value turns it off. See [Application name](#application-name) |
| `PREST_PG_REQUEST_SETTINGS`          | `false`          | v2.7.0: expose each request's method, path, headers and verified JWT claims to SQL as transaction-local settings. Also `PREST_DB_REQUEST_SETTINGS`, which wins. See [Request settings in SQL](#request-settings-in-sql) |
| `PREST_PG_ALLOWED_DATABASES`         |                  | v2.5.2: comma-separated extra databases on the `[pg]` host, served with the `[pg]` credentials when no registry is configured. Also `PREST_DB_ALLOWED_DATABASES`. Replaces `PREST_PG_SINGLE`, which is ignored. See [Multi-database](multi-database.md#no-registry-mode-v252). |
| `PREST_ENGINE`                       | `postgres`       | v2.5.0: `postgres` or `mysql`. Any other value fails startup. See [MySQL](../databases/mysql.md). |
| `PREST_MYSQL_PREPARE`                | `false`          | MySQL only: `true` uses the binary prepare protocol instead of interpolated parameters. |
| `DATABASE_ALIAS_N`                   |                  | Multi-database registry alias (1-based index). Also `PREST_DATABASE_ALIAS_N`. See [Multi-database](multi-database.md).                    |
| `DATABASE_URL_N`                     |                  | Connection URL for `DATABASE_ALIAS_N`. Also `PREST_DATABASE_URL_N`. Env wins over TOML.                                                  |
| `PREST_CACHE_ENABLED`                | false            | embedded cache system                                                                                                                    |
| `PREST_CACHE_TIME`                   | 10               | TTL in minute (time to live)                                                                                                             |
| `PREST_CACHE_STORAGEPATH`            | ./               | path where the cache file will be created                                                                                                |
| `PREST_CACHE_SUFIXFILE`              | .cache.prestd.db | suffix of the name of the file that is created                                                                                           |
| `PREST_CACHE_MAXENTRIES`             | `10000`          | v2.8.2: most live entries in the cache file. See [Response cache](cache.md#one-cache-file-v282)                                       |
| `PREST_CACHE_MAXBYTES`               | `67108864`       | v2.8.2: most bytes of live entries, 64 MiB. See [Response cache](cache.md#one-cache-file-v282)                                        |
| `PREST_JWT_DEFAULT`                  | `false`          | v2+: enable default JWT middleware on all routes (except whitelist)                                                                        |
| `PREST_STUDIO_ENABLED`               | `true`           | v2.2.0+: serve embedded pREST Studio at `/_studio/` (set `false` to disable; returns 404)                                                  |
| `PREST_JWT_KEY`                      |                  | HMAC secret. v2.4.2+ requires ≥32 bytes for HS256, ≥48 for HS384, ≥64 for HS512. With `auth.enabled = true`, v2.8.0+ refuses to start without a valid key |
| `PREST_JWT_ALGO`                     | HS256            | v2.4.2+: the only signature algorithm accepted for verification (case-sensitive). Ignored before v2.4.2                                    |
| `PREST_JWT_WELLKNOWNURL`             |                  | URL of .wellknown config of IDP used to fetch the JWKS used to verify token signature. Ignored if PREST_JWT_JWKS is set                  | 
| `PREST_JWT_JWKS`                     |                  | JWKS used to verify token signature. If set, PREST_JWT_WELLKNOWNURL is ignored                                                           | 
| `PREST_JWT_WHITELIST`                | `^\/auth$`       | **Space-separated** regex patterns for endpoints that skip JWT verification, e.g. `"^/auth$ ^/_health$ ^/_ready$"`. Do not use commas or JSON-array syntax — see [Whitelist](../api-reference/auth.md#whitelist) |
| `PREST_AUTH_ENABLED`                 | `false`          | enables `/auth` and requires a token on CRUD, `/_QUERIES`, `/_mcp`, and — from v2.5.2 — the catalog routes, `/show`, and `/_PLUGIN`. See [Auth](../api-reference/auth.md#routes-that-require-auth-v252) |
| `PREST_AUTH_ENCRYPT`                 | `bcrypt`         | v2 default; v1 used `MD5`                                                                                                                |
| `PREST_AUTH_TYPE`                    | `body`           |                                                                                                                                          |
| `PREST_AUTH_SCHEMA`                  | `public`         | on MySQL, defaults to the connection database                                                                                           |
| `PREST_AUTH_TABLE`                   | `prest_users`    | reserved from v2.5.2: never reachable through REST, `_join`, or MCP. See [Permissions](permissions.md#reserved-tables-v252)              |
| `PREST_AUTH_USERNAME`                | `username`       |                                                                                                                                          |
| `PREST_AUTH_PASSWORD`                | `password`       |                                                                                                                                          |
| `PREST_AUTH_TOKEN_TTL`               | `6h`             | v2.6.0: lifetime of tokens issued by `/auth`, as a duration (`30m`, `12h`) or a number of seconds. See [Auth](#auth) |
| `PREST_SSL_MODE`                     | `require`        | **v1 only (removed in v2)** — use `PREST_PG_SSL_MODE` instead                                                                              |
| `PREST_SSL_CERT`                     |                  | **v1 only (removed in v2)** — use `PREST_PG_SSL_CERT` instead                                                                              |
| `PREST_SSL_KEY`                      |                  | **v1 only (removed in v2)** — use `PREST_PG_SSL_KEY` instead                                                                               |
| `PREST_SSL_ROOTCERT`                 |                  | **v1 only (removed in v2)** — use `PREST_PG_SSL_ROOTCERT` instead                                                                          |
| `PREST_LOG_LEVEL`                    |                  | v2 only: log verbosity (`debug`, `info`, `warn`, `error`)                                                                                |
| `PREST_PLUGINPATH`                   | `./lib`          | path to plugin storage `.so`. See [Plugins](../plugins/README.md)                                                                        |
| `PREST_BUILD_PLUGINS`                | `1` (Docker)     | container entrypoint only: `1` compiles `/app/lib/src` into `.so` files at start; `0` in `-noplugins` images. See [Plugins in Docker](../plugins/README.md#plugins-in-docker) |
| `PREST_ACCESS_ALLOW_UNSCOPED_WRITES` | `false`          | v2.5.3: `true` lets `DELETE`, `PUT`, and `PATCH` run with no filter, touching every row of the table. Off, such requests are **400**. See [Permissions — Unscoped writes](permissions.md#unscoped-writes-v253) |
| `PREST_EXPOSE_ENABLED`               | `false`          | when `true`, disables all listing endpoints (`/databases`, `/schemas`, `/tables`). See [Expose Data](#expose-data)                         |
| `PREST_EXPOSE_TABLES`                | `true`           | when `false`, disables table listing. See [Expose Data](#expose-data)                                                                      |
| `PREST_EXPOSE_SCHEMAS`               | `true`           | when `false`, disables schema listing. See [Expose Data](#expose-data)                                                                      |
| `PREST_EXPOSE_DATABASES`             | `true`           | when `false`, disables database listing. See [Expose Data](#expose-data)                                                                   |
| `PREST_JSON_AGG_TYPE`                | `jsonb_agg`      | changes how pREST encodes data from the database, can be set also to `json_agg`                                                          |
| `PREST_QUERY_GUARD_ENABLED`          | `false`          | unreleased: rejects reads by execution plan. See [Query Guard](query-guard.md)                                                           |
| `PREST_QUERY_GUARD_REJECT_SEQ_SCAN`  | `false`          | refuses plans containing a sequential scan. See [Query Guard](query-guard.md)                                                            |
| `PREST_QUERY_GUARD_REJECT_PARALLEL_SEQ_SCAN` | `false`          | refuses parallel sequential scans. See [Query Guard](query-guard.md)                                                                     |
| `PREST_QUERY_GUARD_MAX_COST`         | `0`              | ceiling on the estimated total cost (`0` disables). See [Query Guard](query-guard.md)                                                    |
| `PREST_QUERY_GUARD_MAX_ROWS`         | `0`              | ceiling on the estimated returned rows (`0` disables). See [Query Guard](query-guard.md)                                                 |
| `PREST_QUERY_GUARD_REQUIRE_INDEX_USAGE` | `false`          | plan must contain at least one index scan. See [Query Guard](query-guard.md)                                                             |
| `PREST_QUERY_GUARD_MAX_JOINS`        | `0`              | ceiling on join nodes in the plan (`0` disables). See [Query Guard](query-guard.md)                                                      |
| `PREST_QUERY_GUARD_ALLOW_TABLES`     | empty            | comma-separated relations exempt from the scan rules. See [Query Guard](query-guard.md#allow_tables)                                     |

### TOML

Optionally the prestd can be configured by TOML file.

You can follow this sample and create your own `prest.toml` file and put this on the same folder that you run `prestd` command.

```toml
migrations = "./migrations"
# engine = "mysql"   # v2.5.0; default "postgres"
# pluginpath = "./lib"   # top-level key, before any [table]

# debug = true
# enabling debug mode will disable JWT authorization

[http]
port = 3000
# allowed_hosts = ["api.example.com", ".example.org"]   # v2.6.0; see Allowed hosts
# request_id_header = "X-Request-Id"   # v2.6.0; see Request IDs
# max_rows = 10000   # v2.8.2; see HTTP limits
# max_body_bytes = 10485760   # v2.8.2; see HTTP limits
# max_inflight_body_bytes = 536870912   # v2.8.2; see HTTP limits
# read_timeout = 60   # v2.8.2; seconds; see HTTP limits
# max_batch_records = 10000   # v2.8.2; see HTTP limits

# Serve pREST itself over HTTPS (see deployment/serving-over-https.md).
# Unrelated to [pg.ssl] below, which is the database connection.
# [https]
# mode = true
# cert = "/etc/prest/certs/fullchain.pem"
# key = "/etc/prest/certs/privkey.pem"

# Browser access from other origins (see get-started/cors-support.md).
# [cors]
# alloworigin = ["https://app.example.com"]
# allowheaders = ["Content-Type", "Authorization"]
# allowmethods = ["GET", "HEAD", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"]
# allowcredentials = true

# Rate limits, payload inspection and IP lists (see get-started/request-security.md).
# [guard]   # v2.7.0
# enabled = true
# rate_limit = 100   # requests per client IP per window; 0 turns rate limiting off
# rate_limit_window = 60
# exclude_paths = ["/_health", "/_ready"]
# trusted_proxies = ["10.0.0.0/8"]   # proxies whose X-Forwarded-For names the client

[jwt]
default = false
key = "secret"
algo = "HS256"

[auth]
enabled = true
type = "body"
encrypt = "bcrypt"
table = "prest_users"
username = "username"
password = "password"

[pg]
host = "127.0.0.1"
user = "postgres"
pass = "mypass"
port = 5432
database = "prest"
# allowed_databases = ["reporting"]   # v2.5.2; pg.single was removed
# timezone = "America/Sao_Paulo"   # v2.6.0; see Session time zone
# application_name = "prestd"   # v2.6.0; see Application name
# request_settings = true   # v2.7.0; see Request settings in SQL
## or used cloud factor
# URL = "postgresql://user:pass@localhost/mydatabase/?sslmode=disable"

[pg.ssl]
mode = "disable"
cert = "./PATH"
key = "./PATH"
rootcert = "./PATH"

# [cache]   # response cache; see Response cache (cache.md)
# enabled = false
# time = 10   # minutes
# storagepath = "./"
# sufixfile = ".cache.prestd.db"
# maxentries = 10000   # v2.8.2; a new key is refused at the cap
# maxbytes = 67108864   # v2.8.2; 64 MiB

[expose]
enabled = false
databases = true
schemas = true
tables = true

# Table permissions (see get-started/permissions.md)
[access]
restrict = false
# allow_unscoped_writes = false   # v2.5.3; true allows DELETE/PUT/PATCH with no filter

# Middleware plugin (see plugins/middleware-plugin.md); only the first entry that loads is used
# [[pluginmiddlewarelist]]
# file = "hello"
# func = "Hello"
```

### Configuration as JSON

Available from v2.6.0 ([#1100](https://github.com/prest/prest/pull/1100)).

Flat `PREST_*` variables cannot express arrays of tables such as `[[access.tables]]`, `[[queries.scripts]]` or `[[cache.endpoints]]`. To run a container without mounting a `prest.toml`, put the application config in one JSON document in `PREST_CONFIG_JSON`, and keep the listener and database settings in their own variables.

`prestd config export-json` converts a TOML file into that document:

```sh
prestd config export-json -f prest.toml > app-config.json
```

| Flag | Effect |
| ---- | ------ |
| `-f`, `--file` | TOML file to read. Defaults to `PREST_CONF`, else `./prest.toml` |
| `--pretty` | Indent the output |
| `--include-infra` | Also export the sections pREST never reads from the document (below). For debugging only |

Only the keys the file sets are exported: defaults and `PREST_*` variables are not baked in. For a file with an `[access]` section, the output is:

```json
{"access":{"restrict":true,"tables":[{"fields":["id","name"],"name":"employees","permissions":["read"]}]}}
```

Pass it to pREST as is, or base64-encoded where multi-line values get mangled:

```sh
export PREST_PG_URL='postgres://user:pass@db:5432/prest'
export PREST_CONFIG_JSON="$(cat app-config.json)"
# or
export PREST_CONFIG_JSON_B64="$(base64 < app-config.json | tr -d '\n')"
```

On Kubernetes, store the document in a Secret and reference it with `valueFrom.secretKeyRef`, as the [deployment manifest](https://github.com/prest/prest/blob/main/install-manifests/kubernetes/deployment.yaml) shows.

**How it is merged.** pREST reads its defaults, then `prest.toml`, then the document, then the `PREST_*` variables:

- The document overrides the file key by key. An array replaces the file's array whole: a document with `access.tables` replaces every `[[access.tables]]` entry of the file, it does not add to them.
- A `null` value is skipped: the file's value, or the default, stays.
- A `PREST_*` variable still overrides the document. For example, `PREST_ACCESS_RESTRICT=false` turns off a `restrict = true` that came from the document.
- When both variables are set, `PREST_CONFIG_JSON` is used and `PREST_CONFIG_JSON_B64` is ignored with a warning.

**Never read from the document:** `http`, `https`, `engine`, `pg`, `mysql`, `databases` and `queries.location`. Each of these is ignored with a warning such as `config json: ignoring infrastructure key (use env vars) key=http`, so a stale export cannot move the port or point pREST at another database. Set them with their own variables.

**Startup fails** instead of falling back to defaults when the document cannot be applied. prestd logs `ERROR loading config` with one of these errors and exits:

| Problem | Error |
| ------- | ----- |
| Is not valid JSON | `parse PREST_CONFIG_JSON: invalid character …` |
| Is valid JSON but not an object, such as `[1]` | `parse PREST_CONFIG_JSON: document must be a JSON object` |
| Is over 1 MiB (a warning is logged above 256 KiB) | `parse PREST_CONFIG_JSON: document is … bytes, the limit is 1048576` |
| Uses a dotted key | `parse PREST_CONFIG_JSON: key "access.restrict": use nested objects, not dotted keys` |
| Puts a value where the defaults or the file have a table, or the reverse | `parse PREST_CONFIG_JSON: key "jwt" must be an object`, `… key "auth.enabled" must not be an object` |
| Is in `PREST_CONFIG_JSON_B64` but is not valid base64 | `decode PREST_CONFIG_JSON_B64: …` |

A document read from `PREST_CONFIG_JSON_B64` reports the same errors with `parse PREST_CONFIG_JSON_B64:`.

{% hint style="danger" %}
The document can hold secrets such as `jwt.key`. Store it as a secret, not in a ConfigMap or a committed file. pREST logs only its top-level key names (at `debug` level), never the values.
{% endhint %}

### Authorization

#### JWT

JWT middleware is controlled by `jwt.default`. In **v2+**, the default is **`false`**; you must set `jwt.default = true` (or `PREST_JWT_DEFAULT=true`) to enable JWT enforcement. Enabling debug mode disables JWT at runtime.

`/_mcp` (v2.1.0+) uses the same auth stack as other HTTP routes — when JWT or auth is enabled, MCP clients must send the same credentials. See [MCP over HTTP](mcp-over-http.md) and [Auth](../api-reference/auth.md).

```toml
[jwt]
default = true
key = "a-secret-of-at-least-32-bytes!!!"
```

**HMAC key length (v2.4.2+):** `jwt.key` must meet the RFC 7518 minimum for its algorithm — **32 bytes** for `HS256` (the default), **48** for `HS384`, **64** for `HS512` ([#1017](https://github.com/prest/prest/pull/1017)). What happens to a missing or shorter key depends on the version:

- **v2.4.2 to v2.7.0:** the key is **discarded at startup**; pREST keeps serving with `/auth` unregistered and the auth middleware passing requests through unauthenticated.
- **From v2.8.0:** with `auth.enabled = true`, prestd **refuses to start** on an empty or too-short `jwt.key`, so auth is never switched off silently. Debug mode does not bypass the check, and `jwt.jwks` or `jwt.wellknownurl` does not replace `jwt.key` for `[auth]`, because `/auth` signs and verifies with it. The errors are `auth.enabled is true but jwt.key is empty (required to verify HS256 tokens)` and `jwt.key is shorter than the minimum required for the configured HMAC algorithm (algo HS256: got 6 bytes, want 32)` ([GHSA-6rr5-r952-c2c2](https://github.com/prest/prest/security/advisories/GHSA-6rr5-r952-c2c2)).
- **`jwt.default = true` with `auth.enabled = false`:** unchanged. A too-short key is discarded and, without `jwks` or `wellknownurl`, the default JWT middleware is disabled with an error log.

Full detail and the log lines to grep for: [Auth — HMAC key requirements](../api-reference/auth.md#hmac-key-requirements-v242).

**JWT configuration (v2+):** when `jwt.default = true` and no verification material is provided (`jwt.key`, `jwt.jwks`, or `jwt.wellknownurl`), pREST **auto-disables** the JWT middleware and logs an error — the server continues to start ([#974](https://github.com/prest/prest/pull/974), shipped in v2.0.0). When `auth.enabled = true` without `jwt.key`, the auth endpoint is also auto-disabled. This prevents authentication bypass via an empty HMAC key ([GHSA-fj7v-859r-2fm4](https://github.com/prest/prest/security/advisories/GHSA-fj7v-859r-2fm4)).

> **v2.0.0-rc6 tagged binary:** the [v2.0.0-rc6](../releases/v2.0.0-rc6.md) release **refuses to start** in the same situations. See [Changes since rc6](../releases/main-since-rc6.md) for the difference.

Debug mode bypasses JWT enforcement at runtime.

See [Upgrading to v2](upgrading-to-v2.md) for migration guidance from v1.

Since **v2.4.2** ([#1017](https://github.com/prest/prest/pull/1017)), the token is validated against the algorithm configured in `jwt.algo` — not the one declared in the token's own header. A token signed with a different `alg` is rejected with `401`. Earlier v2 releases accepted the header's algorithm, which is what makes this a behavior change on upgrade.

Supported values, matched **case-sensitively**:

* The [HMAC signing method](https://en.wikipedia.org/wiki/HMAC): `HS256`, `HS384`, `HS512`
* The [RSA signing method](https://en.wikipedia.org/wiki/RSA_(cryptosystem)): `RS256`, `RS384`, `RS512`, and `PS256`, `PS384`, `PS512`
* The [ECDSA signing method](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm): `ES256`, `ES384`, `ES512`
* `EdDSA`

{% hint style="warning" %}
A value outside that set — including `hs256` in lowercase or an explicit `algo = ""` — makes **every request return HTTP 500** with `unsupported JWT signature algorithm`. Leave `jwt.algo` unset to get the `HS256` default.
{% endhint %}

The provided `jwt.key` or JWKS is then used to verify the signature.

Instead of the key, you could provide the URL of a .well-known OpenID configuration or the JWKS directly through `PREST_JWT_WELLKNOWNURL` or `PREST_JWT_JWKS` as environment variables or by using the TOML configuration file:

```toml
[jwt]
wellknownurl = https://accounts.google.com/.well-known/openid-configuration
jwks = {"keys": [{"kty": "RSA", "alg": "RS256", "kid": "93b495162af0c87cc7a51686294097040daf3b43", "n": "3NXwASNf_7-9hOWDKyZ39qgz-yl_npuIsBgxnhNoE7WyQQl-muajPsQRdFqM-HWsAAbS_WtLrmf2aRSmjXBm8wXHIeJjcrZiWeUnSyfZLDr13jxXhN0rDvdiZEsAlaKuh-iCgwC_pXd0TtWpaYlv5FFguuSitKTOiDR6z3eSZUd0XNxr8POCDQ7VlG_4HyzhsO7nOwgivO-PzekDEbcoLI93U8uzKZXYHSRxYWhoSp47PbM9D5WbuwXqbmXRp9TjiJUy6GqEOJ4K2FNvqe-g6C3BnpPVuHZNaVf8QGP806rWrWPdJ0irGBhg-EasC-sdFSrH3kxMxBFfVsuj69U-7Q", "use": "sig", "e": "AQAB" }]}
```

_**prestd**_ will parse the JWKS to find the corresponding key from the token and fail if it does not find it.

### White list

By default the `/auth` endpoint does not require JWT. The **whitelist** option configures which endpoints skip JWT verification. In v2, entries are **regular expressions**.

```toml
[jwt]
default = true
whitelist = ["^\\/auth$", "^\\/ping$", "^\\/ping\\/.*"]
```

### Auth

pREST has support in jwt token generation based on two fields (example user and password), being possible to use an existing table from your database to login configuring some parameters in the configuration file (or environment variable), _by default this feature is_ **disabled**.

```toml
[auth]
enabled = true
type = "body"
encrypt = "bcrypt"
table = "prest_users"
username = "username"
password = "password"
token_ttl = "6h"
```

| Name       | Description                                                                                                                                                            |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`  | **Boolean** field that activates or deactivates token generation endpoint support                                                                                      |
| `type`     | Type that will receive the login, support for **body and http basic authentication**                                                                                   |
| `encrypt`  | Type of encryption used in password field. v2 default is `bcrypt`; also supports `MD5` and `SHA1`                                                                     |
| `table`    | Table name we will consult _(query)_                                                                                                                                   |
| `username` | User **field** that will be consulted - if your software uses email just abstract name username (at prestd code level it was necessary to define an internal standard) |
| `password` | Password **field** that will be consulted                                                                                                                              |
| `token_ttl` | How long a token issued by `/auth` stays valid (its `exp` claim), default `6h`. A Go duration such as `30m` or `12h`, or a number of seconds. A value under one second, or one that does not parse, fails startup. From v2.6.0 ([#1097](https://github.com/prest/prest/pull/1097)) |

> to validate all endpoints with generated jwt token must be activated jwt option

### Expose Data

The expose data settings control access to **discovery**, as opposed to `[access]`, which controls whether data can be read or written. They cover the REST listing routes:

* `/databases`
* `/schemas`
* `/tables`

and, since **v2.4.1** ([#1016](https://github.com/prest/prest/pull/1016)), the catalog surface of the [MCP endpoint](mcp-over-http.md) — `/_mcp` previously bypassed these settings entirely, so a deployment that hid its catalog over REST still exposed it to any MCP client.

By default, all listing endpoints are **enabled** (`expose.enabled = false` means listings are allowed).

{% hint style="warning" %}
`enabled` is the master switch: the three per-listing flags **only take effect while `enabled = true`**. Setting `databases = false` on its own does nothing, because the default `enabled = false` allows every listing regardless.
{% endhint %}

To disable all listings:

```toml
[expose]
enabled = true
databases = false
schemas = false
tables = false
```

To disable just the database listing:

```toml
[expose]
enabled = true      # required
databases = false
schemas = true
tables = true
```

| Name        | Description                                                                        |
| ----------- | ---------------------------------------------------------------------------------- |
| `enabled`   | Set to `true` to activate exposure control. While `false`, everything is listable.  |
| `databases` | With `enabled = true`, set to `false` to **disable** _databases_ listing.           |
| `schemas`   | With `enabled = true`, set to `false` to **disable** _schemas_ listing.             |
| `tables`    | With `enabled = true`, set to `false` to **disable** _tables_ listing.              |

Environment overrides: `PREST_EXPOSE_ENABLED`, `PREST_EXPOSE_DATABASES`, `PREST_EXPOSE_SCHEMAS`, `PREST_EXPOSE_TABLES`.

**From v2.8.0,** with `tables = false`, `GET /{database}/{schema}` and `GET /show/{database}/{schema}/{table}` answer **401** `unauthorized listing`, like `/tables`.

**On MCP (v2.4.1+):** a denied listing removes the matching `prest.list_*` tool from discovery and makes `tools/call` return `400` with `unauthorized listing` (REST returns `401` for the same message). If **any** listing is denied, the per-table `prest.select.{database}.{schema}.{table}` tools are withheld too — their names and descriptions disclose table and column names. `prest.describe_table` and `prest.select_table` remain available, subject to [permissions](permissions.md). See [MCP over HTTP — Safety and limits](mcp-over-http.md#safety-and-limits).

#### Default values for Exposure Settings

| Name      | Default Value |
| --------- | ------------- |
| enabled   | `false`       |
| databases | `true`        |
| schemas   | `true`        |
| tables    | `true`        |

### SSL

PostgreSQL connection SSL is configured via `[pg.ssl]` in TOML or `PREST_PG_SSL_*` environment variables (v2). The legacy `[ssl]` block and `PREST_SSL_*` variables were removed in v2. See [Upgrading to v2](upgrading-to-v2.md).

These settings only cover the connection from pREST to the database. To serve pREST's own API over HTTPS, use `[https]`. See [Serving over HTTPS](../deployment/serving-over-https.md).

There are 4 options to set on ssl mode:

| Name          | Description                      | Comment                                                                                                                       |
| ------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `require`     | Always SSL                       | skips SSL verification step; v1 default                                                                                       |
| `disable`     | SSL off                          | v2 default when no config file is found                                                                                       |
| `verify-ca`   | Always SSL                       | verifies that the certificate presented is signed by a trusted CA                                                             |
| `verify-full` | Always SSL                       | verifies that the certificate presented is signed by a trusted CA and the server host name matches the one in the certificate |

Available from v2.7.0 ([#1134](https://github.com/prest/prest/pull/1134)): the Postgres user, password, database, host and SSL file paths may contain spaces, quotes or backslashes. pREST quotes them in the connection string. Before v2.7.0, a value like that stopped prestd at startup with `missing "=" after ...`.

### Session time zone

Available from v2.6.0 ([#1106](https://github.com/prest/prest/pull/1106)).

`timestamptz` values come back in the session time zone of the connection, and `now()` and date arithmetic use it too. By default that is the server's `TimeZone` setting. To choose it, set `pg.timezone` to an [IANA time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones):

```toml
[pg]
timezone = "America/Sao_Paulo"
```

Every pooled connection starts in that zone, with no `SET` per request. A row stored as `2026-11-13T15:14:26Z` is then returned as:

```json
[{"at": "2026-11-13T12:14:26.485542-03:00", "id": 1}]
```

| Where | Setting | Wins over |
| ----- | ------- | --------- |
| Default connection | `pg.timezone`, `PREST_PG_TIMEZONE`, `PREST_DB_TIMEZONE` | `PREST_DB_TIMEZONE` wins over `PREST_PG_TIMEZONE`, which wins over the TOML key |
| Default connection URL | `?timezone=` on `pg.url`, `PREST_PG_URL` or `DATABASE_URL` | `pg.timezone` and its variables |
| A `[[databases]]` entry | `timezone` in the entry | `pg.timezone`, which the entry inherits when it sets none |
| A registry URL | `?timezone=` on the entry `url` or `DATABASE_URL_N` | The entry's `timezone` |

- Only IANA names are accepted, such as `UTC`, `Europe/Berlin` or `America/Sao_Paulo`. `Local`, a path, and any other value are logged (`config key invalid, using default key=pg.timezone`) and ignored, and the connection keeps the server default. Startup does not fail.
- If PostgreSQL itself does not know a zone pREST accepted (the server ships its own time zone data), pREST logs `postgres rejected session timezone, using server default` and reconnects without it.
- Postgres and TimescaleDB only. MySQL ignores the setting, and MySQL registry entries do not inherit `pg.timezone`.

### Application name

Available from v2.6.0 ([#1091](https://github.com/prest/prest/pull/1091)).

pREST names its PostgreSQL connections `prestd` by default, so you can tell them apart from other clients in `pg_stat_activity` and in the server log. Set `pg.application_name` to choose another name:

```toml
[pg]
application_name = "prestd-orders"
```

Or set it in the environment. `PREST_DB_APPLICATION_NAME` is read first, then `PREST_PG_APPLICATION_NAME`, then the TOML key.

- An empty value turns the name off. An empty variable counts as set, so `PREST_PG_APPLICATION_NAME=` turns it off even when `prest.toml` sets a name.
- pREST sends the name as libpq's `fallback_application_name`, so a name you already give the connection wins: `application_name` (or `fallback_application_name`) in `pg.url`, `DATABASE_URL` or a registry URL, or `PGAPPNAME` in the environment of `prestd`.
- The name is added each time pREST opens a connection, so every pooled connection carries it, including reconnects.
- PostgreSQL `[[databases]]` entries use the same name, even when the root `engine` is `mysql`. There is no per-entry key. MySQL connections do not use it.

To see it, query `pg_stat_activity`:

```sql
SELECT application_name, count(*)
FROM pg_stat_activity
GROUP BY application_name;
```

To show it in the PostgreSQL log, add `%a` to `log_line_prefix`, for example `log_line_prefix = '%m [%p] %a '`.

### Request settings in SQL

{% hint style="warning" %}
Available from v2.7.0 ([#1140](https://github.com/prest/prest/pull/1140)).
{% endhint %}

Set `pg.request_settings` to let SQL see who is calling and how. Views, functions, triggers, column defaults and row level security policies can then authorize and audit by caller, instead of relying only on the `[access]` lists in `prest.toml`:

```toml
[pg]
request_settings = true
```

Or set it in the environment. `PREST_DB_REQUEST_SETTINGS` is read first, then `PREST_PG_REQUEST_SETTINGS`, then the TOML key. It is off by default.

Every statement that a table route (`/{database}/{schema}/{table}`, `/batch/{database}/{schema}/{table}`) or a `/_QUERIES` script runs is then wrapped in a transaction that first sets:

| Setting | Value |
| ------- | ----- |
| `request.method` | `GET`, `POST`, … |
| `request.path` | `/prest/public/orders` |
| `request.headers` | JSON object of the request headers, keyed by lower-case name, without `Authorization`, `Proxy-Authorization`, `Cookie`, `X-Api-Key`, `X-Auth-Token` and `X-Access-Token` |
| `request.jwt.claims` | JSON object of the claims of the bearer token pREST verified (`jwt.default` or `auth.enabled`); `{}` without one |

The names are the ones other Postgres-native API servers use, so SQL written for them reads these settings unchanged. The settings are local to that transaction, so a pooled connection never carries them into another request. Read them with `current_setting`:

```sql
-- each caller sees only their own rows
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_orders ON orders
    USING (owner = current_setting('request.jwt.claims', true)::json->>'sub');

-- in a trigger: stamp the /auth user on every write
NEW.updated_by := current_setting('request.jwt.claims', true)::json->'UserInfo'->>'username';
```

- Every claim of the token is kept, including the ones pREST itself does not read, such as `sub`, `role` or a tenant ID. The JSON keeps the token's key order and number digits. A payload that is not a JSON object becomes `{}`, so a `::json` cast always works.
- Values of a repeated header are joined with `", "`. `Host` is included.
- Inserts, updates, deletes, batch `VALUES` and batch `COPY` all run with the settings, so triggers and column defaults see them too.
- A failed `BEGIN`, `set_config`, statement or `COMMIT` is the request's error, and the transaction is rolled back.
- A value that is not a boolean logs `pg.request_settings is not a boolean, request settings are disabled` and leaves the feature off. Startup still succeeds.
- Postgres and TimescaleDB only. MySQL ignores the setting. Catalog routes, `/show` and `/_mcp` do not get the settings.

{% hint style="warning" %}
Only the credential headers listed above are left out of `request.headers`. Strip any other header that carries a secret, such as `X-Amz-Security-Token`, before requests reach pREST.

Row level security never applies to superusers or `BYPASSRLS` roles, and applies to a table's owner only with `FORCE ROW LEVEL SECURITY`. Connect pREST as a role that is none of these.

In v2.7.0 the [response cache](cache.md) keys responses by URL and user only, so leave it off for endpoints whose result depends on other claims or on headers. From v2.8.0 this is handled for you: with `pg.request_settings` on, the cache key also includes a SHA-256 digest of the settings SQL sees (method, path, non-credential headers and verified JWT claims, minus the request ID header), so a row level security filtered response is never served to another tenant. The key is unchanged while the setting is off.
{% endhint %}

Each statement costs a `BEGIN`, a `set_config` and a `COMMIT` more, and is prepared in its transaction instead of being reused from the `pg.cache` statement cache. That is why the key is opt-in.

`pg.cache` (default `true`) turns on the prepared-statement cache for each database connection. Its limits are fixed in v2.8.2: 512 statements, SQL up to 4 KiB each, 512 KiB in total, and idle statements closed after 60 s. A statement in a request with a body is not cached. Set `pg.cache = false` to turn the cache off.

### Debug Mode

Set environment variable `PREST_DEBUG` or `debug=true` in `prest.toml`.

```toml
debug = true
```

Debug mode disables JWT middleware at runtime and bypasses startup JWT validation.

### Logging

v2 uses Go's `slog` package for structured logging. JSON logs are emitted to stdout on **every** startup.

Database credentials are redacted in error logs ([#972](https://github.com/prest/prest/pull/972)).

**Since v2.4.2** ([#1023](https://github.com/prest/prest/pull/1023)), logs no longer carry caller-influenced SQL or parameter values:

| Path | What is logged |
| ---- | -------------- |
| Custom query scripts (`/_QUERIES`) | **No SQL at any level**, on both the read and write paths — the statement is composed from a template the caller feeds. Use PostgreSQL statement logging instead |
| CRUD routes | The statement at `debug`, with parameter **values** replaced by a count: `msg="generated SQL" parameter_count=2` |
| Script headers rejected by the value screen | A `warn` line naming the header only — never its value. Expect these on script endpoints hit by browsers |

Set the `PREST_LOG_LEVEL` environment variable to control verbosity:

| Level   | Description |
| ------- | ----------- |
| `debug` | CRUD SQL and detailed diagnostics |
| `info`  | General operational messages |
| `warn`  | Warnings such as public mode, config fallbacks, or auto-disabled features |
| `error` | Errors only |

### Custom queries storage

Filesystem scripts under `PREST_QUERIES_LOCATION` / `[queries] location` are the default. In **v2.2.0+**, database-backed storage and the `/_QUERIES/registry` admin API are also available — see [Custom Queries](../api-reference/custom-queries.md) and [v2.2.0](../releases/v2.2.0.md). The commented sample in [`samples/prest.sample.toml`](https://github.com/prest/prest/blob/v2.8.2/samples/prest.sample.toml) lists every `[queries]` key.

### pREST Studio

Embedded UI at `/_studio/` (v2.2.0+, enabled by default):

```toml
[studio]
enabled = true
```

Or `PREST_STUDIO_ENABLED=false` to disable. See [pREST Studio](prest-studio.md).

### Query Guard

Optional protection for installations exposed to third parties, not in a release yet ([#1012](https://github.com/prest/prest/pull/1012)): generated table reads are planned with `EXPLAIN (FORMAT JSON, VERBOSE)` and refused with `422` when the plan breaks a rule you configure: sequential scans, cost and row ceilings, join count, or no index scan. Disabled by default; policies can differ per database.

See [Query Guard](query-guard.md) for the full `[query_guard]` section and tuning guidance.

### Configuration resilience

Since **v2.0.0** ([#974](https://github.com/prest/prest/pull/974)), pREST does not abort startup because of configuration problems. Instead it logs warnings and applies safe fallbacks:

| Problem | Fallback |
| ------- | -------- |
| Missing, unreadable, or malformed TOML | Viper defaults and environment overrides |
| Invalid structured keys (`access.tables`, `cache.endpoints`, `databases`) | Zero/empty values + warning |
| Queries path unavailable | Retry `~/queries`; if that fails, disable custom queries |
| Cache storage path unavailable | Retry `./`; if that fails, disable cache |
| Invalid database registry entry | Entry skipped with warning |
| Unreachable registry entry (v2.5.2) | Served lazily; answers `503` `database unavailable` until it connects |
| `pg.single` / `PREST_PG_SINGLE` set (v2.5.2) | Ignored with a warning — see [Multi-database](multi-database.md#migrating-from-pgsingle) |
| Unsafe JWT/auth config | JWT or auth auto-disabled with error log. Exception: with `auth.enabled = true`, v2.8.0+ refuses to start on an unusable `jwt.key` — see [JWT](#jwt) |
| HMAC `jwt.key` below the RFC 7518 minimum (v2.4.2+) | Key discarded, then auth/JWT auto-disabled with error log. With `auth.enabled = true`, v2.8.0+ refuses to start instead — see [Auth](../api-reference/auth.md#hmac-key-requirements-v242) |
| Invalid `pg.timezone` or `?timezone=` (v2.6.0+) | Ignored with a warning; the server default zone is used — see [Session time zone](#session-time-zone) |
| `http.allowed_hosts` with entries but no host name in them (v2.6.0+) | Error log; every request gets 400 instead of the check being turned off — see [Allowed hosts](#allowed-hosts) |
| Invalid `http.request_id_header` (v2.6.0+) | Ignored with a warning; request IDs stay off — see [Request IDs](#request-ids) |
| Invalid `http.max_rows` (v2.8.2+) | Warning; `10000` is used — see [HTTP limits](#http-limits-v282) |
| Invalid `pg.request_settings` (v2.7.0+) | Ignored with a warning; request settings stay off — see [Request settings in SQL](#request-settings-in-sql) |
| Invalid `[guard]` value (v2.7.0+), including an integer that does not fit an `int`; for a boolean or number, even with the guard off | Error log; every request gets 500 instead of the guard being turned off — see [Request security](request-security.md#invalid-configuration) |

Startup still fails on a few errors that cannot fall back safely: an unknown `engine` value, a MySQL connection without a user or database (v2.5.0), a registry where **every** entry is unreachable (v2.5.2), from v2.6.0, a `PREST_CONFIG_JSON` document that cannot be applied (see [Configuration as JSON](#configuration-as-json)), and, from v2.8.0, `auth.enabled = true` with an empty or too-short `jwt.key` (see [JWT](#jwt)).

One more case is deliberate: [Query Guard](query-guard.md#requirements-and-startup-behavior) enabled with a rule on a database whose adapter cannot produce execution plans **aborts startup**. Falling back to "serve unprotected" would silently defeat the feature.

### Multi-database

pREST supports routing to multiple databases or clusters via a database registry: configure `[[databases]]` entries or `DATABASE_ALIAS_N` / `DATABASE_URL_N` environment pairs. Without a registry, list extra databases on the `[pg]` host in `pg.allowed_databases`. `pg.single` was removed in v2.5.2 and is ignored with a warning.

See the [Multi-database guide](multi-database.md) for URL routing, TOML examples, Kubernetes setup, and connection pooling. Full sample: [examples/multi-database-config.toml](examples/multi-database-config.toml).

Since **v2.3.0** ([#999](https://github.com/prest/prest/pull/999)), each alias can auto-select a **Postgres or Timescale** adapter. **v2.5.0** adds an explicit `engine = "mysql"` dialect ([#1048](https://github.com/prest/prest/pull/1048)). SQLite is still roadmap.

### Observability (OpenTelemetry) (v2.4.0)

Since **v2.4.0** ([#1003](https://github.com/prest/prest/pull/1003)), pREST supports **opt-in** OTLP/gRPC push telemetry — HTTP, Postgres, and MCP traces; `http.server.*` / `db.client.operation.duration` / `db.sql.connection.*` metrics; and a `slog` → OTel logs bridge that still writes to stdout. No new HTTP route is added — there is no `/metrics` scrape endpoint.

```toml
[otel]
enabled = false
service_name = "prestd"
# endpoint = "otel-collector:4317"
protocol = "grpc"
sample_ratio = 1.0
metrics_interval = "15s"
insecure = false
db_statement = false
```

| Key | Env override | Default | Purpose |
|---|---|---|---|
| `enabled` | `PREST_OTEL_ENABLED` | `false` | Master switch — zero overhead and no outbound connections when off |
| `service_name` | `PREST_OTEL_SERVICE_NAME` | `prestd` | Resource `service.name` |
| `endpoint` | `PREST_OTEL_ENDPOINT` | _(unset)_ | OTLP gRPC collector `host:port` |
| `protocol` | `PREST_OTEL_PROTOCOL` | `grpc` | Only `grpc` for now |
| `sample_ratio` | `PREST_OTEL_SAMPLE_RATIO` | `1.0` | Trace head sampling, clamped `0.0–1.0` |
| `metrics_interval` | `PREST_OTEL_METRICS_INTERVAL` | `15s` | Metric export period |
| `insecure` | `PREST_OTEL_INSECURE` | `false` | Disable TLS to collector (local/dev) |
| `db_statement` | `PREST_OTEL_DB_STATEMENT` | `false` | Record SQL text on DB spans (trusted environments only) |

Available from v2.7.0 ([#1154](https://github.com/prest/prest/pull/1154)): the upgraded otelhttp made the server body-size metrics opt-in. At startup pREST sets `OTEL_GO_X_HTTP_METRICS_OPTIN=http.server.request.body.size,http.server.response.body.size` when the variable is unset, so `http.server.request.body.size` and `http.server.response.body.size` keep being exported. Any value you set, even an empty one, is left alone.

If the exporter can't be built at startup, pREST logs a warning and keeps serving with telemetry disabled — setup fails closed. A self-contained SigNoz stack lives under `dev/signoz/` in the pREST repo (`make signoz-up` / `make signoz-down`) for local viewing. See [v2.4.0 release notes](../releases/v2.4.0.md).

### Allowed hosts

Available from v2.6.0 ([#1107](https://github.com/prest/prest/pull/1107)).

By default pREST answers a request whatever its `Host` header says. Anything that builds a URL or a cache entry from that header can then be pointed at a host you never meant to serve (an HTTP Host header attack). `http.allowed_hosts` lists the host names pREST serves:

```toml
[http]
allowed_hosts = ["api.example.com", ".example.org", "10.0.0.12"]
```

Or as a comma-separated variable: `PREST_HTTP_ALLOWED_HOSTS=api.example.com,.example.org,10.0.0.12`.

A request for any other host gets **400** `{"error": "invalid Host header"}` before routing, auth, or CORS run, so preflight requests are refused too. The rejection is logged as `request rejected: host not in http.allowed_hosts`.

| Entry | Matches |
| ----- | ------- |
| `api.example.com` | That host, in any case and on any port: `API.example.com:3000` matches |
| `.example.org` | `example.org` and every subdomain, such as `a.b.example.org` |
| `*` | Every host, including a request with no `Host` header |
| `::1` or `[::1]` | The IPv6 loopback, written either way |

- Unset or empty serves every host, as before.
- Entries are host names: a port is dropped with a warning, so `127.0.0.1:3000` is read as `127.0.0.1`. A trailing dot is ignored.
- If the setting has entries but none is a host name (such as `.` or `:8080`), every request gets 400. pREST logs an error instead of turning the check off.
- An HTTP/1.0 request without a `Host` header only matches `*`.

{% hint style="warning" %}
`/_health` and `/_ready` are checked too. Add the host your load balancer and probes send, often the pod or instance IP, or the probes fail with 400. A Kubernetes `httpGet` probe sends the pod IP unless you set `httpHeaders` with a `Host`.
{% endhint %}

### Request IDs

Available from v2.6.0 ([#1114](https://github.com/prest/prest/pull/1114)).

A request ID ties a client's error report to the access-log line of the same request. Set `http.request_id_header` to the header that carries it:

```toml
[http]
request_id_header = "X-Request-Id"
```

Or as a variable: `PREST_HTTP_REQUEST_ID_HEADER=X-Request-Id`. Unset, or empty in `prest.toml`, pREST adds no request ID and the access log keeps its usual format.

| Incoming header value | Request ID pREST uses |
| --------------------- | --------------------- |
| 1 to 200 printable ASCII characters, no spaces | The client's value, unchanged |
| Missing, empty, longer than 200 characters, or containing a space, a control character or any non-ASCII character | 32 lowercase hex characters (128 random bits) |

A value that does not qualify is replaced, never rejected.

- The header name is canonicalised, so `x-request-id` is used as `X-Request-Id`. A name that is not a valid header field name logs `http.request_id_header is not a valid header name, request IDs are disabled` and turns the feature off. Startup still succeeds.
- pREST sets the ID on the response before routing, auth or the host check run, so error responses carry it too: `400`, `404`, a request refused by [Allowed hosts](#allowed-hosts), and the `500` from a panic pREST recovers before it starts the response.
- Each access-log line ends with ` | ` and the request ID.
- When CORS is on, pREST lists the header in `Access-Control-Expose-Headers`, so browser scripts can read it. A browser that sends its own ID still needs the header in `cors.allowheaders`. See [CORS Support](cors-support.md).
- Handlers get the ID in the request header. Plugins read it with `middlewares.RequestIDFromContext(r.Context())`, which returns `""` when request IDs are off.
- A client chooses its own ID, so request IDs are neither authenticated nor guaranteed unique.

### HTTP limits (v2.8.2)

From [v2.8.2](../releases/v2.8.2.md), pREST caps how many rows one read returns and how much request data the server holds at once. Before v2.8.2, request bodies had no size limit, requests had no read timeout, and table reads had no row cap.

Each key is set in `[http]`. Its environment variable overrides the file.

| Key | Env var | Default | What it limits | What the client gets when the limit is hit |
| --- | --- | --- | --- | --- |
| `max_rows` | `PREST_HTTP_MAX_ROWS` | `10000` | Rows one read returns, and the largest `_page_size` | A table read stops at `max_rows` with no marker. A `_page_size` above it gets 400 `could not perform PaginateIfPossible: invalid page size`. A `_QUERIES` result above it gets 400 `result exceeds the maximum number of rows` |
| `max_body_bytes` | `PREST_HTTP_MAX_BODY_BYTES` | `10485760` (10 MiB) | Size of one request body | 413 `request body exceeds the limit of 10485760 bytes`. A chunked body gets the same answer |
| `max_inflight_body_bytes` | `PREST_HTTP_MAX_INFLIGHT_BODY_BYTES` | `536870912` (512 MiB) | Memory held by all request bodies at once | The request waits up to 1 s, then gets 503 `server is busy, retry later` with `Retry-After: 1` |
| `max_batch_records` | `PREST_HTTP_MAX_BATCH_RECORDS` | `10000` | Records in one batch insert | 413 `batch exceeds the limit of 10000 records` |
| `read_timeout` | `PREST_HTTP_READ_TIMEOUT` | `60` (seconds) | Time to receive a whole request | 408 `request body read timed out` |

Errors from these limits are JSON, for example `{"error": "request body exceeds the limit of 10485760 bytes"}`.

#### Invalid values

| Value | Result |
| --- | --- |
| `max_body_bytes`, `max_inflight_body_bytes`, `read_timeout` or `max_batch_records` is not a whole number above 0 (for example `read_timeout = 0` or `max_body_bytes = abc`) | `prestd` stops at startup with `invalid http limit` |
| `max_inflight_body_bytes` is below `max_body_bytes` | `prestd` stops at startup with `invalid http limit` |
| `max_rows` is 0, negative or not a number (for example `-1`) | Warning in the log; `10000` is used. Unset or empty uses `10000` without a warning |

`max_inflight_body_bytes` must be at least `max_body_bytes`. There is no unlimited value for `max_rows`.

#### Raise a limit

Set the key in `[http]` in `prest.toml`, or set its env var, then restart `prestd`:

```toml
[http]
max_rows = 50000
max_body_bytes = 20971520               # 20 MiB
max_inflight_body_bytes = 1073741824    # keep at least max_body_bytes
```

Raise a limit only when a client needs it. A higher limit lets one request use more memory. Size `max_inflight_body_bytes` for the most uploads you expect at the same time.

#### Renderers with a request body

A request with a body and a non-JSON `_renderer` (`xml`, `msgpack`, `csv`, `rows` or `columns`) holds 8 MiB of the in-flight budget until its response is rendered. A budget below 8 MiB refuses such requests with 413. If the JSON response to be rendered is larger than 1 KiB, pREST sends JSON instead, with `Content-Type: application/json` and the header `Prest-Renderer-Fallback: json`. A request with no body, such as a GET, keeps its renderer.

#### Login body (`/auth`)

With `auth.type = "body"`, the login body is capped at 64 KiB (65536 bytes). A longer body gets 413 `login body exceeds 65536 bytes`.

#### `read_timeout` and `timeout`

| Key | Default | Meaning |
| --- | --- | --- |
| `http.read_timeout` (v2.8.2) | 60 s | Time to receive a whole request. It also limits each write of a response to a request with a body |
| `http.timeout` | 60 s | Time one request may run inside pREST |

### Request security

{% hint style="warning" %}
Available from v2.7.0 ([#1044](https://github.com/prest/prest/pull/1044)).
{% endhint %}

`[guard]` is an opt-in middleware for per-client rate limits, attack payload inspection, IP allow and block lists, auto-bans and cloud provider range blocking, with optional shared state in Redis. It is off by default. See [Request security](request-security.md).

### CORS support

**Cross-Origin Resource Sharing**

`[cors]` sets which browser origins, request headers and methods may call pREST. The defaults allow every origin but only the `Content-Type` header and no `PATCH`, so a browser app that sends `Authorization` needs `allowheaders` changed. See [CORS Support](cors-support.md).

### Health check endpoints

| Endpoint | Purpose | Behavior |
|----------|---------|----------|
| `GET /_health` | Liveness | Pings the default database. Returns 503 when unhealthy. |
| `GET /_ready` | Readiness | Pings the default database and every registered alias ([#973](https://github.com/prest/prest/pull/973)). Use for Kubernetes readiness probes. |

For multi-database deployments, prefer `/_ready` over `/_health` as the readiness probe. See [Deploying with Docker](../deployment/deploying-with-docker.md).

## Related

- [Multi-database](multi-database.md)
- [examples/multi-database-config.toml](examples/multi-database-config.toml)
- [MCP over HTTP](mcp-over-http.md)
- [pREST Studio](prest-studio.md)
- [Custom Queries](../api-reference/custom-queries.md)
- [Auth](../api-reference/auth.md)
- [Request security](request-security.md)
- [v2.8.0 release notes](../releases/v2.8.0.md)
- [v2.7.0 release notes](../releases/v2.7.0.md)
- [v2.6.0 release notes](../releases/v2.6.0.md)
- [v2.4.2 release notes](../releases/v2.4.2.md)
- [v2.4.1 release notes](../releases/v2.4.1.md)
- [v2.4.0 release notes](../releases/v2.4.0.md)
- [Acronyms](../prestd/acronyms.md) · [JWT](../prestd/acronyms.md#jwt) · [MCP](../prestd/acronyms.md#mcp)
