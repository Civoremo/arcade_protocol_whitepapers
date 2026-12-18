# Arcade Protocol Whitepaper

**A Yield-Generating, USDC-Native On-Chain Arcade Protocol on Base**

| Field | Value |
| :--- | :--- |
| **Version** | 1.0 (Aligned with current repository implementation) |
| **Date** | December 18, 2026 |
| **Target Network** | Base (Ethereum L2 — Mainnet `8453`, Sepolia `84532`) |
| **Settlement Asset** | Configurable ERC-20 (USDC, 6 decimals) |
| **Upgrade Pattern** | UUPS (EIP-1822 / ERC-1967) |
| **Compiler** | Solidity `^0.8.20` (`solc 0.8.24`, EVM `cancun`, `via_ir`) |

---

## Abstract

Arcade Protocol is a modular, upgradeable, USDC-settled arcade infrastructure built on Base. It pairs off-chain gameplay—preserving low-latency player experience and compatibility with web and native game engines (such as Unity)—with transparent, verifiable on-chain accounting for credits, sessions, revenue splits, prize pools, developer compensation, yield generation, and ERC-1155 achievement badges.

Rather than introducing a volatile speculative token, Arcade Protocol denominates all value flows in USDC and uses non-transferable, non-refundable internal credits for gameplay. Revenue from every credit purchase is deterministically split at the point of sale across the protocol treasury (30%), the developer pool (30%), and the prize reserve (40%). Idle prize and developer reserves can be routed into pluggable yield strategies—implemented first via an Aave V3 wrapper—so capital earns yield while awaiting weekly and daily payouts. To eliminate wallet friction during active play, the protocol provides a native, time-bounded relayer approval system enabling gasless session starts and score submissions with sequential nonce replay protection.

This whitepaper documents the Arcade Protocol's motivation, architecture, economic model, gameplay and competition mechanics, yield system, gasless execution layer, badge progression, governance and security model, and known trade-offs, strictly grounded in the repository's implemented smart contracts.

---

## Table of Contents

1. [Introduction & Problem Statement](#1-introduction--problem-statement)
2. [Design Principles](#2-design-principles)
3. [System Architecture](#3-system-architecture)
4. [Economic & Monetary Model](#4-economic--monetary-model)
5. [Games, Play Modes & Session Lifecycle](#5-games-play-modes--session-lifecycle)
6. [Competitions, Payouts & Developer Rewards](#6-competitions-payouts--developer-rewards)
7. [Special Events & Milestone Rewards](#7-special-events--milestone-rewards)
8. [Yield Generation Architecture](#8-yield-generation-architecture)
9. [Gasless Transactions & Session Relayers](#9-gasless-transactions--session-relayers)
10. [Badges & Reputation NFTs](#10-badges--reputation-nfts)
11. [Access Control, Governance & Upgradeability](#11-access-control-governance--upgradeability)
12. [Security Model, Trust Assumptions & Known Limitations](#12-security-model-trust-assumptions--known-limitations)
13. [Deployment & Verification](#13-deployment--verification)
14. [Roadmap](#14-roadmap)
15. [Appendix](#15-appendix)

---

## 1. Introduction & Problem Statement

Web3 gaming protocols frequently suffer from three structural flaws:

1. **Unsustainable tokenomics.** Games anchored to volatile native ERC-20 tokens often rely on inflationary emissions rather than organic player spend. When speculative demand recedes, prize pools collapse and players leave.
2. **Poor player UX.** Requiring a wallet signature and gas fee for every arcade run destroys the quick-session loop that makes casual and skill-based arcade games engaging.
3. **Opaque, misaligned monetization for developers.** Indie and casual game developers struggle to integrate fair, automated revenue sharing and prize-pool accounting without building custom smart contracts and treasury infrastructure from scratch.

Meanwhile, fully on-chain game execution imposes high latency and computational constraints that are unnecessary for real-time arcade titles, whereas fully off-chain platforms force players and developers to trust an opaque operator with custody of prize funds and payout fairness.

**Arcade Protocol** resolves these tensions with a hybrid design:

- **Stablecoin-native economy:** Players pay and win in USDC. Credits are strictly internal accounting units—not tradable tokens—decoupling gameplay pricing from secondary-market volatility.
- **Deterministic on-chain settlement:** Revenue splits, pool allocations, payout caps, and duplicate-free payout execution are enforced on-chain in `ArcadeCore`.
- **Off-chain gameplay, on-chain anchoring:** Games run at full native speed off-chain, while every session begins with an on-chain `actionId` and scores are anchored back on-chain within strict time windows.
- **Productive idle liquidity:** Both the prize reserve and developer pool can be deployed into external DeFi yield protocols (such as Aave V3) between payout cycles.
- **Gasless play sessions:** A single, time-limited relayer approval (up to 7 days) lets players start games without signing or paying gas on each run.
- **Built-in developer alignment:** Developers receive an automatic 30% share of every credit burned on their games (in `NORMAL` and `DAILY` modes), settled directly to their wallet each week.

---

## 2. Design Principles

| Principle | Realization in Code |
| :--- | :--- |
| **No on-chain sorting** | Leaderboards are ranked off-chain; contracts store only best scores per `(period, game, player)` and validate payout arrays up to fixed caps (10 weekly, 5 daily). |
| **Separation of concerns** | `ArcadeCore` owns canonical storage and core state transitions; events, manual allocations, admin config, read views, and batch/yield-aware payouts live in satellite contracts to keep bytecode modular and below EIP-170 (24,576 bytes). |
| **Stable, predictable accounting** | USDC-denominated pools, basis-point (`BPS`, denominator `10,000`) math, dust-free revenue splits, and deterministic 2-decimal-place (whole-cent) rounding for pool allocations. |
| **Upgrade safety** | Dedicated append-only `ArcadeCoreStorage` with a 50-slot `__gap`, ERC-1967 UUPS proxies for stateful core contracts, and CI-enforced storage-layout snapshots. |
| **Defense in depth** | OpenZeppelin `AccessControlUpgradeable`, `ReentrancyGuard`, `SafeERC20`, custom errors, once-only payout flags, withdrawal rate limits, and capped rescue functions. |

---

## 3. System Architecture

Arcade Protocol uses a **hub-and-spoke** smart contract topology anchored by two UUPS-upgradeable proxies (`ArcadeCore` and `ArcadeBadges`) and surrounded by five non-upgradeable companion contracts plus pluggable yield strategies.

### 3.1 Architecture Diagram

```mermaid
graph TB
    subgraph Actors
        Player[Player Wallet]
        Relayer[Approved Relayer]
        Backend[Backend Services]
        Admin[Admin / Multisig]
    end

    subgraph Core["Upgradeable Core (ERC-1967 / UUPS)"]
        AC[ArcadeCore]
        AB[ArcadeBadges<br/>ERC-1155]
    end

    subgraph Satellites["Modular Companion Contracts (Immutable Core Ref)"]
        AEM[ArcadeEventManager]
        AAM[ArcadeAllocationManager]
        ACM[ArcadeConfigManager]
        APA[ArcadePayoutAutomation]
        ACFG[ArcadeConfig<br/>Read-Only Views]
    end

    subgraph External["External DeFi & Assets"]
        USDC[(USDC / PayoutToken)]
        AYS[IYieldStrategy<br/>e.g., AaveYieldStrategy]
        AAVE[Aave V3 Pool]
        Treas[Treasury Wallet]
        Dev[Developer Wallets]
    end

    Player -->|buyCredits / startGame / approveRelayer| AC
    Player -->|claimEventMilestone| AEM
    Player -->|upgradeBadge| AB
    Relayer -->|startGameMeta| AC

    Backend -->|submitScore / submitEventScore / submitScoreMeta| AC
    Backend -->|batch & yield-aware payouts| APA
    Backend -->|allocateWeekly / DailyPrizePools| AAM
    Backend -->|mintBadge| AB

    Admin -->|config updates| ACM
    Admin -->|setEvent / addEventMilestone| AEM
    Admin -->|seedPrizePool| AAM
    Admin -->|addGame / updateGame / upgrades / recovery| AC

    AEM -->|internal hooks| AC
    AAM -->|internal hooks| AC
    ACM -->|config setters| AC
    APA -->|execute & withdraw/deposit yield| AC
    ACFG -.->|view reads| AC

    AC <-->|deposits / withdrawals| AYS
    AYS <-->|supply / withdraw| AAVE
    AC -->|30% immediate| Treas
    AC -->|prizes & milestones| Player
    AC -->|weekly dev payouts| Dev
    AC <--> USDC
```

### 3.2 Contract Inventory

| Contract | Path | Upgradeable | Primary Responsibility |
| :--- | :--- | :---: | :--- |
| **`ArcadeCore`** | `src/ArcadeCore.sol` | Yes (UUPS) | Canonical state, credit purchases/burns, games, sessions, scores, auto-allocations, revenue splits, yield deposit/withdrawal, payout execution, gasless meta-txs, and admin recovery. |
| **`ArcadeCoreStorage`** | `src/ArcadeCoreStorage.sol` | Inherited | Append-only storage layout for `ArcadeCore` with a 50-slot `__gap`. |
| **`ArcadeBadges`** | `src/ArcadeBadges.sol` | Yes (UUPS) | ERC-1155 achievement badges with role-gated minting and player-initiated burn-to-upgrade ladders. |
| **`ArcadeEventManager`** | `src/ArcadeEventManager.sol` | No (replaceable) | Event creation/updates, milestone configuration, overlap checks, and post-event milestone claim processing. |
| **`ArcadeAllocationManager`** | `src/ArcadeAllocationManager.sol` | No (replaceable) | Proportional weekly/daily prize pool allocation (up to 100 games) and explicit prize pool seeding. |
| **`ArcadeConfigManager`** | `src/ArcadeConfigManager.sol` | No (replaceable) | Admin-gated facade forwarding protocol parameter updates to `ArcadeCore`. |
| **`ArcadeConfig`** | `src/ArcadeConfig.sol` | No (replaceable) | Read-only helper exposing arrays, config tuples, yield balances, accrued yield, and event/milestone structs. |
| **`ArcadePayoutAutomation`** | `src/automation/ArcadePayoutAutomation.sol` | No (replaceable) | Batch payouts (up to 100 games/tx) and yield-aware payout wrappers that withdraw shortfalls and re-deposit idle reserves. |
| **`AaveYieldStrategy`** | `src/yield-strategies/AaveYieldStrategy.sol` | No (swappable) | Reference `IYieldStrategy` wrapper supplying USDC to Aave V3 and holding interest-bearing `aUSDC`. |

Because `ArcadeEventManager`, `ArcadeAllocationManager`, `ArcadeConfigManager`, and `ArcadePayoutAutomation` hold **no user funds or canonical ledger state** and reference `ArcadeCore` via an `immutable` proxy address, upgrading any of them simply requires deploying a new version and updating the corresponding pointer (`setEventManager`, `setAllocationManager`, `setConfigManager`, `setPayoutAutomation`) on `ArcadeCore`.

### 3.3 Supporting Modules & Internal Libraries

- **Definitions:** `ArcadeConstants`, `ArcadeRoles`, `ArcadeTypes`, `ArcadeErrors` (centralized custom errors for gas-efficient reverts).
- **Active Libraries:** `RevenueSplit`, `PoolAllocation`, `PayoutValidation`, `YieldOperations`, `DailyPoints`, `EventHelpers`, `AccessControlHelpers`.
- **Additional Modular Libraries:** `CreditBurning`, `PayoutExecution`, and `ConfigHelpers` reside in `src/libraries/` as reusable helpers (while `ArcadeCore` currently implements paid-only burning and consolidated payout logic directly to optimize bytecode and inline storage access).

---

## 4. Economic & Monetary Model

### 4.1 Internal Credits

Credits are the unit of gameplay expenditure. They are **not** an ERC-20 token; they are stored as an internal mapping (`paidCredits[address]`) inside `ArcadeCoreStorage`.

- **Non-transferable:** Credits cannot be sent between wallets or traded on secondary markets.
- **Non-refundable:** Once purchased, credits cannot be redeemed back for USDC.
- **Configurable metadata:** Initialized with `creditSymbol` (default `"ARC"`), `creditDecimals` (default `0` for whole credits), and `creditsPerUSDC` (default `10`).

When a player calls `buyCredits(usdcAmount, referrer)` (with `usdcAmount > 0`), `ArcadeCore` transfers `usdcAmount` of `payoutToken` via `SafeERC20` and mints internal credits:

$$
\text{credits} = \left\lfloor \frac{\text{usdcAmount} \times \text{creditsPerUSDC}}{10^{\text{decimals}}} \right\rfloor
$$

> **Note on Bonus Credits & Referrals:** The original design document envisioned a secondary `bonusCredits` balance and a one-time referral reward on a referee's first purchase. To stay within the EIP-170 bytecode limit on `ArcadeCore`, referral minting and bonus-credit burning are **not active** in the current contract implementation (`setReferralReward` is retained as a no-op stub, and `referrer` in `buyCredits` is ignored). Their storage slots remain reserved in `ArcadeCoreStorage` for UUPS compatibility and potential future re-introduction via a satellite contract.

### 4.2 Revenue Split at Purchase (Stage 1)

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

### 4.3 Pool Allocation on Play (Stage 2)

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

#### Worked Example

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

### 4.4 Manual Proportional Allocation & Seeding

In addition to automatic per-play allocation, `ArcadeAllocationManager` supports two supplementary mechanisms:

1. **Proportional Pool Allocation (`allocateWeeklyPrizePools` / `allocateDailyPrizePools`):** Restricted to `PAYOUT_EXECUTOR_ROLE` (up to `100` games per call). Takes a `totalAvailablePrize` (drawn from `prizeReserve` plus optional `additionalUsdcAmount` pulled from the caller) and splits it proportionally to `paidCreditsUsed` using the full `totalAvailablePrize` in the numerator (avoiding order-dependent shrinking-remainder bias). Each share is rounded down to 2 decimal places, and the rounding remainder goes to the last eligible game. Weekly allocation requires `weeklyPaidCreditsUsed >= minWeeklyActivity`; daily allocation requires `dailyPaidCreditsUsed > 0`. Both reject games that already have a non-zero allocated pool for that period.
2. **Prize Pool Seeding (`seedPrizePool`):** Restricted to `ADMIN_ROLE` or `PAYOUT_EXECUTOR_ROLE`. Transfers `depositAmount` into `ArcadeCore`'s `prizeReserve` and allocates specific `amounts` (`sum(amounts) <= depositAmount`) to listed weekly or daily game pools, allowing operators or sponsors to guarantee or boost prizes. Any unallocated excess remains in `prizeReserve`.

---

## 5. Games, Play Modes & Session Lifecycle

### 5.1 Game Registry

Games are registered and updated by `ADMIN_ROLE` using a minimal on-chain struct; display metadata (title, artwork, descriptions, binary URLs) lives off-chain:

```solidity
struct Game {
    bool active;
    uint256 creditCost;
    address developerWallet;
}
```

- `addGame(gameId, creditCost, developerWallet)` creates an active game (rejects already-active IDs and zero developer addresses).
- `updateGame(gameId, active, creditCost, developerWallet)` toggles status, adjusts cost, or updates the developer payout wallet.
- Inactive games cannot be started (`onlyActiveGame` reverts with `GameNotActive`).

### 5.2 Play Modes

Arcade Protocol defines three `PlayMode` values with distinct competitive and economic behavior:

| Mode | Credits Burned | Credit Activity Counters Updated | Prize Pool Target | Dev Pool Target | High Score Updated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`NORMAL`** | `paidCredits` | `weeklyPaidCreditsUsed` | `weeklyPrizePools[week][gameId]` | `weeklyDeveloperPools[week][gameId]` | `weeklyHighScore` |
| **`DAILY`** | `paidCredits` | `weeklyPaidCreditsUsed` & `dailyPaidCreditsUsed` | `dailyPrizePools[day][gameId]` | `weeklyDeveloperPools[week][gameId]` | `dailyHighScore` |
| **`EVENT`** | `paidCredits` | `weeklyPaidCreditsUsed`* | `eventPrizePools[eventId]` | *None* | `bestEventScore` |

**Hybrid `DAILY` Model:** Daily plays contribute economically to the game's weekly activity and developer pool (helping games reach `minWeeklyActivity`), but **do not** write to `weeklyHighScore`. Weekly leaderboards remain strictly `NORMAL`-mode competition.

*\*Note on `EVENT` mode:* In `ArcadeCore._startGame`, `weeklyPaidCreditsUsed[week][gameId]` is incremented whenever `paidCreditsBurned > 0` across all modes, while automatic developer allocation is explicitly skipped for `EVENT`. Also, enforcing that an active event replaces `NORMAL` play is handled at the application/frontend layer; `ArcadeCore` itself does not revert `NORMAL` starts during an event.

### 5.3 Time Periods, Sessions & Score Submission

Time periods are derived deterministically from Unix `block.timestamp`:

$$
\text{week} = \left\lfloor \frac{\text{block.timestamp}}{604{,}800} \right\rfloor, \qquad \text{day} = \left\lfloor \frac{\text{block.timestamp}}{86{,}400} \right\rfloor
$$

1. **Session Start:** Calling `startGame(gameId, mode)` (or `startGameMeta` via a relayer) burns `creditCost` credits, performs allocations, mints a sequential `actionId` (from `actionIdCounter` for `NORMAL`/`DAILY`, or `eventActionIdCounter` for `EVENT`), and stores:
   ```solidity
   struct Action {
       address player;
       uint256 gameId;
       uint256 week;
       uint256 day;
       PlayMode mode;
   }
   ```
2. **Off-Chain Gameplay:** The player plays the session in the game client (web/Unity) linked to `actionId`.
3. **Score Submission:** A backend service holding `SCORE_SUBMITTER_ROLE` submits the verified score:
   - `submitScore(actionId, score)` (or `submitScoreMeta`): Requires `action.week == currentWeek`; for `DAILY`, also requires `action.day == currentDay`. Updates `weeklyHighScore` or `dailyHighScore` only if `score` strictly exceeds the stored score.
   - `submitEventScore(eventActionId, score)`: Resolves the currently active event for `action.gameId` (reverting if outside `[startTime, endTime]`) and updates `bestEventScore[eventId][player]` if strictly greater.

---

## 6. Competitions, Payouts & Developer Rewards

### 6.1 Weekly Competitions (Top 10)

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

### 6.2 Daily Tournaments (Top 5) & Player of the Day

- **Default deployment payout shares** (`dailyPayoutShares`, configured in `Deploy.s.sol`, sum `<= 10,000` BPS):

| Rank | 1st | 2nd | 3rd | 4th | 5th |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Share (BPS)** | 4000 | 3000 | 2000 | 700 | 300 |
| **Share (%)** | 40% | 30% | 20% | 7% | 3% |
| **Daily Points** | 10 | 7 | 5 | 3 | 1 |

- **No minimum activity gate:** Daily tournaments always pay out regardless of volume.
- **Global "Player of the Day":** During `executeDailyPayouts`, each winner receives recognition points stored in `dailyPoints[day][winner]` (configurable via `setDailyPoints`). These points carry no direct USDC payout and power global daily rankings and badge awards.
- **Leftover handling:** Mirrors weekly payouts—unspent funds return to `prizeReserve` and the daily pool slot is zeroed.

### 6.3 Weekly Developer Payouts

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

### 6.4 Batch & Yield-Aware Automation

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

### 6.5 Daily Operational Triggers

- `rolloverDay()`: Permissionless once-per-day transition when `block.timestamp / 1 days > currentDay`. Advances `currentDay` (and `currentWeek` if the week boundary crossed) and emits `DayRolledOver(newDay)`.
- `mintBadges(day)`: Permissionless once-per-day marker (requires `badgeContract != address(0)`) recording `badgesMintedForDay[day] = true` and emitting `BadgesMinted(day)`. Actual ERC-1155 token minting is executed via `ArcadeBadges.mintBadge` by `BADGE_MINTER_ROLE`.

---

## 7. Special Events & Milestone Rewards

Special events are managed by `ArcadeEventManager` and provide time-boxed, milestone-based USDC rewards for a single game.

- **Configuration (`setEvent`):** `ADMIN_ROLE` specifies `eventId`, `gameId` (must be active), `startTime`, `endTime` (`startTime < endTime`), and `poolAmount`. If `poolAmount` exceeds the existing value, the delta is transferred from the admin to `ArcadeCore`.
- **Non-overlap enforcement:** Events may run concurrently across **different** games, but overlapping intervals for the **same** game are rejected via `_checkNoOverlappingEvents` (gas-limited loop over IDs `0..99`, stopping early if `< 10%` of gas remains). Active event lookup in `EventHelpers.findActiveEvent` scans IDs `0..1000`.
- **Dual Funding:** Total claimable event liquidity equals `event_.poolAmount` (admin-seeded) plus `eventPrizePools[eventId]` (auto-allocated from `EVENT`-mode credit burns). Event funds are kept liquid in `ArcadeCore` (not automatically deposited to yield).
- **Milestones (`addEventMilestone`):** `ADMIN_ROLE` attaches unique `(milestoneId, scoreThreshold, rewardAmount)` tiers (`> 0`).
- **Claims (`claimEventMilestone`):** Manual, player-initiated, `nonReentrant`, and **first-come, first-served**:
  - Event must have ended (`block.timestamp > event_.endTime`).
  - One claim per `(eventId, milestone, player)`.
  - Player's `bestEventScore[eventId][player]` must be `>= milestone_.scoreThreshold` (a single qualifying run can unlock multiple milestones).
  - Total pool (`poolAmount + eventPrizePools[eventId]`) must be `>= claimedAmount + rewardAmount`.

---

## 8. Yield Generation Architecture

Arcade Protocol supports **two independent yield strategies**, allowing prize and developer reserves to earn yield concurrently without commingling accounting:

- `prizeYieldStrategy` (backs `prizeReserve`, principal tracked in `prizeYieldDeposited`).
- `developerYieldStrategy` (backs `developerPool`, principal tracked in `developerYieldDeposited`).

Any strategy conforms to `IYieldStrategy`:

```solidity
interface IYieldStrategy {
    function deposit(uint256 amount) external;
    function withdraw(uint256 amount) external returns (uint256);
    function getBalance() external view returns (uint256);
    function underlying() external view returns (address);
}
```

### 8.1 Deposit, Withdrawal & Strategy Switching Rules

| Operation | Access Control | Guardrails |
| :--- | :--- | :--- |
| **`depositPrizeYield()` / `depositDeveloperYield()`** | Permissionless | Sweeps entire `prizeReserve` / `developerPool` (`> 0`); uses `forceApprove`; updates `yieldDeposited` and resets liquid pool to `0`. No per-day deposit cap. |
| **`withdrawPrizeYield(amount)` / `withdrawDeveloperYield(amount)`** | `ADMIN_ROLE` or `payoutAutomation` | `nonReentrant`; `amount > 0`; `amount <= MAX_SINGLE_WITHDRAWAL` (`1,000,000 USDC`); **max 1 withdrawal per UTC day** per pool (using `type(uint256).max` sentinel for "never withdrawn"); verifies actual balance delta `>= amount`. |
| **`setPrizeYieldStrategy(addr)` / `setDeveloperYieldStrategy(addr)`** | `ADMIN_ROLE` or `configManager` | If an old strategy is set and `getBalance() > 0`, withdraws the **entire** balance back into `prizeReserve` / `developerPool` and resets `yieldDeposited = 0` before switching. |

### 8.2 Reference Strategy: `AaveYieldStrategy`

`AaveYieldStrategy` connects `ArcadeCore` to **Aave V3**:

- Stores `immutable` references to `aavePool` (`IPool`), `usdc` (`IERC20`), and `aUSDC` (`IAToken`).
- Verifies at construction that `aUSDC.UNDERLYING_ASSET_ADDRESS() == usdc`.
- `deposit(amount)` pulls USDC from `msg.sender`, resets any residual allowance before calling `safeIncreaseAllowance`, and calls `aavePool.supply(usdc, amount, address(this), 0)`.
- `withdraw(amount)` calls `aavePool.withdraw(usdc, amount, msg.sender)` and enforces a minimum received threshold of `99.9%` (`amount * 999 / 1000`) to guard against rounding/liquidity shortfalls.
- `getBalance()` returns `aUSDC.balanceOf(address(this))`, which automatically rebases upward as interest accrues.

### 8.3 Yield Tracking & Distribution Note

`ArcadeConfig.getPrizeYieldEarned()` and `getDeveloperYieldEarned()` compute all-time accrued yield as `max(0, strategy.getBalance() - yieldDeposited)`. When withdrawn, `YieldOperations.updateYieldTracking` safely clamps `yieldDeposited` to `0` whenever `withdrawn > yieldDeposited`, and credits the full withdrawn amount to the respective liquid pool (`prizeReserve` or `developerPool`).

> **Implementation vs. Original Spec:** While the original v1 design doc specified splitting earned yield interest 30/30/40 across treasury, developers, and prizes, the current on-chain implementation keeps withdrawn yield inside its originating pool (`prizeReserve` or `developerPool`) without automatically re-splitting interest. Any cross-pool yield split must be performed operationally or added in a future upgrade.

---

## 9. Gasless Transactions & Session Relayers

To deliver a smooth arcade experience without per-game wallet popups, `ArcadeCore` implements a session-based relayer approval mechanism:

```mermaid
sequenceDiagram
    participant P as Player
    participant AC as ArcadeCore
    participant R as Relayer (Pays Gas)
    participant S as Score Submitter

    Note over P,AC: One-time setup (1s to 7 days)
    P->>AC: approveRelayerForSession(relayer, duration)
    AC-->>P: RelayerApproved(player, relayer, expiry)

    Note over P,R: Gasless gameplay loop
    P->>R: Request start game (off-chain auth)
    R->>AC: startGameMeta(player, gameId, mode, nonce)
    AC->>AC: Verify approval, msg.sender == relayer, expiry, nonce == prev + 1
    AC->>AC: Burn paidCredits & create actionId
    AC-->>R: GameStartedMeta(..., actionId, nonce)

    Note over P,S: After session finishes
    S->>AC: submitScoreMeta(player, actionId, score, nonce + 1)
    AC->>AC: Verify SCORE_SUBMITTER_ROLE, active approval, nonce, action owner
    AC-->>S: ScoreSubmittedMeta(..., score, nonce + 1)

    Note over P,AC: Optional instant exit
    P->>AC: revokeRelayer()
    AC-->>P: RelayerRevoked(player, relayer)
```

Key security properties:

- **Bounded blast radius:** Approvals expire automatically after `duration` (`1 second <= duration <= 7 days`) and can be revoked immediately via `revokeRelayer()`.
- **Strict sequential nonces:** `playerNonces[player]` requires `nonce == oldNonce + 1` on both `startGameMeta` and `submitScoreMeta`, eliminating replay and out-of-order execution attacks.
- **Role separation:** `startGameMeta` strictly requires `msg.sender == approval.relayer`, whereas `submitScoreMeta` requires `SCORE_SUBMITTER_ROLE` (decoupled from the relayer address), separating gas sponsorship from score-submission authority.
- **Scope limitation:** Relayers can only start games on behalf of the player; they cannot withdraw USDC, transfer credits, upgrade badges, or claim event milestones.

---

## 10. Badges & Reputation NFTs

`ArcadeBadges` is a UUPS-upgradeable **ERC-1155** contract designed for cosmetic and reputation achievements (daily/weekly podiums, global "Player of the Day", and event recognition).

- **Minting:** `mintBadge(to, badgeId, amount)` is restricted to `BADGE_MINTER_ROLE` (granted to the backend/automation and/or `ArcadeCore`).
- **Burn-to-Upgrade Linear Ladders:** Players call `upgradeBadge(player, fromBadgeId, toBadgeId, amount)` directly (`msg.sender == player`). The contract burns `burnAmount * amount` of `fromBadgeId` and mints `amount` of `toBadgeId` at zero protocol fee (gas only).
- **Upgrade Configuration:** `ADMIN_ROLE` registers allowed paths via `setUpgradeConfig(fromBadgeId, toBadgeId, burnAmount)` with `1 <= burnAmount <= 1000`.
- **Metadata:** Managed via `setBaseURI(baseURI_)` (`ADMIN_ROLE`).

### Reference Testnet Ladder (`config.testnet.json`)

| From Tier (ID) | To Tier (ID) | Burn Ratio (per 1 target) |
| :--- | :--- | :---: |
| Bronze (`1`) | Silver (`2`) | `10` |
| Silver (`2`) | Gold (`3`) | `5` |
| Gold (`3`) | Platinum (`4`) | `3` |
| Platinum (`4`) | Diamond (`5`) | `2` |

*(Note: `ArcadeBadges` inherits standard `ERC1155Upgradeable` without overriding `_update` to block transfers. While positioned as cosmetic/reputation items, badges are currently transferable ERC-1155 tokens on-chain unless a soulbound restriction is added in a future upgrade.)*

---

## 11. Access Control, Governance & Upgradeability

### 11.1 Role Matrix

Roles are defined in `ArcadeRoles` using OpenZeppelin `AccessControl` / `AccessControlUpgradeable`:

| Role | Contracts | Capabilities |
| :--- | :--- | :--- |
| **`DEFAULT_ADMIN_ROLE`** | All `AccessControl` contracts | Grants and revokes all other roles. |
| **`ADMIN_ROLE`** | `ArcadeCore`, `ArcadeBadges`, `ArcadeEventManager`, `ArcadeAllocationManager`, `ArcadeConfigManager` | UUPS upgrades (`_authorizeUpgrade`), game registry, protocol parameters, yield strategy switching, yield withdrawals, event/milestone setup, prize pool seeding, badge upgrade config & URI, token rescue, and ledger sync. |
| **`SCORE_SUBMITTER_ROLE`** | `ArcadeCore` | `submitScore`, `submitEventScore`, `submitScoreMeta`. |
| **`PAYOUT_EXECUTOR_ROLE`** | `ArcadeCore`, `ArcadePayoutAutomation`, `ArcadeAllocationManager` | Single/batch/yield-aware player payouts, weekly developer payouts, proportional pool allocation, prize pool seeding. |
| **`BADGE_MINTER_ROLE`** | `ArcadeBadges` | `mintBadge`. |
| **Registered Satellite Addresses** | `ArcadeCore` | `eventManager`, `allocationManager`, `configManager`, and `payoutAutomation` are allowlisted via `AccessControlHelpers` to invoke internal hooks on `ArcadeCore`. |

### 11.2 Upgradeability & Storage Safety

- `ArcadeCore` and `ArcadeBadges` are deployed behind OpenZeppelin `ERC1967Proxy` contracts.
- `_authorizeUpgrade` on both contracts is restricted to `ADMIN_ROLE`.
- `ArcadeCoreStorage` keeps all storage variables in strict append-only order with a `uint256[50] private __gap`.
- Continuous integration (`.github/workflows/ci.yml`) automatically runs:
  1. `forge build --sizes` (using `FOUNDRY_PROFILE=size` to enforce the EIP-170 24,576-byte limit).
  2. `python3 scripts/check-storage-layout.py` against `.storage-layout/ArcadeCore.json`.
  3. `forge test --no-match-path "test/fork/*"`.

### 11.3 Admin Recovery & Token Migration Helpers

To support safe operational migrations (such as switching `payoutToken` from mock USDC to Circle USDC), `ArcadeCore` includes `ADMIN_ROLE`-only recovery functions (added without altering storage layout):

- `rescueERC20(token, to, amount)` (`nonReentrant`): If `token == payoutToken`, strictly caps withdrawals to `balanceOf(this) - (prizeReserve + developerPool)`. Non-payout tokens (e.g., deprecated tokens or accidental transfers) can be rescued in full.
- `adminSetLiquidPools`, `adminSetWeeklyPrizePool`, `adminSetDailyPrizePool`, `adminSetWeeklyDeveloperPool`, `adminSetEventPrizePool`: Direct ledger reconciliation helpers (no token transfers). *Note: Events on these helpers are omitted to stay under the EIP-170 bytecode limit; all calls remain recorded in on-chain transaction history.*

---

## 12. Security Model, Trust Assumptions & Known Limitations

### 12.1 Implemented Protections

- **Reentrancy protection:** `ReentrancyGuard` on credit purchases, game starts, yield withdrawals, payout execution, pool allocations/seeding, event claims, and `rescueERC20`.
- **Safe token handling:** `SafeERC20` for all transfers and `forceApprove` for yield deposits.
- **Once-only execution:** Boolean guards on `(week, gameId)` payouts, `(day, gameId)` payouts, `(week, gameId)` dev payouts, `(eventId, milestone, player)` claims, `dailyRolloverExecuted[day]`, and `badgesMintedForDay[day]`.
- **Input & payout validation:** Strict `BPS` sum checks, zero-address/zero-amount checks, duplicate-winner detection, `winnersHash` event logging, and `MAX_SINGLE_WITHDRAWAL` (`1M USDC`) cap.
- **Withdrawal rate limiting:** At most one withdrawal per UTC day per yield pool via `withdrawPrizeYield` / `withdrawDeveloperYield`.

### 12.2 Testing & Internal Review

- **Automated test suite:** `237` test functions across 9 Foundry test files (`ArcadeCore.t.sol`: 100, `ArcadeAllocationManager.t.sol`: 28, `ArcadeEventManager.t.sol`: 25, `AaveYieldStrategy.t.sol`: 23, `ArcadeConfig.t.sol`: 22, `ArcadeBadges.t.sol`: 21, `ConfigPayoutWiring.t.sol`: 6, `AdminRecovery.t.sol`: 6, `AaveYieldStrategyFork.t.sol`: 6).
- **Internal security review:** Documented in `design_docs/security_audit.md` (covering prior critical/high findings such as safe yield-tracking updates via `updateYieldTracking`, gas-bounded event overlap iteration, and `AaveYieldStrategy` withdrawal slippage checks).

### 12.3 Trust Assumptions & Mainnet Hardening Considerations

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

---

## 13. Deployment & Verification

### 13.1 Latest Base Sepolia Testnet Deployment

Recorded in `Deployed_Artifacts/Live/deployment-summary.json` (Chain ID `84532` / `0x14a34`, deployed `2026-12-17T19:12:34.981Z`):

| Component | Address | Notes |
| :--- | :--- | :--- |
| **`ArcadeCore` (Proxy)** | `0x6c1e2b75590a1474b56d7805a4fe50e975e76896` | Primary entry point |
| **`ArcadeCore` (Implementation)** | `0xbf20f7184046e9ef393597130b4116e8fb4ee215` | UUPS logic |
| **`ArcadeBadges` (Proxy)** | `0xe84dccbf381682e1ee7e318c72b61e565b0ad722` | ERC-1155 entry point |
| **`ArcadeBadges` (Implementation)** | `0x027001f6d34d5f0c5cc46712b4b456c1615121d3` | UUPS logic |
| **`ArcadeEventManager`** | `0x25d63f4552ec0687cf7e557872454a22ba309454` | Satellite |
| **`ArcadeAllocationManager`** | `0x860137cccb35c6cdd7c7a527e486980dcbc32deb` | Satellite |
| **`ArcadeConfigManager`** | `0xf1b243e83279250f1dfbd9d2eae707f37401bd4f` | Satellite |
| **`ArcadePayoutAutomation`** | `0x41ead8f887bfdf824bd05252ccda51a9b00cd5e6` | Satellite |

Previously deployed Base Sepolia yield wrapper (`Base_Sepolia/AaveWrapper_deployment.md`):

| Component | Address | Notes |
| :--- | :--- | :--- |
| **`AaveYieldStrategy`** | `0x7bE331001cbeB1FF5E2c73b2B0B7314F57BAaD19` | Verified; wraps Aave V3 Pool `0x8bAB6d1b75f19e9eD9fCe8b9BD338844fF79aE27` (underlying `0xba50Cd2A20f6DA35D788639E581bca8d0B5d4D5f`, `aUSDC` `0x10F1A9D11CDf50041f3f8cB7191CBE2f31750ACC`) |

---

## 14. Roadmap

1. **Security & Mainnet Readiness**
   - Restrict `AaveYieldStrategy.withdraw` (and `deposit`) to the authorized vault/proxy address.
   - Complete an independent external smart contract audit.
   - Transition `DEFAULT_ADMIN_ROLE` and `ADMIN_ROLE` to a multisig with timelock.
   - Decide on optional soulbound transfer restrictions for `ArcadeBadges`.
2. **Protocol Completeness (v2 Satellites)**
   - Re-introduce referrals and `bonusCredits` via a dedicated satellite contract using the already-reserved `ArcadeCoreStorage` slots.
   - Add automated on-chain 30/30/40 yield-interest harvesting and distribution.
   - Add an explicit post-event `sweepUnusedEventFunds` helper to return unclaimed event balances to `treasury`.
   - Replace bounded event-ID scans with an `activeEventByGame` mapping for unbounded scaling.
   - Emit events for admin recovery operations and enforce optional `minWeeklyActivity` gating on developer payouts directly on-chain if desired.
3. **Ecosystem Expansion**
   - Deploy to **Base Mainnet** (`chainId: 8453`) with native Circle USDC and Aave V3 Base.
   - Onboard additional third-party arcade developers and SDK integrations (web, Unity).
   - Introduce additional `IYieldStrategy` adapters (e.g., ERC-4626 vaults, Morpho, Compound).
   - Explore verifiable score proofs (e.g., TEEs or ZK gameplay proofs) to progressively minimize trust in `SCORE_SUBMITTER_ROLE`.

---

## 15. Appendix

### 15.1 Default Protocol Parameters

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

### 15.2 Original Design Doc (`CLAUDE.md`) vs. Current Implementation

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
