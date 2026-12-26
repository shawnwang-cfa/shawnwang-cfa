# Shawn Wang, MBA, CFA, FRM

**Stablecoin Infrastructure · Backend Systems (Go / Python) · Production AI Engineering**  
Toronto, ON · [LinkedIn](https://www.linkedin.com/in/shawn-wang-cfa-frm-445134106) · `xhaonan@gmail.com`

---

I build **production-grade backend systems, agentic AI workflows, and on-chain data infrastructure** for institutional **stablecoin ecosystems (`RLUSD`, `USDC`, `XRPL`, `Ethereum`)**—backed by 14+ years in tier-1 capital markets (`RBC Capital Markets`, `ICBC Canada`) where correctness, determinism, and zero-error auditability matter.

> **Portfolio Focus**: ~80% **Backend Engineering & Production AI Systems** (Go 1.24, Python 3.12, FastAPI, MCP JSON-RPC, Hybrid RAG, Eval Harnesses, Async Indexers) · ~20% **Stablecoin Market Microstructure & Risk Engineering** (<10% Treasury).

---

## System Architecture Map

```mermaid
flowchart LR
    Ledger["1. stablecoin-ledger-engine\n(Go 1.24 Double-Entry · WAL · Idempotency · DLQ)"]
    Indexer["3. onchain-stablecoin-indexer\n(Async XRPL/DefiLlama · Reorg Safety · Prometheus)"]
    Agent["2. stablecoin-ai-ops-agent\n(FastAPI · MCP Server · Hybrid RAG · Evals)"]
    Risk["4. ai-market-risk-engine\n(Regime Softmax · GEX · VaR/CVaR Tool API)"]
    Research["5. stablecoin-settlement-corridors\n(XRPL CLOB+AMM vs StableSwap · Monte Carlo)"]

    Indexer -->|Live Peg & Flow Telemetry| Agent
    Risk -->|Deterministic Math Contracts| Agent
    Ledger -->|Reserve & Mint/Burn Events| Indexer
    Research -. Microstructure Parameters .-> Risk
```

## Featured Repositories

| Repository | Stack | Focus | Highlights |
| :--- | :--- | :--- | :--- |
| **[`stablecoin-ledger-engine`](https://github.com/shawnwang-cfa/stablecoin-ledger-engine)** | `Go 1.24` · `PostgreSQL DDL` · `REST` | Backend Systems | Zero-dep double-entry `RLUSD`/`USDC` mint/burn ledger, `int64` micro-units, fsynced WAL crash recovery, Stripe-style idempotency, HMAC-SHA256 webhooks + DLQ, 100-goroutine race-tested concurrency. |
| **[`stablecoin-ai-ops-agent`](https://github.com/shawnwang-cfa/stablecoin-ai-ops-agent)** | `Python 3.12` · `FastAPI` · `MCP` · `SQLite FTS5` | AI Engineering | Production ops/compliance triage agent, MCP JSON-RPC 2.0 server, BM25 + TF-IDF Hybrid RAG (RRF), deterministic anti-hallucination & prompt-injection guardrails, 15-case golden eval suite (**100% pass / 100% attack block**). |
| **[`onchain-stablecoin-indexer`](https://github.com/shawnwang-cfa/onchain-stablecoin-indexer)** | `Python 3.12` · `asyncio` · `FastAPI` · `XRPL` | Data / Backend | Multi-chain stablecoin event indexer (`RLUSD`, `USDC`, `USDT`, `PYUSD`), atomic chain-reorg rollback, depeg/whale-burn alerts, Prometheus `/metrics`, live weekly Actions telemetry snapshot. |
| **[`ai-market-risk-engine`](https://github.com/shawnwang-cfa/ai-market-risk-engine)** | `Python 3.12` · `FastAPI` · `NumPy` · `Pandas` | AI Tooling & Quant | AI-callable quant microservice: 6-regime softmax state machine, Black-Scholes Dollar Net GEX & Zero-Gamma Flip, 95%/99% VaR/CVaR, Effective Breadth, and OpenAI/Anthropic/MCP JSON tool schemas. |
| **[`stablecoin-settlement-corridors`](https://github.com/shawnwang-cfa/stablecoin-settlement-corridors)** | `Python 3.12` · `NumPy` · `SVG` | Stablecoin Research | Exact Newton-Raphson Curve StableSwap (`A=200`) vs. XRPL Hybrid CLOB+AMM slippage curves, primary mint/burn arbitrage bounds, and 5,000-path 24/7 settlement Monte Carlo ([Read Memo](https://github.com/shawnwang-cfa/stablecoin-settlement-corridors/blob/main/RESEARCH_MEMO.md)). |

---

## Core Engineering Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Distributed Systems** | Go 1.24 (stdlib, race detector, WAL, HMAC webhooks), Python 3.12, FastAPI, Pydantic v2, asyncio, REST / OpenAPI 3.1, Docker |
| **AI & Agent Infrastructure** | Model Context Protocol (MCP JSON-RPC 2.0), Hybrid RAG (BM25 + TF-IDF cosine + RRF), Anti-Hallucination Numeric Guardrails, Automated Eval Harnesses, Tool-Use Contracts |
| **Data & On-Chain Infra** | SQLite WAL / FTS5, PostgreSQL DDL (deferred triggers, idempotency tables), XRPL JSON-RPC (`gateway_balances`), DefiLlama APIs, Prometheus `/metrics`, GitHub Actions CI/Cron |
| **Quant & Digital Assets** | Stablecoin Mint/Burn & Reserve Mechanics (`RLUSD`, `USDC`), Curve StableSwap / CLOB Microstructure, Black-Scholes Greeks & GEX, VaR/CVaR, Macro Regimes |

---

*Clean-Room Notice: All public repositories use open protocol specs, public APIs, and synthetic institutional fixtures. Zero proprietary employer code, data, or personal portfolio holdings.*
