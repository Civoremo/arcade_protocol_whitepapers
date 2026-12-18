# 4. Session Lifecycle, Authentication & Gasless UX

## 4.1 EIP-712 Authentication & Nonces

All player session mutations and wallet-based logins use **EIP-712 typed structured data** (`packages/shared/src/auth/eip712.ts`) bound to `(name, version: "1", chainId, verifyingContract: ArcadeCore)`:

| Domain | Message Type | Signed Fields |
| :--- | :--- | :--- |
| `Arcade Protocol - Game Session` | `CreateSession` | `actionId`, `walletAddress`, `gameId`, `clientVersion`, `issuedAt`, `expiresAt`, `nonce` |
| `Arcade Protocol - Game Session` | `EndSession` | `actionId`, `walletAddress`, `score`, `inputRecordsHash`, `issuedAt`, `expiresAt`, `nonce` |
| `Arcade Protocol - Admin Login` | `AdminLogin` | `walletAddress`, `issuedAt`, `expiresAt`, `nonce` |

Nonces are tracked globally in PostgreSQL (`nonces` table with `UNIQUE (wallet_address, chain_id, nonce)`). Per spec `R3.11–R3.12`, expired signatures on session actions increase the risk score rather than auto-rejecting outright, allowing graceful handling of transient clock/network jitter.

## 4.2 Session Guarantees & Pinning

Every session row obeys strict invariants enforced at both the API and database levels:

- **One session per `actionId` (`R3.7`):** `action_id NUMERIC(78, 0) UNIQUE`.
- **One active session per wallet per chain (`R3.8`):** Partial unique index `idx_sessions_unique_active_per_wallet ON sessions(wallet_address, chain_id) WHERE status = 'active'`.
- **Ownership verification (`R3.5–R3.6`):** Wallet must match `actions(actionId).player` on-chain at both creation and submission.
- **Immutable version pinning:** At creation, a session records `spec_version` and (via migration `024`) pins `registry_version` and `max_session_duration`. Subsequent rule or game updates cannot alter an in-flight run.

## 4.3 Liveness, Heartbeats & Auto-Closure

A session remains `active` until `/v1/sessions/end` is called or `session-service` closes it (`auto-close.ts`). Two independent timers govern auto-closure:

1. **Idle Timeout:** If `COALESCE(last_seen_at, created_at)` exceeds `SESSION_IDLE_TIMEOUT_SECONDS` (default `180s`) without a client heartbeat, the session closes with reason `idle`.
2. **Hard Safety Cap (`maxSessionDuration`):** If `created_at + max_session_duration` (default `3600s`, configurable per game) is exceeded, the session closes with reason `safety_cap`.

Before marking a session `AUTO_CLOSED`, `session-service` atomically inserts a sentinel submission (`score = '0'`, `is_sentinel = true`, `ON CONFLICT (session_id) DO NOTHING`) and enqueues it on the chain's submission worker. Additionally, a **stale-action cleanup query** (`stale-actions.ts`) scans for indexed `GameStarted` / `GameStartedMeta` events older than 10 minutes that have a session row but no submission or on-chain `ScoreSubmitted*` event, ensuring orphaned actions are cleanly closed.

## 4.4 Gasless Meta-Transactions

To eliminate wallet popups during rapid arcade play, Arcade Protocol implements a **24-hour delegated relayer model** (`RelayerService`, `Gasless_design_documentation/`):

1. **One-time approval:** The player approves the backend relayer address on `ArcadeCore` (indexed via `RelayerApproved` / `RelayerRevoked`).
2. **Gasless `startGame`:** `POST /v1/transactions/start-game` passes `verifyWalletOwnership`, per-wallet-per-hour rate limits, on-chain approval checks, and gas-price ceiling checks. `RelayerService` fetches the player's nonce **directly from chain** (`playerNonces(player)`—never cached, preventing race conditions), submits `startGameMeta`, extracts `actionId` from the receipt, and creates the session with `is_gasless = true`.
3. **Gasless `endSession`:** `conditionalEip712Auth` verifies active on-chain relayer approval so approved players can submit without signing an additional EIP-712 payload. The submission enters the exact same validation pipeline; `submission-worker` inspects `is_gasless` and dispatches `submitScoreMeta` instead of the executor's direct `submitScore`.

All gasless transactions are audited in `relayer_transactions` and `relayer_approvals`, and admins can monitor or pause the relayer via `/v1/admin/relayer/*`.
