# 5. Score Validation, Anti-Cheat & Deterministic Replay

Score validation runs asynchronously inside `validation-service` (never synchronously inside `api-gateway` request handlers). The backend supports three distinct validation paths depending on game type:

## 5.1 Heuristic 60 Hz Validation (Legacy Games)

For non-registry games (`registry_version IS NULL`), `validation.ts` models gameplay at a **fixed 60 Hz tick rate** and validates:

- **Tick monotonicity:** Every tick index must strictly increase (`ticks[i].tick > ticks[i-1].tick`).
- **Max tick gap:** Gaps between consecutive recorded ticks must not exceed `maxTickGap` (default `10`).
- **Action rate limits:** Total actions divided by session duration must not exceed `maxActionRate` (default `10.0` actions/sec).
- **Duration plausibility & weighted risk score:** Computes `risk_score ∈ [0, 1]` using configurable weights (default: `tickGap: 0.3`, `actionRate: 0.2`, `duration: 0.2`, `statistical: 0.3`). Submissions with `risk_score > riskThreshold` (default `0.7`) are rejected with `RISK_THRESHOLD`.

## 5.2 Server-Side RNG Verification

For RNG-driven games (such as Game 1), a dedicated BullMQ `rng-worker` generates and stores a random `uint256` (`rng_status`: `PENDING → READY | FAILED`, bounded by `RNG_RANGE_MAX`, default `1_000_000`). Before submitting on-chain, `submission-worker` strictly verifies `rngStatus === 'READY'` and `submittedScore === rngValue`; any mismatch or missing RNG transitions the submission to `failed_terminal`.

## 5.3 Authoritative Deterministic Replay (Registry Games)

For developer-submitted games, **deterministic replay is the sole score authority** (`RFC R4.10–R4.13`, `replay-validation.ts`). The client records a compact input tape (embedded in `inputRecords.metadata.replayTape`) using a server-derived per-session seed:

```text
seed = HMAC-SHA256(SESSION_SEED_SECRET, "arcade-2d-v1:" + chainId + ":" + actionId)
```

Because the seed is derived from a server secret, players cannot cherry-pick favorable RNG layouts, yet the seed is deterministic for any `(chainId, actionId)`. When a session ends, `validation-service` loads the **pinned immutable snapshot** from `game_registry_history` matching the session's `registry_version` and replays the tape against the exact rules and verifier pinned at creation. Operational errors (e.g., missing secret, missing snapshot, unavailable verifier) throw and retry the job rather than falsely rejecting the player. If the replayed score does not match the client's claimed `BigInt(score)` **exactly**, the run is rejected with `REPLAY_FAILED` (`SCORE_MISMATCH`).

### Built-In Verifiers
In-process verifier families live in `packages/shared/src/verifiers/families/`. The flagship built-in verifier is `snake-replay` (`1.0.0` and `1.1.0`), which uses **integer-only math** and a seeded **Mulberry32 PRNG** so identical `(seed, inputs, rules)` always produce the exact same score across platforms.

### Universal Custom WASM Verifiers (ABI v1)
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

## 5.4 Rejections, Sentinel Scores & Input Archival

When validation fails—or when `session-service` auto-closes an expired session—the backend **must** submit a **sentinel score of `0`** (`is_sentinel = true`):

- Permanently closes `actionId` on-chain so the session cannot be replayed.
- Is strictly idempotent (`UNIQUE (session_id)` and on-chain idempotency).
- **Never** appears in leaderboards and is **never** eligible for rewards.

Standard rejection codes are `TICK_GAP`, `ACTION_RATE`, `RISK_THRESHOLD`, `TIMEOUT`, `OWNERSHIP_MISMATCH`, and `REPLAY_FAILED`. On rejection, the client receives structured diagnostics (`observedValues` and `reason`) without exposing sensitive internal thresholds; on success, only a minimal response is returned (`R5.7–R5.9`).

Paid-run input records are compressed and archived to object storage under `{chain_id}/{game_id}/{records_hash}.zstd` (falling back to the submissions R2/S3 bucket if no dedicated bucket is configured), ensuring indefinite, immutable, content-addressable auditability (`R11.3–R11.4`).
