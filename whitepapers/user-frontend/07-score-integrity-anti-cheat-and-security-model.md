# 7. Score Integrity, Anti-Cheat & Security Model

## 7.1 Smart Contract Safeguards

- **Reentrancy Protection:** Value-moving functions are guarded by `ReentrancyGuard` (`nonReentrant`).
- **Checks-Effects-Interactions (CEI):** State flags (such as `weeklyPayoutsExecuted[week][gameId] = true`) and pool deductions occur before external `safeTransfer` calls.
- **Idempotency:** Payouts, daily rollovers (`dailyRolloverExecuted`), and daily badge mints (`badgesMintedForDay`) can execute at most once per period.
- **Payout Validation:** Rejects mismatched array lengths, duplicate winners, zero addresses, zero amounts, >10 weekly winners, insufficient `minWeeklyActivity`, and totals exceeding the allocated pool.
- **Strict Nonce & Expiry Checks:** Meta-transactions validate both relayer approval expiry and exact `playerNonces[player]`.

## 7.2 Off-Chain Validation & Replay Verification

- **No Client-Trusted Scores:** Even when a game submits a `claimedScore`, the backend validation worker is the sole authority for what gets submitted on-chain.
- **Telemetry & Risk Scoring (Standard/Unity Games):** Checks 60 Hz tick continuity (`TICK_GAP`), action-rate bounds (`ACTION_RATE`), duration anomalies, and statistical risk. Validated input records are zstd-compressed and archived immutably in object storage. Rejected runs receive a sentinel submission.
- **Deterministic Replay (`arcade-2d-v1`):** For registry games, the backend issues a session-specific `seed` and re-simulates the player's `tape` under the game's verifier (e.g., builtin `snake-replay@1.0.0` / `1.1.0`, or sandboxed WASM in v2). Any mismatch between `claimedScore` and the replayed score rejects the session.
- **Server-Side RNG (Game 1):** Random numbers are generated exclusively on the backend (`crypto`) and persisted before score submission.

## 7.3 Session Pinning & Immutable Hosting

When a developer updates a live game, in-flight runs must never mix v1 game code with v2 verifier rules. On session start, the backend pins `sessions.registry_version` to a snapshot in `game_registry_history`. `GET /v1/sessions/:id/replay-seed` returns the full pinned snapshot (`registryVersion`, `playUrl`, `buildVersion`, `maxSessionSeconds`, `verifierId`, `verifierVersion`, `rules`). `GameHostPlayArea` always loads and validates the iframe origin against this pinned `playUrl`—even if the catalog listing has already advanced to a newer version. Published build prefixes (`games/{chainId}/{gameId}/{buildVersion}/`) are immutable.

## 7.4 Frontend & Iframe Isolation

- All registry games load from the Arcade play CDN (`*.arcadeprotocol.app`), separate from the main app origin (`prizecadia.xyz`), and never from developer-hosted domains.
- `GameHostPlayArea` verifies `event.origin` on every `postMessage` and checks `protocol === "arcade-2d-v1"`.
- The player browser never executes verifier WASM modules; verifier binaries stay in private storage.

## 7.5 Trust Assumptions, Governance & Risk Disclosures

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
