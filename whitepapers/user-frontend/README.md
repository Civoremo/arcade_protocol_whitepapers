# Arcade Protocol (PrizeCadia)

## Technical Whitepaper

- **Version:** 1.0 (Protocol v1 / v3.2.x Contract Suite & v2 Platform Roadmap)
- **Date:** December 2026
- **Product Interface:** [PrizeCadia.xyz](https://prizecadia.xyz)
- **Target Settlement Layer:** Base (EVM Layer 2; currently deployed/configured for Base Sepolia `84532` and local Anvil `31337`)
- **Settlement Asset:** USDC (ERC-20, 6 decimals)

> **Scope & Status Note:** This whitepaper synthesizes the current implementation of the `Arcade_Protocol_User_FE` repository, its compiled smart contract ABIs (`src/abis/`), integration guides, gasless design documentation, and the cross-repo v2 developer platform plan. Where older repository documents diverge from the live codebase and ABIs, this document reflects the active code and latest ABIs (see [Appendix B](./appendix-b-documentation-reconciliation-note.md)). Planned or feature-flagged **v2** capabilities are explicitly labeled throughout.

---

## Abstract

Arcade Protocol is a USDC-denominated, hybrid on-chain arcade infrastructure powering **PrizeCadia**. Players purchase non-transferable, non-refundable play credits (`ARC`) using USDC, burn credits to enter competitive runs, compete on periodic per-game leaderboards, and earn automated USDC payouts and upgradeable ERC-1155 achievement badges. Every credit purchase splits revenue deterministically on-chain across the protocol treasury (30%), a developer pool (30%), and a yield-eligible prize reserve (40%), while every credit burn automatically allocates the corresponding prize and developer shares to the specific game and period being played.

To balance financial transparency with responsive arcade gameplay, Arcade Protocol separates **value settlement** (on-chain, verifiable, idempotent) from **game execution and verification** (off-chain, low-latency, backend-authoritative). Session-based relayer approvals eliminate per-run gas prompts on Layer 2, while EIP-712 typed-data signatures, replay-seed pinning, and deterministic input-tape verification prevent client-side score manipulation. An additive **v2 developer platform** extends the protocol from hand-integrated titles to a versioned registry supporting sandboxed, deterministic WebAssembly (WASM) score verifiers so third-party developers can publish and upgrade new arcade genres without modifying backend verifier deployments.

---

## Table of Contents

1. [Executive Summary](./01-executive-summary.md)
2. [Product & Ecosystem Overview](./02-product-and-ecosystem-overview.md)
3. [System Architecture](./03-system-architecture.md)
4. [Tokenomics & Protocol Economics](./04-tokenomics-and-protocol-economics.md)
5. [Smart Contract Architecture](./05-smart-contract-architecture.md)
6. [Gameplay Session Lifecycle & Gasless UX](./06-gameplay-session-lifecycle-and-gasless-ux.md)
7. [Score Integrity, Anti-Cheat & Security Model](./07-score-integrity-anti-cheat-and-security-model.md)
8. [Developer Platform & v2 Roadmap](./08-developer-platform-and-v2-roadmap.md)
9. [Conclusion](./09-conclusion.md)
- [Appendix A: Key Configurable Defaults & Constants](./appendix-a-key-configurable-defaults-and-constants.md)
- [Appendix B: Documentation Reconciliation Note](./appendix-b-documentation-reconciliation-note.md)
