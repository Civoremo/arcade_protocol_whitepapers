# 12. Security Model, Trust Assumptions & Known Limitations

## 12.1 Implemented Protections

- **Reentrancy protection:** `ReentrancyGuard` on credit purchases, game starts, yield withdrawals, payout execution, pool allocations/seeding, event claims, and `rescueERC20`.
- **Safe token handling:** `SafeERC20` for all transfers and `forceApprove` for yield deposits.
- **Once-only execution:** Boolean guards on `(week, gameId)` payouts, `(day, gameId)` payouts, `(week, gameId)` dev payouts, `(eventId, milestone, player)` claims, `dailyRolloverExecuted[day]`, and `badgesMintedForDay[day]`.
- **Input & payout validation:** Strict `BPS` sum checks, zero-address/zero-amount checks, duplicate-winner detection, `winnersHash` event logging, and `MAX_SINGLE_WITHDRAWAL` (`1M USDC`) cap.
- **Withdrawal rate limiting:** At most one withdrawal per UTC day per yield pool via `withdrawPrizeYield` / `withdrawDeveloperYield`.

## 12.2 Testing & Internal Review

- **Automated test suite:** `237` test functions across 9 Foundry test files (`ArcadeCore.t.sol`: 100, `ArcadeAllocationManager.t.sol`: 28, `ArcadeEventManager.t.sol`: 25, `AaveYieldStrategy.t.sol`: 23, `ArcadeConfig.t.sol`: 22, `ArcadeBadges.t.sol`: 21, `ConfigPayoutWiring.t.sol`: 6, `AdminRecovery.t.sol`: 6, `AaveYieldStrategyFork.t.sol`: 6).
- **Internal security review:** Documented in `design_docs/security_audit.md` (covering prior critical/high findings such as safe yield-tracking updates via `updateYieldTracking`, gas-bounded event overlap iteration, and `AaveYieldStrategy` withdrawal slippage checks).

## 12.3 Trust Assumptions & Mainnet Hardening Considerations

For full transparency, the following trust boundaries and implementation nuances should be recognized and addressed prior to or during mainnet production:

1. **Trusted Backend Roles:** Because gameplay and leaderboard ranking happen off-chain, users trust `SCORE_SUBMITTER_ROLE` to report honest scores (and not submit duplicate scores for the same `actionId`) and `PAYOUT_EXECUTOR_ROLE` to submit accurate top-N winner lists matching the published leaderboard.
2. **Privileged `ADMIN_ROLE`:** `ADMIN_ROLE` can upgrade proxies, switch yield strategies, adjust revenue splits, and call ledger-sync helpers. For mainnet, `DEFAULT_ADMIN_ROLE` and `ADMIN_ROLE` should be held by a **hardware-backed multisig** paired with a **timelock** contract.
3. **`AaveYieldStrategy.withdraw` Access Control:** In `src/yield-strategies/AaveYieldStrategy.sol`, `withdraw(amount)` currently forwards funds directly to `msg.sender` without restricting `msg.sender` to `ArcadeCore`. **Before mainnet deployment (or holding real funds), `AaveYieldStrategy` should be restricted so only the authorized `ArcadeCore` proxy (or designated owner/vault) can withdraw.**
4. **External DeFi Risk:** Funds deployed to `AaveYieldStrategy` inherit Aave V3 smart-contract, oracle, and utilization/liquidity risks (e.g., temporary inability to withdraw if pool utilization is near 100%).
5. **EIP-170 Bytecode Headroom:** `ArcadeCore` operates close to the 24,576-byte contract size limit and relies on `FOUNDRY_PROFILE=size` (`optimizer_runs = 1`, `via_ir = true`, `bytecode_hash = "none"`, `cbor_metadata = false`) for deployment. Future features should continue to be placed in satellite contracts.
6. **Event Overlap & Lookup Bounds:** `_checkNoOverlappingEvents` scans `eventId` `0..99` (with a 10% remaining-gas break), while `EventHelpers.findActiveEvent` scans `0..1000`. Event IDs should be kept within those bounds (or indexed via an active-event mapping in a future upgrade).
7. **Event Pool Recovery:** There is no dedicated `sweepUnusedEventFunds` function; after an event concludes and claims settle, unused event funds remain in `ArcadeCore` and (if above `prizeReserve + developerPool`) can be recovered by `ADMIN_ROLE` via `rescueERC20`.
8. **No `rescueERC20` Event:** `rescueERC20` and `adminSet*` helpers omit events due to bytecode constraints; monitoring infrastructure should alert on call traces for those selectors.
9. **Permissionless Housekeeping Calls:** `rolloverDay()`, `mintBadges(day)`, `depositPrizeYield()`, and `depositDeveloperYield()` are permissionless. Note that `deposit*Yield()` sweeps the full liquid pool into the strategy (while `withdraw*Yield()` is capped at once per day), so operators should coordinate yield deposits relative to payout scheduling or use the yield-aware batch functions.
10. **Independent External Audit:** While an internal review exists, an independent third-party smart contract audit is recommended before mainnet launch with significant TVL.
