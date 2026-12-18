# 10. Badges & Reputation NFTs

`ArcadeBadges` is a UUPS-upgradeable **ERC-1155** contract designed for cosmetic and reputation achievements (daily/weekly podiums, global "Player of the Day", and event recognition).

- **Minting:** `mintBadge(to, badgeId, amount)` is restricted to `BADGE_MINTER_ROLE` (granted to the backend/automation and/or `ArcadeCore`).
- **Burn-to-Upgrade Linear Ladders:** Players call `upgradeBadge(player, fromBadgeId, toBadgeId, amount)` directly (`msg.sender == player`). The contract burns `burnAmount * amount` of `fromBadgeId` and mints `amount` of `toBadgeId` at zero protocol fee (gas only).
- **Upgrade Configuration:** `ADMIN_ROLE` registers allowed paths via `setUpgradeConfig(fromBadgeId, toBadgeId, burnAmount)` with `1 <= burnAmount <= 1000`.
- **Metadata:** Managed via `setBaseURI(baseURI_)` (`ADMIN_ROLE`).

## Reference Testnet Ladder (`config.testnet.json`)

| From Tier (ID) | To Tier (ID) | Burn Ratio (per 1 target) |
| :--- | :--- | :---: |
| Bronze (`1`) | Silver (`2`) | `10` |
| Silver (`2`) | Gold (`3`) | `5` |
| Gold (`3`) | Platinum (`4`) | `3` |
| Platinum (`4`) | Diamond (`5`) | `2` |

*(Note: `ArcadeBadges` inherits standard `ERC1155Upgradeable` without overriding `_update` to block transfers. While positioned as cosmetic/reputation items, badges are currently transferable ERC-1155 tokens on-chain unless a soulbound restriction is added in a future upgrade.)*
