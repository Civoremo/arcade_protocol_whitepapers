# 4. Economic & Monetary Model

## 4.1 Internal Credits

Credits are the unit of gameplay expenditure. They are **not** an ERC-20 token; they are stored as an internal mapping (`paidCredits[address]`) inside `ArcadeCoreStorage`.

- **Non-transferable:** Credits cannot be sent between wallets or traded on secondary markets.
- **Non-refundable:** Once purchased, credits cannot be redeemed back for USDC.
- **Configurable metadata:** Initialized with `creditSymbol` (default `"ARC"`), `creditDecimals` (default `0` for whole credits), and `creditsPerUSDC` (default `10`).

When a player calls `buyCredits(usdcAmount, referrer)` (with `usdcAmount > 0`), `ArcadeCore` transfers `usdcAmount` of `payoutToken` via `SafeERC20` and mints internal credits:

$$
\text{credits} = \left\lfloor \frac{\text{usdcAmount} \times \text{creditsPerUSDC}}{10^{\text{decimals}}} \right\rfloor
$$

> **Note on Bonus Credits & Referrals:** The original design document envisioned a secondary `bonusCredits` balance and a one-time referral reward on a referee's first purchase. To stay within the EIP-170 bytecode limit on `ArcadeCore`, referral minting and bonus-credit burning are **not active** in the current contract implementation (`setReferralReward` is retained as a no-op stub, and `referrer` in `buyCredits` is ignored). Their storage slots remain reserved in `ArcadeCoreStorage` for UUPS compatibility and potential future re-introduction via a satellite contract.

## 4.2 Revenue Split at Purchase (Stage 1)

Every USDC purchase is immediately partitioned using `RevenueSplit.calculateSplits` with admin-configurable basis-point parameters (enforced to sum to exactly `10,000` BPS):

$$
\text{treasuryShare} = \left\lfloor \frac{\text{amount} \times \text{treasuryShareBPS}}{10{,}000} \right\rfloor
$$

$$
\text{developerShare} = \left\lfloor \frac{\text{amount} \times \text{developerShareBPS}}{10{,}000} \right\rfloor
$$

$$
\text{prizeShare} = \text{amount} - \text{treasuryShare} - \text{developerShare}
$$

Assigning the residual to `prizeShare` ensures zero rounding loss across the three buckets.

| Destination | Default Share | Settlement Timing | Accounting Bucket |
| :--- | :---: | :--- | :--- |
| **Treasury** | `3000` BPS (30%) | Immediate ERC-20 transfer | Sent directly to `treasury` |
| **Developers** | `3000` BPS (30%) | Held in `ArcadeCore` (or `developerYieldStrategy`) | `developerPool` |
| **Prizes** | `4000` BPS (40%) | Held in `ArcadeCore` (or `prizeYieldStrategy`) | `prizeReserve` |

## 4.3 Pool Allocation on Play (Stage 2)

Because players may purchase credits in one week and spend them across different games and weeks, revenue is **only attributed to specific games and competition periods when credits are burned** via `_startGame`.

```mermaid
flowchart LR
    Buy["buyCredits(10 USDC)"] --> Split{"Revenue Split<br/>30 / 30 / 40"}
    Split -->|3.00 USDC| Treasury[Treasury Wallet<br/>Immediate]
    Split -->|3.00 USDC| DevRes[developerPool<br/>Unallocated Reserve]
    Split -->|4.00 USDC| PrizeRes[prizeReserve<br/>Unallocated Reserve]

    DevRes <-->|deposit / withdraw| DevYield[developerYieldStrategy]
    PrizeRes <-->|deposit / withdraw| PrizeYield[prizeYieldStrategy]

    Play["startGame()<br/>Burn paidCredits"] --> CalcD["Dev Auto-Alloc<br/>(NORMAL & DAILY only)"]
    Play --> CalcP["Prize Auto-Alloc<br/>(All modes)"]

    CalcD --> WDev["weeklyDeveloperPools<br/>[week][gameId]"]
    CalcP -->|NORMAL| WPrize["weeklyPrizePools<br/>[week][gameId]"]
    CalcP -->|DAILY| DPrize["dailyPrizePools<br/>[day][gameId]"]
    CalcP -->|EVENT| EPrize["eventPrizePools<br/>[eventId]"]
```

For each session burning `paidCreditsBurned` credits, `PoolAllocation.calculateAllocation` computes the USDC value and rounds **down** to two decimal places (whole USDC cents, stripping the last 4 digits of 6-decimal USDC):

$$
\text{rawValue} = \left\lfloor \frac{\text{paidCreditsBurned} \times 10^{\text{decimals}} \times \text{shareBPS}}{\text{creditsPerUSDC} \times 10{,}000} \right\rfloor
$$

$$
\text{allocatedValue} = \left\lfloor \frac{\text{rawValue}}{10{,}000} \right\rfloor \times 10{,}000
$$

- **Prize allocation** runs for all play modes and routes `allocatedValue` (using `prizeShareBPS`) to `weeklyPrizePools[week][gameId]` (`NORMAL`), `dailyPrizePools[day][gameId]` (`DAILY`), or `eventPrizePools[eventId]` (`EVENT`).
- **Developer allocation** runs for `NORMAL` and `DAILY` modes only (excluded for `EVENT`) and routes `allocatedValue` (using `developerShareBPS`) to `weeklyDeveloperPools[week][gameId]`.
- **Yield-compatible reserve accounting:** When allocating, `prizeReserve` (or `developerPool`) is decremented by `allocatedValue`, or floored at `0` if `allocatedValue > reserve`. This allows players to keep playing and accumulating pool entitlements even when liquid USDC has already been swept into a yield strategy. At payout time, the shortfall is pulled back from the yield strategy.
- **Rounding dust:** Sub-cent fractions truncated by `roundDownTo2Decimals` naturally remain in the unallocated reserve.

### Worked Example

Assume `creditsPerUSDC = 10`, USDC has `6` decimals (`1 USDC = 1,000,000`), revenue splits are `3000 / 3000 / 4000`, and Game #2 (*Avalanche*) has `creditCost = 4`.

1. **Purchase:** Alice calls `buyCredits(10_000_000, address(0))` (10 USDC).
   - Alice receives `100` credits (`paidCredits[Alice] += 100`).
   - `3.00 USDC` transfers immediately to `treasury`.
   - `developerPool` increases by `3.00 USDC`.
   - `prizeReserve` increases by `4.00 USDC`.
2. **Play:** Alice starts 1 `NORMAL` session of Game #2 (`4` credits burned, equivalent to `0.40 USDC` face value).
   - Prize share: `4 * 10^6 * 4000 / (10 * 10000) = 160,000` (`0.16 USDC`) → added to `weeklyPrizePools[week][2]`.
   - Developer share: `4 * 10^6 * 3000 / (10 * 10000) = 120,000` (`0.12 USDC`) → added to `weeklyDeveloperPools[week][2]`.
   - `weeklyPaidCreditsUsed[week][2] += 4`.

## 4.4 Manual Proportional Allocation & Seeding

In addition to automatic per-play allocation, `ArcadeAllocationManager` supports two supplementary mechanisms:

1. **Proportional Pool Allocation (`allocateWeeklyPrizePools` / `allocateDailyPrizePools`):** Restricted to `PAYOUT_EXECUTOR_ROLE` (up to `100` games per call). Takes a `totalAvailablePrize` (drawn from `prizeReserve` plus optional `additionalUsdcAmount` pulled from the caller) and splits it proportionally to `paidCreditsUsed` using the full `totalAvailablePrize` in the numerator (avoiding order-dependent shrinking-remainder bias). Each share is rounded down to 2 decimal places, and the rounding remainder goes to the last eligible game. Weekly allocation requires `weeklyPaidCreditsUsed >= minWeeklyActivity`; daily allocation requires `dailyPaidCreditsUsed > 0`. Both reject games that already have a non-zero allocated pool for that period.
2. **Prize Pool Seeding (`seedPrizePool`):** Restricted to `ADMIN_ROLE` or `PAYOUT_EXECUTOR_ROLE`. Transfers `depositAmount` into `ArcadeCore`'s `prizeReserve` and allocates specific `amounts` (`sum(amounts) <= depositAmount`) to listed weekly or daily game pools, allowing operators or sponsors to guarantee or boost prizes. Any unallocated excess remains in `prizeReserve`.
