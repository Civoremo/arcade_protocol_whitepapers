# Arcade Protocol Whitepaper

**A Yield-Generating, USDC-Native On-Chain Arcade Protocol on Base**

| Field | Value |
| :--- | :--- |
| **Version** | 1.0 (Aligned with current repository implementation) |
| **Date** | December 18, 2026 |
| **Target Network** | Base (Ethereum L2 — Mainnet `8453`, Sepolia `84532`) |
| **Settlement Asset** | Configurable ERC-20 (USDC, 6 decimals) |
| **Upgrade Pattern** | UUPS (EIP-1822 / ERC-1967) |
| **Compiler** | Solidity `^0.8.20` (`solc 0.8.24`, EVM `cancun`, `via_ir`) |

---

## Abstract

Arcade Protocol is a modular, upgradeable, USDC-settled arcade infrastructure built on Base. It pairs off-chain gameplay—preserving low-latency player experience and compatibility with web and native game engines (such as Unity)—with transparent, verifiable on-chain accounting for credits, sessions, revenue splits, prize pools, developer compensation, yield generation, and ERC-1155 achievement badges.

Rather than introducing a volatile speculative token, Arcade Protocol denominates all value flows in USDC and uses non-transferable, non-refundable internal credits for gameplay. Revenue from every credit purchase is deterministically split at the point of sale across the protocol treasury (30%), the developer pool (30%), and the prize reserve (40%). Idle prize and developer reserves can be routed into pluggable yield strategies—implemented first via an Aave V3 wrapper—so capital earns yield while awaiting weekly and daily payouts. To eliminate wallet friction during active play, the protocol provides a native, time-bounded relayer approval system enabling gasless session starts and score submissions with sequential nonce replay protection.

This whitepaper documents the Arcade Protocol's motivation, architecture, economic model, gameplay and competition mechanics, yield system, gasless execution layer, badge progression, governance and security model, and known trade-offs, strictly grounded in the repository's implemented smart contracts.

---

## Table of Contents

1. [Introduction & Problem Statement](./01-introduction-and-problem-statement.md)
2. [Design Principles](./02-design-principles.md)
3. [System Architecture](./03-system-architecture.md)
4. [Economic & Monetary Model](./04-economic-and-monetary-model.md)
5. [Games, Play Modes & Session Lifecycle](./05-games-play-modes-and-session-lifecycle.md)
6. [Competitions, Payouts & Developer Rewards](./06-competitions-payouts-and-developer-rewards.md)
7. [Special Events & Milestone Rewards](./07-special-events-and-milestone-rewards.md)
8. [Yield Generation Architecture](./08-yield-generation-architecture.md)
9. [Gasless Transactions & Session Relayers](./09-gasless-transactions-and-session-relayers.md)
10. [Badges & Reputation NFTs](./10-badges-and-reputation-nfts.md)
11. [Access Control, Governance & Upgradeability](./11-access-control-governance-and-upgradeability.md)
12. [Security Model, Trust Assumptions & Known Limitations](./12-security-model-trust-assumptions-and-known-limitations.md)
13. [Deployment & Verification](./13-deployment-and-verification.md)
14. [Roadmap](./14-roadmap.md)
15. [Appendix](./15-appendix.md)
