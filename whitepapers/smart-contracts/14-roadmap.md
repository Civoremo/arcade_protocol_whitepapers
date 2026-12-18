# 14. Roadmap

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
