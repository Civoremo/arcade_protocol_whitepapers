# 15. Appendix

## 15.1 Default Protocol Parameters

| Parameter | Storage / Constant | Default Value | Configurable? |
| :--- | :--- | :--- | :---: |
| `TREASURY_SHARE_BPS` | `treasuryShareBPS` | `3000` (30%) | Yes (`sum == 10000`) |
| `DEVELOPER_SHARE_BPS` | `developerShareBPS` | `3000` (30%) | Yes (`sum == 10000`) |
| `PRIZE_SHARE_BPS` | `prizeShareBPS` | `4000` (40%) | Yes (`sum == 10000`) |
| `creditsPerUSDC` | `creditsPerUSDC` | `10` (deploy default) | Yes (`> 0`) |
| `creditSymbol` | `creditSymbol` | `"ARC"` (deploy default) | At init |
| `creditDecimals` | `creditDecimals` | `0` (deploy default) | At init |
| `minWeeklyActivity` | `minWeeklyActivity` | `10` paid credits | Yes |
| `weeklyPayoutShares` | `uint256[10]` | `[3000, 2000, 1500, 1000, 800, 600, 400, 300, 200, 200]` | Yes (`sum <= 10000`) |
| `dailyPayoutShares` | `uint256[5]` | `[4000, 3000, 2000, 700, 300]` (deploy default) | Yes (`sum <= 10000`) |
| Daily Points (1st–5th) | `dailyPoints1st..5th` | `10, 7, 5, 3, 1` | Yes |
| `BPS_DENOMINATOR` | Constant | `10000` | No |
| `MAX_SINGLE_WITHDRAWAL` | Constant | `1,000,000 * 1e6` (1M USDC) | No |
| Max Relayer Approval | `approveRelayerForSession` | `7 days` (`604,800` s) | No |
| Max Badge Burn Ratio | `setUpgradeConfig` | `1000` | No |
| Max Batch Size | `ArcadePayoutAutomation` / `ArcadeAllocationManager` | `100` games | No |

## 15.2 Original Design Doc (`CLAUDE.md`) vs. Current Implementation

| Topic | Original Design Doc (`CLAUDE.md`) | Current On-Chain Code (`src/`) |
| :--- | :--- | :--- |
| **Referrals & `bonusCredits`** | Active one-time bonus credits; `NORMAL` burns bonus first. | Removed from `ArcadeCore` for EIP-170 size; storage & `setReferralReward` stub preserved. Paid credits only. |
| **Developer Pool Yield** | Liquid only (only prize share yields). | Dual independent yield strategies: both `prizeYieldStrategy` and `developerYieldStrategy`. |
| **Yield Interest Split** | 30/30/40 split of earned interest. | Withdrawn yield remains in its originating pool (`prizeReserve` or `developerPool`). |
| **Yield Deposit Cadence** | Once per day. | No per-day deposit cap; **withdrawals** are rate-limited to once per UTC day per pool. |
| **Developer Pool Allocation** | Weekly proportional distribution. | Automatically allocated per play to `weeklyDeveloperPools[week][gameId]` (`NORMAL`/`DAILY`), paid weekly. |
| **Event Pool Funding** | Admin-seeded USDC. | Admin-seeded `poolAmount` **plus** `eventPrizePools[eventId]` auto-allocated from `EVENT` plays. |
| **Event Weekly Weighting** | No weekly weighting. | `weeklyPaidCreditsUsed` increments for all modes; dev auto-allocation is skipped for `EVENT`. |
| **Gasless Transactions** | Not specified in v1 doc. | Implemented via `approveRelayerForSession`, `revokeRelayer`, `startGameMeta`, `submitScoreMeta`. |
| **Payout Token** | Fixed USDC. | Configurable ERC-20 `payoutToken` (6-decimal USDC required by dev payout dust buffer). |
| **Badge Transferability** | Cosmetic/reputation (described as non-transferable in `README.md`). | Standard transferable ERC-1155 (no `_update` hook blocking transfers). |
| **Score Submission Gate** | One submission per `actionId`. | Enforced off-chain by `SCORE_SUBMITTER_ROLE`; on-chain enforces time windows and monotonic high-score updates. |
