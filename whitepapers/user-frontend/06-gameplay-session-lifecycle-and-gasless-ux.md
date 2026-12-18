# 6. Gameplay Session Lifecycle & Gasless UX

## 6.1 Gasless Meta-Transactions (Relayer Model)

To avoid wallet confirmation prompts on every run, `ArcadeCore` stores a per-player session approval in `relayerApprovals[player] = { relayer, expiry, approved }` and a unified monotonic nonce in `playerNonces[player]`:

1. **One-Time Session Approval:** Before their first gasless run, the player executes a single on-chain transaction `approveRelayerForSession(relayer, duration)` (frontend default: **24 hours**; contract design max: **7 days**). Players can call `revokeRelayer()` at any time.
2. **Gasless Start:** Clicking *Start Game* calls `POST /v1/transactions/start-game` (with exponential-backoff retries if the backend RPC lags briefly behind the approval receipt). The relayer calls `startGameMeta(player, gameId, mode, nonce)` on `ArcadeCore`, burns the player's credits, emits `GameStartedMeta`, and auto-creates the backend session.
3. **Gasless Score Submission:** After gameplay/validation, the backend's `SCORE_SUBMITTER_ROLE` submits `submitScoreMeta(player, actionId, score, nonce)`.
4. **Automatic Fallback:** If `NEXT_PUBLIC_ENABLE_GASLESS` is disabled or the player rejects the relayer approval prompt, the frontend falls back seamlessly to a direct user-paid `startGame(gameId, mode)` transaction followed by an EIP-712 `CreateSession` call.

## 6.2 End-to-End Gasless Registry-Game Sequence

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

## 6.3 EIP-712 Typed-Data Authentication

Authenticated API mutations use EIP-712 signatures under the domain `{ name: "Arcade Protocol - Game Session", version: "1", chainId, verifyingContract: ARCADE_CORE_ADDRESS }`, with globally unique UUID v4 nonces and **5-minute (300s)** expiry windows:

- **`CreateSession`:** `(actionId, walletAddress, gameId, clientVersion, issuedAt, expiresAt, nonce)`
- **`EndSession`:** `(actionId, walletAddress, score, inputRecordsHash, issuedAt, expiresAt, nonce)` — where `inputRecordsHash = keccak256(utf8(JSON.stringify(inputRecords)))`
- **`BadgeUpgrade`:** `(fromBadgeId, toBadgeId, amount, chainId, walletAddress, issuedAt, expiresAt, nonce)`
- **`EventMilestoneClaim`:** `(eventId, milestoneId, chainId, walletAddress, issuedAt, expiresAt, nonce)`

## 6.4 Abandonment, Forfeits & Resilience

- **Single Active Session:** The backend enforces at most one active session per wallet per chain (`idx_sessions_unique_active_per_wallet`). For Game 1, starting a new run only forfeits prior sessions that have **not** yet produced an RNG result or submitted a score, so completed runs are never accidentally excluded from leaderboards.
- **Refresh / Leave Behavior:** When active sessions exist, `ForfeitHandler` displays a browser confirmation prompt on unload/refresh (configurable via `NEXT_PUBLIC_ENABLE_FORFEIT_WARNING`). Abandonment is detected server-side; the auto-closure worker closes expired sessions every 30 seconds with a sentinel score of `0`.
- **Event & Session Recovery:** On direct starts, the frontend combines live `GameStarted` event watching with a 5-second fallback against indexed backend events and direct receipt log decoding (`GameStarted` / `GameStartedMeta`). If a gasless start encounters a closed/duplicate `actionId`, the client recovers the session or Game 1 RNG result via backend fallback lookups.

## 6.5 Gas Sponsorship Economics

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
