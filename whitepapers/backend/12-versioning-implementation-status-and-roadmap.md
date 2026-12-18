# 12. Versioning, Implementation Status & Roadmap

## 12.1 Specification Versioning (`R13.1–R13.4`)

- New spec versions maintain backward compatibility for in-flight sessions created under earlier versions.
- Validation always uses the `spec_version` (and `registry_version`) pinned at session creation.
- Payout snapshots always use the latest spec version; finalized payouts are **never** retroactively modified.
- Minimum supported client version is `v1.0.0`, with a 30-day deprecation notice window.

## 12.2 Current Implementation Status (Transparency Matrix)

| Subsystem | Status | Notes |
| :--- | :--- | :--- |
| Core v3.2.x microservices & 28 DB migrations | **Implemented** | All 11 packages + `infra/play-worker` present and wired. |
| Canonical ordering, reorg indexer & webhooks | **Implemented** | Single-writer advisory lock; mainnet `finalized` / testnet `latest`. |
| Payout automation (daily, weekly, batch, yield, dev) | **Implemented** | Includes empty-vault routing bypass, `minWeeklyActivity` gate, and daily yield sweep. |
| Multicall3 preview & governance bundles | **Implemented** | Deterministic `planHash`, simulation, and audit tables. |
| Gasless meta-transaction relayer | **Implemented** | `RelayerService.paused` is currently an in-memory static flag; multi-instance deployments should back this flag in PostgreSQL/Redis. |
| Heuristic 60 Hz validation | **Implemented (defaults)** | `getValidationConfig` returns hardcoded defaults (`maxTickGap: 10`, `maxActionRate: 10`, `riskThreshold: 0.7`); DB-backed per-game/version config loading is marked `TODO`. |
| Developer platform v1 & `snake-replay` (`1.0.0`/`1.1.0`) | **Implemented** | Registration gated by `SUBMISSION_REGISTER_ENABLED` (default `false`). |
| Developer platform v2 (version updates) | **Implemented (gated)** | Gated by `SUBMISSION_VERSION_UPDATES_ENABLED` (default `false`). |
| Universal WASM ABI v1 verifier loader | **Implemented (gated)** | Gated by `WASM_VERIFIER_LOADER_ENABLED` (default `false`). Fuel is enforced as a derived wall-clock deadline (`min(timeoutMs, fuel / 50_000)`), not VM instruction metering. |
| Redis leaderboard same-score dedup | **Known minor delta** | `leaderboard.ts` dedup check orders same-score ties `DESC` for a wallet; PostgreSQL materialized views and `payout-service` strictly enforce normative `ASC` ordering. |

## 12.3 Roadmap & Future Enhancements

1. **Production rollout of v2 Developer Platform:** Complete ABI v1 loader proof, enable `WASM_VERIFIER_LOADER_ENABLED`, and turn on `SUBMISSION_VERSION_UPDATES_ENABLED` once `GameHost` consumes pinned play payloads end-to-end.
2. **True instruction-level WASM fuel metering:** Replace the wall-clock-derived fuel budget with deterministic VM instruction counting.
3. **Database-backed per-game heuristic configs & relayer pause state:** Remove the remaining hardcoded `getValidationConfig` defaults and promote `RelayerService.paused` to shared storage for horizontal scaling.
4. **Non-normative protocol extensions (`§17`):**
   - Standalone deterministic simulators for players and auditors
   - Community/operator dispute resolution tooling
   - ML-assisted anomaly detection layered atop deterministic validation
   - Real-time WebSocket leaderboard streaming

---

*This whitepaper reflects the canonical `v3.2.x` specification and the source code of `arcade_protocol_backend` as of December 2026. For normative RFC rules, see `CLAUDE.md` and `design_docs/RFC_DOCS.md`; for contract-level details, see `integration_guides/Contract_Flow_Summary_Doc.md` and `integration_guides/CONTRACT_REFERENCE.md`.*
