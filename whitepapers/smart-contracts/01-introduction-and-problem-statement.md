# 1. Introduction & Problem Statement

Web3 gaming protocols frequently suffer from three structural flaws:

1. **Unsustainable tokenomics.** Games anchored to volatile native ERC-20 tokens often rely on inflationary emissions rather than organic player spend. When speculative demand recedes, prize pools collapse and players leave.
2. **Poor player UX.** Requiring a wallet signature and gas fee for every arcade run destroys the quick-session loop that makes casual and skill-based arcade games engaging.
3. **Opaque, misaligned monetization for developers.** Indie and casual game developers struggle to integrate fair, automated revenue sharing and prize-pool accounting without building custom smart contracts and treasury infrastructure from scratch.

Meanwhile, fully on-chain game execution imposes high latency and computational constraints that are unnecessary for real-time arcade titles, whereas fully off-chain platforms force players and developers to trust an opaque operator with custody of prize funds and payout fairness.

**Arcade Protocol** resolves these tensions with a hybrid design:

- **Stablecoin-native economy:** Players pay and win in USDC. Credits are strictly internal accounting units—not tradable tokens—decoupling gameplay pricing from secondary-market volatility.
- **Deterministic on-chain settlement:** Revenue splits, pool allocations, payout caps, and duplicate-free payout execution are enforced on-chain in `ArcadeCore`.
- **Off-chain gameplay, on-chain anchoring:** Games run at full native speed off-chain, while every session begins with an on-chain `actionId` and scores are anchored back on-chain within strict time windows.
- **Productive idle liquidity:** Both the prize reserve and developer pool can be deployed into external DeFi yield protocols (such as Aave V3) between payout cycles.
- **Gasless play sessions:** A single, time-limited relayer approval (up to 7 days) lets players start games without signing or paying gas on each run.
- **Built-in developer alignment:** Developers receive an automatic 30% share of every credit burned on their games (in `NORMAL` and `DAILY` modes), settled directly to their wallet each week.
