# Shawn Wang, MBA, CFA, FRM

**Stablecoin Infrastructure · Distributed Backend Systems (Go / Python) · Production AI Engineering**  
Toronto, ON · [LinkedIn](https://www.linkedin.com/in/shawn-wang-cfa-frm-445134106) · `xhaonan@gmail.com`

---

I build **production-grade distributed backends, agentic payment rails, and institutional clearing systems** for **stablecoin ecosystems (`RLUSD`, `USDC`, `XRPL`, `Ethereum`)**—backed by 14+ years in tier-1 capital markets (`RBC Capital Markets`, `ICBC Canada`) where microsecond determinism, zero-error invariants, and verifiable on-chain finality matter.

> **Curated Elite 6 Focus**: ~85% **Backend Engineering, Distributed Systems & Production AI** (Go 1.24 zero-dep cores, Python 3.12, FastAPI, MCP JSON-RPC, Ed25519, Saga/CRC32 WAL, Graph Netting, Live XRPL Testnet Proofs) · ~15% **Prime Risk & Market Microstructure** (<10% Treasury).

---

## System Architecture Map

```mermaid
flowchart LR
    X402["★ x402-agent-stablecoin-gateway\n(HTTP 402 · Live XRPL Testnet RLUSD · MCP Agent)"]
    Prime["★ institutional-prime-margin-engine\n(Go 1.24 Cross-Margin · ~2.06 µs · Netting · AI Copilot)"]
    RFQ["★ stablecoin-rfq-pricing-and-hedger\n(Go 1.24 L2 Book · A-S Pricer · Ed25519 · Convex SOR)"]
    PvP["★ atomic-pvp-clearing-orchestrator\n(Go 1.24 Saga FSM · XRPL Escrow · EVM HTLC · WAL)"]
    Ledger["stablecoin-ledger-engine\n(Go 1.24 Double-Entry · WAL · Idempotency · DLQ)"]
    Indexer["onchain-stablecoin-indexer\n(Async XRPL/DefiLlama · Reorg Safety · Weekly Cron)"]

    X402 -->|Live On-Chain RLUSD Proof| Indexer
    RFQ -->|OTC Fills & Inventory| Prime
    RFQ -->|Cross-Venue Settlement| PvP
    PvP -->|Atomic Legs| Ledger
    Prime -. Multilateral Netting .-> Ledger
    Ledger -->|Reserve & Mint/Burn Events| Indexer
```

## Featured Elite 6 Repositories

### Flagship Institutional Engines (`v1.0.0`)

| Repository | Stack | Focus | Highlights |
| :--- | :--- | :--- | :--- |
| **★ [`x402-agent-stablecoin-gateway`](https://github.com/shawnwang-cfa/x402-agent-stablecoin-gateway)** `v1.0.0` | `Go 1.24` · `Python 3.12` · `XRPL Testnet` · `MCP` | **Agentic Payments (Live On-Chain)** | HTTP `402` (`x402`) AI agent stablecoin gateway with Ed25519-scoped session mandates (**`1.29 µs/op`, ~775K checks/sec**), CRC32 torn-tail-safe replay WAL, 50-call micropayment netting (`98%` L1 reduction), Python MCP `SpendGuard`, and **[9 live validated XRPL Testnet `RLUSD` txs](https://github.com/shawnwang-cfa/x402-agent-stablecoin-gateway/blob/main/ONCHAIN_PROOF.md)**. |
| **★ [`institutional-prime-margin-engine`](https://github.com/shawnwang-cfa/institutional-prime-margin-engine)** `v1.0.0` | `Go 1.24` · `Python 3.12` · `FastAPI` · `MCP` | **Prime Brokerage / AI** | 128-bit fixed-point cross-margining & dynamic WWR haircuts, 64-shard pre-trade gatekeeper (**`2.06 µs/op`, ~486K checks/sec**), 3-stage graph multilateral netting (1,000-graph proofs), clock-injected liquidation waterfall FSM, 4 ADRs, and Python AI Euler IM / optimal `RLUSD` cure copilot. |
| **★ [`stablecoin-rfq-pricing-and-hedger`](https://github.com/shawnwang-cfa/stablecoin-rfq-pricing-and-hedger)** `v1.0.0` | `Go 1.24` · `Python 3.12` · `Ed25519` · `WS` | **OTC RFQ / Market-Making** | Multi-venue L2 book aggregator (Coinbase/Kraken WS, XRPL CLOB, Curve/UniV3 exact AMM discretizers), Avellaneda-Stoikov inventory-skew pricer, VPIN/markout toxic-flow defense, **Ed25519 signed firm quotes (`48.31 µs/op`)**, and convex gas-aware SOR auto-hedger (`24.60 µs/op`). |
| **★ [`atomic-pvp-clearing-orchestrator`](https://github.com/shawnwang-cfa/atomic-pvp-clearing-orchestrator)** `v1.0.0` | `Go 1.24` · `XRPL Escrow` · `EVM HTLC` | **Distributed Clearing** | Zero-dep cross-border PvP/DvP orchestrator eliminating Herstatt risk across `CNH` (OSFI/PBoC), `CAD` Lynx, `USD` Fedwire, `USTB`, `RLUSD` (`PREIMAGE-SHA-256` DER Escrow), and `USDC` HTLCs. 64-shard Saga FSM, CRC32 torn-WAL recovery, post-reveal forward recovery, and chaos fault-injection suite. |

### Core Infrastructure & Live On-Chain Telemetry

| Repository | Stack | Focus | Highlights |
| :--- | :--- | :--- | :--- |
| **[`stablecoin-ledger-engine`](https://github.com/shawnwang-cfa/stablecoin-ledger-engine)** | `Go 1.24` · `PostgreSQL DDL` · `REST` | Backend Systems | Zero-dep double-entry `RLUSD`/`USDC` mint/burn ledger, `int64` micro-units, fsynced WAL crash recovery, Stripe-style idempotency, HMAC-SHA256 webhooks + DLQ, 100-goroutine race-tested concurrency. |
| **[`onchain-stablecoin-indexer`](https://github.com/shawnwang-cfa/onchain-stablecoin-indexer)** | `Python 3.12` · `asyncio` · `FastAPI` · `XRPL` | Data / On-Chain Infra | Multi-chain stablecoin event indexer (`RLUSD`, `USDC`, `USDT`, `PYUSD`), atomic chain-reorg rollback, depeg/whale-burn alerts, Prometheus `/metrics`, live weekly Actions telemetry snapshot. |

---

## Core Engineering Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Distributed Systems** | Go 1.24 (stdlib, 64-shard locking, Saga FSM, CRC32 WAL, Ed25519 signing, RFC 6455 WS, race detector, HMAC webhooks), Python 3.12, FastAPI, Pydantic v2, asyncio, OpenAPI 3.1, Docker |
| **AI & Agentic Infrastructure** | HTTP `402` (`x402`) Machine Payments, Model Context Protocol (MCP JSON-RPC 2.0), Scoped Session Mandates, Prompt-Injection Spend Guards, Deterministic Verification & Tool Contracts |
| **On-Chain & Data Infra** | XRPL Testnet/Mainnet JSON-RPC (`RLUSD` 40-hex, `TrustSet`/`TF_SET_FREEZE`, `Clawback`, `PREIMAGE-SHA-256` Escrows, `book_offers`, `gateway_balances`), EVM HTLCs, SQLite WAL, PostgreSQL DDL, Prometheus `/metrics`, GitHub Actions CI/Cron |
| **Institutional Quant & Clearing** | Cross-Margining & WWR Haircuts, Multilateral Graph Netting, Liquidation Waterfalls, Avellaneda-Stoikov RFQ & VPIN Toxic-Flow Defense, Convex Multi-Venue SOR, PvP/DvP Herstatt Elimination |

---

*Clean-Room Notice: All public repositories use open protocol specs, public APIs/testnets, and synthetic institutional fixtures. Zero proprietary employer code, data, secrets, or personal portfolio holdings.*
