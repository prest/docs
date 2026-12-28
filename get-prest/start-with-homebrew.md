# Start with Homebrew

### Prerequisites

* macOS (or Linux with [Homebrew](https://brew.sh/))
* [Homebrew](https://brew.sh/)

***

## Install prestd (homebrew-core)

Install the pREST server from the official Homebrew core formula:

```sh
brew install prestd
```

Formula: [formulae.brew.sh/formula/prestd](https://formulae.brew.sh/formula/prestd) [![Homebrew](https://img.shields.io/badge/dynamic/json.svg?url=https://formulae.brew.sh/api/formula/prestd.json\&query=$.versions.stable\&label=homebrew)](https://formulae.brew.sh/formula/prestd)

Check which version Homebrew installed:

```sh
brew info prestd
```

{% hint style="danger" %}
**You need v2.8.2 or later.** Earlier versions are affected by the [security issues fixed in v2.8.2](../releases/v2.8.2.md#security-fixes). On 28 Dec 2026 the core formula was at 2.8.2. If `brew upgrade prestd` still gives an older version, run `brew update` first, or install [v2.8.2 from GitHub Releases](https://github.com/prest/prest/releases/tag/v2.8.2) or with [Docker](../deployment/deploying-with-docker.md).
{% endhint %}

***

## Install prest-mcp (pREST Homebrew tap)

Clients such as Cursor and Claude Desktop speak MCP over **stdio**. pREST exposes MCP over **HTTP** at `/_mcp`. The official adapter bridges the two.

Formulae that are not in homebrew-core ship from the [prest/homebrew-tap](https://github.com/prest/homebrew-tap) repository:

| Formula | Package | Description |
|---------|---------|-------------|
| `prest-mcp` | [prest-mcp-adapter](https://github.com/prest/prest-mcp-adapter) | Stdio MCP adapter for pREST’s `/_mcp` endpoint |

### Install

```sh
brew install prest/tap/prest-mcp
```

Or tap once, then install:

```sh
brew tap prest/tap
brew install prest-mcp
```

### Quick check

```sh
PREST_MCP_URL=http://localhost:3000/_mcp prest-mcp
```

Point MCP clients at this binary — see [Install pREST MCP Adapter](../ai/install-prest-mcp.md), the [Homebrew adapter tutorial](../tutorials/install-prest-mcp-homebrew.md), [Cursor](../ai/cursor.md), and [Claude Desktop](../ai/claude-desktop.md).

***

## Next steps

1. Configure and run **prestd** against your Postgres database — [Configuring pREST](../get-started/configuring-prest.md).
2. Confirm MCP discovery: `curl -s http://localhost:3000/_mcp`.
3. Connect your IDE with the adapter — [Cursor](../ai/cursor.md) or [Claude Desktop](../ai/claude-desktop.md).
4. Compare install channels — [Distribution](distribution.md).

## Related documentation

- [Install adapter with Homebrew](../tutorials/install-prest-mcp-homebrew.md)
- [Install pREST MCP Adapter](../ai/install-prest-mcp.md)
- [AI and MCP](../ai/README.md)
- [MCP over HTTP](../get-started/mcp-over-http.md)
- [Distribution channels](distribution.md)
- [Get pREST](README.md)
- [homebrew-tap](https://github.com/prest/homebrew-tap) · [prest-mcp-adapter](https://github.com/prest/prest-mcp-adapter)
