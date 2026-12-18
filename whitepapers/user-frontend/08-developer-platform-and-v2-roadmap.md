# 8. Developer Platform & v2 Roadmap

The **v2 Developer Platform** (`design_docs/V2_DEVELOPER_PLATFORM_PLAN.md`) is an additive upgrade enabling third-party developers to iterate on live titles and launch entirely new genres without waiting for Arcade engineers to deploy new in-process verifier families.

## 8.1 v1 vs. v2 Capabilities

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

## 8.2 Game Version Updates & Rollbacks

- **Same On-Chain `gameId`:** A new submission of kind `version_update` reuses the game's existing `gameId` (no second `addGame` call). Only the developer wallet matching the live registry / on-chain `developerWallet` may publish updates.
- **Default Fee Schedule:**
  - **Version-update listing fee:** `0 USDC` (initial listing fee already paid).
  - **Verifier fee:** `0 USDC` if reusing the currently published `verifierId@version` (build/metadata/rules-only changes); **`10 USDC`** if changing `verifierId` / `verifierVersion` or publishing a new WASM artifact.
- **Immutability & Rollback:** Builds promote to write-once prefixes `games/{chainId}/{gameId}/{buildVersion}/`. Each publish increments `game_registry.version` and appends a snapshot to `game_registry_history`. Governance can roll back by republishing a prior snapshot as version `current + 1` without deleting old CDN prefixes.

## 8.3 Sandboxed WASM Verifier Runtime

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

## 8.4 Phased Rollout & Feature Flags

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
