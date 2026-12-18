# 3. System Architecture

Arcade Protocol uses a **hub-and-spoke** smart contract topology anchored by two UUPS-upgradeable proxies (`ArcadeCore` and `ArcadeBadges`) and surrounded by five non-upgradeable companion contracts plus pluggable yield strategies.

## 3.1 Architecture Diagram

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

## 3.2 Contract Inventory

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

## 3.3 Supporting Modules & Internal Libraries

- **Definitions:** `ArcadeConstants`, `ArcadeRoles`, `ArcadeTypes`, `ArcadeErrors` (centralized custom errors for gas-efficient reverts).
- **Active Libraries:** `RevenueSplit`, `PoolAllocation`, `PayoutValidation`, `YieldOperations`, `DailyPoints`, `EventHelpers`, `AccessControlHelpers`.
- **Additional Modular Libraries:** `CreditBurning`, `PayoutExecution`, and `ConfigHelpers` reside in `src/libraries/` as reusable helpers (while `ArcadeCore` currently implements paid-only burning and consolidated payout logic directly to optimize bytecode and inline storage access).
