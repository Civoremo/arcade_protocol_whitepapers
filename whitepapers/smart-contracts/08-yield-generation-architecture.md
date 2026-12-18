# 8. Yield Generation Architecture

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

## 8.1 Deposit, Withdrawal & Strategy Switching Rules

| Operation | Access Control | Guardrails |
| :--- | :--- | :--- |
| **`depositPrizeYield()` / `depositDeveloperYield()`** | Permissionless | Sweeps entire `prizeReserve` / `developerPool` (`> 0`); uses `forceApprove`; updates `yieldDeposited` and resets liquid pool to `0`. No per-day deposit cap. |
| **`withdrawPrizeYield(amount)` / `withdrawDeveloperYield(amount)`** | `ADMIN_ROLE` or `payoutAutomation` | `nonReentrant`; `amount > 0`; `amount <= MAX_SINGLE_WITHDRAWAL` (`1,000,000 USDC`); **max 1 withdrawal per UTC day** per pool (using `type(uint256).max` sentinel for "never withdrawn"); verifies actual balance delta `>= amount`. |
| **`setPrizeYieldStrategy(addr)` / `setDeveloperYieldStrategy(addr)`** | `ADMIN_ROLE` or `configManager` | If an old strategy is set and `getBalance() > 0`, withdraws the **entire** balance back into `prizeReserve` / `developerPool` and resets `yieldDeposited = 0` before switching. |

## 8.2 Reference Strategy: `AaveYieldStrategy`

`AaveYieldStrategy` connects `ArcadeCore` to **Aave V3**:

- Stores `immutable` references to `aavePool` (`IPool`), `usdc` (`IERC20`), and `aUSDC` (`IAToken`).
- Verifies at construction that `aUSDC.UNDERLYING_ASSET_ADDRESS() == usdc`.
- `deposit(amount)` pulls USDC from `msg.sender`, resets any residual allowance before calling `safeIncreaseAllowance`, and calls `aavePool.supply(usdc, amount, address(this), 0)`.
- `withdraw(amount)` calls `aavePool.withdraw(usdc, amount, msg.sender)` and enforces a minimum received threshold of `99.9%` (`amount * 999 / 1000`) to guard against rounding/liquidity shortfalls.
- `getBalance()` returns `aUSDC.balanceOf(address(this))`, which automatically rebases upward as interest accrues.

## 8.3 Yield Tracking & Distribution Note

`ArcadeConfig.getPrizeYieldEarned()` and `getDeveloperYieldEarned()` compute all-time accrued yield as `max(0, strategy.getBalance() - yieldDeposited)`. When withdrawn, `YieldOperations.updateYieldTracking` safely clamps `yieldDeposited` to `0` whenever `withdrawn > yieldDeposited`, and credits the full withdrawn amount to the respective liquid pool (`prizeReserve` or `developerPool`).

> **Implementation vs. Original Spec:** While the original v1 design doc specified splitting earned yield interest 30/30/40 across treasury, developers, and prizes, the current on-chain implementation keeps withdrawn yield inside its originating pool (`prizeReserve` or `developerPool`) without automatically re-splitting interest. Any cross-pool yield split must be performed operationally or added in a future upgrade.
