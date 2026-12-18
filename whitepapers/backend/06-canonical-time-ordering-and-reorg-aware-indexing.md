# 6. Canonical Time, Ordering & Reorg-Aware Indexing

## 6.1 Canonical Ordering & Tie-Breaking

`completed_at` is derived **exclusively** from the on-chain `ScoreSubmitted` (or `ScoreSubmittedMeta`) event—never from the API receipt timestamp (`R2.1`). For equal scores, the canonical ordering tuple is:

1. `block_timestamp` — **ascending** (earlier wins)
2. `transactionIndex` — **ascending** (earlier wins)
3. `logIndex` — **ascending** (earlier wins)

Ranks are strictly sequential with **no shared ranks** (`R2.6–R2.7`). Every finalized submission persists `block_number`, `block_timestamp`, `tx_index`, `log_index`, and `tx_hash`.

## 6.2 Contract-Aligned Periods

To match Solidity integer division in `ArcadeCore` (`packages/shared/src/utils/period-utils.ts`):

- **Contract Day:** `Math.floor(timestamp / 86400)` — `00:00:00 UTC` to `23:59:59 UTC`.
- **Contract Week:** `Math.floor(timestamp / 604800)` — **Thursday `00:00:00 UTC` to Wednesday `23:59:59 UTC`** (aligned to Unix epoch).

## 6.3 Submission State Machine & Recovery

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

## 6.4 Reorg-Aware Indexer

`indexer-service` guarantees exact convergence between on-chain logs and PostgreSQL:

- **Single-writer safety:** Before advancing a chain's cursor, the indexer acquires a PostgreSQL session advisory lock (`pg_try_advisory_lock(0x412cade0, chainId)`), preventing duplicate processing or skipped blocks during rolling deploys.
- **Dual ingestion:** Supports adaptive RPC `eth_getLogs` polling (`logRangeSize: 200`, `nearTipRangeSize: 50`, `catchupThreshold: 500`) alongside an optional authenticated HTTP webhook server (`webhook-server.ts`) for managed indexers (**Alchemy Custom Webhooks, Goldsky, Envio**, or raw log push).
- **Block tag policy (`block-tag.ts`):** Mainnets crawl up to `finalized` by default (per spec §9). Local Anvil (`31337`) and testnets where `safe`/`finalized` can stall (Base Sepolia `84532`, Ethereum Sepolia `11155111`, Arbitrum Sepolia `421614`, OP Sepolia `11155420`) default to `latest` for responsive UI updates, relying on reorg rewind for correctness. Overridable via `INDEXER_BLOCK_TAG[_<chainId>]`.
- **Indexed events:** Tracks 35+ `ArcadeCore` events (credits, game starts, scores, payouts, rollover, milestones, badges, yield, upgrades, roles, pool allocations, event/game management, config changes, and gasless meta-transactions) plus `ArcadeBadges` events (`BadgeMinted`, `BadgeUpgraded`, `UpgradeConfigSet`).
- **Reorg detection & Incident Mode:** The indexer stores `(block_number, block_hash)` in `block_tracking`. A parent/hash mismatch triggers a rewind to the common ancestor capped at `maxReorgDepth` (`R7.1–R7.4`). If a reorg exceeds `maxReorgDepth`, the backend enters **Incident Mode** (`incident_mode` table), pausing submissions and payouts until manual admin resolution (`R7.5–R7.7`). After any rewind and replay, Redis leaderboards are rebuilt from PostgreSQL (`R7.8–R7.9`).

## 6.5 Leaderboards

`leaderboard-service` stores cached projections in Redis keyed by:

```text
leaderboard:{chainId}:{gameId}:{period}:{periodIdentifier}[:mode{mode}]
```

Score-`0` and sentinel entries are excluded. Optimistic (`pending`) entries may be displayed before finalization (`R8.2`). Authoritative rankings are computed in PostgreSQL using materialized views (such as `leaderboard_weekly_mv`), which deduplicate per wallet using `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY score DESC, block_timestamp ASC, tx_index ASC, log_index ASC)`.

> **Implementation Note:** In `leaderboard-service/src/leaderboard.ts`, the Redis update guard for same-score deduplication within a single wallet currently compares canonical tuples with `DESC` (newer-wins), whereas PostgreSQL materialized views (`020_create_materialized_views.sql`) and `payout-service` strictly enforce the normative `ASC` (earlier-wins) ordering. Because Redis is non-authoritative and payouts read exclusively from PostgreSQL, financial ranking strictly obeys spec §4.2.
