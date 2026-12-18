# 2. Economic Model & On-Chain Protocol Layer

Arcade Protocol is a **USDC-denominated** arcade deployed across EVM-compatible networks. The backend interacts with a modular suite of smart contracts whose ABIs live in `packages/shared/src/contracts/abis/`:

| Contract | Role |
| :--- | :--- |
| `ArcadeCore` | Main protocol contract (UUPS upgradeable, `ArcadeCoreStorage`). Manages credits, game starts, score submissions, pools, referrals, yield pointers, and meta-transactions. |
| `ArcadeBadges` | ERC-1155 badge NFT contract (UUPS upgradeable) with role-gated minting and a burn-to-upgrade linear ladder. |
| `ArcadePayoutAutomation` | Executes batched player payouts, weekly developer payouts, and `*WithYield` flows that withdraw from yield vaults and re-deposit leftover reserves. |
| `ArcadeEventManager` | Manages special limited-time events, event pools, and player milestone claims. |
| `ArcadeAllocationManager` | Manages prize and developer pool allocations. |
| `ArcadeConfig` / `ArcadeConfigManager` | Protocol-wide parameters (credit conversion rate, payout share tables, revenue splits, daily points, `minWeeklyActivity`). |
| `AaveYieldStrategy` (`IYieldStrategy`) | Yield adapter generating passive returns on idle prize reserves and developer pools. |
| `Multicall3` | Canonical batching contract used by governance to simulate and execute atomic multi-call payout/admin bundles. |

## 2.1 Credit Lifecycle & Revenue Split

Players acquire **non-transferable, non-refundable** credits by calling `buyCredits(uint256 usdcAmount, address referrer)`:

```text
credits = (usdcAmount * creditsPerUSDC) / (10 ** usdcDecimals)
```

For example, with `creditsPerUSDC = 10` and USDC (`6` decimals), `1 USDC` (`1_000_000`) mints `10` paid credits. On every purchase, USDC is split across three buckets (configurable via `RevenueSplitsSet`):

```text
100% USDC Purchase
 ├── 30% ──► Treasury        (transferred immediately)
 ├── 30% ──► Developer Pool  (distributed weekly to game studios)
 └── 40% ──► Prize Reserve   (funds player competitions; yield-bearing)
```

> **Note on Bonus Credits:** Earlier contract iterations tracked referral bonus credits alongside paid credits. In the current `startGame` contract flow, bonus-credit burning has been removed: all play modes burn **paid credits only**, and only paid credits count toward prize and developer pool weighting. Referrals continue to be indexed (`referrals`, `referral_counts`, `first_purchases`) for attribution and rewards.

## 2.2 Play Modes & Automatic Pool Allocation

To begin a run, a player (or approved gasless relayer) calls `startGame(uint256 gameId, PlayMode mode)`, which burns the game's `creditCost` and emits `GameStarted(player, gameId, actionId, mode)`:

| Mode | Enum | Competition Window | Prize Pool Allocation | Developer Pool Allocation |
| :--- | :---: | :--- | :--- | :--- |
| `NORMAL` | `0` | Weekly (Thu–Wed UTC) | `weeklyPrizePools[week][gameId]` | `weeklyDeveloperPools[week][gameId]` |
| `DAILY` | `1` | Daily (00:00–23:59 UTC) | `dailyPrizePools[day][gameId]` | `weeklyDeveloperPools[week][gameId]` |
| `EVENT` | `2` | Bounded event period | `eventPrizePools[eventId]` | *None* (events use separate pools) |

When credits are burned, the contract automatically allocates the corresponding USDC value from the reserves:

```text
prizeAllocation = (paidCreditsBurned * 10**usdcDecimals * PRIZE_SHARE_BPS)     / (creditsPerUSDC * 10_000)
devAllocation   = (paidCreditsBurned * 10**usdcDecimals * DEVELOPER_SHARE_BPS) / (creditsPerUSDC * 10_000)
```

At default rates (`10 credits/USDC`, 40% prize, 30% developer), burning `1` credit allocates **0.04 USDC** to the active prize pool and **0.03 USDC** to the game's weekly developer pool (for `NORMAL` and `DAILY` modes). Weekly payouts also enforce a minimum activity threshold (`minWeeklyActivity`, default `10` paid credits/week per game); games below this threshold are skipped rather than retried.

## 2.3 Yield Management

Idle USDC sitting in `prizeReserve` and `developerPool` can be deployed into an `IYieldStrategy` (such as `AaveYieldStrategy`). Because `ArcadeCore.depositPrizeYield()` and `depositDeveloperYield()` are public, once-daily idempotent functions, `payout-service` runs a scheduled daily sweep (`yield-deposit.ts`) with the following safeguards:

- Skips when no strategy is configured or when the balance is below `YIELD_DEPOSIT_MIN_AMOUNT` (default `1_000_000` = `1 USDC`).
- Simulates every deposit via `staticCall` first; reverts such as "already deposited today" are treated as a clean `not_due` skip.
- Serializes transactions through the shared `withExecutorLock` mutex so sweeps cannot race payouts for the same signer nonce.
- Supports an immediate kill switch (`YIELD_DEPOSIT_ENABLED=false`).

## 2.4 Daily Points, Events & ERC-1155 Badges

- **Daily Points & Rollover:** Top 5 daily finishers receive configurable points (defaults: `10, 7, 5, 3, 1`). At UTC day boundaries, `rollover-service` calls `rolloverDay()` idempotently.
- **Special Events:** Events cannot overlap for the same game and combine admin-seeded and auto-allocated prize pools. Players earn milestone rewards (`EventMilestoneAdded`, `EventMilestoneClaimed`) via `event-claim-service`.
- **ArcadeBadges (ERC-1155):** The backend (`BADGE_MINTER_ROLE`) mints achievement badges via `mintBadge(to, badgeId, amount)`. Players can burn lower-tier badges to mint higher tiers via `upgradeBadge` according to on-chain `upgradeConfigs` (e.g., `10 × L1 → 1 × L2`).
