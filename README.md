# Arcade Protocol Whitepapers

**Arcade Protocol** is a USDC-denominated, hybrid on-chain arcade infrastructure built for **Base** (EVM Layer 2), powering [PrizeCadia](https://prizecadia.xyz). It pairs low-latency off-chain gameplay and authoritative verification with transparent, deterministic on-chain settlement for play credits (`ARC`), revenue splits, prize pools, developer payouts, yield generation, and ERC-1155 achievement badges.

## Technical Whitepaper Suite

This documentation is organized into three companion whitepapers, each aligned with a layer of the live protocol implementation:

1. [**User Frontend & Platform**](./whitepapers/user-frontend/README.md) — Product overview (PrizeCadia), ecosystem participants, competition modes (`NORMAL`, `DAILY`, `EVENT`), session lifecycle, gasless UX, anti-cheat overview, and the v2 developer platform roadmap.
2. [**Backend Architecture**](./whitepapers/backend/README.md) — Off-chain execution and verification services (`v3.2.x` specification), 60 Hz anti-cheat, RNG and deterministic WASM replay verification, canonical ordering and reorg-aware indexing, payout computation, and isolated third-party game hosting.
3. [**Smart Contracts & Economics**](./whitepapers/smart-contracts/README.md) — Hub-and-spoke UUPS contract architecture (`ArcadeCore`, `ArcadeBadges`, and companion contracts), USDC-native credit accounting and 30% / 30% / 40% revenue splits, Aave V3 yield strategies, gasless relayer approvals, governance, and security model.
