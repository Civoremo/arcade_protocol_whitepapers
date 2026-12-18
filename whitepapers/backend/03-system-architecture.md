# 3. System Architecture

The backend is implemented as a **TypeScript / Node.js (>=18) pnpm workspace monorepo** composed of **11 packages** (8 independently deployable/runnable services, 1 multicall helper package, 1 rollover worker, and 1 shared core library), plus a **Cloudflare Worker** edge host (`infra/play-worker`).

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        FE["Web / Unity Game Client"]
        ADMIN_FE["Admin & Developer Portal"]
        PLAY["Cloudflare Play Worker\n(g{chainId}-{gameId}.PLAY_DOMAIN)"]
    end

    subgraph Edge["API & Control Plane"]
        GW["api-gateway\n(Express, EIP-712, Relayer, Rate Limit)"]
        ADM["admin-service\n(Admin RBAC, Developer Portal, Preview Proxy)"]
    end

    subgraph Workers["Async Workers & Daemons"]
        VAL["validation-service\n(60Hz, Replay, WASM, Recovery)"]
        SUB["submission-worker\n(Per-Chain BullMQ Workers)"]
        SES["session-service\n(Auto-Close & Stale Actions)"]
        IDX["indexer-service\n(RPC Poll + Webhooks, Reorg Rewind)"]
        LB["leaderboard-service\n(Redis Projection & Rebuild)"]
        PAY["payout-service\n(Snapshots, Batch, Dev, Yield)"]
        ROL["rollover-service\n(Daily Rollover)"]
        MC["multicall-service\n(Multicall3 Plans & Simulation)"]
    end

    subgraph Data["Storage & Messaging"]
        PG[("PostgreSQL 15\n(Authoritative)")]
        RD[("Redis 7\n(Cache + BullMQ)")]
        OBJ[("S3 / R2 Object Storage\n(Input Records, Builds, WASM)")]
    end

    subgraph Chain["EVM Blockchains"]
        SC["ArcadeCore / ArcadeBadges /\nArcadePayoutAutomation / Yield"]
    end

    FE --> GW
    FE --> PLAY
    ADMIN_FE --> ADM
    PLAY --> OBJ

    GW <--> RD
    GW <--> PG
    GW -->|startGameMeta / RPC| SC

    ADM <--> PG
    ADM <--> RD
    ADM <--> OBJ
    ADM --> MC

    RD --> VAL
    VAL <--> OBJ
    VAL --> PG
    VAL --> RD

    RD --> SUB
    SUB --> SC
    SUB --> PG

    SES --> PG
    SES --> RD

    SC -->|Logs / Webhooks| IDX
    IDX --> PG
    IDX --> RD

    PG --> LB
    LB --> RD

    PG --> PAY
    PAY --> SC
    ROL --> SC
    MC -->|staticCall| SC
```

## 3.1 Package Breakdown

| Package | Responsibility |
| :--- | :--- |
| `@arcade/api-gateway` | Public HTTP API (`/v1/*`): sessions, submissions, leaderboards, prize pools, events, players, actions, games, competitions, protocol stats, badges, images, contract-state cache, gasless transactions (`/v1/transactions/start-game`), relayer status/admin, Swagger UI, `/health`, and Prometheus metrics. |
| `@arcade/session-service` | Enforces session liveness: closes idle or capped sessions with sentinel score `0` and cleans up stale on-chain `GameStarted*` actions lacking submissions. |
| `@arcade/validation-service` | Consumes the `validation` BullMQ queue. Executes 60 Hz heuristic checks, registry deterministic replay (built-in or WASM ABI v1), archives input records to object storage, runs internal developer `sample-replay` jobs, and runs `recovery-worker` for stuck/orphaned submissions. |
| `@arcade/submission-worker` | Chain-specific BullMQ workers that transition validated/sentinel submissions on-chain (`submitScore` or `submitScoreMeta`), enforce status guards, verify Game 1 RNG equality, and record canonical ordering tuples. |
| `@arcade/indexer-service` | Single-writer (PostgreSQL advisory lock) reorg-aware indexer supporting both RPC log polling and managed webhooks (Alchemy, Goldsky, Envio). Indexes 35+ `ArcadeCore` events and 3 `ArcadeBadges` events, detects/rewinds reorgs, and triggers incident mode on deep reorgs. |
| `@arcade/leaderboard-service` | Maintains Redis leaderboard projections with optimistic pending entries, period-aligned keys, and full rebuilds from PostgreSQL after reorgs. |
| `@arcade/payout-service` | Creates immutable finalized snapshots, computes top-5 daily / top-10 weekly prizes, executes individual/batched/yield-routed player payouts, runs automatic weekly developer payouts, and sweeps idle reserves into yield strategies. |
| `@arcade/multicall-service` | Library for deterministic `Multicall3` calldata construction, canonical call ordering, `keccak256` `planHash`/`calldataHash` generation, and pre-flight simulation for governance execution bundles. |
| `@arcade/rollover-service` | Executes idempotent `rolloverDay()` transitions on `ArcadeCore` at UTC day boundaries. |
| `@arcade/admin-service` | Separate Express server (default port `3001`) hosting three isolated auth domains: `/admin/*` (RBAC JWT), `/developer/*` (separate JWT secret & audience), and `/preview/builds/*` (short-lived signed staging preview tokens). |
| `@arcade/shared` | Shared Zod-validated config, PostgreSQL pool & 28 SQL migrations, `BlockchainClient` with RPC failover, EIP-712 utilities, contract ABIs, S3/R2 storage clients, verifier registry & WASM validator, game/RNG worker registry, Winston logger, Prometheus metrics, rate limiters, and period helpers. |

## 3.2 Storage & Messaging Stack

- **PostgreSQL 15 (Authoritative):** Holds all durable protocol state across 28 versioned SQL migrations, including materialized views (`leaderboard_weekly_mv`, etc.), partial unique indexes, and audit logs.
- **Redis 7 (Non-Authoritative Cache & Queue):** Backs BullMQ job queues (e.g., `validation`, per-chain submission queues, `rng`, `sample-replay`) and short-lived caches (`defaultTTL: 3600s`, `leaderboardTTL: 300s`). Redis loss does not cause data loss; leaderboards are rebuilt from PostgreSQL.
- **Object Storage (S3 / Cloudflare R2 / GCS / Azure):** Stores immutable compressed input records (`zstd`, `gzip`, or `none`), staged/published developer game builds, catalog images, and `verifier.wasm` artifacts.
