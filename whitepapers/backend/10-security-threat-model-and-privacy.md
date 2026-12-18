# 10. Security, Threat Model & Privacy

## 10.1 Role-Based Access Control & Emergency Controls

Admin users authenticate via EIP-712 `AdminLogin` signatures exchanged for JWTs (`ADMIN_JWT_SECRET`) and are authorized against four hierarchical/scoped roles in `admin_users`:

- **`Viewer`:** Read-only access to dashboards and state.
- **`Operator`:** Day-to-day operations, payout retries, relayer controls, rollovers.
- **`Auditor`:** Full access to rejection diagnostics and archived input record retrieval (logged with requester and reason).
- **`Governance`:** Financial authority, snapshot overrides (2-of-N approvals), game registration/approval, bulk exports, and emergency shutdowns.

**Emergency Shutdown (`R12.1–R12.4`):** Supports configurable scopes (`EMERGENCY_SCOPES`). Activation and deactivation require governance approval. Affected clients receive only a generic `SERVICE_UNAVAILABLE` error to prevent leaking operational details during an active incident, while full context is logged internally.

## 10.2 Privacy & Identity Handling

- Wallet addresses in API responses and analytics are **hashed by default** (`R11.7`).
- Full wallet address reveal requires an explicit admin action, and **every reveal is logged** in `admin_actions` (`R11.8`).
- Supports GDPR compliance through wallet hashing and right-to-deletion for non-financial records, while retaining immutable financial records and audit trails per regulatory requirements.

## 10.3 Adversarial Threat Matrix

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
