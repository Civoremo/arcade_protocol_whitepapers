# 7. Payout Computation, Settlement & Governance Automation

## 7.1 Immutable Snapshots & Prize Calculation

At the close of each daily or weekly period, `payout-service` creates an immutable `payout_snapshots` record anchored to an RPC `finalized` `block_number` and `spec_version` (`3.2.x`). No submission mined after `block_number` affects that payout (`R9.1–R9.3`).

- **Deduplication & cutoff:** Each wallet is counted **once** (its best finalized, non-sentinel score). The top **5** wallets qualify for daily payouts; the top **10** qualify for weekly payouts.
- **Share & rounding rules (`prize-calculation.ts`):** Payout share sets are rejected if they exceed `10,000 BPS` (100%). Individual USDC awards (6 decimals) are rounded **down** to 2 decimal places (`(amount / 10000n) * 10000n`, eliminating fractional cents) so rounding can never overdraw the pool.
- **Activity gate:** Weekly payouts verify `weeklyPaidCreditsUsed(week, gameId) >= minWeeklyActivity()` before executing.

## 7.2 Yield-Aware Routing & Batch Execution

`payout-route.ts` dynamically selects the optimal on-chain execution path for each payout:

- **Yield strategy configured & funded (`prizeYieldDeposited > 0`):** Routes through `ArcadePayoutAutomation` (`*WithYield`), withdrawing required USDC from the yield vault before paying winners.
- **No strategy, or strategy set with an empty vault:** Routes directly to `ArcadeCore.execute*Payouts` from the allocated pool, avoiding unnecessary `AlreadyDepositedToday` reverts triggered by `ArcadePayoutAutomation`'s trailing re-deposit step.
- **Batching (`batch-payout.ts`):** When 2–100 eligible games share a period and the batch route is usable, `payout-service` bundles them into a single `ArcadePayoutAutomation` transaction (default gas limit `5,000,000`).

## 7.3 Developer Payouts & Failure Recovery

- **Automatic weekly developer payouts (`developer-payout.ts`):** Scans finished weeks with unpaid developer pools on-chain and calls `ArcadePayoutAutomation.executeWeeklyDeveloperPayouts[WithYield]` in batches of up to `25` games per transaction (`DEVELOPER_PAYOUTS_ENABLED=true`).
- **Atomicity:** Partial payouts **must not** occur—either all recipients receive their full amount, or the transaction reverts and the period is locked (`§11.6.5`).
- **Retry policy (`§11.6.2`):** Transient failures retry up to **3 times** with exponential backoff (**1 min, 5 min, 15 min**) within a **24-hour** window from snapshot creation. After exhaustion or on permanent failures (insufficient balance, invalid recipients, contract revert), the execution row transitions to `locked` for operator/governance intervention.
- **Executor serialization:** Player payouts, developer payouts, and daily yield sweeps share `withExecutorLock` to prevent nonce collisions on the executor wallet.

## 7.4 Multicall3 Governance Bundles & Snapshot Overrides

For governance-driven payout execution (e.g., via a Safe multisig), `admin-service` (`GET/POST /admin/payouts/preview`) delegates to `multicall-service` to construct a verifiable `ExecutionBundle`:

- **Deterministic hashing:** Computes `planHash = keccak256(abi.encode(period, periodIdentifier, gameId, winners, amounts, chainId, blockNumber))` and `calldataHash = keccak256(calldata)` for replay protection.
- **Bounded freshness:** Previews expire after `previewExpiryBlocks` (default `10` blocks) and include a pre-flight `simulation` result (`ok`, `gasEstimate`, `revertReason`) plus human-readable decoded `CallInfo` labels.
- **Audit tables:** Every intent, plan, and execution is stored in `audit_intents`, `execution_plans`, and `plan_executions` (migration `003`).
- **Snapshot overrides (`R9.15–R9.19`):** Overriding an immutable snapshot requires **two independent `Admin.Governance` approvals**, enforces configurable cooldowns, supports a two-person emergency bypass, and writes a permanent audit row to `snapshot_overrides` (migration `010`).
