# 1. Executive Summary

## 1.1 The Problem

Competitive casual gaming and early blockchain gaming each face structural bottlenecks:

- **Opaque Web2 Arcades:** Players cannot independently audit prize pool funding, developer revenue splits, or payout distribution. Prize pools and payout records live solely inside private databases.
- **Volatile Tokenomics in Web3 Games:** Many blockchain games tie entry fees and rewards to speculative native tokens, exposing players and developers to price volatility, reflexive emissions, and unsustainable reward loops.
- **Transaction Friction:** Prompting a player's wallet to sign and pay gas for every single arcade run destroys the immediacy of casual, replayable games.
- **Trust & Cheating:** Running real-time physics and rendering fully on-chain is prohibitively expensive and slow, while trusting client-reported scores allows trivial memory editing and spoofing.

## 1.2 The Arcade Protocol Solution

Arcade Protocol addresses these gaps with a focused, hybrid architecture:

1. **Stablecoin-Denominated, Non-Speculative Credits:** Players buy `ARC` credits with USDC. `ARC` is an internal, non-transferable, non-refundable on-chain accounting unit—not a tradable ERC-20 token. Entry costs and payouts remain anchored to USDC.
2. **Transparent, Usage-Driven Economics:** Revenue splits on credit purchase (30% treasury / 30% developer / 40% prize reserve by default). As players burn credits to play, `ArcadeCore` automatically allocates USDC to that game's active prize pool and weekly developer pool.
3. **Productive Idle Reserves:** Unallocated prize reserves and developer pools can be routed into independent ERC-20 yield strategies (such as `AaveYieldStrategy` backed by Aave V3 `aUSDC`), with yield-aware payout automation withdrawing liquidity only when needed.
4. **Thin Client, Authoritative Verification:** The browser client never generates authoritative randomness or scores. Depending on the game type, outcomes come from a backend RNG worker, a risk-scored validation pipeline, or deterministic replay of a recorded input tape against a server-issued seed.
5. **Gasless-First L2 UX:** Built for Base, players grant a time-limited, revocable session approval (default 24 hours) to a relayer so starting runs and recording scores require no per-run gas payments—while retaining a direct on-chain fallback.
6. **Extensible Developer Platform (v1 → v2):** Third-party HTML5/2D games run inside a sandboxed iframe (`GameHost`) speaking the `arcade-2d-v1` bridge protocol, hosted on an immutable CDN. In v2, developers can ship version updates to existing `gameId`s and upload sandboxed WASM verifiers for arbitrary new genres.

## 1.3 Core Protocol Invariants

- The frontend **never** generates authoritative randomness, scores, leaderboards, or prize pools.
- Credits (`paidCredits`) are **non-transferable and non-refundable**; they burn immediately at `startGame` and never refund on forfeit or error.
- Forfeited runs score `0` and are **excluded** from leaderboards, while their credit burn **still counts** toward prize pools and activity weighting.
- Every on-chain write action is gated by wallet connection and target network checks.
- On-chain payouts are **idempotent** (executable at most once per `(period, gameId)`) and emit a `winnersHash` for independent verification.
- In-flight registry game sessions are **pinned** to the exact registry snapshot (`playUrl`, `rules`, `buildVersion`, verifier) that was live at session start.
