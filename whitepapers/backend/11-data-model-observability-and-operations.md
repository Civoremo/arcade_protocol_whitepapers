# 11. Data Model, Observability & Operations

## 11.1 Relational Schema Overview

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

## 11.2 Data Retention & Archival Policy

| Artifact | Hot Retention (PostgreSQL) | Long-Term Retention |
| :--- | :--- | :--- |
| Active sessions | Until completion + 30 days | — |
| Completed sessions | 90 days | Archived |
| Input records | Short-term metadata | Object storage, **indefinite** (immutable, content-addressable) |
| Submission records | 1 year | Archived |
| Payout snapshots | **Indefinite** | Financial record |
| Audit logs | 7 years | Compliance (tamper-evident) |
| Admin action logs | **Indefinite** | — |

## 11.3 Observability, Alerting & Target SLAs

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

## 11.4 Deployment & Testing

- **Local development:** `docker-compose.yml` (PostgreSQL 15 + Redis 7) and `pnpm dev`.
- **Production deployment:** Configured for **Railway** (`railway.json`, `RAILPACK` builder, `pnpm build`) with reference `Dockerfile.example` and **Kubernetes** manifests (`kubernetes/api-gateway.yaml`). CI runs via `.github/workflows/ci.yml`.
- **Operational tooling:** Over 25 CLI scripts in `scripts/` for migrations, admin bootstrapping, indexer checks, missing-score diagnosis, sentinel verification, block/payout backfills, and chain data archival (`archive-chain-data.ts`).
- **Testing posture (`§16`):** Unit tests (Jest + `ts-jest`, covering EIP-712, validation, WASM runner, replay validation, payout routing/calldata/locking, multicall ordering, status guards, submission flows), integration tests (indexer, submission lifecycle), and spec-defined E2E, load/stress, chaos, and security suites.
