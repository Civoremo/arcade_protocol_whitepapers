# 11. Access Control, Governance & Upgradeability

## 11.1 Role Matrix

Roles are defined in `ArcadeRoles` using OpenZeppelin `AccessControl` / `AccessControlUpgradeable`:

| Role | Contracts | Capabilities |
| :--- | :--- | :--- |
| **`DEFAULT_ADMIN_ROLE`** | All `AccessControl` contracts | Grants and revokes all other roles. |
| **`ADMIN_ROLE`** | `ArcadeCore`, `ArcadeBadges`, `ArcadeEventManager`, `ArcadeAllocationManager`, `ArcadeConfigManager` | UUPS upgrades (`_authorizeUpgrade`), game registry, protocol parameters, yield strategy switching, yield withdrawals, event/milestone setup, prize pool seeding, badge upgrade config & URI, token rescue, and ledger sync. |
| **`SCORE_SUBMITTER_ROLE`** | `ArcadeCore` | `submitScore`, `submitEventScore`, `submitScoreMeta`. |
| **`PAYOUT_EXECUTOR_ROLE`** | `ArcadeCore`, `ArcadePayoutAutomation`, `ArcadeAllocationManager` | Single/batch/yield-aware player payouts, weekly developer payouts, proportional pool allocation, prize pool seeding. |
| **`BADGE_MINTER_ROLE`** | `ArcadeBadges` | `mintBadge`. |
| **Registered Satellite Addresses** | `ArcadeCore` | `eventManager`, `allocationManager`, `configManager`, and `payoutAutomation` are allowlisted via `AccessControlHelpers` to invoke internal hooks on `ArcadeCore`. |

## 11.2 Upgradeability & Storage Safety

- `ArcadeCore` and `ArcadeBadges` are deployed behind OpenZeppelin `ERC1967Proxy` contracts.
- `_authorizeUpgrade` on both contracts is restricted to `ADMIN_ROLE`.
- `ArcadeCoreStorage` keeps all storage variables in strict append-only order with a `uint256[50] private __gap`.
- Continuous integration (`.github/workflows/ci.yml`) automatically runs:
  1. `forge build --sizes` (using `FOUNDRY_PROFILE=size` to enforce the EIP-170 24,576-byte limit).
  2. `python3 scripts/check-storage-layout.py` against `.storage-layout/ArcadeCore.json`.
  3. `forge test --no-match-path "test/fork/*"`.

## 11.3 Admin Recovery & Token Migration Helpers

To support safe operational migrations (such as switching `payoutToken` from mock USDC to Circle USDC), `ArcadeCore` includes `ADMIN_ROLE`-only recovery functions (added without altering storage layout):

- `rescueERC20(token, to, amount)` (`nonReentrant`): If `token == payoutToken`, strictly caps withdrawals to `balanceOf(this) - (prizeReserve + developerPool)`. Non-payout tokens (e.g., deprecated tokens or accidental transfers) can be rescued in full.
- `adminSetLiquidPools`, `adminSetWeeklyPrizePool`, `adminSetDailyPrizePool`, `adminSetWeeklyDeveloperPool`, `adminSetEventPrizePool`: Direct ledger reconciliation helpers (no token transfers). *Note: Events on these helpers are omitted to stay under the EIP-170 bytecode limit; all calls remain recorded in on-chain transaction history.*
