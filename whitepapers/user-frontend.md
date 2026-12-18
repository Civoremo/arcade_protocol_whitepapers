# Arcade Protocol (PrizeCadia)

## Technical Whitepaper

- **Version:** 1.0 (Protocol v1 / v3.2.x Contract Suite & v2 Platform Roadmap)
- **Date:** December 2026
- **Product Interface:** [PrizeCadia.xyz](https://prizecadia.xyz)
- **Target Settlement Layer:** Base (EVM Layer 2; currently deployed/configured for Base Sepolia `84532` and local Anvil `31337`)
- **Settlement Asset:** USDC (ERC-20, 6 decimals)

> **Scope & Status Note:** This whitepaper synthesizes the current implementation of the `Arcade_Protocol_User_FE` repository, its compiled smart contract ABIs (`src/abis/`), integration guides, gasless design documentation, and the cross-repo v2 developer platform plan. Where older repository documents diverge from the live codebase and ABIs, this document reflects the active code and latest ABIs (see [Appendix B](#appendix-b-documentation-reconciliation-note)). Planned or feature-flagged **v2** capabilities are explicitly labeled throughout.

---

## Abstract

Arcade Protocol is a USDC-denominated, hybrid on-chain arcade infrastructure powering **PrizeCadia**. Players purchase non-transferable, non-refundable play credits (`ARC`) using USDC, burn credits to enter competitive runs, compete on periodic per-game leaderboards, and earn automated USDC payouts and upgradeable ERC-1155 achievement badges. Every credit purchase splits revenue deterministically on-chain across the protocol treasury (30%), a developer pool (30%), and a yield-eligible prize reserve (40%), while every credit burn automatically allocates the corresponding prize and developer shares to the specific game and period being played.

To balance financial transparency with responsive arcade gameplay, Arcade Protocol separates **value settlement** (on-chain, verifiable, idempotent) from **game execution and verification** (off-chain, low-latency, backend-authoritative). Session-based relayer approvals eliminate per-run gas prompts on Layer 2, while EIP-712 typed-data signatures, replay-seed pinning, and deterministic input-tape verification prevent client-side score manipulation. An additive **v2 developer platform** extends the protocol from hand-integrated titles to a versioned registry supporting sandboxed, deterministic WebAssembly (WASM) score verifiers so third-party developers can publish and upgrade new arcade genres without modifying backend verifier deployments.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product & Ecosystem Overview](#2-product--ecosystem-overview)
3. [System Architecture](#3-system-architecture)
4. [Tokenomics & Protocol Economics](#4-tokenomics--protocol-economics)
5. [Smart Contract Architecture](#5-smart-contract-architecture)
6. [Gameplay Session Lifecycle & Gasless UX](#6-gameplay-session-lifecycle--gasless-ux)
7. [Score Integrity, Anti-Cheat & Security Model](#7-score-integrity-anti-cheat--security-model)
8. [Developer Platform & v2 Roadmap](#8-developer-platform--v2-roadmap)
9. [Conclusion](#9-conclusion)
- [Appendix A: Key Configurable Defaults & Constants](#appendix-a-key-configurable-defaults--constants)
- [Appendix B: Documentation Reconciliation Note](#appendix-b-documentation-reconciliation-note)

---

## 1. Executive Summary

### 1.1 The Problem

Competitive casual gaming and early blockchain gaming each face structural bottlenecks:

- **Opaque Web2 Arcades:** Players cannot independently audit prize pool funding, developer revenue splits, or payout distribution. Prize pools and payout records live solely inside private databases.
- **Volatile Tokenomics in Web3 Games:** Many blockchain games tie entry fees and rewards to speculative native tokens, exposing players and developers to price volatility, reflexive emissions, and unsustainable reward loops.
- **Transaction Friction:** Prompting a player's wallet to sign and pay gas for every single arcade run destroys the immediacy of casual, replayable games.
- **Trust & Cheating:** Running real-time physics and rendering fully on-chain is prohibitively expensive and slow, while trusting client-reported scores allows trivial memory editing and spoofing.

### 1.2 The Arcade Protocol Solution

Arcade Protocol addresses these gaps with a focused, hybrid architecture:

1. **Stablecoin-Denominated, Non-Speculative Credits:** Players buy `ARC` credits with USDC. `ARC` is an internal, non-transferable, non-refundable on-chain accounting unit—not a tradable ERC-20 token. Entry costs and payouts remain anchored to USDC.
2. **Transparent, Usage-Driven Economics:** Revenue splits on credit purchase (30% treasury / 30% developer / 40% prize reserve by default). As players burn credits to play, `ArcadeCore` automatically allocates USDC to that game's active prize pool and weekly developer pool.
3. **Productive Idle Reserves:** Unallocated prize reserves and developer pools can be routed into independent ERC-20 yield strategies (such as `AaveYieldStrategy` backed by Aave V3 `aUSDC`), with yield-aware payout automation withdrawing liquidity only when needed.
4. **Thin Client, Authoritative Verification:** The browser client never generates authoritative randomness or scores. Depending on the game type, outcomes come from a backend RNG worker, a risk-scored validation pipeline, or deterministic replay of a recorded input tape against a server-issued seed.
5. **Gasless-First L2 UX:** Built for Base, players grant a time-limited, revocable session approval (default 24 hours) to a relayer so starting runs and recording scores require no per-run gas payments—while retaining a direct on-chain fallback.
6. **Extensible Developer Platform (v1 → v2):** Third-party HTML5/2D games run inside a sandboxed iframe (`GameHost`) speaking the `arcade-2d-v1` bridge protocol, hosted on an immutable CDN. In v2, developers can ship version updates to existing `gameId`s and upload sandboxed WASM verifiers for arbitrary new genres.

### 1.3 Core Protocol Invariants

- The frontend **never** generates authoritative randomness, scores, leaderboards, or prize pools.
- Credits (`paidCredits`) are **non-transferable and non-refundable**; they burn immediately at `startGame` and never refund on forfeit or error.
- Forfeited runs score `0` and are **excluded** from leaderboards, while their credit burn **still counts** toward prize pools and activity weighting.
- Every on-chain write action is gated by wallet connection and target network checks.
- On-chain payouts are **idempotent** (executable at most once per `(period, gameId)`) and emit a `winnersHash` for independent verification.
- In-flight registry game sessions are **pinned** to the exact registry snapshot (`playUrl`, `rules`, `buildVersion`, verifier) that was live at session start.

---

## 2. Product & Ecosystem Overview

### 2.1 Brand vs. Protocol

- **Arcade Protocol** is the underlying smart contract suite, indexing/validation backend, and EIP-712 signing domain (`Arcade Protocol - Game Session`).
- **PrizeCadia** (`prizecadia.xyz`) is the user-facing arcade web application built on Arcade Protocol, styled as a modern dark-mode cabinet interface (`Games`, `Leaderboards`, `Activity`).

### 2.2 Ecosystem Participants

| Participant | Primary Role | Incentives / Controls |
| --- | --- | --- |
| **Players** | Connect wallet, buy `ARC` credits with USDC, optionally approve relayer, play runs, view leaderboards & payouts, collect/upgrade badges | Transparent USDC prizes, low-friction gameplay, verifiable on-chain scores and `winnersHash` payouts |
| **Game Developers** | Build games (e.g., `arcade-2d-v1` static packages), submit builds/rules/verifiers, ship updates | Automatic 30% revenue share on every paid credit burned in their games (NORMAL/DAILY), settled weekly in USDC |
| **Protocol Treasury** | Receives 30% of every credit purchase immediately upon `buyCredits` | Funds protocol infrastructure, relayer gas sponsorship, and development |
| **Backend & Relayer** | Indexes chain events, manages sessions, runs RNG/validation/replay workers, sponsors meta-transactions, submits scores and payouts | Role-restricted wallets (`SCORE_SUBMITTER_ROLE`, `PAYOUT_EXECUTOR_ROLE`, `BADGE_MINTER_ROLE`) plus user-approved relayer |
| **Admin / Governance** | Registers/updates games, tunes BPS parameters, manages events & yield strategies, upgrades UUPS contracts, reviews developer submissions | `ADMIN_ROLE` and `ArcadeConfigManager` (see [Section 7.5](#75-trust-assumptions-governance--risk-disclosures)) |

### 2.3 Competition Modes & Epoch Windows

`ArcadeCore` supports three `PlayMode` values (all burning `paidCredits` only):

| Mode | Enum | Competition Scope | Leaderboard & Rewards | Pool Funding |
| --- | --- | --- | --- | --- |
| **NORMAL** | `0` | Weekly per game | Top 10 winners (default 30%→2% split); requires `minWeeklyActivity` (default 10 credits/week) | Auto-allocated from `prizeReserve` on burn + optional manual allocation/seeding |
| **DAILY** | `1` | Daily per game | Top 5 winners (configurable BPS); no min activity; awards **Player of the Day** points (defaults: 10, 7, 5, 3, 1) | Auto-allocated from `prizeReserve` on burn + optional manual allocation/seeding |
| **EVENT** | `2` | Time-bounded special event per game | Non-overlapping window; replaces NORMAL when active; score-threshold milestone claims (`claimEventMilestone`) after `endTime` | Admin-seeded `poolAmount` + auto-allocated `eventPrizePools[eventId]` |

**Contract-Aligned Time Windows:** Both `ArcadeCore` and the frontend (`period-utils.ts`) derive integer period IDs directly from Unix timestamps:

- **Contract Day:** `floor(timestamp / 86400)` — **00:00:00 UTC → 23:59:59 UTC**.
- **Contract Week:** `floor(timestamp / 604800)` — **Thursday 00:00:00 UTC → Wednesday 23:59:59 UTC** (aligned to Unix epoch, Thursday Jan 1, 1970).

> Note: Frontend mode visibility flags (`NEXT_PUBLIC_SHOW_WEEKLY`, `NEXT_PUBLIC_SHOW_DAILY`) control which modes are surfaced in navigation and homepage views. In `DAILY` mode, burned credits also increment `weeklyPaidCreditsUsed` for weighting, though daily scores do **not** update `weeklyHighScore`.

### 2.4 Live Game Runtime Paths

The player frontend routes each `gameId` to one of three execution surfaces:

1. **Backend RNG (`GameOnePlayArea` — `gameId === "1"`):** Instant-result games such as *RNG Game* (draws an integer from 1 to 999,999). A backend RNG worker generates the result and submits the score automatically; the frontend animates a slot-style reel display and polls until finalization.
2. **Unity WebGL (`UnityGamePlayArea` — `gameId === "2"`):** Legacy WebGL builds such as *Avalanche* (a tetraminos puzzle game with 300s gameplay and 360s max session duration). Compressed `.wasm.gz`, `.framework.js.gz`, and `.data.gz` assets are served with explicit `Content-Encoding: gzip`, decompressed MIME types, and immutable `Cache-Control` headers via Next.js middleware and response headers.
3. **Registry / Developer Games (`GameHostPlayArea` — `game.registry.playUrl` with `scoreMode === "replay"`):** Static HTML5/2D packages published through the developer portal and hosted on the dedicated Arcade play CDN (`*.arcadeprotocol.app`). Runs inside a sandboxed `<iframe>` communicating over the `arcade-2d-v1` `postMessage` bridge.

---

## 3. System Architecture

### 3.1 High-Level Overview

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

### 3.2 Backend Services & Workers

The backend is implemented as a modular Node.js / TypeScript system backed by PostgreSQL (authoritative relational state, contract-state mirrors, and materialized views for leaderboards), Redis (caching, rate limiting, and BullMQ job queues), and S3/R2-compatible object storage:

- **API Gateway:** Exposes REST endpoints under `/v1/*` (sessions, leaderboards, prize pools, credits, games, badges, protocol state, indexed events, players, gasless transactions, relayer health, and JWT-protected admin routes) with Zod schema validation and Redis-backed per-IP/per-wallet sliding-window rate limiting.
- **Session Service:** Enforces the session state machine (`active → ended → terminal` or `active → auto_closed → terminal`), enforces one active session per wallet per chain (`idx_sessions_unique_active_per_wallet`), tracks nonces, and runs an auto-closure worker every **30 seconds** to close expired sessions with sentinel submissions.
- **RNG Worker:** Generates cryptographic random outcomes for Game 1 (`RNG Game`), retrying up to 3 times before finalizing a run as `FORFEITED_ERROR` on failure.
- **Validation Service & Worker:** For skill games, validates tick timing (60 Hz model for standard telemetry), action rates, and weighted risk scores (tick gap, action rate, duration, statistical risk), archives zstd-compressed input records in content-addressable object storage, or executes deterministic replay verification for `arcade-2d-v1` registry games.
- **Submission Worker:** Per-chain BullMQ worker that submits validated scores (or sentinel submissions for rejected/expired runs) on-chain and tracks submission progress (`queued → submitted → confirmed → finalized` or `failed_terminal`).
- **Indexer Service:** Subscribes to `ArcadeCore`, `ArcadeBadges`, and helper contract events (including gasless and consolidated yield events), handles chain reorgs, updates PostgreSQL mirrors, and invalidates Redis cache keys.
- **Leaderboard & Payout Services:** Compute rankings database-first (with contract fallback), cache active boards in Redis, prepare payout snapshots, and execute idempotent on-chain payouts.

### 3.3 Player Frontend Architecture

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

### 3.4 GameHost & the `arcade-2d-v1` Bridge

For registry-published developer games, `GameHostPlayArea` mounts the game's static build inside an `<iframe>` configured with `sandbox="allow-scripts allow-same-origin"` (hosted on a separate `*.arcadeprotocol.app` CDN origin, never a developer-controlled host).

All bridge messages use the envelope `{ protocol: "arcade-2d-v1", type, ... }`, and the host strictly checks `event.origin === new URL(pinnedPlayUrl).origin`:

| Direction | Message Type | Payload / Purpose |
| --- | --- | --- |
| Game → Host | `ready` | Signals the build is initialized and ready to receive `session.start` |
| Host → Game | `session.start` | `{ sessionId, seed, tickRate, rules?, buildVersion?, maxSessionSeconds? }` from the **pinned** replay-seed snapshot |
| Game → Host | `session.end` | `{ claimedScore, tape }` where `tape` is the recorded deterministic `ReplayTape` |
| Host → Game | `session.close` | Instructs the iframe to tear down the active run |
| Bidirectional | `error` | `{ code, message? }` for structured bridge/runtime failures |

---

## 4. Tokenomics & Protocol Economics

### 4.1 Credits (`ARC`) and Settlement Currency (USDC)

- **Settlement Token:** USDC (ERC-20, 6 decimals). On Base Sepolia, the protocol uses Circle's official testnet USDC (with a link to Circle's faucet). On local Anvil (`31337`), it uses `MockUSDC` with a permissionless dev-only mint button (**100 USDC** per mint, disabled once balance reaches the **1,000 USDC** cap).
- **Credits (`ARC`):** Credits are internal accounting balances stored in `ArcadeCore.paidCredits[player]` (default symbol `ARC`, `0` decimals). They are **not** transferable between wallets, cannot be traded on secondary markets, and cannot be redeemed back for USDC.
- **Purchasing Credits:** Players approve USDC and call `buyCredits(usdcAmount, _)` (the frontend offers quick presets of **1, 5, and 10 USDC**). The purchase button is disabled while the player has an active session with pending RNG. Credits received are computed as:

$$
\text{credits} = \frac{\text{usdcAmount} \times \text{creditsPerUSDC}}{10^{\text{usdcDecimals}}}
$$

where `creditsPerUSDC` is admin-configurable (e.g., `10` credits per `1 USDC`).

### 4.2 Revenue Split & Burn-Driven Allocation

```mermaid
flowchart LR
    Player["Player Wallet<br/>(USDC)"] -->|"buyCredits()"| Core["ArcadeCore"]
    Core -->|"30% immediate<br/>(3,000 BPS)"| Treasury["Protocol Treasury"]
    Core -->|"30%<br/>(3,000 BPS)"| DevPool["developerPool<br/>(yield-eligible)"]
    Core -->|"40%<br/>(4,000 BPS)"| PrizeRes["prizeReserve<br/>(yield-eligible)"]

    Burn["startGame()<br/>Burns paidCredits"] -.->|"30% of burned value<br/>(NORMAL & DAILY)"| WDev["weeklyDeveloperPools<br/>[week][gameId]"]
    Burn -.->|"40% of burned value<br/>(all modes)"| PPool["Active Prize Pool<br/>weekly / daily / event"]

    DevPool -->|"allocates on burn"| WDev
    PrizeRes -->|"allocates on burn"| PPool

    WDev -->|"weekly batch payout"| DevWallet["Game Developer Wallet"]
    PPool -->|"payout / milestone claim"| Winners["Top Players"]
    PPool -.->|"unspent leftover"| PrizeRes
```

#### Step 1 — On Purchase (`buyCredits`)

Using default configurable splits (`BPS_DENOMINATOR = 10,000`):

- **30% (`3,000 BPS`) → Treasury:** Transferred immediately in USDC.
- **30% (`3,000 BPS`) → `developerPool`:** Held for weekly developer payouts (eligible for yield deployment).
- **40% (`4,000 BPS`) → `prizeReserve`:** Held for player prize pools (eligible for yield deployment).

#### Step 2 — On Credit Burn (`startGame`)

When a player burns `paidCreditsBurned` to start a game, `ArcadeCore` automatically allocates the USDC value of those burned credits proportionally:

- **Prize Pool Allocation (all modes):**

$$
\text{prizeAllocation} = \frac{\text{paidCreditsBurned} \times 10^{\text{usdcDecimals}} \times \text{prizeShareBPS}}{\text{creditsPerUSDC} \times 10{,}000}
$$

Deducted from `prizeReserve` (capped at remaining reserve) and added to:
  - `weeklyPrizePools[week][gameId]` (`NORMAL`)
  - `dailyPrizePools[day][gameId]` (`DAILY`)
  - `eventPrizePools[eventId]` (`EVENT`)

- **Developer Pool Allocation (`NORMAL` and `DAILY` only; excluded for `EVENT`):**

$$
\text{devAllocation} = \frac{\text{paidCreditsBurned} \times 10^{\text{usdcDecimals}} \times \text{developerShareBPS}}{\text{creditsPerUSDC} \times 10{,}000}
$$

Added to `weeklyDeveloperPools[week][gameId]` and deducted from `developerPool` when liquid (if funds are currently deployed in yield, the allocation is still tracked and withdrawn at payout time).

#### Worked Example

Assume `creditsPerUSDC = 10` (1 credit = `0.10 USDC`) and default `30 / 30 / 40` splits:

1. A player spends **10.00 USDC** → receives **100 ARC**.
   - `3.00 USDC` goes immediately to the Treasury.
   - `3.00 USDC` enters `developerPool`.
   - `4.00 USDC` enters `prizeReserve`.
2. The player enters 1 run of a `NORMAL`-mode game costing **1 ARC** (`0.10 USDC` face value):
   - `0.04 USDC` moves from `prizeReserve` → `weeklyPrizePools[week][gameId]`.
   - `0.03 USDC` is allocated from `developerPool` → `weeklyDeveloperPools[week][gameId]`.
   - `0.03 USDC` was already routed to the Treasury on purchase (`0.04 + 0.03 + 0.03 = 0.10 USDC`).

In addition to automatic burn-driven allocation, `ArcadeAllocationManager` supports manual proportional allocation (`allocateWeeklyPrizePools`, `allocateDailyPrizePools`) and explicit pool seeding (`seedPrizePool`).

### 4.3 Payout Schedules & Settlement

- **Weekly Player Payouts (`NORMAL`):**
  - Default distribution across **Top 10** ranks (configurable via `setWeeklyPayoutShares`):

| Rank | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th | 10th | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Share (BPS)** | 3,000 | 2,000 | 1,500 | 1,000 | 800 | 600 | 400 | 300 | 200 | 200 | **10,000** |
| **Share (%)** | 30% | 20% | 15% | 10% | 8% | 6% | 4% | 3% | 2% | 2% | **100%** |

  - Requires `weeklyPaidCreditsUsed[week][gameId] >= minWeeklyActivity` (default **10 paid credits**).
  - Unspent leftover (e.g., rounding dust or fewer than 10 participants) is returned directly to `prizeReserve`, and `weeklyPrizePools[week][gameId]` is zeroed.
- **Daily Player Payouts (`DAILY`):**
  - **Top 5** winners with admin-configurable BPS shares (`dailyPayoutShares[5]`) and **no** minimum activity threshold.
  - Awards **Player of the Day** points (`dailyPoints[day][player]`, defaults `10, 7, 5, 3, 1`), which accumulate across all games for that day.
- **Special Event Claims (`EVENT`):**
  - After `block.timestamp > event.endTime`, players whose `bestEventScore[eventId][player]` meets a milestone threshold call `claimEventMilestone(eventId, milestoneId)`.
  - Deductions draw from auto-allocated `eventPrizePools[eventId]` first, then admin-seeded `events[eventId].poolAmount`.
- **Weekly Developer Payouts:**
  - Executed separately across eligible games via `ArcadePayoutAutomation` / `executeWeeklyDeveloperPayoutsInternal`, transferring USDC to each game's `developerWallet` and automatically withdrawing from developer yield if liquid `developerPool` is insufficient.
- **Auditability:** Both `WeeklyPayoutExecuted` and `DailyPayoutExecuted` emit `winnersHash = keccak256(abi.encode(winners, amounts))`, allowing anyone to verify off-chain payout tables against on-chain transfers.

### 4.4 Yield Management

Idle capital in `prizeReserve` and `developerPool` can each be connected to an independent `IYieldStrategy` contract (`deposit`, `withdraw`, `getBalance`, `underlying`):

- **Reference Strategy (`AaveYieldStrategy`):** Supplies USDC to an **Aave V3 Pool** and holds interest-bearing `aUSDC`, accruing yield continuously with full liquidity.
- **Daily Deposits:** `depositPrizeYield()` and `depositDeveloperYield()` sweep each respective liquid balance into its configured strategy (at most once per day).
- **Withdrawals & Strategy Changes:** Admin-only `withdrawPrizeYield(amount)` and `withdrawDeveloperYield(amount)` pull funds back into `prizeReserve` and `developerPool`, respectively. Updating a strategy withdraws the existing balance before switching pointers.
- **Yield-Aware Payouts:** `ArcadePayoutAutomation` exposes `*WithYield` functions that automatically withdraw from the strategy when a payout requires liquidity currently parked in yield.
- **Consolidated Events (v3.2.x):** All yield activity emits three unified events parameterized by `bool isPrize`: `YieldDeposited`, `YieldWithdrawn`, and `YieldStrategySet`.

> **Operational Note:** Because `prizeYieldStrategy` and `developerYieldStrategy` can point at either separate or shared `AaveYieldStrategy` wrappers, clearing a **shared** wrapper requires withdrawing developer principal first before clearing the prize strategy so developer funds are not swept into `prizeReserve`. Using distinct strategy instances eliminates this coupling.

### 4.5 Legacy & Removed Mechanics

Earlier protocol versions included `bonusCredits` and first-purchase referral rewards. Both have been **removed**: all play modes burn only `paidCredits`, the second parameter of `buyCredits(uint256 usdcAmount, address)` is unused, and `setReferralReward` remains solely as a no-op compatibility stub. The underlying storage variables remain in `ArcadeCoreStorage` strictly to preserve UUPS upgrade layout compatibility.

---

## 5. Smart Contract Architecture

### 5.1 Contract Suite

To stay below EVM bytecode size limits and cleanly separate responsibilities, `ArcadeCore` delegates specialized logic to non-upgradeable helper contracts and internal libraries:

| Contract | Pattern | Responsibility |
| --- | --- | --- |
| `ArcadeCore` | UUPS Upgradeable | Core entry point: `buyCredits`, `startGame`, `startGameMeta`, `submitScore`, `submitScoreMeta`, relayer approvals, payouts, yield hooks, `rolloverDay`, game registry (`addGame`/`updateGame`) |
| `ArcadeCoreStorage` | Inherited Storage | Isolated state layout preserving upgrade safety across UUPS implementations |
| `ArcadeBadges` | UUPS Upgradeable (ERC-1155) | Achievement badge NFTs with burn-to-upgrade crafting (`upgradeBadge`, `upgradeConfigs`) |
| `ArcadeEventManager` | Non-upgradeable Helper | Time-bounded event creation (`setEvent`), milestone setup (`addEventMilestone`), and claims (`claimEventMilestone`) |
| `ArcadeAllocationManager` | Non-upgradeable Helper | Manual weekly/daily prize pool allocation and `seedPrizePool` |
| `ArcadeConfigManager` | Non-upgradeable Helper | Delegates admin configuration updates (splits, shares, points, conversion rate, yield strategies, payout token, treasury) to `ArcadeCore` |
| `ArcadeConfig` | Read-Only View | Aggregated view getters for splits, payout shares, points, yield balances/earnings, and event/milestone data |
| `ArcadePayoutAutomation` | Non-upgradeable Helper | Single, batch, and yield-aware payout execution for weekly/daily players and weekly developers |
| `ArcadeAutomation` | Automation Adapter | Chainlink Automation integration for scheduled rollovers and payouts (per contract docs) |
| `AaveYieldStrategy` | Strategy (`IYieldStrategy`) | Aave V3 USDC ↔ `aUSDC` yield wrapper |

Internal libraries (`AccessControlHelpers`, `ConfigHelpers`, `CreditBurning`, `EventHelpers`, `PayoutExecution`, `PayoutValidation`, `PoolAllocation`, `DailyPoints`, `RevenueSplit`, `YieldOperations`) encapsulate validation and accounting math.

### 5.2 Key On-Chain Roles

Defined in `ArcadeRoles` (using OpenZeppelin `AccessControlUpgradeable`):

| Role | Primary Capabilities |
| --- | --- |
| `ADMIN_ROLE` | Add/update games, modify configuration (or via `ArcadeConfigManager`), create/update events, withdraw yield, change payout token, override pool accounting (`adminSet*`), `rescueERC20`, and execute UUPS upgrades (`upgradeToAndCall`) |
| `SCORE_SUBMITTER_ROLE` | Call `submitScore`, `submitEventScore`, and `submitScoreMeta` (may submit on behalf of any player-approved relayer) |
| `BADGE_MINTER_ROLE` | Call `ArcadeBadges.mintBadge` |
| `PAYOUT_EXECUTOR_ROLE` | Execute weekly/daily payouts and manual pool allocations (typically Chainlink Automation or backend payout service) |

### 5.3 Badges & Progression (`ArcadeBadges`)

`ArcadeBadges` implements ERC-1155 multi-token badges with configurable burn-to-upgrade crafting:

- **Minting:** Triggered during daily operations (`mintBadges(day)` is idempotent per day via `badgesMintedForDay[day]`) or directly by `BADGE_MINTER_ROLE`.
- **Upgrading:** Players call `upgradeBadge(player, fromBadgeId, toBadgeId, amount)` to burn `upgradeConfigs[fromBadgeId][toBadgeId] * amount` source badges and mint `amount` target badges (e.g., burn 10 × L1 → mint 1 × L2).

### 5.4 Upgradeability & Emergency Controls

- `ArcadeCore` and `ArcadeBadges` use the **UUPS (Universal Upgradeable Proxy Standard)** pattern; all new storage slots must be appended to `ArcadeCoreStorage`.
- `ArcadeCore` includes operational recovery functions: `rescueERC20(token, to, amount)` and `adminSet*` pool setters (`adminSetWeeklyPrizePool`, `adminSetDailyPrizePool`, `adminSetEventPrizePool`, `adminSetWeeklyDeveloperPool`, `adminSetLiquidPools`), used during clean-slate migrations (e.g., migrating from mock USDC to Circle USDC on testnet).

### 5.5 Network Configuration

| Environment | Network | Chain ID | Payout Token | RPC / Hosting |
| --- | --- | --- | --- | --- |
| **Local Dev** | Anvil | `31337` | `MockUSDC` (mintable in UI) | `http://127.0.0.1:8545` (fallback `localhost:8545`) |
| **Testnet** | Base Sepolia | `84532` | Circle testnet USDC (6 dec) | `https://sepolia.base.org` (or custom RPC env) |
| **Production Target** | Base Mainnet | `8453` | Circle USDC (6 dec) | Planned target for low-fee L2 settlement |

---

## 6. Gameplay Session Lifecycle & Gasless UX

### 6.1 Gasless Meta-Transactions (Relayer Model)

To avoid wallet confirmation prompts on every run, `ArcadeCore` stores a per-player session approval in `relayerApprovals[player] = { relayer, expiry, approved }` and a unified monotonic nonce in `playerNonces[player]`:

1. **One-Time Session Approval:** Before their first gasless run, the player executes a single on-chain transaction `approveRelayerForSession(relayer, duration)` (frontend default: **24 hours**; contract design max: **7 days**). Players can call `revokeRelayer()` at any time.
2. **Gasless Start:** Clicking *Start Game* calls `POST /v1/transactions/start-game` (with exponential-backoff retries if the backend RPC lags briefly behind the approval receipt). The relayer calls `startGameMeta(player, gameId, mode, nonce)` on `ArcadeCore`, burns the player's credits, emits `GameStartedMeta`, and auto-creates the backend session.
3. **Gasless Score Submission:** After gameplay/validation, the backend's `SCORE_SUBMITTER_ROLE` submits `submitScoreMeta(player, actionId, score, nonce)`.
4. **Automatic Fallback:** If `NEXT_PUBLIC_ENABLE_GASLESS` is disabled or the player rejects the relayer approval prompt, the frontend falls back seamlessly to a direct user-paid `startGame(gameId, mode)` transaction followed by an EIP-712 `CreateSession` call.

### 6.2 End-to-End Gasless Registry-Game Sequence

```mermaid
sequenceDiagram
    actor Player
    participant FE as PrizeCadia FE<br/>(GameHost)
    participant API as Backend API &<br/>Relayer
    participant Core as ArcadeCore<br/>(Base L2)
    participant Val as Validation /<br/>Replay Worker
    participant Iframe as Sandboxed Game<br/>(Play CDN)

    Player->>FE: Click "Start Game"
    alt Relayer not approved / expired
        FE->>Core: approveRelayerForSession(relayer, 24h)
        Core-->>FE: Confirmed
    end
    FE->>API: POST /v1/transactions/start-game
    API->>Core: startGameMeta(player, gameId, mode, nonce)
    Core-->>API: GameStartedMeta (actionId) + Auto-Allocations
    API-->>FE: { txHash, actionId, sessionId }

    FE->>API: GET /v1/sessions/:id/replay-seed
    API-->>FE: { seed, registryVersion, playUrl, rules, buildVersion, ... }
    FE->>Iframe: Load pinned playUrl
    Iframe-->>FE: postMessage { type: "ready" }
    FE->>Iframe: postMessage { type: "session.start", seed, tickRate, rules, ... }

    Player->>Iframe: Plays game (inputs recorded to tape)
    Iframe-->>FE: postMessage { type: "session.end", claimedScore, tape }

    FE->>API: EndSession (EIP-712 signed + replayTape + pinned version)
    API->>Val: Enqueue validation job
    Val->>Val: Load pinned snapshot, replay tape with seed
    Val->>Core: submitScore / submitScoreMeta (exact match or sentinel)
    FE->>API: Poll session (every 7s) until finalized
    API-->>FE: FINALIZED + submissionStatus: finalized
    FE-->>Player: Display score, refresh leaderboard & prize pool
```

### 6.3 EIP-712 Typed-Data Authentication

Authenticated API mutations use EIP-712 signatures under the domain `{ name: "Arcade Protocol - Game Session", version: "1", chainId, verifyingContract: ARCADE_CORE_ADDRESS }`, with globally unique UUID v4 nonces and **5-minute (300s)** expiry windows:

- **`CreateSession`:** `(actionId, walletAddress, gameId, clientVersion, issuedAt, expiresAt, nonce)`
- **`EndSession`:** `(actionId, walletAddress, score, inputRecordsHash, issuedAt, expiresAt, nonce)` — where `inputRecordsHash = keccak256(utf8(JSON.stringify(inputRecords)))`
- **`BadgeUpgrade`:** `(fromBadgeId, toBadgeId, amount, chainId, walletAddress, issuedAt, expiresAt, nonce)`
- **`EventMilestoneClaim`:** `(eventId, milestoneId, chainId, walletAddress, issuedAt, expiresAt, nonce)`

### 6.4 Abandonment, Forfeits & Resilience

- **Single Active Session:** The backend enforces at most one active session per wallet per chain (`idx_sessions_unique_active_per_wallet`). For Game 1, starting a new run only forfeits prior sessions that have **not** yet produced an RNG result or submitted a score, so completed runs are never accidentally excluded from leaderboards.
- **Refresh / Leave Behavior:** When active sessions exist, `ForfeitHandler` displays a browser confirmation prompt on unload/refresh (configurable via `NEXT_PUBLIC_ENABLE_FORFEIT_WARNING`). Abandonment is detected server-side; the auto-closure worker closes expired sessions every 30 seconds with a sentinel score of `0`.
- **Event & Session Recovery:** On direct starts, the frontend combines live `GameStarted` event watching with a 5-second fallback against indexed backend events and direct receipt log decoding (`GameStarted` / `GameStartedMeta`). If a gasless start encounters a closed/duplicate `actionId`, the client recovers the session or Game 1 RNG result via backend fallback lookups.

### 6.5 Gas Sponsorship Economics

From the repository's operations cost planning (`Gasless_design_documentation/COST_ANALYSIS.md`), estimated gas footprints per action are:

| Operation | Estimated Gas | Frequency |
| --- | --- | --- |
| `approveRelayerForSession` | ~45,000 | 1× per 24h session (or up to 7d) |
| `startGameMeta` | ~50,000 | Per game started |
| `submitScoreMeta` | ~30,000 | Per score submitted |

At an illustrative Base L2 assumption of **0.1 gwei** and **$2,500 / ETH** (`$0.025` per 100k gas), a player running 5 games per day with 1 daily approval consumes ~445,000 gas (~`$0.11`/user/day). Actual L2 spend varies with live Base gas prices, L1 data-availability fees, and ETH price. Operators control spend via:

- **Per-wallet rate limiting** (default 20 relayer tx/hour).
- **Max gas price caps** (`RELAYER_MAX_GAS_PRICE`, returning `GAS_PRICE_TOO_HIGH` during spikes).
- **Approval duration tuning** (extending from 24h toward 7d reduces approval gas by ~85%).
- **Emergency pause/resume endpoints** (`/v1/admin/relayer/pause`, `/resume`) and low-balance alerts.
- **Cost-recovery headroom:** Funded from the 30% treasury share (and optionally future purchase fees, tiered access, or sponsorships).

---

## 7. Score Integrity, Anti-Cheat & Security Model

### 7.1 Smart Contract Safeguards

- **Reentrancy Protection:** Value-moving functions are guarded by `ReentrancyGuard` (`nonReentrant`).
- **Checks-Effects-Interactions (CEI):** State flags (such as `weeklyPayoutsExecuted[week][gameId] = true`) and pool deductions occur before external `safeTransfer` calls.
- **Idempotency:** Payouts, daily rollovers (`dailyRolloverExecuted`), and daily badge mints (`badgesMintedForDay`) can execute at most once per period.
- **Payout Validation:** Rejects mismatched array lengths, duplicate winners, zero addresses, zero amounts, >10 weekly winners, insufficient `minWeeklyActivity`, and totals exceeding the allocated pool.
- **Strict Nonce & Expiry Checks:** Meta-transactions validate both relayer approval expiry and exact `playerNonces[player]`.

### 7.2 Off-Chain Validation & Replay Verification

- **No Client-Trusted Scores:** Even when a game submits a `claimedScore`, the backend validation worker is the sole authority for what gets submitted on-chain.
- **Telemetry & Risk Scoring (Standard/Unity Games):** Checks 60 Hz tick continuity (`TICK_GAP`), action-rate bounds (`ACTION_RATE`), duration anomalies, and statistical risk. Validated input records are zstd-compressed and archived immutably in object storage. Rejected runs receive a sentinel submission.
- **Deterministic Replay (`arcade-2d-v1`):** For registry games, the backend issues a session-specific `seed` and re-simulates the player's `tape` under the game's verifier (e.g., builtin `snake-replay@1.0.0` / `1.1.0`, or sandboxed WASM in v2). Any mismatch between `claimedScore` and the replayed score rejects the session.
- **Server-Side RNG (Game 1):** Random numbers are generated exclusively on the backend (`crypto`) and persisted before score submission.

### 7.3 Session Pinning & Immutable Hosting

When a developer updates a live game, in-flight runs must never mix v1 game code with v2 verifier rules. On session start, the backend pins `sessions.registry_version` to a snapshot in `game_registry_history`. `GET /v1/sessions/:id/replay-seed` returns the full pinned snapshot (`registryVersion`, `playUrl`, `buildVersion`, `maxSessionSeconds`, `verifierId`, `verifierVersion`, `rules`). `GameHostPlayArea` always loads and validates the iframe origin against this pinned `playUrl`—even if the catalog listing has already advanced to a newer version. Published build prefixes (`games/{chainId}/{gameId}/{buildVersion}/`) are immutable.

### 7.4 Frontend & Iframe Isolation

- All registry games load from the Arcade play CDN (`*.arcadeprotocol.app`), separate from the main app origin (`prizecadia.xyz`), and never from developer-hosted domains.
- `GameHostPlayArea` verifies `event.origin` on every `postMessage` and checks `protocol === "arcade-2d-v1"`.
- The player browser never executes verifier WASM modules; verifier binaries stay in private storage.

### 7.5 Trust Assumptions, Governance & Risk Disclosures

Arcade Protocol is intentionally **pragmatic and hybrid** rather than fully trustless in v1. Users and integrators should be aware of the following trust boundaries and risks:

| Area | Current Trust Assumption / Risk | Mitigation / Path Forward |
| --- | --- | --- |
| **Admin Privileges & Upgradeability** | `ADMIN_ROLE` can upgrade `ArcadeCore` and `ArcadeBadges` (UUPS), change `payoutToken`, update revenue/payout splits, adjust pool balances (`adminSet*`), and call `rescueERC20`. | Use a multisig and timelock for `ADMIN_ROLE` in production; emit events on all config changes; reserve `adminSet*` / `rescueERC20` for audited migrations. |
| **Off-Chain Score & Payout Authority** | `SCORE_SUBMITTER_ROLE` submits scores and `PAYOUT_EXECUTOR_ROLE` submits ranked winner lists. Compromised keys could submit invalid scores or payouts within the allocated pool. | Isolated role-specific wallets, compressed input archival, deterministic replay verification, `winnersHash` auditability, and Chainlink Automation support. |
| **Shared Yield Wrapper Ordering** | If `prizeYieldStrategy` and `developerYieldStrategy` share one `AaveYieldStrategy` contract, clearing the prize strategy before withdrawing developer principal sweeps developer funds into `prizeReserve`. | Deploy separate `AaveYieldStrategy` instances for prize and developer pools, or follow strict withdrawal runbooks (`CIRCLE_USDC_CLEAN_SLATE.md`). |
| **External DeFi & Smart Contract Risk** | Yield-bearing reserves depend on Aave V3 and `aUSDC` smart contract security and liquidity. | Yield strategies are modular (`IYieldStrategy`), swappable, and optional (can be unset to hold liquid USDC). |
| **Relayer Liveness & Rate Limits** | Gasless starts depend on relayer ETH balance, RPC availability, and gas-price caps. | Low-balance alerts, emergency pause controls, and automatic fallback to direct user-paid `startGame`. |
| **Iframe Sandbox** | `GameHostPlayArea` uses `sandbox="allow-scripts allow-same-origin"`. If a game were ever hosted on the **same** origin as the parent app, it could escape sandboxing. | Enforce hosting strictly on a dedicated, separate CDN origin (`*.arcadeprotocol.app`), never the parent app origin. |
| **WASM Verifiers (v2)** | Developer-uploaded WASM is untrusted code. | Zero host imports, no WASI/clock/random/fd, 32 MiB memory cap, fuel limit, 2s timeout, double-run determinism check, private worker-only execution, and admin review. |
| **Non-Refundable Burns & RNG/Backend Errors** | Credits burn immediately on `startGame`; network loss, browser refresh, or exhausted RNG retries forfeit the run without refund. | Clear UI warnings (`ForfeitHandler`), session recovery flows, and 3× backend RNG retries. |

---

## 8. Developer Platform & v2 Roadmap

The **v2 Developer Platform** (`design_docs/V2_DEVELOPER_PLATFORM_PLAN.md`) is an additive upgrade enabling third-party developers to iterate on live titles and launch entirely new genres without waiting for Arcade engineers to deploy new in-process verifier families.

### 8.1 v1 vs. v2 Capabilities

| Capability | v1 Status | v2 Status |
| --- | --- | --- |
| First-time game submission, review, and registration | Built | Built |
| `GameHost` + `arcade-2d-v1` + replay seed + tape | Built | Built (session-pinned) |
| In-process builtin verifiers (`snake-replay@1.0.0`, `1.1.0`) | Built | Kept for builtins |
| Upload WASM artifact for review & R2 archive | Store + hash only | Validated package + runtime |
| Execute uploaded WASM as score authority | Not built | **Built in v2** |
| Submit a new version of an already-registered game | Locked (`v1` only) | **Built in v2** (`version_update`) |
| Session pin to `registry_version` + `game_registry_history` | Built | Enforced end-to-end in `GameHost` |
| Governance rollback to prior registry snapshot | Not built | **Built in v2** |

### 8.2 Game Version Updates & Rollbacks

- **Same On-Chain `gameId`:** A new submission of kind `version_update` reuses the game's existing `gameId` (no second `addGame` call). Only the developer wallet matching the live registry / on-chain `developerWallet` may publish updates.
- **Default Fee Schedule:**
  - **Version-update listing fee:** `0 USDC` (initial listing fee already paid).
  - **Verifier fee:** `0 USDC` if reusing the currently published `verifierId@version` (build/metadata/rules-only changes); **`10 USDC`** if changing `verifierId` / `verifierVersion` or publishing a new WASM artifact.
- **Immutability & Rollback:** Builds promote to write-once prefixes `games/{chainId}/{gameId}/{buildVersion}/`. Each publish increments `game_registry.version` and appends a snapshot to `game_registry_history`. Governance can roll back by republishing a prior snapshot as version `current + 1` without deleting old CDN prefixes.

### 8.3 Sandboxed WASM Verifier Runtime

Developers introducing a new game genre upload a package containing `manifest.json`, `verifier.wasm`, and `rules_config`, stored privately at `verifiers/{verifierId}/{version}/`.

**ABI (`apiVersion: 1`):**

- **Imports:** **None** (no WASI, no clock, no randomness, no filesystem/network).
- **Required Exports:** `memory`, `arcade_alloc(len) -> ptr`, `arcade_replay(ptr, len) -> ptr` (length-prefixed UTF-8 JSON result).
- **Optional Exports:** `arcade_parse_rules(ptr, len)` (submission-time rule validation), `arcade_max_session_seconds()`.
- **Request JSON:** `{ "seed": "...", "tape": { "protocolVersion": "arcade-2d-v1", "tickRate": 10, "inputs": [] }, "rules": {} }`
- **Response JSON:** `{ "ok": true, "score": "12", "ticks": 80, "endedBy": "collision" }` or `{ "ok": false, "reason": "ILLEGAL_ACTION" }`

**Sandbox & Conformance Checks (in Validation Worker, e.g., Wasmtime):**

1. Verify `verifier.wasm` SHA-256 against the pinned registry snapshot hash (server-computed hash is authoritative).
2. Enforce **32 MiB** default memory cap, **fuel/instruction limit**, and **2-second** wall-clock timeout.
3. **Determinism Double-Run:** Replay the tape **twice** consecutively; both runs must return identical scores and end reasons.
4. **Exact Match:** Compare the replayed score to `claimedScore`; any mismatch rejects the session.
5. **Family Ownership:** The first successfully registered publisher owns a `verifierId` (or Arcade for builtins); later versions require the owner or governance.

### 8.4 Phased Rollout & Feature Flags

| Phase | Scope | Status / Gate |
| --- | --- | --- |
| **0** | Docs, ABI spec, feature flags, schema | Spec defined |
| **1** | Registry version bump, history snapshots, cache invalidation | Enables admin/ops v2 publish |
| **2** | Version-update submissions in backend & admin/dev portal | Gated by `SUBMISSION_VERSION_UPDATES_ENABLED` |
| **3** | Session-pinned `playUrl`/rules via `replay-seed` + `GameHost` | **Implemented in Player FE** |
| **4** | WASM package validation, private storage, availability probe | Verifies manifest, magic bytes, SHA-256 |
| **5** | WASM loader in validation service (`hasVerifier` / `runVerifier`) | Gated by `WASM_VERIFIER_LOADER_ENABLED` |
| **6** | Signed staging preview, rollback UI, metrics, conformance fixtures | Operational hardening |
| **7** | Updated developer docs, Snake `1.1.0` template, local `arcade-verify` CLI | External developer onboarding |

**Explicitly Out of Scope for v2:** Unity upload pipelines, automatic verifier generation, public WASM hosting, migrating a game to a different `gameId`, cross-game shared mutable verifier state, and automated credit refunds.

---

## 9. Conclusion

Arcade Protocol combines the transparency and programmability of on-chain USDC settlement with the responsiveness, fairness, and accessibility of a modern web arcade. By anchoring its economy in non-speculative credits (`ARC`), automatically routing revenue across players (40%), developers (30%), and the treasury (30%), deploying idle reserves into modular yield strategies, and removing per-run gas friction on Base L2, it creates a sustainable flywheel for both players and independent game creators.

With session-pinned `GameHost` execution already live in the PrizeCadia frontend and the v2 versioned registry and sandboxed WASM verifier runtime on the roadmap, Arcade Protocol is positioned to evolve from a curated set of cabinets into an open, verifiable, multi-genre arcade platform.

---

## Appendix A: Key Configurable Defaults & Constants

| Parameter | Default Value | Configurable? | Notes |
| --- | --- | --- | --- |
| `BPS_DENOMINATOR` | `10,000` | No (constant) | 100% in basis points |
| `treasuryShareBPS` | `3,000` (30%) | Yes (`setRevenueSplits`) | Transferred immediately on `buyCredits` |
| `developerShareBPS` | `3,000` (30%) | Yes (`setRevenueSplits`) | Added to `developerPool`; auto-allocated on burn |
| `prizeShareBPS` | `4,000` (40%) | Yes (`setRevenueSplits`) | Added to `prizeReserve`; auto-allocated on burn |
| `weeklyPayoutShares` | `[3000, 2000, 1500, 1000, 800, 600, 400, 300, 200, 200]` | Yes (`setWeeklyPayoutShares`) | Top 10 ranks (sums to 10,000 BPS) |
| `dailyPayoutShares` | 5-element BPS array | Yes (`setDailyPayoutShares`) | Top 5 ranks |
| `dailyPoints` (1st–5th) | `10, 7, 5, 3, 1` | Yes (`setDailyPoints`) | Player of the Day cumulative points |
| `minWeeklyActivity` | `10` paid credits | Yes (`setMinWeeklyActivity`) | Per `(week, gameId)` for weekly payouts |
| `creditSymbol` / `creditDecimals` | `ARC` / `0` | Configured on-chain | Internal accounting unit, non-transferable |
| `USDC_DECIMALS` | `6` | ERC-20 standard | Circle USDC (or `MockUSDC` on Anvil) |
| `RELAYER_APPROVAL_DURATION` | `86,400s` (24 hours) | Per approval (max 7d in design) | Revocable anytime via `revokeRelayer()` |
| `SESSION_POLL_INTERVAL` | `7,000 ms` (7s) | Frontend constant | Heartbeat until session & submission terminal |
| `Auto-Closure Worker` | `30s` interval | Backend config | Closes sessions past `maxSessionDuration` |
| `EIP-712` Expiry | `300s` (5 minutes) | Frontend/backend | UUID v4 nonces |
| `RELAYER_RATE_LIMIT_PER_HOUR` | `20` tx/wallet/hour | Backend env | Protects relayer gas budget |
| `MockUSDC` Mint / Cap | `100` / `1,000` USDC | Frontend constant (Anvil only) | Hidden on Base Sepolia |

---

## Appendix B: Documentation Reconciliation Note

Because this repository spans multiple iterations of the protocol, a few legacy markdown files contain outdated statements. This whitepaper resolves those in favor of the active source code and compiled ABIs:

- **Frontend Framework:** `CLAUDE.md` outlines an earlier SvelteKit + ethers.js v6 design; the actual application (`package.json`, `src/`) is **Next.js 14 (App Router), React 18, `wagmi` v2, `viem` v2, Zustand, and React Query**.
- **Weekly Window Alignment:** `CLAUDE.md` mentions Monday 00:00 UTC; the actual contract (`block.timestamp / 1 weeks`) and `src/lib/utils/period-utils.ts` align weeks to **Thursday 00:00 UTC → Wednesday 23:59:59 UTC**.
- **Bonus Credits & Referrals:** `Contract_Flow_Summary_Doc.md` still documents bonus credits and referrals; `06_Smart_Contract_Docs.md` and `src/abis/ArcadeCore.json` confirm both have been removed (storage slots and `setReferralReward` stub retained only for UUPS upgrade compatibility).
- **Yield Events & Strategies:** `ArcadeCore` uses **separate** prize and developer yield strategies and emits consolidated v3.2.x events (`YieldDeposited`, `YieldWithdrawn`, `YieldStrategySet` with `bool isPrize`), superseding older single-strategy / 6-event documentation.
