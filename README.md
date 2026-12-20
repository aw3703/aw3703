# Ric (`aw3703`)

Building **[BatchIn](https://batchin.tech)** — a verifiable inference gateway for open-source frontier models (dual OpenAI + Anthropic protocols, per-request `X-BatchIn-ZDR`, RFC 8032 Ed25519 VaaS receipts) and procedural physical-world RLVR benchmarks.

[![BatchIn Public Stars](https://img.shields.io/github/stars/aw3703/batchin-public?style=flat-square&logo=github&label=batchin-public)](https://github.com/aw3703/batchin-public/stargazers)
[![CI Gate](https://img.shields.io/github/actions/workflow/status/aw3703/batchin-public/ci.yml?branch=main&style=flat-square&label=CI%20Gate)](https://github.com/aw3703/batchin-public/actions/workflows/ci.yml)
[![Glama MCP Score](https://glama.ai/mcp/servers/aw3703/batchin-public/badges/score.svg)](https://glama.ai/mcp/servers/aw3703/batchin-public)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)](https://api.batchin.tech/openapi.json)
[![Website](https://img.shields.io/badge/batchin.tech-111111?style=flat-square)](https://batchin.tech)

---

## Featured Open-Source Project: [aw3703/batchin-public](https://github.com/aw3703/batchin-public)

Client SDKs, CLI, MCP Server, offline Ed25519 receipt verifiers, and the standalone zero-dependency **BatchIn-AltData** physical-world benchmark sample.

| Component | What It Does | Entry Point |
| :--- | :--- | :--- |
| **Dual-Protocol Gateway API** | Drop-in OpenAI (`/v1/chat/completions`, `/v1/responses`) & Anthropic (`/v1/messages`) routing for `kimi-k3.1-pro`, `minimax-m4`, `glm-5.4`, `deepseek-v4-pro`, `deepseek-v4.1-flash`, `qwen3.8-max` | [`api.batchin.tech/v1/models`](https://api.batchin.tech/v1/models) |
| **BatchIn MCP Server (`v0.2.0`)** | Zero-dependency Python stdio MCP connector with 9 schema-verified tools & 4 resources (live on Glama) | [`packages/mcp-server`](https://github.com/aw3703/batchin-public/tree/main/packages/mcp-server) |
| **VaaS Offline Receipt Verifier** | Client-side RFC 8032 Ed25519 + SHA-256 verification for billable inference receipts (`@batchin/vaas`, `batchin-vaas`) | [`batchin.tech/en/verify`](https://batchin.tech/en/verify) |
| **Zero-Data-Retention (`X-BatchIn-ZDR`)** | Per-request `X-BatchIn-ZDR: true` enforces metadata-only logging, trace redaction, and `Cache-Control: no-store` | [`batchin.tech/en/privacy`](https://batchin.tech/en/privacy) |
| **BatchIn-AltData Public Sample** | Standalone pure-Python physical-world discovery benchmark (`cstr-kinetics-public`, `compositional-ode-public`) — runs locally in ~4s with zero dependencies | [`benchmarks/altdata-sample`](https://github.com/aw3703/batchin-public/tree/main/benchmarks/altdata-sample) |

### Try the Public Benchmark Locally (~4s, Zero Dependencies)

```bash
git clone https://github.com/aw3703/batchin-public.git
cd batchin-public/benchmarks/altdata-sample
python3 run_eval.py --agent reference   # 10/10 no-oracle system-identification reference
python3 run_eval.py --agent naive       # 0/10 constant/naive baseline
```

### Verified MCP Server on Glama

<a href="https://glama.ai/mcp/servers/aw3703/batchin-public">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/aw3703/batchin-public/badges/card.svg" alt="BatchIn MCP server" />
</a>

---

## Technical Focus & Stack

- **Inference Control Planes**: OpenAI/Anthropic protocol translation, hedged dual-dispatch failover, deterministic streaming JSON AST auto-healing, USD ledger & rate-card governance.
- **Verifiable AI & Privacy**: RFC 8032 Ed25519 detached receipts, SHA-256 Merkle proofs, per-request zero-data-retention (`ContextVar` + trace redaction + cache bypass).
- **Verifiable RLVR / Benchmark Environments**: Procedural continuous-dynamics & industrial control environments with OOD train/eval isolation and privilege-separated Harbor dual-container verification.
- **Core Stack**: Python (`FastAPI`, `SQLAlchemy`, `PyNaCl`, `uv`) · TypeScript (`Next.js 16.5`, `Node.js`, Vercel AI SDK) · `PostgreSQL` · `Redis` · `MCP` · `Docker` / `Harbor`.

---

## Citation

```bibtex
@software{batchin_public_2026,
  author = {aw3703},
  title = {BatchIn: Verifiable Open-Source Model Gateway and AltData Physical-World Benchmarks},
  year = {2026},
  url = {https://github.com/aw3703/batchin-public},
  note = {v1.1.0 — RFC-0001, RFC-0002, RFC-0003}
}
```

## Links

- **Platform**: [batchin.tech](https://batchin.tech) · **Models**: [batchin.tech/en/models](https://batchin.tech/en/models) · **Benchmarks**: [batchin.tech/en/benchmarks](https://batchin.tech/en/benchmarks)
- **Specs & Discovery**: [OpenAPI 3.1](https://api.batchin.tech/openapi.json) · [llms.txt](https://batchin.tech/llms.txt) · [MCP Server Card](https://api.batchin.tech/.well-known/mcp/server-card.json)
- **Glama Directory**: [glama.ai/mcp/servers/aw3703/batchin-public](https://glama.ai/mcp/servers/aw3703/batchin-public)
