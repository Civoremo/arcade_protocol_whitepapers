# 9. Multi-Chain Architecture

Arcade Protocol enforces strict chain isolation (`RFC R10.1–R10.4`):

- Leaderboards, prize pools, developer pools, sessions, and payouts are **completely isolated per chain**.
- The same wallet address on two different chains is treated as two **distinct identities**.
- Submission workers, BullMQ queues, indexer loops, and RPC clients are instantiated per chain.
- `chain_id` is persisted on every authoritative table and included in EIP-712 domains and `planHash` preimages.

## Configured & Supported Networks

| Network | `chain_id` | Default `maxReorgDepth` | Default `finalizationBlocks` | Default Indexer Block Tag | Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Ethereum Mainnet | `1` | `7` | `12` | `finalized` | Spec launch target; configured |
| Polygon | `137` | `128` | `128` | `finalized` | Spec launch target; configured |
| Arbitrum One | `42161` | `1` | `1` | `finalized` | Spec launch target; configured |
| Base Sepolia | `84532` | `1` | `1` | `latest` | Active testnet; configured |
| Local Anvil | `31337` | `1` | `1` | `latest` | Local development; configured |

*(Additionally, `block-tag.ts` recognizes Ethereum Sepolia `11155111`, Arbitrum Sepolia `421614`, and OP Sepolia `11155420` for `latest`-crawl behavior.)*

Each chain configures its own primary + fallback RPC URLs (with automatic failover in `BlockchainClient`), contract addresses, USDC address, `Multicall3` address, `gasPriceMultiplier` (default `1.2`), `maxGasPrice`, and `previewExpiryBlocks` (default `10`). Adding or removing chains in production requires governance approval and a full audit trail.
