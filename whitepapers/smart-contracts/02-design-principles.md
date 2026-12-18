# 2. Design Principles

| Principle | Realization in Code |
| :--- | :--- |
| **No on-chain sorting** | Leaderboards are ranked off-chain; contracts store only best scores per `(period, game, player)` and validate payout arrays up to fixed caps (10 weekly, 5 daily). |
| **Separation of concerns** | `ArcadeCore` owns canonical storage and core state transitions; events, manual allocations, admin config, read views, and batch/yield-aware payouts live in satellite contracts to keep bytecode modular and below EIP-170 (24,576 bytes). |
| **Stable, predictable accounting** | USDC-denominated pools, basis-point (`BPS`, denominator `10,000`) math, dust-free revenue splits, and deterministic 2-decimal-place (whole-cent) rounding for pool allocations. |
| **Upgrade safety** | Dedicated append-only `ArcadeCoreStorage` with a 50-slot `__gap`, ERC-1967 UUPS proxies for stateful core contracts, and CI-enforced storage-layout snapshots. |
| **Defense in depth** | OpenZeppelin `AccessControlUpgradeable`, `ReentrancyGuard`, `SafeERC20`, custom errors, once-only payout flags, withdrawal rate limits, and capped rescue functions. |
