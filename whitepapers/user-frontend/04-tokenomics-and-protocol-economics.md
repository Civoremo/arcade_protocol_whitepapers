# 4. Tokenomics & Protocol Economics

## 4.1 Credits (`ARC`) and Settlement Currency (USDC)

- **Settlement Token:** USDC (ERC-20, 6 decimals). On Base Sepolia, the protocol uses Circle's official testnet USDC (with a link to Circle's faucet). On local Anvil (`31337`), it uses `MockUSDC` with a permissionless dev-only mint button (**100 USDC** per mint, disabled once balance reaches the **1,000 USDC** cap).
- **Credits (`ARC`):** Credits are internal accounting balances stored in `ArcadeCore.paidCredits[player]` (default symbol `ARC`, `0` decimals). They are **not** transferable between wallets, cannot be traded on secondary markets, and cannot be redeemed back for USDC.
- **Purchasing Credits:** Players approve USDC and call `buyCredits(usdcAmount, _)` (the frontend offers quick presets of **1, 5, and 10 USDC**). The purchase button is disabled while the player has an active session with pending RNG. Credits received are computed as:

$$
\text{credits} = \frac{\text{usdcAmount} \times \text{creditsPerUSDC}}{10^{\text{usdcDecimals}}}
$$

where `creditsPerUSDC` is admin-configurable (e.g., `10` credits per `1 USDC`).

## 4.2 Revenue Split & Burn-Driven Allocation

```mermaid
flowchart LR
    Player["Player Wallet<br/>(USDC)"] -->|"buyCredits()"| Core["ArcadeCore"]
    Core -->|"30% immediate<br/>(3,000 BPS)"| Treasury["Protocol Treasury"]
    Core -->|"30%<br/>(3,000 BPS)"| DevPool["developerPool<br/>(yield-eligible)"]
    Core -->|"40%<br/>(4,000 BPS)"| PrizeRes["prizeReserve<br/>(yield-eligible)"]

    Burn["startGame()<br/>Burns paidCredits"] -.->|"30% of burned value<br/>(NORMAL & DAILY)"| WDev["weeklyDeveloperPools<br/>[week][gameId]"]
    Burn -.->|"40% of burned value<br/>(all modes)"| PPool["Active Prize Pool<br/>weekly / daily / event"]

    DevPool -->|"allocates on burn"| WDev
    PrizeRes -->|"allocates on burn"| PPool

    WDev -->|"weekly batch payout"| DevWallet["Game Developer Wallet"]
    PPool -->|"payout / milestone claim"| Winners["Top Players"]
    PPool -.->|"unspent leftover"| PrizeRes
```

### Step 1 — On Purchase (`buyCredits`)

Using default configurable splits (`BPS_DENOMINATOR = 10,000`):

- **30% (`3,000 BPS`) → Treasury:** Transferred immediately in USDC.
- **30% (`3,000 BPS`) → `developerPool`:** Held for weekly developer payouts (eligible for yield deployment).
- **40% (`4,000 BPS`) → `prizeReserve`:** Held for player prize pools (eligible for yield deployment).

### Step 2 — On Credit Burn (`startGame`)

When a player burns `paidCreditsBurned` to start a game, `ArcadeCore` automatically allocates the USDC value of those burned credits proportionally:

- **Prize Pool Allocation (all modes):**

$$
\text{prizeAllocation} = \frac{\text{paidCreditsBurned} \times 10^{\text{usdcDecimals}} \times \text{prizeShareBPS}}{\text{creditsPerUSDC} \times 10{,}000}
$$

Deducted from `prizeReserve` (capped at remaining reserve) and added to:
  - `weeklyPrizePools[week][gameId]` (`NORMAL`)
  - `dailyPrizePools[day][gameId]` (`DAILY`)
  - `eventPrizePools[eventId]` (`EVENT`)

- **Developer Pool Allocation (`NORMAL` and `DAILY` only; excluded for `EVENT`):**

$$
\text{devAllocation} = \frac{\text{paidCreditsBurned} \times 10^{\text{usdcDecimals}} \times \text{developerShareBPS}}{\text{creditsPerUSDC} \times 10{,}000}
$$

Added to `weeklyDeveloperPools[week][gameId]` and deducted from `developerPool` when liquid (if funds are currently deployed in yield, the allocation is still tracked and withdrawn at payout time).

### Worked Example

Assume `creditsPerUSDC = 10` (1 credit = `0.10 USDC`) and default `30 / 30 / 40` splits:

1. A player spends **10.00 USDC** → receives **100 ARC**.
   - `3.00 USDC` goes immediately to the Treasury.
   - `3.00 USDC` enters `developerPool`.
   - `4.00 USDC` enters `prizeReserve`.
2. The player enters 1 run of a `NORMAL`-mode game costing **1 ARC** (`0.10 USDC` face value):
   - `0.04 USDC` moves from `prizeReserve` → `weeklyPrizePools[week][gameId]`.
   - `0.03 USDC` is allocated from `developerPool` → `weeklyDeveloperPools[week][gameId]`.
   - `0.03 USDC` was already routed to the Treasury on purchase (`0.04 + 0.03 + 0.03 = 0.10 USDC`).

In addition to automatic burn-driven allocation, `ArcadeAllocationManager` supports manual proportional allocation (`allocateWeeklyPrizePools`, `allocateDailyPrizePools`) and explicit pool seeding (`seedPrizePool`).

## 4.3 Payout Schedules & Settlement

- **Weekly Player Payouts (`NORMAL`):**
  - Default distribution across **Top 10** ranks (configurable via `setWeeklyPayoutShares`):

| Rank | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th | 10th | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Share (BPS)** | 3,000 | 2,000 | 1,500 | 1,000 | 800 | 600 | 400 | 300 | 200 | 200 | **10,000** |
| **Share (%)** | 30% | 20% | 15% | 10% | 8% | 6% | 4% | 3% | 2% | 2% | **100%** |

  - Requires `weeklyPaidCreditsUsed[week][gameId] >= minWeeklyActivity` (default **10 paid credits**).
  - Unspent leftover (e.g., rounding dust or fewer than 10 participants) is returned directly to `prizeReserve`, and `weeklyPrizePools[week][gameId]` is zeroed.
- **Daily Player Payouts (`DAILY`):**
  - **Top 5** winners with admin-configurable BPS shares (`dailyPayoutShares[5]`) and **no** minimum activity threshold.
  - Awards **Player of the Day** points (`dailyPoints[day][player]`, defaults `10, 7, 5, 3, 1`), which accumulate across all games for that day.
- **Special Event Claims (`EVENT`):**
  - After `block.timestamp > event.endTime`, players whose `bestEventScore[eventId][player]` meets a milestone threshold call `claimEventMilestone(eventId, milestoneId)`.
  - Deductions draw from auto-allocated `eventPrizePools[eventId]` first, then admin-seeded `events[eventId].poolAmount`.
- **Weekly Developer Payouts:**
  - Executed separately across eligible games via `ArcadePayoutAutomation` / `executeWeeklyDeveloperPayoutsInternal`, transferring USDC to each game's `developerWallet` and automatically withdrawing from developer yield if liquid `developerPool` is insufficient.
- **Auditability:** Both `WeeklyPayoutExecuted` and `DailyPayoutExecuted` emit `winnersHash = keccak256(abi.encode(winners, amounts))`, allowing anyone to verify off-chain payout tables against on-chain transfers.

## 4.4 Yield Management

Idle capital in `prizeReserve` and `developerPool` can each be connected to an independent `IYieldStrategy` contract (`deposit`, `withdraw`, `getBalance`, `underlying`):

- **Reference Strategy (`AaveYieldStrategy`):** Supplies USDC to an **Aave V3 Pool** and holds interest-bearing `aUSDC`, accruing yield continuously with full liquidity.
- **Daily Deposits:** `depositPrizeYield()` and `depositDeveloperYield()` sweep each respective liquid balance into its configured strategy (at most once per day).
- **Withdrawals & Strategy Changes:** Admin-only `withdrawPrizeYield(amount)` and `withdrawDeveloperYield(amount)` pull funds back into `prizeReserve` and `developerPool`, respectively. Updating a strategy withdraws the existing balance before switching pointers.
- **Yield-Aware Payouts:** `ArcadePayoutAutomation` exposes `*WithYield` functions that automatically withdraw from the strategy when a payout requires liquidity currently parked in yield.
- **Consolidated Events (v3.2.x):** All yield activity emits three unified events parameterized by `bool isPrize`: `YieldDeposited`, `YieldWithdrawn`, and `YieldStrategySet`.

> **Operational Note:** Because `prizeYieldStrategy` and `developerYieldStrategy` can point at either separate or shared `AaveYieldStrategy` wrappers, clearing a **shared** wrapper requires withdrawing developer principal first before clearing the prize strategy so developer funds are not swept into `prizeReserve`. Using distinct strategy instances eliminates this coupling.

## 4.5 Legacy & Removed Mechanics

Earlier protocol versions included `bonusCredits` and first-purchase referral rewards. Both have been **removed**: all play modes burn only `paidCredits`, the second parameter of `buyCredits(uint256 usdcAmount, address)` is unused, and `setReferralReward` remains solely as a no-op compatibility stub. The underlying storage variables remain in `ArcadeCoreStorage` strictly to preserve UUPS upgrade layout compatibility.
