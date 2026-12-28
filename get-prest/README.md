---
description: >-
  Download and run pREST — Docker, Homebrew, or Go — for instant
  REST and MCP APIs on SQL databases (PostgreSQL native today).
---

# Get pREST

Download and run pREST to get instant REST and MCP APIs for your SQL database.
PostgreSQL is the native adapter today — see [Databases](../databases/README.md).
If this is your first install, start with [Start with Docker](start-with-docker.md) or [Deploying with Docker](../deployment/deploying-with-docker.md). Compare channels in [Distribution](distribution.md).

* Use the Docker Hub image
* Use the GitHub image
* [Homebrew](start-with-homebrew.md) — `prestd` (homebrew-core) and `prest-mcp` ([prest/tap](https://github.com/prest/homebrew-tap))
* Download from [source](start-with-golang.md) and run
* GitHub [releases](https://github.com/prest/prest/releases)
* [Distribution channels](distribution.md) — which method for server vs MCP adapter

## Latest: v2.8.2

**[v2.8.2](../releases/v2.8.2.md)** (28 Dec 2026) is a security release. It closes six advisories, among them an SQL injection in `_QUERIES` scripts, and adds default limits for rows, request bodies and the response cache. The opt-in `[guard]` middleware now uses the OWASP Core Rule Set. See the [upgrade guide](../get-started/upgrading-to-v2.md), [pREST Studio](../get-started/prest-studio.md), [MCP over HTTP](../get-started/mcp-over-http.md), and [AI and MCP](../ai/README.md).

* **Binary:** [v2.8.2 assets](https://github.com/prest/prest/releases/tag/v2.8.2) (64-bit platforms only)
* **Docker:** `prest/prest:v2.8.2`
* **Go:** `go install github.com/prest/prest/v2/cmd/prestd@v2.8.2`

{% hint style="danger" %}
**Upgrade from v2.8.1 or earlier now.** A table read returns at most 10,000 rows by default, and a `_QUERIES` script that prints a column name needs the `ident` helper. See [v2.8.2 — Upgrading](../releases/v2.8.2.md#upgrading-from-v281).
{% endhint %}

{% hint style="danger" %}
**Coming from v2.7.0 or earlier?** Some requests and configurations that used to pass are refused: with `auth.enabled = true`, `prestd` does not start without a long enough `jwt.key`, and with `restrict = true`, write filters and joins need read access to every column they use. See [v2.8.0 — Upgrading](../releases/v2.8.0.md#upgrading-from-v270).
{% endhint %}

{% hint style="warning" %}
**Check your `jwt.key` length before you upgrade.** It must be at least 32 bytes for HS256. With `auth.enabled = true`, `prestd` refuses to start on a shorter key. With only `jwt.default = true`, the key is discarded and, without a JWKS, JWT checks switch off. See [Auth — HMAC key requirements](../api-reference/auth.md#hmac-key-requirements-v242).
{% endhint %}
* **MCP adapter:** `brew install prest/tap/prest-mcp` or see [Install pREST MCP Adapter](../ai/install-prest-mcp.md)

Database support labels: [Databases](../databases/README.md).

## Related

- [Homepage](../README.md)
- [Acronyms](../prestd/acronyms.md) ([REST](../prestd/acronyms.md#rest), [MCP](../prestd/acronyms.md#mcp))
- [Databases](../databases/README.md)
- [Get Started](../get-started/README.md)
- [v2.8.2 release notes](../releases/v2.8.2.md) · [v2.8.1 release notes](../releases/v2.8.1.md) · [v2.8.0 release notes](../releases/v2.8.0.md) · [v2.7.0 release notes](../releases/v2.7.0.md) · [v2.6.0 release notes](../releases/v2.6.0.md) · [v2.5.3 release notes](../releases/v2.5.3.md) · [v2.5.2 release notes](../releases/v2.5.2.md)
