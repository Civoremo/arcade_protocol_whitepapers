# 6. Competitions, Payouts & Developer Rewards

## 6.1 Weekly Competitions (Top 10)

- **Default payout shares** (`weeklyPayoutShares`, configurable by admin, sum `<= 10,000` BPS):

| Rank | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th | 10th |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Share (BPS)** | 3000 | 2000 | 1500 | 1000 | 800 | 600 | 400 | 300 | 200 | 200 |
| **Share (%)** | 30% | 20% | 15% | 10% | 8% | 6% | 4% | 3% | 2% | 2% |

- **Minimum activity gate:** `weeklyPaidCreditsUsed[week][gameId]` must be `>= minWeeklyActivity` (default `10`). Games below the threshold cannot execute weekly prize payouts; their funds remain in the protocol reserves.
- **Execution:** `executeWeeklyPayouts(week, gameId, winners, amounts)` requires `PAYOUT_EXECUTOR_ROLE` and enforces:
  1. Not already executed (`weeklyPayoutsExecuted[week][gameId] == false`).
  2. `winners.length == amounts.length` and `winners.length <= 10`.
  3. No zero addresses, no zero payout amounts, and no duplicate winners (pairwise check via `PayoutValidation`).
  4. `sum(amounts) <= weeklyPrizePools[week][gameId]`.
  5. Contract `payoutToken` balance `>= sum(amounts)`.
- **Auditability & Leftovers:** Emits `WeeklyPayoutExecuted(week, gameId, total, keccak256(abi.encode(winners, amounts)))`. If fewer than 10 winners are paid (or the total is less than the pool), the leftover amount is returned to `prizeReserve` and `weeklyPrizePools[week][gameId]` is cleared to `0`.

## 6.2 Daily Tournaments (Top 5) & Player of the Day

- **Default deployment payout shares** (`dailyPayoutShares`, configured in `Deploy.s.sol`, sum `<= 10,000` BPS):

| Rank | 1st | 2nd | 3rd | 4th | 5th |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Share (BPS)** | 4000 | 3000 | 2000 | 700 | 300 |
| **Share (%)** | 40% | 30% | 20% | 7% | 3% |
| **Daily Points** | 10 | 7 | 5 | 3 | 1 |

- **No minimum activity gate:** Daily tournaments always pay out regardless of volume.
- **Global "Player of the Day":** During `executeDailyPayouts`, each winner receives recognition points stored in `dailyPoints[day][winner]` (configurable via `setDailyPoints`). These points carry no direct USDC payout and power global daily rankings and badge awards.
- **Leftover handling:** Mirrors weekly payouts—unspent funds return to `prizeReserve` and the daily pool slot is zeroed.

## 6.3 Weekly Developer Payouts

Developer payouts are triggered via `ArcadePayoutAutomation.executeWeeklyDeveloperPayouts` (or `executeWeeklyDeveloperPayoutsWithYield`), which invokes `ArcadeCore.executeWeeklyDeveloperPayoutsInternal(week, gameIds)`:

- Rejects any game where `weeklyDevPayoutsExecuted[week][gameId]` is already `true`.
- Aggregates `weeklyDeveloperPools[week][gameId]` across games with `allocated > 0` and verifies `developerPool + developerYieldDeposited >= totalAllocated`.
- If `developerPool < totalAllocated`, automatically withdraws the shortfall from `developerYieldStrategy` plus a small rounding dust buffer:
  $$
  \text{dustBuffer} = \left\lfloor \frac{\text{withdrawAmount}}{10^6} \right\rfloor + 1
  $$
  *(Note: this path explicitly enforces `payoutToken.decimals() == 6`.)*
- Marks each paid game executed, transfers USDC directly to `games[gameId].developerWallet`, and emits `WeeklyDeveloperPayoutsExecuted`.

*(Note: On-chain, `executeWeeklyDeveloperPayoutsInternal` checks `allocated > 0` rather than `minWeeklyActivity`. If enforcing the minimum weekly activity gate for developers as well, the backend payout executor filters `gameIds` accordingly before submission.)*

## 6.4 Batch & Yield-Aware Automation

`ArcadePayoutAutomation` bundles operations for the backend `PAYOUT_EXECUTOR_ROLE` (which requires granting `PAYOUT_EXECUTOR_ROLE` to `ArcadePayoutAutomation` on `ArcadeCore` as well as to the backend signer on `ArcadePayoutAutomation`):

| Function | Scope | Yield Behavior |
| :--- | :--- | :--- |
| `executeDailyPayoutsBatch` | Up to 100 games | Checks liquid balance; executes all; re-deposits leftover `prizeReserve` if `> 0`. |
| `executeWeeklyPayoutsBatch` | Up to 100 games | Checks liquid balance; executes all; re-deposits leftover `prizeReserve` if `> 0`. |
| `executeDailyPayoutsWithYield` | 1 game | Withdraws `total - prizeReserve` if needed; executes; re-deposits leftover `prizeReserve`. |
| `executeWeeklyPayoutsWithYield` | 1 game | Validates `minWeeklyActivity`; withdraws shortfall; executes; re-deposits leftover `prizeReserve`. |
| `executeDailyPayoutsBatchWithYield` | Up to 100 games | Single aggregate withdrawal for all games; executes all; re-deposits leftover `prizeReserve`. |
| `executeWeeklyPayoutsBatchWithYield` | Up to 100 games | Single aggregate withdrawal for all games; executes all; re-deposits leftover `prizeReserve`. |
| `executeWeeklyDeveloperPayouts` | `gameIds[]` | Delegates to `ArcadeCore` (auto-withdraws dev shortfall with dust buffer). |
| `executeWeeklyDeveloperPayoutsWithYield` | `gameIds[]` | Same as above, then re-deposits remaining `developerPool` to `developerYieldStrategy`. |

Because `ArcadeCore` enforces a once-per-day withdrawal limit per pool, **batch yield-aware functions are the intended path** when multiple games require liquidity from the yield strategy on the same day.

## 6.5 Daily Operational Triggers

- `rolloverDay()`: Permissionless once-per-day transition when `block.timestamp / 1 days > currentDay`. Advances `currentDay` (and `currentWeek` if the week boundary crossed) and emits `DayRolledOver(newDay)`.
- `mintBadges(day)`: Permissionless once-per-day marker (requires `badgeContract != address(0)`) recording `badgesMintedForDay[day] = true` and emitting `BadgesMinted(day)`. Actual ERC-1155 token minting is executed via `ArcadeBadges.mintBadge` by `BADGE_MINTER_ROLE`.
