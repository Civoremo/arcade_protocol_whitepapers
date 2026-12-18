# 1. Executive Summary & Core Principles

Fully on-chain games suffer from high latency, per-move gas costs, and limited expressiveness. Conversely, purely off-chain gaming platforms rely on opaque databases, discretionary dispute resolution, and unverifiable payout distributions. Arcade Protocol separates **real-time execution** from **verifiable settlement**:

- **Off-chain execution, on-chain truth:** Every game run is anchored to an on-chain `actionId` created when a player burns credits. On-chain state is the final source of truth for scores, pools, and payouts.
- **Deterministic accountability:** Rankings, tie-breaks, and payouts are reproducible purely from finalized blockchain logs and immutable, content-addressable input records.
- **Frictionless play:** Optional meta-transactions via a backend relayer let players play gaslessly for 24-hour sessions after a single on-chain approval, without bypassing validation or on-chain nonce security.
- **Permissioned-quality, open-ecosystem publishing:** Independent developers can submit games and custom WASM replay verifiers through a fee-gated, reviewable pipeline with version pinning and strict browser sandboxing.

## Normative Principles (`RFC R1.1–R13.4`)

All backend services conform to seven foundational invariants defined in the v3.2.x normative specification (`CLAUDE.md` / `design_docs/RFC_DOCS.md`):

1. **On-chain finality (`R1.1`):** On-chain state is the sole authoritative source for scores and payouts.
2. **Idempotency & retry safety:** Every submission, rollover, yield sweep, and payout execution can be safely retried without duplicate side effects.
3. **Deterministic auditability (`R1.4–R1.5`):** All rankings and prize distributions are deterministic and reconstructible from immutable records.
4. **Chain-derived tie-breaking (`R2.4`):** Ties are broken exclusively by on-chain ordering metadata—never server wall clocks or API arrival times.
5. **Reorg convergence:** Off-chain state (PostgreSQL) must automatically converge to finalized chain state; Redis is strictly a rebuildable cache.
6. **Conservative, non-retroactive validation (`R4.9`):** Validation rules, risk thresholds, and game registry versions are pinned at session creation and never retroactively applied.
7. **Governance-grade financial controls (`R11.6`):** Payout execution uses multisig-controlled executors, and snapshot overrides require dual independent governance approval.
