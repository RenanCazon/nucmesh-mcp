# Nucmesh MCP

**One MCP URL for 8+ verified AI tools.**

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.nucmesh%2Fgateway%20active-2ea44f)](https://registry.modelcontextprotocol.io/v0/servers?search=com.nucmesh/gateway)
[![Live Gateway](https://img.shields.io/badge/Live%20Gateway-nucmesh.com%2Fmcp-0b0c0e)](https://nucmesh.com/mcp)
[![Verified Tools](https://img.shields.io/badge/Verified%20Tools-8-1f6feb)](https://nucmesh.com)
[![A2A](https://img.shields.io/badge/A2A-v1.0-8250df)](https://nucmesh.com/.well-known/agent-card.json)

[![Add to Cursor](https://img.shields.io/badge/Add%20to-Cursor-111111?logo=cursor&logoColor=white)](cursor://anysphere.cursor-deeplink/mcp/install?name=nucmesh&config=eyJ1cmwiOiJodHRwczovL251Y21lc2guY29tL21jcCJ9)

Connect **one** MCP endpoint, `https://nucmesh.com/mcp`, and unlock PDF extraction, YouTube transcripts, web extraction, DNS/SSL intel, GitHub analysis, trust checks and receipt verification. No 10 accounts, no 10 subscriptions, zero captchas. Every tool manifest is Ed25519-signed and every execution returns a cryptographic receipt.

## Install

### Cursor

Click **[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=nucmesh&config=eyJ1cmwiOiJodHRwczovL251Y21lc2guY29tL21jcCJ9)**, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nucmesh": {
      "url": "https://nucmesh.com/mcp"
    }
  }
}
```

### Claude Code / CLI

```bash
claude mcp add --transport http nucmesh https://nucmesh.com/mcp
```

Or add this repository as a Claude Code plugin marketplace:

```
/plugin marketplace add RenanCazon/nucmesh-mcp
/plugin install nucmesh@nucmesh
```

### Any MCP client (Streamable HTTP)

```json
{
  "mcpServers": {
    "nucmesh": {
      "url": "https://nucmesh.com/mcp",
      "transport": "streamable-http"
    }
  }
}
```

**Auth note:** discovery (`initialize` and `tools/list`) is public and works without a token. `tools/call` requires a Bearer capability token (or OAuth 2.1 PKCE). Add it as `"headers": { "Authorization": "Bearer <token>" }`.

## 8 verified live tools

| Tool | What it does | Page | MCP endpoint |
| --- | --- | --- | --- |
| `web-extract` | Clean text, metadata and links from a public web page | [@nucmesh/web-extract](https://nucmesh.com/@nucmesh/web-extract) | [`/mcp`](https://nucmesh.com/@nucmesh/web-extract/mcp) |
| `pdf-extract` | Clean text, metadata and page count from a public PDF URL | [@nucmesh/pdf-extract](https://nucmesh.com/@nucmesh/pdf-extract) | [`/mcp`](https://nucmesh.com/@nucmesh/pdf-extract/mcp) |
| `youtube-transcript` | Clean transcript with timestamps and video metadata | [@nucmesh/youtube-transcript](https://nucmesh.com/@nucmesh/youtube-transcript) | [`/mcp`](https://nucmesh.com/@nucmesh/youtube-transcript/mcp) |
| `domain-intel` | DNS (A/AAAA/MX/TXT/NS), TLS certificate validity, HTTP headers and RDAP | [@nucmesh/domain-intel](https://nucmesh.com/@nucmesh/domain-intel) | [`/mcp`](https://nucmesh.com/@nucmesh/domain-intel/mcp) |
| `github-intel` | Public repo metadata: stars, language, releases, README summary, activity | [@nucmesh/github-intel](https://nucmesh.com/@nucmesh/github-intel) | [`/mcp`](https://nucmesh.com/@nucmesh/github-intel/mcp) |
| `trust-check` | Verify a node or creator's identity, signature and trust level | [@nucmesh/trust-check](https://nucmesh.com/@nucmesh/trust-check) | [`/mcp`](https://nucmesh.com/@nucmesh/trust-check/mcp) |
| `receipt-verifier` | Verify an Ed25519-signed Nucmesh execution receipt | [@nucmesh/receipt-verifier](https://nucmesh.com/@nucmesh/receipt-verifier) | [`/mcp`](https://nucmesh.com/@nucmesh/receipt-verifier/mcp) |
| `sandbox` | Safe sandbox node for testing calls and receipts | [@nucmesh/sandbox](https://nucmesh.com/@nucmesh/sandbox) | [`/mcp`](https://nucmesh.com/@nucmesh/sandbox/mcp) |

The gateway also exposes registry tools (`search_nodes`, `verify_node`, `verify_receipt`). Agents can discover Nucmesh over A2A v1.0 via the [Agent Card](https://nucmesh.com/.well-known/agent-card.json) and `https://nucmesh.com/a2a`.

## Founding 100 for creators

**Monetize your MCP in 2 minutes. Skip auth, Stripe, and billing.**

1. Sign in with GitHub
2. Import your MCP URL or OpenAPI spec
3. Set a USD price per call

**Founding 100: 0% platform fee for 12 months · 5% standard · USD payouts via Stripe**

Publish at **https://nucmesh.com/publish**.

## About this repository

The Nucmesh core runs hosted at **https://nucmesh.com**. This repository is only the public MCP showcase and client installation hub (README + Claude Code marketplace manifest). It does not contain the Nucmesh backend or frontend source code.

- Website: https://nucmesh.com
- Docs: https://nucmesh.com/docs
- Support: https://nucmesh.com/support
