# Nucmesh MCP

**One MCP URL for 44 live public tools, plus a verified directory of 7,129 official Brazilian and global entities.**

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.nucmesh%2Fgateway-2ea44f)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.nucmesh)
[![Live Gateway](https://img.shields.io/badge/Live%20Gateway-nucmesh.com%2Fmcp-0b0c0e)](https://nucmesh.com/mcp)
[![Public Tools](https://img.shields.io/badge/Public%20Tools-44-1f6feb)](https://nucmesh.com/.well-known/mcp.json)
[![Official Entities](https://img.shields.io/badge/Official%20Entities-7%2C129-8250df)](https://nucmesh.com/explore)
[![A2A](https://img.shields.io/badge/A2A-v1.0-8250df)](https://nucmesh.com/.well-known/agent-card.json)

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=nucmesh&config=eyJ1cmwiOiJodHRwczovL251Y21lc2guY29tL21jcCJ9)

Connect **one** MCP endpoint, `https://nucmesh.com/mcp` (Streamable HTTP), and give your agent:

- **44 live public tools**: verified business directory, official Brazilian data, official YouTube, global open data, web/PDF extraction, domain and GitHub intel, and Ed25519 receipt verification.
- **7,129 official entities** built only from official public sources: Banco Central do Brasil, CVM, SUSEP, ANS, Anatel, ANAC, .gov.br bodies and the Official MCP Registry.
- **5,571 IBGE municipalities** and **2,005 CNAE** economic-activity codes.
- **Signed receipts**: every tool call returns an Ed25519-signed receipt that anyone can verify offline.

No scraping of private data, no video hosting, strict anti-SSRF on every fetch.

## Install

### Cursor

Click the **Add to Cursor** button above, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nucmesh": {
      "url": "https://nucmesh.com/mcp"
    }
  }
}
```

The button uses `https://cursor.com/en/install-mcp?name=nucmesh&config=eyJ1cmwiOiJodHRwczovL251Y21lc2guY29tL21jcCJ9`, where `config` is the Base64 of `{"url":"https://nucmesh.com/mcp"}`. Direct deeplink: `cursor://anysphere.cursor-deeplink/mcp/install?name=nucmesh&config=eyJ1cmwiOiJodHRwczovL251Y21lc2guY29tL21jcCJ9`.

### Claude Code

```bash
claude mcp add --transport http nucmesh https://nucmesh.com/mcp
```

Or add this repository as a Claude Code plugin marketplace:

```
/plugin marketplace add RenanCazon/nucmesh-mcp
/plugin install nucmesh@nucmesh
```

### Claude Desktop

Remote servers are added in **Settings → Connectors → Add custom connector** with the URL `https://nucmesh.com/mcp`. If your Claude Desktop build only reads local (stdio) servers from `claude_desktop_config.json`, use the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "nucmesh": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nucmesh.com/mcp"]
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "nucmesh": {
      "type": "http",
      "url": "https://nucmesh.com/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "nucmesh": {
      "serverUrl": "https://nucmesh.com/mcp"
    }
  }
}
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

### Access and authentication

- `initialize` and `tools/list` are public.
- **Anonymous free quota (no key):** 23 read tools (business directory and Compra Protegida status, official YouTube, Dados Vivos Brasil and Global Open Data) accept up to 20 `tools/call` per hour per IP, each with a signed receipt. Over the limit: HTTP 429 + `Retry-After`.
- Other `tools/call` requests need `Authorization: Bearer <token>` (OAuth 2.1 + PKCE, or a prepaid wallet key from https://nucmesh.com/wallet). Without a token they return HTTP 401 + `WWW-Authenticate`. Some tools are free and some are priced per call; see https://nucmesh.com/llms-full.txt.

## The 44 live public tools

The authoritative list is always `tools/list` on `https://nucmesh.com/mcp` and the [MCP Server Card](https://nucmesh.com/.well-known/mcp.json).

### Directory and receipts (4)

| Tool | What it does |
| --- | --- |
| `search_nodes` | Search verified Nucmesh tools, public-data nodes and businesses by keyword or handle. |
| `verify_node` | Verify a node's Ed25519 manifest signature, RFC 8785 content hash and revocation status. |
| `verify_receipt` | Fetch and verify an Ed25519-signed Nucmesh receipt by its receipt ID. |
| `verify_nucmesh_receipt` | Validate a `NucmeshReceiptV1` by receipt ID or raw JSON against the Nucmesh Ed25519 JWKS. |

### Verified businesses and Compra Protegida (7)

| Tool | What it does |
| --- | --- |
| `business_search` | Search Verified Business Profiles and the official public catalog by name, handle, domain, CNPJ, category, city or state. |
| `business_get_profile` | Full profile: verified checks with dates and receipt IDs, owner-declared policies, official channels and actions. |
| `business_check_trust` | Identity and domain verification checks for a business, CNPJ or domain, with explicit `not_verified` claims. |
| `business_list_offers` | Up to 10 owner-declared products or services with final prices and official item URLs. |
| `commerce_create_checkout` | Create a Compra Protegida (protected purchase) order and return a **human** checkout URL with a transparent fee summary. |
| `commerce_get_order` | Order status, timeline and protection state (`paid_held`, `shipped`, `delivered`, `released`, `disputed`, `refunded`...). |
| `commerce_get_receipt` | Latest signed receipt of an order plus its full event hash chain, public and PII-free. |

### Official Brazilian data (8)

| Tool | What it does |
| --- | --- |
| `br_bcb_indicators` | Latest official Banco Central indicators in one call: Selic target, IPCA (monthly and 12 months), CDI and PTAX USD/EUR. |
| `br_bcb_series` | Official Banco Central time series (PTAX, Selic, CDI, IPCA, IGP-M...). |
| `br_ibge_municipality` | The 5,571 official IBGE municipalities by name (accent-insensitive), state or IBGE code. |
| `br_ibge_cnae` | CNAE 2.3 economic-activity codes (2,005) by code or description. |
| `br_cep_lookup` | Brazilian postal code (CEP) lookup via ViaCEP with BrasilAPI fallback. |
| `br_national_holidays` | Brazilian national holidays of a year plus the next upcoming one. |
| `br_cnpj_lookup` | Public company registration data (Receita Federal open data) by CNPJ, with partner CPFs masked. |
| `br_fipe_price` | Official Tabela FIPE vehicle reference prices, brands, models and years. |

### Official YouTube (5)

| Tool | What it does |
| --- | --- |
| `youtube_latest_videos` | Up to 15 recent videos of a channel through the official public RSS feed. |
| `youtube_video_info` | Title, channel, thumbnail and embed URL through the official oEmbed endpoint. |
| `youtube_search_indexed` | Search the catalog of official YouTube channels of Brazilian institutions. |
| `youtube_search` | Open video search through the official YouTube Data API v3 when configured; otherwise a clean fallback from the official channel catalog. |
| `get_youtube_transcript` | oEmbed metadata and public captions with timestamps for a public YouTube video. |

Public video page: https://nucmesh.com/yt/<video_id> (official youtube-nocookie player; videos stay hosted on YouTube).

### Global open data (8)

| Tool | What it does |
| --- | --- |
| `wiki_summary` | Compact Wikipedia summary (official REST API) plus structured Wikidata facts. |
| `pkg_lookup` | Latest version, license, repository and deprecation status from npm, PyPI or crates.io. |
| `pkg_vulnerabilities` | Known vulnerabilities (GHSA/CVE, severity, fixed versions) from OSV.dev. |
| `weather_forecast` | Current conditions and a 1–7 day forecast for any city or coordinates (Open-Meteo). |
| `hn_search` | Hacker News search or front page through the official Algolia HN Search API. |
| `podcast_search` | Search the public podcast directory: title, author and official RSS feed URL. |
| `podcast_rss_episodes` | Recent episodes from a public podcast RSS/Atom feed (strict anti-SSRF). |
| `science_search` | Scholarly search over OpenAlex, Crossref and PubMed, deduplicated by DOI. |

### Research and filings (4)

| Tool | What it does |
| --- | --- |
| `arxiv_search` | Search arXiv papers by query, author, category and date range. |
| `arxiv_paper` | Structured metadata for an arXiv paper, with optional full-text extraction. |
| `sec_company_filings` | Recent SEC EDGAR filings (10-K, 10-Q, 8-K, 20-F, S-1...) by ticker or CIK. |
| `sec_filing_facts` | Structured XBRL financial facts (revenue, net income, assets, EPS...) from SEC EDGAR. |

### Web, documents and infrastructure (8)

| Tool | What it does |
| --- | --- |
| `extract_url` | Clean title, metadata and Markdown from a public URL (anti-SSRF). |
| `extract_pdf` | Page count, metadata and clean text from a public PDF URL (anti-SSRF). |
| `parse_document` | Markdown, tables and structured fields from PDFs and images, with OCR fallback. |
| `render_page` | Render a public URL in headless Chromium (Markdown, JSON or screenshot). |
| `web_search_clean` | Real-time web search with deduplicated results and clean excerpts. |
| `inspect_domain` | DNS, TLS certificate, HTTP security headers and RDAP/WHOIS for a domain. |
| `audit_domain` | Check a domain's DNS, HTTPS headers and agent discovery files (agent card, llms.txt, OpenAPI, OAuth metadata). |
| `inspect_github_repo` | Structured intel for a public GitHub repository: stats, releases, README summary and recent commits. |

## Official entity catalog (7,129, Level 0)

Every entity comes from an official public source and is listed as **Level 0 — official public data, not yet claimed** until its official representative claims it for free. Level 0 listings link to the official website and never enable purchases.

| Source | Entities |
| --- | ---: |
| Anatel (telecom operators) | 2,565 |
| Official MCP Registry (MCP servers) | 1,499 |
| ANS (health plans) | 1,098 |
| CVM (market participants and brokers) | 760 |
| Banco Central do Brasil (banks, fintechs, payment institutions, cooperatives) | 474 |
| SUSEP (insurers) | 367 |
| ANAC (airlines) | 276 |
| .gov.br public bodies and essential services | 90 |
| **Total** | **7,129** |

Counts as of 2026-12-22; live counters: https://nucmesh.com/v1/stats/home. Only public business data is stored: no personal CPF, personal phone, personal email or residential address.

Browse: https://nucmesh.com/explore · Search API: https://nucmesh.com/v1/public-entities/search

## Discovery for agents

- MCP endpoint: https://nucmesh.com/mcp
- MCP Server Card: https://nucmesh.com/.well-known/mcp.json
- A2A Agent Card: https://nucmesh.com/.well-known/agent-card.json
- llms.txt: https://nucmesh.com/llms.txt · full guide: https://nucmesh.com/llms-full.txt
- OpenAPI: https://nucmesh.com/openapi.json
- Receipt signing keys (JWKS): https://nucmesh.com/.well-known/jwks.json

## Publish your own MCP

Creators can publish an MCP server or OpenAPI at https://nucmesh.com/publish. Stores can claim a verified profile for free at https://nucmesh.com/publish/business.

## About this repository

The Nucmesh core runs hosted at **https://nucmesh.com**. This repository is the public MCP showcase and client installation hub (README + Claude Code marketplace manifest). It does not contain the Nucmesh backend or frontend source code.

- Website: https://nucmesh.com
- Docs: https://nucmesh.com/docs
- Support: https://nucmesh.com/support
