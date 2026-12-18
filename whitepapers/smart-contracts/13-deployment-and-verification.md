# 13. Deployment & Verification

## 13.1 Latest Base Sepolia Testnet Deployment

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
