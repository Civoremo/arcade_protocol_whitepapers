# Arcade Protocol — Technical Whitepaper

**A Deterministic, Multi-Chain Architecture for Competitive On-Chain Gaming**

- **Protocol Specification Version:** `v3.2.x` (Final)
- **Repository:** `arcade_protocol_backend` (`v1.0.0`, pnpm monorepo)
- **Date:** December 2026
- **Status:** Living Technical Reference (aligned with implemented backend services and smart contract ABIs)

---

## Abstract

Competitive real-money gaming on public blockchains faces a persistent trilemma: **execution throughput** (real-time games run at 60 Hz or deterministic tick intervals incompatible with block times), **integrity** (preventing client-side score forgery, replay attacks, and tie-break manipulation), and **user experience** (eliminating wallet-prompt fatigue and gas friction during active play).

**Arcade Protocol** resolves this trilemma through a hybrid, cryptographically bound architecture. Players purchase non-transferable credits with USDC and commit to each session on-chain, receiving a unique `actionId`. Gameplay executes off-chain for zero-latency responsiveness, while scores are validated by an authoritative backend pipeline supporting three modes: a 60 Hz heuristic anti-cheat engine, server-generated RNG verification, and **deterministic replay** via built-in or sandboxed **WebAssembly (WASM) ABI v1** verifiers. Validated outcomes—and zero-valued sentinel closures for rejected or abandoned runs—are settled on-chain, where canonical ordering `(block.timestamp, transactionIndex, logIndex)` governs all tie-breaking, leaderboards, and USDC prize payouts.

An open, self-service **Developer Platform** extends the protocol beyond first-party titles, enabling third-party studios to publish versioned web games, attach deterministic verifiers, isolate client execution behind per-game Cloudflare Workers origins, and earn an automated **30% share of protocol revenue** alongside a **40% yield-bearing prize reserve**.

---

## Table of Contents

1. [Executive Summary & Core Principles](#1-executive-summary--core-principles)
2. [Economic Model & On-Chain Protocol Layer](#2-economic-model--on-chain-protocol-layer)
3. [System Architecture](#3-system-architecture)
4. [Session Lifecycle, Authentication & Gasless UX](#4-session-lifecycle-authentication--gasless-ux)
5. [Score Validation, Anti-Cheat & Deterministic Replay](#5-score-validation-anti-cheat--deterministic-replay)
6. [Canonical Time, Ordering & Reorg-Aware Indexing](#6-canonical-time-ordering--reorg-aware-indexing)
7. [Payout Computation, Settlement & Governance Automation](#7-payout-computation-settlement--governance-automation)
8. [Open Developer Platform & Isolated Game Hosting](#8-open-developer-platform--isolated-game-hosting)
9. [Multi-Chain Architecture](#9-multi-chain-architecture)
10. [Security, Threat Model & Privacy](#10-security-threat-model--privacy)
11. [Data Model, Observability & Operations](#11-data-model-observability--operations)
12. [Versioning, Implementation Status & Roadmap](#12-versioning-implementation-status--roadmap)

---

## 1. Executive Summary & Core Principles

Fully on-chain games suffer from high latency, per-move gas costs, and limited expressiveness. Conversely, purely off-chain gaming platforms rely on opaque databases, discretionary dispute resolution, and unverifiable payout distributions. Arcade Protocol separates **real-time execution** from **verifiable settlement**:

- **Off-chain execution, on-chain truth:** Every game run is anchored to an on-chain `actionId` created when a player burns credits. On-chain state is the final source of truth for scores, pools, and payouts.
- **Deterministic accountability:** Rankings, tie-breaks, and payouts are reproducible purely from finalized blockchain logs and immutable, content-addressable input records.
- **Frictionless play:** Optional meta-transactions via a backend relayer let players play gaslessly for 24-hour sessions after a single on-chain approval, without bypassing validation or on-chain nonce security.
- **Permissioned-quality, open-ecosystem publishing:** Independent developers can submit games and custom WASM replay verifiers through a fee-gated, reviewable pipeline with version pinning and strict browser sandboxing.

### Normative Principles (`RFC R1.1–R13.4`)

All backend services conform to seven foundational invariants defined in the v3.2.x normative specification (`CLAUDE.md` / `design_docs/RFC_DOCS.md`):

1. **On-chain finality (`R1.1`):** On-chain state is the sole authoritative source for scores and payouts.
2. **Idempotency & retry safety:** Every submission, rollover, yield sweep, and payout execution can be safely retried without duplicate side effects.
3. **Deterministic auditability (`R1.4–R1.5`):** All rankings and prize distributions are deterministic and reconstructible from immutable records.
4. **Chain-derived tie-breaking (`R2.4`):** Ties are broken exclusively by on-chain ordering metadata—never server wall clocks or API arrival times.
5. **Reorg convergence:** Off-chain state (PostgreSQL) must automatically converge to finalized chain state; Redis is strictly a rebuildable cache.
6. **Conservative, non-retroactive validation (`R4.9`):** Validation rules, risk thresholds, and game registry versions are pinned at session creation and never retroactively applied.
7. **Governance-grade financial controls (`R11.6`):** Payout execution uses multisig-controlled executors, and snapshot overrides require dual independent governance approval.

---

## 2. Economic Model & On-Chain Protocol Layer

Arcade Protocol is a **USDC-denominated** arcade deployed across EVM-compatible networks. The backend interacts with a modular suite of smart contracts whose ABIs live in `packages/shared/src/contracts/abis/`:

| Contract | Role |
| :--- | :--- |
| `ArcadeCore` | Main protocol contract (UUPS upgradeable, `ArcadeCoreStorage`). Manages credits, game starts, score submissions, pools, referrals, yield pointers, and meta-transactions. |
| `ArcadeBadges` | ERC-1155 badge NFT contract (UUPS upgradeable) with role-gated minting and a burn-to-upgrade linear ladder. |
| `ArcadePayoutAutomation` | Executes batched player payouts, weekly developer payouts, and `*WithYield` flows that withdraw from yield vaults and re-deposit leftover reserves. |
| `ArcadeEventManager` | Manages special limited-time events, event pools, and player milestone claims. |
| `ArcadeAllocationManager` | Manages prize and developer pool allocations. |
| `ArcadeConfig` / `ArcadeConfigManager` | Protocol-wide parameters (credit conversion rate, payout share tables, revenue splits, daily points, `minWeeklyActivity`). |
| `AaveYieldStrategy` (`IYieldStrategy`) | Yield adapter generating passive returns on idle prize reserves and developer pools. |
| `Multicall3` | Canonical batching contract used by governance to simulate and execute atomic multi-call payout/admin bundles. |

### 2.1 Credit Lifecycle & Revenue Split

Players acquire **non-transferable, non-refundable** credits by calling `buyCredits(uint256 usdcAmount, address referrer)`:

```text
credits = (usdcAmount * creditsPerUSDC) / (10 ** usdcDecimals)
```

For example, with `creditsPerUSDC = 10` and USDC (`6` decimals), `1 USDC` (`1_000_000`) mints `10` paid credits. On every purchase, USDC is split across three buckets (configurable via `RevenueSplitsSet`):

```text
100% USDC Purchase
 ├── 30% ──► Treasury        (transferred immediately)
 ├── 30% ──► Developer Pool  (distributed weekly to game studios)
 └── 40% ──► Prize Reserve   (funds player competitions; yield-bearing)
```

> **Note on Bonus Credits:** Earlier contract iterations tracked referral bonus credits alongside paid credits. In the current `startGame` contract flow, bonus-credit burning has been removed: all play modes burn **paid credits only**, and only paid credits count toward prize and developer pool weighting. Referrals continue to be indexed (`referrals`, `referral_counts`, `first_purchases`) for attribution and rewards.

### 2.2 Play Modes & Automatic Pool Allocation

To begin a run, a player (or approved gasless relayer) calls `startGame(uint256 gameId, PlayMode mode)`, which burns the game's `creditCost` and emits `GameStarted(player, gameId, actionId, mode)`:

| Mode | Enum | Competition Window | Prize Pool Allocation | Developer Pool Allocation |
| :--- | :---: | :--- | :--- | :--- |
| `NORMAL` | `0` | Weekly (Thu–Wed UTC) | `weeklyPrizePools[week][gameId]` | `weeklyDeveloperPools[week][gameId]` |
| `DAILY` | `1` | Daily (00:00–23:59 UTC) | `dailyPrizePools[day][gameId]` | `weeklyDeveloperPools[week][gameId]` |
| `EVENT` | `2` | Bounded event period | `eventPrizePools[eventId]` | *None* (events use separate pools) |

When credits are burned, the contract automatically allocates the corresponding USDC value from the reserves:

```text
prizeAllocation = (paidCreditsBurned * 10**usdcDecimals * PRIZE_SHARE_BPS)     / (creditsPerUSDC * 10_000)
devAllocation   = (paidCreditsBurned * 10**usdcDecimals * DEVELOPER_SHARE_BPS) / (creditsPerUSDC * 10_000)
```

At default rates (`10 credits/USDC`, 40% prize, 30% developer), burning `1` credit allocates **0.04 USDC** to the active prize pool and **0.03 USDC** to the game's weekly developer pool (for `NORMAL` and `DAILY` modes). Weekly payouts also enforce a minimum activity threshold (`minWeeklyActivity`, default `10` paid credits/week per game); games below this threshold are skipped rather than retried.

### 2.3 Yield Management

Idle USDC sitting in `prizeReserve` and `developerPool` can be deployed into an `IYieldStrategy` (such as `AaveYieldStrategy`). Because `ArcadeCore.depositPrizeYield()` and `depositDeveloperYield()` are public, once-daily idempotent functions, `payout-service` runs a scheduled daily sweep (`yield-deposit.ts`) with the following safeguards:

- Skips when no strategy is configured or when the balance is below `YIELD_DEPOSIT_MIN_AMOUNT` (default `1_000_000` = `1 USDC`).
- Simulates every deposit via `staticCall` first; reverts such as "already deposited today" are treated as a clean `not_due` skip.
- Serializes transactions through the shared `withExecutorLock` mutex so sweeps cannot race payouts for the same signer nonce.
- Supports an immediate kill switch (`YIELD_DEPOSIT_ENABLED=false`).

### 2.4 Daily Points, Events & ERC-1155 Badges

- **Daily Points & Rollover:** Top 5 daily finishers receive configurable points (defaults: `10, 7, 5, 3, 1`). At UTC day boundaries, `rollover-service` calls `rolloverDay()` idempotently.
- **Special Events:** Events cannot overlap for the same game and combine admin-seeded and auto-allocated prize pools. Players earn milestone rewards (`EventMilestoneAdded`, `EventMilestoneClaimed`) via `event-claim-service`.
- **ArcadeBadges (ERC-1155):** The backend (`BADGE_MINTER_ROLE`) mints achievement badges via `mintBadge(to, badgeId, amount)`. Players can burn lower-tier badges to mint higher tiers via `upgradeBadge` according to on-chain `upgradeConfigs` (e.g., `10 × L1 → 1 × L2`).

---

## 3. System Architecture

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

### 3.1 Package Breakdown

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

### 3.2 Storage & Messaging Stack

- **PostgreSQL 15 (Authoritative):** Holds all durable protocol state across 28 versioned SQL migrations, including materialized views (`leaderboard_weekly_mv`, etc.), partial unique indexes, and audit logs.
- **Redis 7 (Non-Authoritative Cache & Queue):** Backs BullMQ job queues (e.g., `validation`, per-chain submission queues, `rng`, `sample-replay`) and short-lived caches (`defaultTTL: 3600s`, `leaderboardTTL: 300s`). Redis loss does not cause data loss; leaderboards are rebuilt from PostgreSQL.
- **Object Storage (S3 / Cloudflare R2 / GCS / Azure):** Stores immutable compressed input records (`zstd`, `gzip`, or `none`), staged/published developer game builds, catalog images, and `verifier.wasm` artifacts.

---

## 4. Session Lifecycle, Authentication & Gasless UX

### 4.1 EIP-712 Authentication & Nonces

All player session mutations and wallet-based logins use **EIP-712 typed structured data** (`packages/shared/src/auth/eip712.ts`) bound to `(name, version: "1", chainId, verifyingContract: ArcadeCore)`:

| Domain | Message Type | Signed Fields |
| :--- | :--- | :--- |
| `Arcade Protocol - Game Session` | `CreateSession` | `actionId`, `walletAddress`, `gameId`, `clientVersion`, `issuedAt`, `expiresAt`, `nonce` |
| `Arcade Protocol - Game Session` | `EndSession` | `actionId`, `walletAddress`, `score`, `inputRecordsHash`, `issuedAt`, `expiresAt`, `nonce` |
| `Arcade Protocol - Admin Login` | `AdminLogin` | `walletAddress`, `issuedAt`, `expiresAt`, `nonce` |

Nonces are tracked globally in PostgreSQL (`nonces` table with `UNIQUE (wallet_address, chain_id, nonce)`). Per spec `R3.11–R3.12`, expired signatures on session actions increase the risk score rather than auto-rejecting outright, allowing graceful handling of transient clock/network jitter.

### 4.2 Session Guarantees & Pinning

Every session row obeys strict invariants enforced at both the API and database levels:

- **One session per `actionId` (`R3.7`):** `action_id NUMERIC(78, 0) UNIQUE`.
- **One active session per wallet per chain (`R3.8`):** Partial unique index `idx_sessions_unique_active_per_wallet ON sessions(wallet_address, chain_id) WHERE status = 'active'`.
- **Ownership verification (`R3.5–R3.6`):** Wallet must match `actions(actionId).player` on-chain at both creation and submission.
- **Immutable version pinning:** At creation, a session records `spec_version` and (via migration `024`) pins `registry_version` and `max_session_duration`. Subsequent rule or game updates cannot alter an in-flight run.

### 4.3 Liveness, Heartbeats & Auto-Closure

A session remains `active` until `/v1/sessions/end` is called or `session-service` closes it (`auto-close.ts`). Two independent timers govern auto-closure:

1. **Idle Timeout:** If `COALESCE(last_seen_at, created_at)` exceeds `SESSION_IDLE_TIMEOUT_SECONDS` (default `180s`) without a client heartbeat, the session closes with reason `idle`.
2. **Hard Safety Cap (`maxSessionDuration`):** If `created_at + max_session_duration` (default `3600s`, configurable per game) is exceeded, the session closes with reason `safety_cap`.

Before marking a session `AUTO_CLOSED`, `session-service` atomically inserts a sentinel submission (`score = '0'`, `is_sentinel = true`, `ON CONFLICT (session_id) DO NOTHING`) and enqueues it on the chain's submission worker. Additionally, a **stale-action cleanup query** (`stale-actions.ts`) scans for indexed `GameStarted` / `GameStartedMeta` events older than 10 minutes that have a session row but no submission or on-chain `ScoreSubmitted*` event, ensuring orphaned actions are cleanly closed.

### 4.4 Gasless Meta-Transactions

To eliminate wallet popups during rapid arcade play, Arcade Protocol implements a **24-hour delegated relayer model** (`RelayerService`, `Gasless_design_documentation/`):

1. **One-time approval:** The player approves the backend relayer address on `ArcadeCore` (indexed via `RelayerApproved` / `RelayerRevoked`).
2. **Gasless `startGame`:** `POST /v1/transactions/start-game` passes `verifyWalletOwnership`, per-wallet-per-hour rate limits, on-chain approval checks, and gas-price ceiling checks. `RelayerService` fetches the player's nonce **directly from chain** (`playerNonces(player)`—never cached, preventing race conditions), submits `startGameMeta`, extracts `actionId` from the receipt, and creates the session with `is_gasless = true`.
3. **Gasless `endSession`:** `conditionalEip712Auth` verifies active on-chain relayer approval so approved players can submit without signing an additional EIP-712 payload. The submission enters the exact same validation pipeline; `submission-worker` inspects `is_gasless` and dispatches `submitScoreMeta` instead of the executor's direct `submitScore`.

All gasless transactions are audited in `relayer_transactions` and `relayer_approvals`, and admins can monitor or pause the relayer via `/v1/admin/relayer/*`.

---

## 5. Score Validation, Anti-Cheat & Deterministic Replay

Score validation runs asynchronously inside `validation-service` (never synchronously inside `api-gateway` request handlers). The backend supports three distinct validation paths depending on game type:

### 5.1 Heuristic 60 Hz Validation (Legacy Games)

For non-registry games (`registry_version IS NULL`), `validation.ts` models gameplay at a **fixed 60 Hz tick rate** and validates:

- **Tick monotonicity:** Every tick index must strictly increase (`ticks[i].tick > ticks[i-1].tick`).
- **Max tick gap:** Gaps between consecutive recorded ticks must not exceed `maxTickGap` (default `10`).
- **Action rate limits:** Total actions divided by session duration must not exceed `maxActionRate` (default `10.0` actions/sec).
- **Duration plausibility & weighted risk score:** Computes `risk_score ∈ [0, 1]` using configurable weights (default: `tickGap: 0.3`, `actionRate: 0.2`, `duration: 0.2`, `statistical: 0.3`). Submissions with `risk_score > riskThreshold` (default `0.7`) are rejected with `RISK_THRESHOLD`.

### 5.2 Server-Side RNG Verification

For RNG-driven games (such as Game 1), a dedicated BullMQ `rng-worker` generates and stores a random `uint256` (`rng_status`: `PENDING → READY | FAILED`, bounded by `RNG_RANGE_MAX`, default `1_000_000`). Before submitting on-chain, `submission-worker` strictly verifies `rngStatus === 'READY'` and `submittedScore === rngValue`; any mismatch or missing RNG transitions the submission to `failed_terminal`.

### 5.3 Authoritative Deterministic Replay (Registry Games)

For developer-submitted games, **deterministic replay is the sole score authority** (`RFC R4.10–R4.13`, `replay-validation.ts`). The client records a compact input tape (embedded in `inputRecords.metadata.replayTape`) using a server-derived per-session seed:

```text
seed = HMAC-SHA256(SESSION_SEED_SECRET, "arcade-2d-v1:" + chainId + ":" + actionId)
```

Because the seed is derived from a server secret, players cannot cherry-pick favorable RNG layouts, yet the seed is deterministic for any `(chainId, actionId)`. When a session ends, `validation-service` loads the **pinned immutable snapshot** from `game_registry_history` matching the session's `registry_version` and replays the tape against the exact rules and verifier pinned at creation. Operational errors (e.g., missing secret, missing snapshot, unavailable verifier) throw and retry the job rather than falsely rejecting the player. If the replayed score does not match the client's claimed `BigInt(score)` **exactly**, the run is rejected with `REPLAY_FAILED` (`SCORE_MISMATCH`).

#### Built-In Verifiers
In-process verifier families live in `packages/shared/src/verifiers/families/`. The flagship built-in verifier is `snake-replay` (`1.0.0` and `1.1.0`), which uses **integer-only math** and a seeded **Mulberry32 PRNG** so identical `(seed, inputs, rules)` always produce the exact same score across platforms.

#### Universal Custom WASM Verifiers (ABI v1)
To support arbitrary game genres without deploying custom TypeScript into the core repo, v2 introduces a frozen **WebAssembly ABI v1** (`wasm-runner.ts`, `wasm/validate.ts`, gated by `WASM_VERIFIER_LOADER_ENABLED`):

- **Zero host imports:** Guest modules cannot perform I/O, access system clocks, read randomness, or make network calls.
- **Required exports:** `memory`, `arcade_alloc(i32) -> i32`, `arcade_replay(i32, i32) -> i32`. (Optional: `arcade_parse_rules`, `arcade_max_session_seconds`.)
- **Host envelope:** UTF-8 JSON passed into guest linear memory:
  ```json
  {
    "protocolVersion": "arcade-2d-v1",
    "seed": "<hex-hmac-seed>",
    "tape": {
      "protocolVersion": "arcade-2d-v1",
      "seed": "<hex-hmac-seed>",
      "tickRate": 10,
      "inputs": []
    },
    "rules": {}
  }
  ```
- **Return contract:** `arcade_replay` returns a pointer to a little-endian `u32` byte length followed by UTF-8 JSON: `{ "ok": true, "score": "<string>", "ticks": N, "endedBy": "..." }` or `{ "ok": false, "reason": "..." }`.
- **Hash pinning:** Before execution, `assertWasmHash` checks the SHA-256 digest of `verifiers/{id}/{version}/verifier.wasm` against `snapshot.verifierArtifactHash`, failing closed on mismatch (`VERIFIER_HASH_MISMATCH`).
- **Process isolation & double-execution:** Each replay executes inside a fresh Node.js `worker_threads` worker that is forcibly terminated on budget expiry. **Every tape is executed twice**; if `score`, `ticks`, or `endedBy` differ between runs, the replay is rejected as `NONDETERMINISTIC`.
- **Resource limits (defaults):**

| Limit | Config Key | Default |
| :--- | :--- | :--- |
| Max WASM binary size | `WASM_VERIFIER_MAX_BYTES` | `5 MiB` |
| Max linear memory | `WASM_VERIFIER_MAX_MEMORY_BYTES` | `32 MiB` |
| Timeout | `WASM_VERIFIER_TIMEOUT_MS` | `2,000 ms` |
| Fuel units | `WASM_VERIFIER_FUEL` | `50,000,000` |
| Effective execution budget | `min(timeoutMs, fuel / 50_000)` | `1,000 ms` (wall-clock derived) |

> **Design Note:** Guest WASM is **never** instantiated or executed inside `api-gateway` or `admin-service`. At upload time, `admin-service` performs structural bytecode inspection only (validating magic bytes, LEB128 sections, zero imports, and export signatures). Developer portal sample replays are queued via an internal BullMQ job and executed exclusively by `validation-service`.

### 5.4 Rejections, Sentinel Scores & Input Archival

When validation fails—or when `session-service` auto-closes an expired session—the backend **must** submit a **sentinel score of `0`** (`is_sentinel = true`):

- Permanently closes `actionId` on-chain so the session cannot be replayed.
- Is strictly idempotent (`UNIQUE (session_id)` and on-chain idempotency).
- **Never** appears in leaderboards and is **never** eligible for rewards.

Standard rejection codes are `TICK_GAP`, `ACTION_RATE`, `RISK_THRESHOLD`, `TIMEOUT`, `OWNERSHIP_MISMATCH`, and `REPLAY_FAILED`. On rejection, the client receives structured diagnostics (`observedValues` and `reason`) without exposing sensitive internal thresholds; on success, only a minimal response is returned (`R5.7–R5.9`).

Paid-run input records are compressed and archived to object storage under `{chain_id}/{game_id}/{records_hash}.zstd` (falling back to the submissions R2/S3 bucket if no dedicated bucket is configured), ensuring indefinite, immutable, content-addressable auditability (`R11.3–R11.4`).

---

## 6. Canonical Time, Ordering & Reorg-Aware Indexing

### 6.1 Canonical Ordering & Tie-Breaking

`completed_at` is derived **exclusively** from the on-chain `ScoreSubmitted` (or `ScoreSubmittedMeta`) event—never from the API receipt timestamp (`R2.1`). For equal scores, the canonical ordering tuple is:

1. `block_timestamp` — **ascending** (earlier wins)
2. `transactionIndex` — **ascending** (earlier wins)
3. `logIndex` — **ascending** (earlier wins)

Ranks are strictly sequential with **no shared ranks** (`R2.6–R2.7`). Every finalized submission persists `block_number`, `block_timestamp`, `tx_index`, `log_index`, and `tx_hash`.

### 6.2 Contract-Aligned Periods

To match Solidity integer division in `ArcadeCore` (`packages/shared/src/utils/period-utils.ts`):

- **Contract Day:** `Math.floor(timestamp / 86400)` — `00:00:00 UTC` to `23:59:59 UTC`.
- **Contract Week:** `Math.floor(timestamp / 604800)` — **Thursday `00:00:00 UTC` to Wednesday `23:59:59 UTC`** (aligned to Unix epoch).

### 6.3 Submission State Machine & Recovery

Every score submission follows a strict normative state machine (`R6.1–R6.4`), guarded by `status-guards.ts` so finalized rows are never overwritten and unvalidated non-sentinel scores cannot be submitted on-chain:

```mermaid
stateDiagram-v2
    [*] --> created
    created --> validated : validation passed
    created --> queued : sentinel / auto-close
    validated --> queued : enqueued on chain worker
    queued --> submitted : tx broadcast
    submitted --> confirmed : tx mined / safe
    confirmed --> finalized : indexed finalized
    submitted --> failed_terminal : permanent error
    validated --> failed_terminal : RNG mismatch
    finalized --> [*]
    failed_terminal --> [*]
```

To handle transient RPC failures, worker restarts, or gasless false-positives (such as an expired relayer approval), `validation-service` also runs `recovery-worker` every **5 minutes** (up to 10 submissions per run), re-enqueueing `created`/`validated` rows stuck for >2 minutes and `queued`/`submitted`/`confirmed` rows orphaned for >10 minutes without a matching on-chain `ScoreSubmitted*` event.

### 6.4 Reorg-Aware Indexer

`indexer-service` guarantees exact convergence between on-chain logs and PostgreSQL:

- **Single-writer safety:** Before advancing a chain's cursor, the indexer acquires a PostgreSQL session advisory lock (`pg_try_advisory_lock(0x412cade0, chainId)`), preventing duplicate processing or skipped blocks during rolling deploys.
- **Dual ingestion:** Supports adaptive RPC `eth_getLogs` polling (`logRangeSize: 200`, `nearTipRangeSize: 50`, `catchupThreshold: 500`) alongside an optional authenticated HTTP webhook server (`webhook-server.ts`) for managed indexers (**Alchemy Custom Webhooks, Goldsky, Envio**, or raw log push).
- **Block tag policy (`block-tag.ts`):** Mainnets crawl up to `finalized` by default (per spec §9). Local Anvil (`31337`) and testnets where `safe`/`finalized` can stall (Base Sepolia `84532`, Ethereum Sepolia `11155111`, Arbitrum Sepolia `421614`, OP Sepolia `11155420`) default to `latest` for responsive UI updates, relying on reorg rewind for correctness. Overridable via `INDEXER_BLOCK_TAG[_<chainId>]`.
- **Indexed events:** Tracks 35+ `ArcadeCore` events (credits, game starts, scores, payouts, rollover, milestones, badges, yield, upgrades, roles, pool allocations, event/game management, config changes, and gasless meta-transactions) plus `ArcadeBadges` events (`BadgeMinted`, `BadgeUpgraded`, `UpgradeConfigSet`).
- **Reorg detection & Incident Mode:** The indexer stores `(block_number, block_hash)` in `block_tracking`. A parent/hash mismatch triggers a rewind to the common ancestor capped at `maxReorgDepth` (`R7.1–R7.4`). If a reorg exceeds `maxReorgDepth`, the backend enters **Incident Mode** (`incident_mode` table), pausing submissions and payouts until manual admin resolution (`R7.5–R7.7`). After any rewind and replay, Redis leaderboards are rebuilt from PostgreSQL (`R7.8–R7.9`).

### 6.5 Leaderboards

`leaderboard-service` stores cached projections in Redis keyed by:

```text
leaderboard:{chainId}:{gameId}:{period}:{periodIdentifier}[:mode{mode}]
```

Score-`0` and sentinel entries are excluded. Optimistic (`pending`) entries may be displayed before finalization (`R8.2`). Authoritative rankings are computed in PostgreSQL using materialized views (such as `leaderboard_weekly_mv`), which deduplicate per wallet using `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY score DESC, block_timestamp ASC, tx_index ASC, log_index ASC)`.

> **Implementation Note:** In `leaderboard-service/src/leaderboard.ts`, the Redis update guard for same-score deduplication within a single wallet currently compares canonical tuples with `DESC` (newer-wins), whereas PostgreSQL materialized views (`020_create_materialized_views.sql`) and `payout-service` strictly enforce the normative `ASC` (earlier-wins) ordering. Because Redis is non-authoritative and payouts read exclusively from PostgreSQL, financial ranking strictly obeys spec §4.2.

---

## 7. Payout Computation, Settlement & Governance Automation

### 7.1 Immutable Snapshots & Prize Calculation

At the close of each daily or weekly period, `payout-service` creates an immutable `payout_snapshots` record anchored to an RPC `finalized` `block_number` and `spec_version` (`3.2.x`). No submission mined after `block_number` affects that payout (`R9.1–R9.3`).

- **Deduplication & cutoff:** Each wallet is counted **once** (its best finalized, non-sentinel score). The top **5** wallets qualify for daily payouts; the top **10** qualify for weekly payouts.
- **Share & rounding rules (`prize-calculation.ts`):** Payout share sets are rejected if they exceed `10,000 BPS` (100%). Individual USDC awards (6 decimals) are rounded **down** to 2 decimal places (`(amount / 10000n) * 10000n`, eliminating fractional cents) so rounding can never overdraw the pool.
- **Activity gate:** Weekly payouts verify `weeklyPaidCreditsUsed(week, gameId) >= minWeeklyActivity()` before executing.

### 7.2 Yield-Aware Routing & Batch Execution

`payout-route.ts` dynamically selects the optimal on-chain execution path for each payout:

- **Yield strategy configured & funded (`prizeYieldDeposited > 0`):** Routes through `ArcadePayoutAutomation` (`*WithYield`), withdrawing required USDC from the yield vault before paying winners.
- **No strategy, or strategy set with an empty vault:** Routes directly to `ArcadeCore.execute*Payouts` from the allocated pool, avoiding unnecessary `AlreadyDepositedToday` reverts triggered by `ArcadePayoutAutomation`'s trailing re-deposit step.
- **Batching (`batch-payout.ts`):** When 2–100 eligible games share a period and the batch route is usable, `payout-service` bundles them into a single `ArcadePayoutAutomation` transaction (default gas limit `5,000,000`).

### 7.3 Developer Payouts & Failure Recovery

- **Automatic weekly developer payouts (`developer-payout.ts`):** Scans finished weeks with unpaid developer pools on-chain and calls `ArcadePayoutAutomation.executeWeeklyDeveloperPayouts[WithYield]` in batches of up to `25` games per transaction (`DEVELOPER_PAYOUTS_ENABLED=true`).
- **Atomicity:** Partial payouts **must not** occur—either all recipients receive their full amount, or the transaction reverts and the period is locked (`§11.6.5`).
- **Retry policy (`§11.6.2`):** Transient failures retry up to **3 times** with exponential backoff (**1 min, 5 min, 15 min**) within a **24-hour** window from snapshot creation. After exhaustion or on permanent failures (insufficient balance, invalid recipients, contract revert), the execution row transitions to `locked` for operator/governance intervention.
- **Executor serialization:** Player payouts, developer payouts, and daily yield sweeps share `withExecutorLock` to prevent nonce collisions on the executor wallet.

### 7.4 Multicall3 Governance Bundles & Snapshot Overrides

For governance-driven payout execution (e.g., via a Safe multisig), `admin-service` (`GET/POST /admin/payouts/preview`) delegates to `multicall-service` to construct a verifiable `ExecutionBundle`:

- **Deterministic hashing:** Computes `planHash = keccak256(abi.encode(period, periodIdentifier, gameId, winners, amounts, chainId, blockNumber))` and `calldataHash = keccak256(calldata)` for replay protection.
- **Bounded freshness:** Previews expire after `previewExpiryBlocks` (default `10` blocks) and include a pre-flight `simulation` result (`ok`, `gasEstimate`, `revertReason`) plus human-readable decoded `CallInfo` labels.
- **Audit tables:** Every intent, plan, and execution is stored in `audit_intents`, `execution_plans`, and `plan_executions` (migration `003`).
- **Snapshot overrides (`R9.15–R9.19`):** Overriding an immutable snapshot requires **two independent `Admin.Governance` approvals**, enforces configurable cooldowns, supports a two-person emergency bypass, and writes a permanent audit row to `snapshot_overrides` (migration `010`).

---

## 8. Open Developer Platform & Isolated Game Hosting

Arcade Protocol includes a full self-service developer platform (v1 live, v2 version updates & WASM loading implemented behind feature flags) allowing third-party studios to submit, preview, verify, and publish games.

### 8.1 Isolated Portal & Submission Lifecycle

Developer routes live under `/developer/*` on `admin-service` with a **completely separate JWT secret and audience** (`DEVELOPER_JWT_SECRET`, 12-hour TTL), dedicated EIP-712 login, and isolated rate limiting.

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> fee_pending : game metadata & build complete
    fee_pending --> fee_paid : 10 USDC fee verified on-chain
    fee_paid --> awaiting_verifier : verifier attached
    awaiting_verifier --> ready_for_review : verifier complete & fee paid
    ready_for_review --> approved : governance approves (with contentHash)
    ready_for_review --> rejected : changes requested (max 3 rounds)
    rejected --> ready_for_review : resubmitted
    approved --> registering : register triggered
    registering --> registered : on-chain addGame + registry published
    registered --> [*]
```

- **Submission fee:** `10 USDC` (`10_000_000` raw units, configurable via `SUBMISSION_FEE_AMOUNT`), verified on-chain to `SUBMISSION_FEE_TREASURY` (`submission_fee_payments`).
- **Review cap:** Up to `3` review rounds per submission (`SUBMISSION_MAX_REVIEW_ROUNDS`).
- **Upload limits (defaults):** Build zip `50 MiB` (`200 MiB` uncompressed, max `2,000` files), verifier artifact `10 MiB` (`5 MiB` extracted `.wasm`), rules config `16 KiB`, up to `5` cover images (`5 MiB` each).
- **Pre-review sample replay:** Developers can test input tapes against their staged or published WASM verifier via `admin-service`, which dispatches an internal BullMQ job to `validation-service` so guest code never runs in `admin-service`.

### 8.2 Hash Identity, Registry Versioning & Reuse

- **Dual hash tracking:** When a verifier zip upload completes, the backend records both the archive's `sha256` and the extracted `verifier.wasm`'s `tree_hash`. Every downstream hop—`verifier.artifact_hash`, `game_registry.verifier_artifact_hash`, and `assertWasmHash` during replay—pins the **extracted WASM SHA-256**.
- **Published family reuse:** `verifier_families` (migration `027`) supports write-once ownership and allows a second game listing to reuse an already-published verifier family by copying its `artifact_sha256`.
- **Immutable registry history:** Publishing a game writes to `game_registry` and appends an immutable snapshot to `game_registry_history`. In v2 (`kind = 'version_update'`), studios can ship new builds/rules without creating a new `gameId`, and admins can roll back to any prior snapshot by republishing it as a new version (invalidating game caches via `invalidateGameCaches`). Active sessions remain pinned to the version they started on.
- **Feature flags (default `false`):** `SUBMISSION_REGISTER_ENABLED`, `SUBMISSION_VERSION_UPDATES_ENABLED`, and `WASM_VERIFIER_LOADER_ENABLED`.

### 8.3 Origin-Isolated Game Hosting (`infra/play-worker`)

Published game builds and catalog images are served from Cloudflare R2 via a lightweight Cloudflare Worker (`infra/play-worker`) enforcing **one browser origin per game**:

```text
https://g{chainId}-{gameId}.{PLAY_DOMAIN}/{version}/...  ──► R2: games/{chainId}/{gameId}/{version}/...
https://g{chainId}-{gameId}.{PLAY_DOMAIN}/images/{n}.png ──► R2: games/{chainId}/{gameId}/images/{n}.png
```

Security and caching controls applied to every response:

- **Strict CSP:** `default-src 'self'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'; frame-ancestors <ALLOWED_EMBEDDERS | 'none'>`. Because each game runs on its own origin and cannot make outbound network requests (`connect-src 'self'`), a malicious game cannot read cookies/storage from the main dApp or other games, nor exfiltrate data.
- **Hardening headers:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Resource-Policy: cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`.
- **Cache semantics:** Write-once build assets are cached with `public, max-age=31536000, immutable`. HTML responses and catalog images use `public, max-age=60, must-revalidate` so updated `frame-ancestors` CSP rules and replaced cover images propagate promptly.
- **Staging previews:** Governance reviewers inspect un-published builds through `admin-service`'s `/preview/builds` proxy using **300-second signed preview tokens** (since sandboxed iframes cannot send admin JWTs).

---

## 9. Multi-Chain Architecture

Arcade Protocol enforces strict chain isolation (`RFC R10.1–R10.4`):

- Leaderboards, prize pools, developer pools, sessions, and payouts are **completely isolated per chain**.
- The same wallet address on two different chains is treated as two **distinct identities**.
- Submission workers, BullMQ queues, indexer loops, and RPC clients are instantiated per chain.
- `chain_id` is persisted on every authoritative table and included in EIP-712 domains and `planHash` preimages.

### Configured & Supported Networks

| Network | `chain_id` | Default `maxReorgDepth` | Default `finalizationBlocks` | Default Indexer Block Tag | Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Ethereum Mainnet | `1` | `7` | `12` | `finalized` | Spec launch target; configured |
| Polygon | `137` | `128` | `128` | `finalized` | Spec launch target; configured |
| Arbitrum One | `42161` | `1` | `1` | `finalized` | Spec launch target; configured |
| Base Sepolia | `84532` | `1` | `1` | `latest` | Active testnet; configured |
| Local Anvil | `31337` | `1` | `1` | `latest` | Local development; configured |

*(Additionally, `block-tag.ts` recognizes Ethereum Sepolia `11155111`, Arbitrum Sepolia `421614`, and OP Sepolia `11155420` for `latest`-crawl behavior.)*

Each chain configures its own primary + fallback RPC URLs (with automatic failover in `BlockchainClient`), contract addresses, USDC address, `Multicall3` address, `gasPriceMultiplier` (default `1.2`), `maxGasPrice`, and `previewExpiryBlocks` (default `10`). Adding or removing chains in production requires governance approval and a full audit trail.

---

## 10. Security, Threat Model & Privacy

### 10.1 Role-Based Access Control & Emergency Controls

Admin users authenticate via EIP-712 `AdminLogin` signatures exchanged for JWTs (`ADMIN_JWT_SECRET`) and are authorized against four hierarchical/scoped roles in `admin_users`:

- **`Viewer`:** Read-only access to dashboards and state.
- **`Operator`:** Day-to-day operations, payout retries, relayer controls, rollovers.
- **`Auditor`:** Full access to rejection diagnostics and archived input record retrieval (logged with requester and reason).
- **`Governance`:** Financial authority, snapshot overrides (2-of-N approvals), game registration/approval, bulk exports, and emergency shutdowns.

**Emergency Shutdown (`R12.1–R12.4`):** Supports configurable scopes (`EMERGENCY_SCOPES`). Activation and deactivation require governance approval. Affected clients receive only a generic `SERVICE_UNAVAILABLE` error to prevent leaking operational details during an active incident, while full context is logged internally.

### 10.2 Privacy & Identity Handling

- Wallet addresses in API responses and analytics are **hashed by default** (`R11.7`).
- Full wallet address reveal requires an explicit admin action, and **every reveal is logged** in `admin_actions` (`R11.8`).
- Supports GDPR compliance through wallet hashing and right-to-deletion for non-financial records, while retaining immutable financial records and audit trails per regulatory requirements.

### 10.3 Adversarial Threat Matrix

Derived from `design_docs/ADVERSERIAL_STRESS_TEST.md` and mapped to enforced protocol and backend controls:

| # | Threat Vector | Primary Defenses |
| :-: | :--- | :--- |
| 1 | **Client-side score forgery** | 60 Hz tick/rate/risk checks; RNG equality for Game 1; authoritative deterministic replay (built-in or WASM ABI v1) with server-derived HMAC seed for registry games. |
| 2 | **Replay attacks** | Globally unique `nonces` table; 1 session per `actionId`; on-chain `playerNonces` for meta-txs; sentinel score `0` permanently closes rejected/expired `actionId`s. |
| 3 | **Multi-session wallet grinding** | Partial unique index allowing only 1 `active` session per `(wallet, chain)`. |
| 4 | **Latency / tie-break abuse** | `completed_at` and tie-breaks derive solely from on-chain `(block.timestamp, txIndex, logIndex)`, never server receipt time. |
| 5 | **Mempool / gas manipulation** | Backend controls executor/relayer submission timing, `gasPriceMultiplier`, and `maxGasPrice`; canonical ordering reflects finalized inclusion. |
| 6 | **Deep chain reorgs** | `block_tracking` hash verification; bounded rewind up to `maxReorgDepth`; automatic Incident Mode pausing submissions & payouts on deeper reorgs. |
| 7 | **Redis cache poisoning / loss** | Redis is strictly non-authoritative; payouts query PostgreSQL exclusively; full Redis rebuild from PostgreSQL on reorg/recovery. |
| 8 | **Payout manipulation** | Finalized immutable snapshots; `keccak256` `planHash`/`calldataHash` for Multicall3; multisig-controlled executor; BPS ≤ 10,000 validation; 2-decimal floor rounding; atomic execution. |
| 9 | **Snapshot / retroactive abuse** | Pinned `spec_version` and `registry_version` per session; immutable `game_registry_history`; dual independent `Governance` approval for snapshot overrides. |
| 10 | **Emergency info leakage** | Generic `SERVICE_UNAVAILABLE` returned to clients during shutdown; detailed diagnostics logged internally only. |
| 11 | **Client version exploits** | `clientVersion` signed inside `CreateSession`; minimum version & deprecation policy; non-retroactive rule pinning. |
| 12 | **Admin / developer compromise** | Separate JWT secrets/audiences for Admin vs. Developer; RBAC; multisig financial execution; dual-approval overrides; zero guest WASM execution in `admin-service`; per-game Cloudflare Worker origin isolation. |

---

## 11. Data Model, Observability & Operations

### 11.1 Relational Schema Overview

PostgreSQL holds **40+ tables** across **28 incremental migrations** (`packages/shared/src/database/migrations/001`–`028`), plus materialized views (`020`):

| Domain | Key Tables |
| :--- | :--- |
| **Core Gameplay** | `sessions`, `score_submissions`, `input_records`, `nonces` |
| **Indexing & Chain State** | `block_tracking`, `contract_events`, `event_processing_failures`, `indexer_state`, `incident_mode`, `config` |
| **Leaderboards & Scores** | `leaderboard_updates`, `weekly_high_scores`, `daily_high_scores`, `event_high_scores`, `daily_points`, `leaderboard_weekly_mv` |
| **Payouts & Pools** | `payout_snapshots`, `payout_executions`, `payout_details`, `snapshot_overrides`, `developer_payout_executions`, `weekly_prize_pools`, `daily_prize_pools`, `event_prize_pools`, `weekly_developer_pools` |
| **Governance & Audit** | `admin_users`, `admin_actions`, `audit_intents`, `execution_plans`, `plan_executions` |
| **Gasless Relayer** | `relayer_transactions`, `relayer_approvals` |
| **Protocol Activity** | `weekly_credit_usage`, `daily_credit_usage`, `event_milestones`, `event_milestone_claims`, `badge_mints`, `badge_upgrades`, `referrals`, `referral_counts`, `first_purchases` |
| **Yield** | `yield_deposits`, `yield_withdrawals`, `yield_strategy_changes` |
| **Developer Platform** | `developer_users`, `game_submissions`, `verifier_rule_submissions`, `submission_uploads`, `submission_fee_payments`, `verifier_families`, `game_registry`, `game_registry_history`, `developer_actions` |

### 11.2 Data Retention & Archival Policy

| Artifact | Hot Retention (PostgreSQL) | Long-Term Retention |
| :--- | :--- | :--- |
| Active sessions | Until completion + 30 days | — |
| Completed sessions | 90 days | Archived |
| Input records | Short-term metadata | Object storage, **indefinite** (immutable, content-addressable) |
| Submission records | 1 year | Archived |
| Payout snapshots | **Indefinite** | Financial record |
| Audit logs | 7 years | Compliance (tamper-evident) |
| Admin action logs | **Indefinite** | — |

### 11.3 Observability, Alerting & Target SLAs

All services emit structured JSON logs via **Winston** and expose **Prometheus** metrics (`prom-client`, default port `9090`), including `submissions_total`, `submission_latency_seconds`, `active_sessions`, `session_duration_seconds`, `validations_total`, `risk_score`, `reorgs_total`, `block_processing_lag`, `payout_executions_total`, `payout_execution_latency_seconds`, and WASM verifier failure/latency metrics.

| Severity | Alert Condition |
| :---: | :--- |
| **P0 (Critical)** | Reorg depth exceeds `maxReorgDepth` (incident mode); payout execution failure |
| **P1 (High)** | Submission queue backlog > threshold; all RPC fallbacks failing; DB connection failure |
| **P2 (Medium)** | Redis unavailability (cache-only); risk score violation spike; auto-closure rate spike |

**Target SLAs/SLOs (`§13.5.3`):**

- API response time (p95): **< 200 ms**
- Submission confirmation: **< 5 blocks**; finalization: **< 12 blocks** (Ethereum)
- Payout execution: **< 1 hour** from snapshot creation
- Leaderboard update latency: **< 30 seconds** after finalization
- Load targets: **1,000 concurrent sessions/chain**, **100 submissions/sec/chain**, full Redis leaderboard rebuild **< 5 minutes**

### 11.4 Deployment & Testing

- **Local development:** `docker-compose.yml` (PostgreSQL 15 + Redis 7) and `pnpm dev`.
- **Production deployment:** Configured for **Railway** (`railway.json`, `RAILPACK` builder, `pnpm build`) with reference `Dockerfile.example` and **Kubernetes** manifests (`kubernetes/api-gateway.yaml`). CI runs via `.github/workflows/ci.yml`.
- **Operational tooling:** Over 25 CLI scripts in `scripts/` for migrations, admin bootstrapping, indexer checks, missing-score diagnosis, sentinel verification, block/payout backfills, and chain data archival (`archive-chain-data.ts`).
- **Testing posture (`§16`):** Unit tests (Jest + `ts-jest`, covering EIP-712, validation, WASM runner, replay validation, payout routing/calldata/locking, multicall ordering, status guards, submission flows), integration tests (indexer, submission lifecycle), and spec-defined E2E, load/stress, chaos, and security suites.

---

## 12. Versioning, Implementation Status & Roadmap

### 12.1 Specification Versioning (`R13.1–R13.4`)

- New spec versions maintain backward compatibility for in-flight sessions created under earlier versions.
- Validation always uses the `spec_version` (and `registry_version`) pinned at session creation.
- Payout snapshots always use the latest spec version; finalized payouts are **never** retroactively modified.
- Minimum supported client version is `v1.0.0`, with a 30-day deprecation notice window.

### 12.2 Current Implementation Status (Transparency Matrix)

| Subsystem | Status | Notes |
| :--- | :--- | :--- |
| Core v3.2.x microservices & 28 DB migrations | **Implemented** | All 11 packages + `infra/play-worker` present and wired. |
| Canonical ordering, reorg indexer & webhooks | **Implemented** | Single-writer advisory lock; mainnet `finalized` / testnet `latest`. |
| Payout automation (daily, weekly, batch, yield, dev) | **Implemented** | Includes empty-vault routing bypass, `minWeeklyActivity` gate, and daily yield sweep. |
| Multicall3 preview & governance bundles | **Implemented** | Deterministic `planHash`, simulation, and audit tables. |
| Gasless meta-transaction relayer | **Implemented** | `RelayerService.paused` is currently an in-memory static flag; multi-instance deployments should back this flag in PostgreSQL/Redis. |
| Heuristic 60 Hz validation | **Implemented (defaults)** | `getValidationConfig` returns hardcoded defaults (`maxTickGap: 10`, `maxActionRate: 10`, `riskThreshold: 0.7`); DB-backed per-game/version config loading is marked `TODO`. |
| Developer platform v1 & `snake-replay` (`1.0.0`/`1.1.0`) | **Implemented** | Registration gated by `SUBMISSION_REGISTER_ENABLED` (default `false`). |
| Developer platform v2 (version updates) | **Implemented (gated)** | Gated by `SUBMISSION_VERSION_UPDATES_ENABLED` (default `false`). |
| Universal WASM ABI v1 verifier loader | **Implemented (gated)** | Gated by `WASM_VERIFIER_LOADER_ENABLED` (default `false`). Fuel is enforced as a derived wall-clock deadline (`min(timeoutMs, fuel / 50_000)`), not VM instruction metering. |
| Redis leaderboard same-score dedup | **Known minor delta** | `leaderboard.ts` dedup check orders same-score ties `DESC` for a wallet; PostgreSQL materialized views and `payout-service` strictly enforce normative `ASC` ordering. |

### 12.3 Roadmap & Future Enhancements

1. **Production rollout of v2 Developer Platform:** Complete ABI v1 loader proof, enable `WASM_VERIFIER_LOADER_ENABLED`, and turn on `SUBMISSION_VERSION_UPDATES_ENABLED` once `GameHost` consumes pinned play payloads end-to-end.
2. **True instruction-level WASM fuel metering:** Replace the wall-clock-derived fuel budget with deterministic VM instruction counting.
3. **Database-backed per-game heuristic configs & relayer pause state:** Remove the remaining hardcoded `getValidationConfig` defaults and promote `RelayerService.paused` to shared storage for horizontal scaling.
4. **Non-normative protocol extensions (`§17`):**
   - Standalone deterministic simulators for players and auditors
   - Community/operator dispute resolution tooling
   - ML-assisted anomaly detection layered atop deterministic validation
   - Real-time WebSocket leaderboard streaming

---

*This whitepaper reflects the canonical `v3.2.x` specification and the source code of `arcade_protocol_backend` as of December 2026. For normative RFC rules, see `CLAUDE.md` and `design_docs/RFC_DOCS.md`; for contract-level details, see `integration_guides/Contract_Flow_Summary_Doc.md` and `integration_guides/CONTRACT_REFERENCE.md`.*
