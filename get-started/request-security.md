---
description: >-
  Turn on pREST's opt-in [guard] middleware for per-client rate limits, attack
  payload inspection, IP allow and block lists, auto-bans and shared Redis state.
---

# Request security

Turn on `[guard]` to rate-limit each client, refuse requests that carry attack payloads, and allow or block client IP addresses before pREST runs auth or queries the database. The guard is off by default, and while it is off pREST behaves exactly as before.

{% hint style="warning" %}
Available from v2.7.0 ([#1044](https://github.com/prest/prest/pull/1044)).
{% endhint %}

The guard runs inside pREST. From v2.8.2 it uses [Coraza](https://github.com/corazawaf/coraza) with the [OWASP Core Rule Set](https://coreruleset.org/) v4.25.0 for payload inspection, in place of guard-core. It complements a reverse proxy or gateway in front of pREST; it does not replace one.

---

## Quick start

```toml
[guard]
enabled = true
rate_limit = 100          # requests per client IP per window; 0 turns rate limiting off
rate_limit_window = 60    # seconds
exclude_paths = ["/_health", "/_ready"]
```

Or with environment variables:

```shell
PREST_GUARD_ENABLED=true
PREST_GUARD_RATE_LIMIT=100
PREST_GUARD_EXCLUDE_PATHS=/_health,/_ready
```

`enabled = true` on its own inspects every request for attack payloads but does not rate-limit, because `rate_limit` defaults to `0`. To see what the guard would refuse before it refuses anything, start with `passive = true` (see [Passive mode](#passive-mode)).

---

## Settings

| TOML key | Environment variable | Default | Description |
| -------- | -------------------- | ------- | ----------- |
| `guard.enabled` | `PREST_GUARD_ENABLED` | `false` | Turn the guard on |
| `guard.passive` | `PREST_GUARD_PASSIVE` | `false` | Log what would be refused, refuse nothing. See [Passive mode](#passive-mode) |
| `guard.rate_limit` | `PREST_GUARD_RATE_LIMIT` | `0` | Requests each client IP may send per window. `0` turns rate limiting off. See [Rate limits](#rate-limits) |
| `guard.rate_limit_window` | `PREST_GUARD_RATE_LIMIT_WINDOW` | `60` | Window length in seconds |
| `guard.penetration_detection` | `PREST_GUARD_PENETRATION_DETECTION` | `true` | Inspect requests for attack payloads. See [Payload inspection](#payload-inspection) |
| `guard.max_body_bytes` | `PREST_GUARD_MAX_BODY_BYTES` | `8192` | How many leading bytes of a request body are inspected |
| `guard.blacklist` | `PREST_GUARD_BLACKLIST` | `[]` | IP addresses and CIDR ranges to refuse. See [IP allow and block lists](#ip-allow-and-block-lists) |
| `guard.whitelist` | `PREST_GUARD_WHITELIST` | `[]` | When not empty, the **only** IP addresses and ranges let in |
| `guard.exclude_paths` | `PREST_GUARD_EXCLUDE_PATHS` | `[]` | Paths that skip every guard check. See [Excluded paths](#excluded-paths) |
| `guard.trusted_proxies` | `PREST_GUARD_TRUSTED_PROXIES` | `[]` | Proxies whose `X-Forwarded-For` header names the client. See [Clients behind a proxy](#clients-behind-a-proxy) |
| `guard.auto_ban` | `PREST_GUARD_AUTO_BAN` | `false` | Ban a client for an hour after repeated attack payloads. See [Auto-ban](#auto-ban) |
| `guard.block_cloud_providers` | `PREST_GUARD_BLOCK_CLOUD_PROVIDERS` | `[]` | Refuse clients in these providers' published address ranges. See [Cloud provider ranges](#cloud-provider-ranges) |
| `guard.cache_url` | `PREST_GUARD_CACHE_URL` | | Store for rate-limit and ban state, `redis://` or `rediss://`. Empty keeps the state in memory. See [Several instances](#several-instances). From v2.8.2 |
| `guard.cache_prefix` | `PREST_GUARD_CACHE_PREFIX` | `prest_guard` | Prefix of the guard's store keys. From v2.8.2 |
| `guard.cache_fail_open` | `PREST_GUARD_CACHE_FAIL_OPEN` | `true` | What happens when the store does not answer. `true` keeps serving on this instance's memory. `false` answers `503`. From v2.8.2 |
| `guard.excluded_rules` | `PREST_GUARD_EXCLUDED_RULES` | `[]` | Attack rule IDs to turn off. See [Excluded rules](#excluded-rules). From v2.8.2 |
| `guard.redis_url`, `guard.redis_prefix`, `guard.redis_fail_open` | `PREST_GUARD_REDIS_URL`, `PREST_GUARD_REDIS_PREFIX`, `PREST_GUARD_REDIS_FAIL_OPEN` | | Still accepted. Aliases of the `cache_*` keys above, with the same defaults. Do not set both names to different values |

A `guard` object in [`PREST_CONFIG_JSON`](configuring-prest.md#configuration-as-json) is applied too. Every value is checked strictly: one that cannot be used makes every request answer `500`, as described in [Invalid configuration](#invalid-configuration).

### Environment variable lists

List variables are **comma-separated**, and spaces around entries are ignored:

```shell
PREST_GUARD_BLACKLIST=203.0.113.0/24,198.51.100.7
PREST_GUARD_EXCLUDE_PATHS="/_health, /_ready"
```

This is the opposite of `PREST_CORS_*` and `PREST_JWT_WHITELIST`, which split on spaces. A space-separated guard list is read as one entry. In `blacklist`, `whitelist` or `trusted_proxies` that entry is not an IP address, so every request gets `500`. In `exclude_paths` it matches no path. A variable replaces the whole list from `prest.toml`; it does not add to it.

---

## Where the guard runs

1. [`http.allowed_hosts`](configuring-prest.md#allowed-hosts) refuses requests for other hosts.
2. [CORS](cors-support.md) answers preflight requests.
3. The guard checks the request.
4. JWT and auth run, then the route.

The guard therefore covers `/auth`, `/_QUERIES`, `/_mcp`, `/_health`, `/_ready` and Studio as well as table routes, unless a path is [excluded](#excluded-paths).

## What a refused request gets

| Reason | Status | `error` | `check` in the log |
| ------ | ------ | ------- | ------------------ |
| Over the rate limit | `429`, with `Retry-After` set to the seconds left in the current window | `Too many requests` | `rate_limit` |
| Attack payload found, or a body with no `Content-Type` or with `text/plain` | `400` | `Suspicious activity detected` | `suspicious_activity` |
| Client on `blacklist`, or not on a non-empty `whitelist` | `403` | `Forbidden` | `ip_security` |
| Client's request brings its count to 10 under [auto-ban](#auto-ban) | `403` | `IP has been banned` | `suspicious_activity` |
| Client banned by [auto-ban](#auto-ban), later requests | `403` | `IP address banned` | `ip_security` |
| Client in a blocked cloud range | `403` | `Cloud provider IP not allowed` | `cloud_provider` |
| Store does not answer, with `cache_fail_open = false` | `503` | `Service temporarily unavailable` | none |

The body is pREST's usual error, `{"error": "Too many requests"}`, and follows `_renderer` like any other error. The guard's own `500` answers are covered in [Invalid configuration](#invalid-configuration) and [Several instances](#several-instances). The response keeps the CORS headers and, when configured, the [request ID](configuring-prest.md#request-ids), so a browser app can read it.

Each refusal is logged as a warning:

```json
{"time":"2026-11-27T10:15:02Z","level":"WARN","msg":"guard request blocked","passive":false,"check":"rate_limit","reason":"Rate limit exceeded (100 requests)","trigger":"","client_ip":"198.51.100.4","method":"GET","path":"/db/public/orders"}
```

For a payload, `reason` is `Suspicious activity detected`, and `trigger` lists the IDs of the Core Rule Set rules that matched, such as `crs rules 920350,920420,949110`. The log does not name the parameter or header that matched. Look up the rule IDs in the [Core Rule Set](https://coreruleset.org/docs/) to see what each one checks. To turn one off, see [Excluded rules](#excluded-rules).

## Response headers

With the guard on, every response it checks, served or refused, also carries these headers:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Resource-Policy: same-origin
X-Permitted-Cross-Domain-Policies: none
X-Download-Options: noopen
```

pREST has no setting to change or remove them. Responses on [excluded paths](#excluded-paths) do not get them.

{% hint style="warning" %}
`Strict-Transport-Security` tells a browser that reached pREST over HTTPS to use only HTTPS for that host **and all its subdomains** for a year. Browsers ignore it on plain HTTP. If a subdomain of the API host still serves plain HTTP, strip the header at your proxy before you turn the guard on.
{% endhint %}

---

## Rate limits

`rate_limit` caps how many requests one client IP may send in any `rate_limit_window` seconds, across all routes together. Every request over the limit gets `429`.

* The window is fixed, not sliding. It starts with the client's first request and ends `rate_limit_window` seconds later, then a new window starts. Refused requests count too, so a client that keeps retrying stays refused until its window ends.
* The guard counts requests before any token is checked, so unauthenticated requests and `POST /auth` logins count too. This also slows down password guessing.
* CORS preflights do not count: the CORS layer answers them before the guard runs.
* Each instance counts on its own unless `cache_url` is set. See [Several instances](#several-instances).
* Behind a load balancer, set [`trusted_proxies`](#clients-behind-a-proxy), or every client shares the balancer's address and one limit.
* Health probes count like any other client. Put `/_health` and `/_ready` in `exclude_paths` so a probe never gets `429`.

## Payload inspection

With `penetration_detection = true` (the default), the guard checks the method, the URL and query string, the request headers (cookies included) and the first `max_body_bytes` bytes of the body against the Core Rule Set. The guard refuses a request when its matching rules add up to a blocking score. One matching rule alone may not refuse it. A refused request gets `400`.

Requests with a body must send a `Content-Type`. A body with no `Content-Type`, or with `text/plain`, gets `400`. See [Upgrading the guard to v2.8.2](#upgrading-the-guard-to-v282).

pREST's own query syntax passes on the default rules, for example `id=$in.1,2`, `name=$ilike.%25n1%25`, `name=$like.n1%25`, `_order=-id`, `_count=*`, `_select=id,name&_page=1&_page_size=2`, `_groupby=name` and `created=$gt.2020-01-01`.

Each inspected body reserves memory from [`http.max_inflight_body_bytes`](configuring-prest.md#http-limits-v282) while the guard checks it. The reservation is 6 MiB, plus 6 KiB for every byte of the first 2 KiB of the body, plus 128 bytes for each byte of the body. At the default 8 KiB, one inspected body reserves about 19 MiB. When the budget is used up, the request gets `503`. A `GET` with no body reserves nothing.

{% hint style="warning" %}
**Legitimate data can look like an attack.** A write whose body holds SQL text such as `SELECT * FROM t WHERE a = 1`, an HTML snippet with a `<script>` tag, or `; DROP TABLE` is refused with `400`, and so is a filter value such as `union select` or `../../`. If your data contains such text, run in [passive mode](#passive-mode) first and read the log. Then exclude the affected paths, or set `penetration_detection = false` to keep only rate limits and IP rules.
{% endhint %}

* A body longer than `max_body_bytes` is checked as URL-encoded text. The bytes past the limit are not inspected, and the request is still served. A larger value inspects more of each body at a higher CPU and memory cost per request.
* Clients on a non-empty `whitelist` are not inspected.
* With [`auto_ban`](#auto-ban), repeated matches ban the client.

## Excluded rules

From v2.8.2, `excluded_rules` turns off Core Rule Set rules by ID. Use it when a rule refuses legitimate traffic, and first confirm the rule ID in the log's `trigger`:

```toml
[guard]
excluded_rules = [920350]
```

Accepted IDs are 911100 to 944999, except the setup rules 9xx000 to 9xx099. Rule 949110 cannot be excluded. Turn off the narrowest rule that fixes the problem.

## IP allow and block lists

```toml
[guard]
enabled = true
blacklist = ["203.0.113.0/24", "198.51.100.7"]
```

* `blacklist` refuses the listed addresses and ranges with `403`.
* `whitelist` is an **allowlist**. As soon as it has an entry, every client that is not on it gets `403`. Listed clients skip rate limits and payload inspection.
* Entries are IP addresses or CIDR ranges. Any other entry, such as a host name, makes every request answer `500`. See [Invalid configuration](#invalid-configuration).
* Both lists match the client address pREST resolved, which is the forwarded address behind a [trusted proxy](#clients-behind-a-proxy).

{% hint style="danger" %}
Do not use `whitelist` to exempt a few addresses from rate limits. It locks out every client that is not listed, load balancer health checks included, unless their paths are in `exclude_paths`.
{% endhint %}

## Clients behind a proxy

Without `trusted_proxies`, the client is the address of the TCP connection. Behind a load balancer or reverse proxy that is the proxy, for every request. All clients then share one rate limit, the IP lists cannot tell them apart, and an auto-ban locks out everyone.

List the proxies' addresses or ranges in `trusted_proxies`:

```toml
[guard]
enabled = true
trusted_proxies = ["10.0.0.0/8"]
```

When the connection comes from a listed proxy, pREST reads `X-Forwarded-For` from the right and skips addresses that are themselves trusted proxies. The first address that is not one is the client. If every address is a trusted proxy, the leftmost one is used.

| Connection from | `X-Forwarded-For` | Client |
| --------------- | ----------------- | ------ |
| `10.0.0.5` (trusted) | `198.51.100.4` | `198.51.100.4` |
| `10.0.0.5` (trusted) | `203.0.113.66, 198.51.100.4` | `198.51.100.4`. The client sent the first entry itself |
| `10.0.0.5` (trusted) | `198.51.100.4, 10.0.0.9` | `198.51.100.4`. `10.0.0.9` is a trusted proxy too |
| `192.0.2.10` (not trusted) | `198.51.100.4` | `192.0.2.10`. The header is ignored |

* Several `X-Forwarded-For` header lines are read as one list.
* An entry may carry the port some proxies append, such as `198.51.100.4:51234` or `[2001:db8::1]:51234`.
* If an entry pREST reaches on the way is not an IP address, it ignores the header and uses the connection's address.
* `X-Real-IP` and `Forwarded` are not read.
* `trusted_proxies` entries must be IP addresses or CIDR ranges. A host name makes every request answer `500`.

## Passive mode

`passive = true` runs every check but refuses nothing. A request that would have been refused is served and logged with `"passive":true`:

```json
{"time":"2026-11-27T10:15:02Z","level":"WARN","msg":"guard request blocked","passive":true,"check":"suspicious_activity","reason":"Suspicious activity detected","trigger":"crs rules 920350,920420,949110","client_ip":"198.51.100.4","method":"POST","path":"/db/public/orders"}
```

* Passive mode covers rate limits, payload inspection, the IP lists and cloud ranges.
* It never bans, even with `auto_ban = true`.
* An [invalid configuration](#invalid-configuration) still answers `500`.

## Auto-ban

`auto_ban = true` bans a client that keeps sending attack payloads. pREST counts the attack detections for each client, across all attack categories. The request that brings the count to 10 gets `403` `IP has been banned`. Every later request from that client gets `403` `IP address banned` for the next hour, whatever it contains. Other clients are not affected.

* The threshold (10) and the ban length (one hour) are fixed.
* The count lasts one hour from the client's first detection, then starts again.
* Requests refused by the rate limit, and protocol refusals such as a missing `Content-Type`, do not count toward a ban.
* Counts and bans are kept in the cache store, so every instance that shares it sees them. The store is in memory, or in Redis when `cache_url` is set.
* Loopback addresses (`127.0.0.0/8` and `::1`) and trusted proxies are never banned.

{% hint style="warning" %}
Behind a load balancer, set `trusted_proxies` before you turn on `auto_ban`. Otherwise the ban lands on the balancer's address and locks out every client at once. That is why `auto_ban` is off by default.
{% endhint %}

## Cloud provider ranges

```toml
[guard]
enabled = true
block_cloud_providers = ["AWS", "GCP", "Azure"]
```

A client whose address is in one of these providers' published ranges gets `403`. The accepted names are `AWS`, `GCP`, `Azure`, `DigitalOcean`, `Linode` and `Vultr`. Case does not matter. Any other name makes every request answer `500`.

pREST downloads the ranges in the background on the first request that reaches the check, not at startup, and refreshes them every hour. It needs outbound HTTPS access to the providers' sites. A failed download is retried after a minute. Until the first download succeeds, that provider's addresses are let through.

## Excluded paths

`exclude_paths` lists paths that skip every guard check, the IP lists and rate limits included. An entry covers that path and everything below it: `/_health` covers `/_health` and `/_health/db`, but not `/_healthz`. The query string is not part of the match.

```toml
[guard]
enabled = true
exclude_paths = ["/_health", "/_ready"]
```

While `exclude_paths` is empty, no path is skipped. Earlier versions did not inspect these paths for payloads by default: `/docs`, `/redoc`, `/openapi.json`, `/openapi.yaml`, `/favicon.ico` and `/static`. From v2.8.2 they are checked like any other path, so requests to a database or table named `docs` or `static` are now inspected. Adding them to `exclude_paths` is not the same: it also skips the rate limit and the IP lists, so add them only if you accept that.

## Several instances

Without `cache_url`, each instance keeps its own rate-limit counts and bans in memory, and a restart clears them. A client whose requests are spread over several instances can then send `rate_limit` requests to each one. Set `cache_url` to share the state:

```toml
[guard]
enabled = true
rate_limit = 100
cache_url = "redis://redis:6379/0"
```

* Counts and bans then survive a restart of prestd, and every instance that uses the same store shares them.
* Keys are `<cache_prefix>:<kind>:<key>`. For example, the rate-limit counter for one client is `prest_guard:rate_limit:198.51.100.4`. Ban and detection keys use `banned_ips:` and `detections:` in place of `rate_limit:`. Give each deployment that shares a Redis database its own prefix.
* prestd does not contact Redis at startup. It starts even when Redis is down, and a store error shows up on requests instead.
* Keys from v2.7.x and v2.8.1 are not read. See [Upgrading the guard to v2.8.2](#upgrading-the-guard-to-v282).

`cache_fail_open` decides what happens when the store does not answer:

| `cache_fail_open` | Store does not answer |
| ----------------- | --------------------- |
| `true` (default) | Requests are served on this instance's memory. Logs `guard cache store unavailable` with `"fallback":true`, and logs once more when the store recovers |
| `false` | Requests get `503` `Service temporarily unavailable` |

While the store is not answering, each request first waits for the Redis timeouts. With a host that does not reply at all, this was about 25 seconds per request in a test.

## Invalid configuration

The guard fails closed. If a `[guard]` value cannot be used, prestd still starts, but every request gets `500` `{"error":"guard configuration invalid"}` instead of running without the protection you asked for. The cause is only in the log, written with every request:

```json
{"time":"2026-11-27T10:15:02Z","level":"ERROR","msg":"guard config invalid, failing closed","err":"guard config invalid: guard.rate_limit: \"100/min\" is not a valid integer"}
```

A value is invalid when:

* `enabled`, `passive`, `penetration_detection`, `auto_ban` or `cache_fail_open` is not a boolean, such as `yes` or `on`. `true`, `false`, `1` and `0` work.
* `rate_limit`, `rate_limit_window` or `max_body_bytes` is not a whole number, such as `100/min` or `2.5`, `rate_limit` is negative, or `rate_limit_window` or `max_body_bytes` is `0` or less. An integer that does not fit Go's `int` is invalid too: a fractional or overflowing number, or `±Inf` (v2.7.0, [#1148](https://github.com/prest/prest/pull/1148)).
* A `blacklist`, `whitelist` or `trusted_proxies` entry is not an IP address or CIDR range.
* A `block_cloud_providers` name is unknown, or a `Provider:!region` entry is malformed.
* An `excluded_rules` ID is outside 911100 to 944999, or is a setup rule (9xx000 to 9xx099). Rule 949110 is refused.
* `cache_url` has a scheme other than `redis`, `rediss` or `memory`, or is malformed. This is checked only when `rate_limit` is above 0, or `auto_ban` is on outside passive mode.
* `cache_*` and its `redis_*` alias are both set to different values.

{% hint style="warning" %}
The first two cases apply even while the guard is off. A boolean or number in `[guard]` that cannot be read makes every request answer `500`, even with `enabled` unset or `false`.
{% endhint %}

---

## Upgrading from v2.7.0 or v2.8.1

### Upgrading the guard to v2.8.2

Follow these steps when you upgrade a server that has `[guard]` on. The server-wide upgrade steps are in the [v2.8.2 release notes](../releases/v2.8.2.md#upgrading-from-v281).

1. **Send a `Content-Type` with every body.** A request with a body and no `Content-Type`, or with `text/plain`, now gets `400` `Suspicious activity detected`. Send `Content-Type: application/json` for JSON bodies. Curl's default form type is accepted.
2. **Try passive mode first.** Set `passive = true`, send your normal traffic, and read the `trigger` field of each log line. The rules match different text than before, so a request that passed may now match a rule.
3. **Turn off the rules that get in the way.** Add the rule IDs from `trigger` to `excluded_rules`, within the range in [Excluded rules](#excluded-rules). Then turn passive mode off.
4. **Use the `cache_*` names.** `cache_url`, `cache_prefix` and `cache_fail_open` replace the `redis_*` keys. The `redis_*` keys still work. If you set a `cache_*` key and its `redis_*` alias to different values, the configuration is invalid and every request gets `500`.
5. **Check the Redis permissions.** With `cache_url` set, the Redis user must be allowed to run `MULTI`, `EXEC`, `SET`, `INCR`, `PTTL`, `PEXPIRE` and `EXISTS` on keys that start with `cache_prefix`.
6. **Expect old counts and bans to be ignored.** The Redis key layout changed, so v2.8.2 does not read the counters or bans that earlier versions wrote. Clients start again from zero.
7. **Check the paths that were skipped by default.** Earlier versions did not inspect `/docs`, `/redoc`, `/openapi.json`, `/openapi.yaml`, `/favicon.ico` and `/static` by default. v2.8.2 inspects them. `exclude_paths` also skips the rate limit and the IP lists, so add only paths that need no protection.

Other changes in the guard:

* The rate limit is a fixed window, not a sliding one. See [Rate limits](#rate-limits).
* Auto-ban counts attack detections across all attack categories, for one hour from the first detection, and the count is shared through the store. See [Auto-ban](#auto-ban).
* prestd does not contact Redis at startup. A store error shows up on requests.
* With `cache_fail_open = false`, a store error answers `503`, not `500`.

---

## Troubleshooting

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| Every request answers `500` `{"error":"guard configuration invalid"}` | A `[guard]` value is invalid | Read the `err` field of the `guard config invalid, failing closed` log line. See [Invalid configuration](#invalid-configuration) |
| Every request answers `503` `Service temporarily unavailable` | The store does not answer, with `cache_fail_open = false` | Restore the store, or set `cache_fail_open = true` to serve on memory meanwhile |
| A JSON write answers `400` `Suspicious activity detected` | The request has no `Content-Type`, or sends `text/plain` | Send `Content-Type: application/json`. See [Upgrading the guard to v2.8.2](#upgrading-the-guard-to-v282) |
| Every client gets `403` `Forbidden` | `whitelist` has entries, so only those addresses are let in | Empty `whitelist`, or list every client range. See [IP allow and block lists](#ip-allow-and-block-lists) |
| All clients get `429` together, or one ban locks everyone out | pREST is behind a proxy and sees only the proxy's address | Set `trusted_proxies`. See [Clients behind a proxy](#clients-behind-a-proxy) |
| Load balancer or Kubernetes probes fail with `429` or `403` | Probes go through the guard like any client | Add `/_health` and `/_ready` to `exclude_paths` |
| A normal-looking write gets `400` `Suspicious activity detected` | Payload inspection matched text in the request | Read `reason` in the log. See [Payload inspection](#payload-inspection) |
| `PREST_GUARD_EXCLUDE_PATHS` has no effect | The paths were separated by spaces | Separate them with commas. See [Environment variable lists](#environment-variable-lists) |

---

## Related

* [Configuring pREST](configuring-prest.md)
* [CORS Support](cors-support.md)
* [Allowed hosts](configuring-prest.md#allowed-hosts)
* [Auth](../api-reference/auth.md)
* [Deploying with Docker](../deployment/deploying-with-docker.md)
* [v2.7.0 release notes](../releases/v2.7.0.md)
* [v2.8.2 release notes](../releases/v2.8.2.md#security-fixes)
* [HTTP limits](configuring-prest.md#http-limits-v282)
* [Acronyms — HTTP](../prestd/acronyms.md#http) · [JWT](../prestd/acronyms.md#jwt)
