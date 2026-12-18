# Appendix A: Key Configurable Defaults & Constants

| Parameter | Default Value | Configurable? | Notes |
| --- | --- | --- | --- |
| `BPS_DENOMINATOR` | `10,000` | No (constant) | 100% in basis points |
| `treasuryShareBPS` | `3,000` (30%) | Yes (`setRevenueSplits`) | Transferred immediately on `buyCredits` |
| `developerShareBPS` | `3,000` (30%) | Yes (`setRevenueSplits`) | Added to `developerPool`; auto-allocated on burn |
| `prizeShareBPS` | `4,000` (40%) | Yes (`setRevenueSplits`) | Added to `prizeReserve`; auto-allocated on burn |
| `weeklyPayoutShares` | `[3000, 2000, 1500, 1000, 800, 600, 400, 300, 200, 200]` | Yes (`setWeeklyPayoutShares`) | Top 10 ranks (sums to 10,000 BPS) |
| `dailyPayoutShares` | 5-element BPS array | Yes (`setDailyPayoutShares`) | Top 5 ranks |
| `dailyPoints` (1st–5th) | `10, 7, 5, 3, 1` | Yes (`setDailyPoints`) | Player of the Day cumulative points |
| `minWeeklyActivity` | `10` paid credits | Yes (`setMinWeeklyActivity`) | Per `(week, gameId)` for weekly payouts |
| `creditSymbol` / `creditDecimals` | `ARC` / `0` | Configured on-chain | Internal accounting unit, non-transferable |
| `USDC_DECIMALS` | `6` | ERC-20 standard | Circle USDC (or `MockUSDC` on Anvil) |
| `RELAYER_APPROVAL_DURATION` | `86,400s` (24 hours) | Per approval (max 7d in design) | Revocable anytime via `revokeRelayer()` |
| `SESSION_POLL_INTERVAL` | `7,000 ms` (7s) | Frontend constant | Heartbeat until session & submission terminal |
| `Auto-Closure Worker` | `30s` interval | Backend config | Closes sessions past `maxSessionDuration` |
| `EIP-712` Expiry | `300s` (5 minutes) | Frontend/backend | UUID v4 nonces |
| `RELAYER_RATE_LIMIT_PER_HOUR` | `20` tx/wallet/hour | Backend env | Protects relayer gas budget |
| `MockUSDC` Mint / Cap | `100` / `1,000` USDC | Frontend constant (Anvil only) | Hidden on Base Sepolia |
