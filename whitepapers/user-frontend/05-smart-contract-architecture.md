# 5. Smart Contract Architecture

## 5.1 Contract Suite

To stay below EVM bytecode size limits and cleanly separate responsibilities, `ArcadeCore` delegates specialized logic to non-upgradeable helper contracts and internal libraries:

| Contract | Pattern | Responsibility |
| --- | --- | --- |
| `ArcadeCore` | UUPS Upgradeable | Core entry point: `buyCredits`, `startGame`, `startGameMeta`, `submitScore`, `submitScoreMeta`, relayer approvals, payouts, yield hooks, `rolloverDay`, game registry (`addGame`/`updateGame`) |
| `ArcadeCoreStorage` | Inherited Storage | Isolated state layout preserving upgrade safety across UUPS implementations |
| `ArcadeBadges` | UUPS Upgradeable (ERC-1155) | Achievement badge NFTs with burn-to-upgrade crafting (`upgradeBadge`, `upgradeConfigs`) |
| `ArcadeEventManager` | Non-upgradeable Helper | Time-bounded event creation (`setEvent`), milestone setup (`addEventMilestone`), and claims (`claimEventMilestone`) |
| `ArcadeAllocationManager` | Non-upgradeable Helper | Manual weekly/daily prize pool allocation and `seedPrizePool` |
| `ArcadeConfigManager` | Non-upgradeable Helper | Delegates admin configuration updates (splits, shares, points, conversion rate, yield strategies, payout token, treasury) to `ArcadeCore` |
| `ArcadeConfig` | Read-Only View | Aggregated view getters for splits, payout shares, points, yield balances/earnings, and event/milestone data |
| `ArcadePayoutAutomation` | Non-upgradeable Helper | Single, batch, and yield-aware payout execution for weekly/daily players and weekly developers |
| `ArcadeAutomation` | Automation Adapter | Chainlink Automation integration for scheduled rollovers and payouts (per contract docs) |
| `AaveYieldStrategy` | Strategy (`IYieldStrategy`) | Aave V3 USDC ↔ `aUSDC` yield wrapper |

Internal libraries (`AccessControlHelpers`, `ConfigHelpers`, `CreditBurning`, `EventHelpers`, `PayoutExecution`, `PayoutValidation`, `PoolAllocation`, `DailyPoints`, `RevenueSplit`, `YieldOperations`) encapsulate validation and accounting math.

## 5.2 Key On-Chain Roles

Defined in `ArcadeRoles` (using OpenZeppelin `AccessControlUpgradeable`):

| Role | Primary Capabilities |
| --- | --- |
| `ADMIN_ROLE` | Add/update games, modify configuration (or via `ArcadeConfigManager`), create/update events, withdraw yield, change payout token, override pool accounting (`adminSet*`), `rescueERC20`, and execute UUPS upgrades (`upgradeToAndCall`) |
| `SCORE_SUBMITTER_ROLE` | Call `submitScore`, `submitEventScore`, and `submitScoreMeta` (may submit on behalf of any player-approved relayer) |
| `BADGE_MINTER_ROLE` | Call `ArcadeBadges.mintBadge` |
| `PAYOUT_EXECUTOR_ROLE` | Execute weekly/daily payouts and manual pool allocations (typically Chainlink Automation or backend payout service) |

## 5.3 Badges & Progression (`ArcadeBadges`)

`ArcadeBadges` implements ERC-1155 multi-token badges with configurable burn-to-upgrade crafting:

- **Minting:** Triggered during daily operations (`mintBadges(day)` is idempotent per day via `badgesMintedForDay[day]`) or directly by `BADGE_MINTER_ROLE`.
- **Upgrading:** Players call `upgradeBadge(player, fromBadgeId, toBadgeId, amount)` to burn `upgradeConfigs[fromBadgeId][toBadgeId] * amount` source badges and mint `amount` target badges (e.g., burn 10 × L1 → mint 1 × L2).

## 5.4 Upgradeability & Emergency Controls

- `ArcadeCore` and `ArcadeBadges` use the **UUPS (Universal Upgradeable Proxy Standard)** pattern; all new storage slots must be appended to `ArcadeCoreStorage`.
- `ArcadeCore` includes operational recovery functions: `rescueERC20(token, to, amount)` and `adminSet*` pool setters (`adminSetWeeklyPrizePool`, `adminSetDailyPrizePool`, `adminSetEventPrizePool`, `adminSetWeeklyDeveloperPool`, `adminSetLiquidPools`), used during clean-slate migrations (e.g., migrating from mock USDC to Circle USDC on testnet).

## 5.5 Network Configuration

| Environment | Network | Chain ID | Payout Token | RPC / Hosting |
| --- | --- | --- | --- | --- |
| **Local Dev** | Anvil | `31337` | `MockUSDC` (mintable in UI) | `http://127.0.0.1:8545` (fallback `localhost:8545`) |
| **Testnet** | Base Sepolia | `84532` | Circle testnet USDC (6 dec) | `https://sepolia.base.org` (or custom RPC env) |
| **Production Target** | Base Mainnet | `8453` | Circle USDC (6 dec) | Planned target for low-fee L2 settlement |
