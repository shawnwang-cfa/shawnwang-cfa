# Shawn Wang, MBA, CFA, FRM

**Stablecoin Infrastructure · Backend Systems (Go / Python) · Production AI Engineering**  
Toronto, ON · [LinkedIn](https://www.linkedin.com/in/shawn-wang-cfa-frm-445134106) · `xhaonan@gmail.com`

---

I build **production-grade backend systems, distributed clearing engines, agentic AI workflows, and institutional digital-asset infrastructure** for **stablecoin ecosystems (`RLUSD`, `USDC`, `XRPL`, `Ethereum`)**—backed by 14+ years in tier-1 capital markets (`RBC Capital Markets`, `ICBC Canada`) where correctness, determinism, and zero-error auditability matter.

> **Portfolio Focus**: ~85% **Backend Engineering, Distributed Systems & Production AI** (Go 1.24 zero-dep cores, Python 3.12, FastAPI, MCP JSON-RPC, Hybrid RAG, Eval Harnesses, Saga/WAL, Graph Netting) · ~15% **Stablecoin Market Microstructure & Prime Risk Engineering** (<10% Treasury).

---

## System Architecture Map

```mermaid
flowchart LR
    RFQ["★ stablecoin-rfq-pricing-and-hedger\n(Go 1.24 L2 Book · A-S Pricer · Ed25519 · Convex SOR)"]
    Prime["★ institutional-prime-margin-engine\n(Go 1.24 Cross-Margin · ~2.06 µs · Netting · AI Copilot)"]
    PvP["★ atomic-pvp-clearing-orchestrator\n(Go 1.24 Saga FSM · XRPL Escrow · EVM HTLC · WAL)"]
    Ledger["stablecoin-ledger-engine\n(Go 1.24 Double-Entry · WAL · Idempotency · DLQ)"]
    Indexer["onchain-stablecoin-indexer\n(Async XRPL/DefiLlama · Reorg Safety · Prometheus)"]
    Agent["stablecoin-ai-ops-agent\n(FastAPI · MCP Server · Hybrid RAG · Evals)"]
    Risk["ai-market-risk-engine\n(Regime Softmax · GEX · VaR/CVaR Tool API)"]
    Research["stablecoin-settlement-corridors\n(XRPL CLOB+AMM vs StableSwap · Monte Carlo)"]

    RFQ -->|OTC Fills & Inventory| Prime
    RFQ -->|Cross-Venue Settlement| PvP
    PvP -->|Atomic Legs| Ledger
    Prime -. Multilateral Netting .-> Ledger
    Ledger -->|Reserve & Mint/Burn Events| Indexer
    Indexer -->|Live Peg & Flow Telemetry| Agent
    Risk -->|Deterministic Math Contracts| Agent
    Research -. Microstructure Parameters .-> Risk
```

## Featured Repositories

### Flagship Institutional Engines (`v1.0.0`)

| Repository | Stack | Focus | Highlights |
| :--- | :--- | :--- | :--- |
| **★ [`institutional-prime-margin-engine`](https://github.com/shawnwang-cfa/institutional-prime-margin-engine)** `v1.0.0` | `Go 1.24` · `Python 3.12` · `FastAPI` · `MCP` | **Prime Brokerage / AI** | 128-bit fixed-point cross-margining & dynamic WWR haircuts, 64-shard pre-trade gatekeeper (**`2.06 µs/op`, ~486K checks/sec**), 3-stage graph multilateral netting (1,000-graph proofs), clock-injected liquidation waterfall FSM, 4 ADRs, and Python AI Euler IM / optimal `RLUSD` cure copilot. |
| **★ [`stablecoin-rfq-pricing-and-hedger`](https://github.com/shawnwang-cfa/stablecoin-rfq-pricing-and-hedger)** `v1.0.0` | `Go 1.24` · `Python 3.12` · `Ed25519` · `WS` | **OTC RFQ / Market-Making** | Multi-venue L2 book aggregator (Coinbase/Kraken WS, XRPL CLOB, Curve/UniV3 exact AMM discretizers), Avellaneda-Stoikov inventory-skew pricer, VPIN/markout toxic-flow defense, **Ed25519 signed firm quotes (`48.31 µs/op`)**, and convex gas-aware SOR auto-hedger (`24.60 µs/op`). |
| **★ [`atomic-pvp-clearing-orchestrator`](https://github.com/shawnwang-cfa/atomic-pvp-clearing-orchestrator)** `v1.0.0` | `Go 1.24` · `XRPL Escrow` · `EVM HTLC` | **Distributed Clearing** | Zero-dep cross-border PvP/DvP orchestrator eliminating Herstatt risk across `CNH` (OSFI/PBoC), `CAD` Lynx, `USD` Fedwire, `USTB`, `RLUSD` (`PREIMAGE-SHA-256` DER Escrow), and `USDC` HTLCs. 64-shard Saga FSM, CRC32 torn-WAL recovery, post-reveal forward recovery, and chaos fault-injection suite. |

### Core Infrastructure, AI Agents & Research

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
| **Backend & Distributed Systems** | Go 1.24 (stdlib, 64-shard locking, Saga FSM, CRC32 WAL, Ed25519 signing, RFC 6455 WS, race detector, HMAC webhooks), Python 3.12, FastAPI, Pydantic v2, asyncio, OpenAPI 3.1, Docker |
| **AI & Agent Infrastructure** | Model Context Protocol (MCP JSON-RPC 2.0), Hybrid RAG (BM25 + TF-IDF cosine + RRF), Anti-Hallucination Numeric Guardrails, Automated Eval Harnesses, Tool-Use Contracts |
| **Data & On-Chain Infra** | SQLite WAL / FTS5, PostgreSQL DDL (deferred triggers, idempotency tables), XRPL JSON-RPC (`gateway_balances`, `book_offers`, `PREIMAGE-SHA-256` Escrows), EVM HTLCs, DefiLlama APIs, Prometheus `/metrics`, GitHub Actions CI/Cron |
| **Quant, Clearing & Prime Infra** | Cross-Margining & WWR Haircuts, Multilateral Graph Netting, Liquidation Waterfalls, Avellaneda-Stoikov RFQ & VPIN Toxic-Flow Defense, Convex Multi-Venue SOR, PvP/DvP Herstatt Elimination, Curve StableSwap / UniV3, Black-Scholes GEX, VaR/CVaR |

---

*Clean-Room Notice: All public repositories use open protocol specs, public APIs, and synthetic institutional fixtures. Zero proprietary employer code, data, or personal portfolio holdings.*
