# 3. System Architecture

## 3.1 High-Level Overview

```mermaid
graph TB
    subgraph Client["Client Layer (Browser / PrizeCadia)"]
        FE["Next.js 14 App<br/>React 18 · wagmi v2 · viem v2<br/>Zustand · React Query"]
        Wallet["Wallet Provider<br/>Reown AppKit (WalletConnect v3)"]
        Host["Game Runtimes<br/>RNG · Unity WebGL · GameHost iframe"]
    end

    subgraph CDN["Static Asset CDN"]
        PlayCDN["Arcade Play CDN<br/>*.arcadeprotocol.app<br/>(Versioned Builds & Art)"]
    end

    subgraph API["API Layer (Express.js)"]
        GW["API Gateway<br/>Zod Validation · CORS"]
        Auth["EIP-712 Auth Middleware<br/>Nonce · Expiry · Ownership"]
        RL["Rate Limiter<br/>Redis Sliding Window"]
    end

    subgraph Services["Backend Services & Workers (Node.js / BullMQ)"]
        Sess["Session Service<br/>& 30s Auto-Closure"]
        Val["Validation Service<br/>& Replay / Risk Worker"]
        RNG["RNG Worker<br/>(Game 1)"]
        Sub["Submission Worker<br/>(Per Chain)"]
        Rel["Relayer Service<br/>(Gasless Meta-Tx)"]
        Idx["Indexer Service<br/>(Events & Reorgs)"]
        LB["Leaderboard &<br/>Payout Services"]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL<br/>Authoritative State &<br/>Materialized Views")]
        Redis[("Redis<br/>Cache & BullMQ")]
        Obj[("Object Storage<br/>S3 / R2 Archives &<br/>Private WASM Verifiers")]
    end

    subgraph Chain["Blockchain Layer (Base / Base Sepolia / Anvil)"]
        Core["ArcadeCore<br/>(UUPS Proxy)"]
        Helpers["Helper Contracts<br/>Events · Allocation · Config ·<br/>PayoutAutomation · Automation"]
        Badges["ArcadeBadges<br/>(ERC-1155 UUPS)"]
        Yield["AaveYieldStrategy<br/>(Aave V3 / aUSDC)"]
        USDC["USDC<br/>(ERC-20, 6 dec)"]
    end

    Wallet <--> FE
    FE <--> Host
    Host <--> PlayCDN
    Wallet -->|"buyCredits / approveRelayer /<br/>direct startGame"| Core
    Wallet -->|"approve"| USDC
    FE --> GW
    GW --> RL --> Auth --> Sess
    GW --> LB
    GW --> Rel
    Sess --> PG
    Sess --> RNG
    Sess --> Val
    Val --> Obj
    Val --> Sub
    RNG --> Redis
    Val --> Redis
    Sub --> Redis
    Rel -->|"startGameMeta"| Core
    Sub -->|"submitScore / submitScoreMeta"| Core
    LB -->|"execute*Payouts"| Core
    Idx <-->|"RPC Events"| Core
    Idx --> PG
    Idx --> Redis
    LB --> PG
    LB --> Redis
    Core <--> Helpers
    Core <--> Badges
    Core <--> Yield
    Core <--> USDC
```

## 3.2 Backend Services & Workers

The backend is implemented as a modular Node.js / TypeScript system backed by PostgreSQL (authoritative relational state, contract-state mirrors, and materialized views for leaderboards), Redis (caching, rate limiting, and BullMQ job queues), and S3/R2-compatible object storage:

- **API Gateway:** Exposes REST endpoints under `/v1/*` (sessions, leaderboards, prize pools, credits, games, badges, protocol state, indexed events, players, gasless transactions, relayer health, and JWT-protected admin routes) with Zod schema validation and Redis-backed per-IP/per-wallet sliding-window rate limiting.
- **Session Service:** Enforces the session state machine (`active → ended → terminal` or `active → auto_closed → terminal`), enforces one active session per wallet per chain (`idx_sessions_unique_active_per_wallet`), tracks nonces, and runs an auto-closure worker every **30 seconds** to close expired sessions with sentinel submissions.
- **RNG Worker:** Generates cryptographic random outcomes for Game 1 (`RNG Game`), retrying up to 3 times before finalizing a run as `FORFEITED_ERROR` on failure.
- **Validation Service & Worker:** For skill games, validates tick timing (60 Hz model for standard telemetry), action rates, and weighted risk scores (tick gap, action rate, duration, statistical risk), archives zstd-compressed input records in content-addressable object storage, or executes deterministic replay verification for `arcade-2d-v1` registry games.
- **Submission Worker:** Per-chain BullMQ worker that submits validated scores (or sentinel submissions for rejected/expired runs) on-chain and tracks submission progress (`queued → submitted → confirmed → finalized` or `failed_terminal`).
- **Indexer Service:** Subscribes to `ArcadeCore`, `ArcadeBadges`, and helper contract events (including gasless and consolidated yield events), handles chain reorgs, updates PostgreSQL mirrors, and invalidates Redis cache keys.
- **Leaderboard & Payout Services:** Compute rankings database-first (with contract fallback), cache active boards in Redis, prepare payout snapshots, and execute idempotent on-chain payouts.

## 3.3 Player Frontend Architecture

The player frontend is a thin client built with **Next.js 14 (App Router)**, **React 18**, **TypeScript**, and **Tailwind CSS**:

- **Wallet & Chain Layer:** `@reown/appkit` (WalletConnect v3) paired with `wagmi` v2 and `viem` v2. Each build targets a single configured chain (`activeChain`), automatically prompting wrong-network wallets to switch before any write action.
- **State Management:** Zustand stores (`walletStore`, `gameStore`, `sessionsStore`, `recentRunsStore`, `leaderboardStore`, `activityStore`) combined with TanStack React Query for server/RPC caching.
- **Smart Polling & Rate-Limit Protection:** To avoid request storms under backend rate limits, `useSmartPolling` adapts query intervals dynamically based on user activity (idle after 2 min, away after 5 min), tab visibility, and exponential backoff when data is unchanged (e.g., leaderboards: 45s active → 90s idle → 180s max; prize pools: 60s → 120s → 300s). A shared 429 cooldown gate (`rateLimitGate.ts`) serves cached data while cooling down instead of firing retry bursts. Active sessions poll every **7 seconds** (acting as a heartbeat) until both session status and score submission reach a terminal state.
- **Application Routes:**
  - `/` — Homepage featuring the primary cabinet hero, featured games row, *How It Works*, and the full live game grid ranked with weekly prize pools.
  - `/game/[gameId]` — Dedicated cabinet page with the play runtime, wallet/credits card, live leaderboard, previous-period payouts (`PreviousPayouts`), in-memory recent runs, and live submitted-score activity feed.
  - `/leaderboards` — Aggregated current leaderboards and previous-period payout summaries across all displayed cabinets.
  - `/activity` — Cross-game feed of latest submitted scores.
- **Local Development Proxy:** On `localhost`, browser API calls rewrite through Next.js (`/backend/*` → `NEXT_PUBLIC_API_BASE_URL`) to avoid CORS mismatches.

## 3.4 GameHost & the `arcade-2d-v1` Bridge

For registry-published developer games, `GameHostPlayArea` mounts the game's static build inside an `<iframe>` configured with `sandbox="allow-scripts allow-same-origin"` (hosted on a separate `*.arcadeprotocol.app` CDN origin, never a developer-controlled host).

All bridge messages use the envelope `{ protocol: "arcade-2d-v1", type, ... }`, and the host strictly checks `event.origin === new URL(pinnedPlayUrl).origin`:

| Direction | Message Type | Payload / Purpose |
| --- | --- | --- |
| Game → Host | `ready` | Signals the build is initialized and ready to receive `session.start` |
| Host → Game | `session.start` | `{ sessionId, seed, tickRate, rules?, buildVersion?, maxSessionSeconds? }` from the **pinned** replay-seed snapshot |
| Game → Host | `session.end` | `{ claimedScore, tape }` where `tape` is the recorded deterministic `ReplayTape` |
| Host → Game | `session.close` | Instructs the iframe to tear down the active run |
| Bidirectional | `error` | `{ code, message? }` for structured bridge/runtime failures |
