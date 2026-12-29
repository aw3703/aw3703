# Ric (`aw3703`)

Building open-source agent infrastructure, verifiable LLM tooling, and deterministic SEC EDGAR financial diligence workflows.

[![BatchIn Public Stars](https://img.shields.io/github/stars/aw3703/batchin-public?style=flat-square&logo=github&label=batchin-public)](https://github.com/aw3703/batchin-public/stargazers)
[![edgar-xray Stars](https://img.shields.io/github/stars/aw3703/edgar-xray?style=flat-square&logo=github&label=edgar-xray)](https://github.com/aw3703/edgar-xray/stargazers)
[![Glama MCP Score](https://glama.ai/mcp/servers/aw3703/batchin-public/badges/score.svg)](https://glama.ai/mcp/servers/aw3703/batchin-public)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aw3703-batchin-public-e665c6da/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aw3703-batchin-public-e665c6da)
[![Website](https://img.shields.io/badge/batchin.tech-111111?style=flat-square)](https://batchin.tech)

---

## Featured Open-Source Projects

### 1. [aw3703/batchin-public](https://github.com/aw3703/batchin-public) (`v1.3.0`, Apache-2.0)

Standalone local LLM resilience tools, dual-protocol OpenAI/Anthropic gateway SDKs, MCP server, offline RFC 8032 Ed25519 receipt signer/verifier, Agent Skills (`npx skills add aw3703/batchin-public`), and zero-dependency physical-world evals.

| Component | What It Does | Entry Point |
| :--- | :--- | :--- |
| **`@batchin/json-auto-healer`** | Zero-token deterministic LLM JSON / tool-call repair engine (TS + Python, `100/100` pathological fixtures) | [`packages/json-auto-healer`](https://github.com/aw3703/batchin-public/tree/main/packages/json-auto-healer) |
| **`batchin-resilience`** | Zero-dependency Python RFC-0002 hedged TTFT stream racing + local ZDR secret/PII scanner (`batchin-guard`) | [`packages/resilience-python`](https://github.com/aw3703/batchin-public/tree/main/packages/resilience-python) |
| **VaaS Offline Signer & Verifier** | RFC-0001 Ed25519 + SHA-256 inference receipt signer and verifier (`@batchin/vaas`, `batchin-vaas`) | [`packages/vaas-sdk-python`](https://github.com/aw3703/batchin-public/tree/main/packages/vaas-sdk-python) |
| **BatchIn MCP Server** | Python stdio MCP server with 9 schema-verified tools & 4 resources (Glama + TensorBlock indexed) | [`packages/mcp-server`](https://github.com/aw3703/batchin-public/tree/main/packages/mcp-server) |
| **BatchIn-AltData Sample** | Standalone zero-dependency physical-world discovery eval (`altdata-eval`) with `OpenEnv`/`verifiers`/`Inspect AI` adapters | [`benchmarks/altdata-sample`](https://github.com/aw3703/batchin-public/tree/main/benchmarks/altdata-sample) |

### 2. [aw3703/edgar-xray](https://github.com/aw3703/edgar-xray) (`v1.0.0`, MIT)

Zero-dependency Python 3.10+ CLI and local Agent Skill (`npx skills add aw3703/edgar-xray`) for US equity fundamental valuation, operating-vs-financing reformulation, forensic accounting screens, two-year `10-K`/`20-F` footnote diffing, `DEF 14A` proxy audits, and split-adjusted point-in-time validation directly from SEC EDGAR filings.

---

### Verified MCP Server on Glama

<a href="https://glama.ai/mcp/servers/aw3703/batchin-public">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/aw3703/batchin-public/badges/card.svg" alt="BatchIn MCP server" />
</a>
