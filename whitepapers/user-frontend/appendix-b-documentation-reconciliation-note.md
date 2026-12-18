# Appendix B: Documentation Reconciliation Note

Because this repository spans multiple iterations of the protocol, a few legacy markdown files contain outdated statements. This whitepaper resolves those in favor of the active source code and compiled ABIs:

- **Frontend Framework:** `CLAUDE.md` outlines an earlier SvelteKit + ethers.js v6 design; the actual application (`package.json`, `src/`) is **Next.js 14 (App Router), React 18, `wagmi` v2, `viem` v2, Zustand, and React Query**.
- **Weekly Window Alignment:** `CLAUDE.md` mentions Monday 00:00 UTC; the actual contract (`block.timestamp / 1 weeks`) and `src/lib/utils/period-utils.ts` align weeks to **Thursday 00:00 UTC → Wednesday 23:59:59 UTC**.
- **Bonus Credits & Referrals:** `Contract_Flow_Summary_Doc.md` still documents bonus credits and referrals; `06_Smart_Contract_Docs.md` and `src/abis/ArcadeCore.json` confirm both have been removed (storage slots and `setReferralReward` stub retained only for UUPS upgrade compatibility).
- **Yield Events & Strategies:** `ArcadeCore` uses **separate** prize and developer yield strategies and emits consolidated v3.2.x events (`YieldDeposited`, `YieldWithdrawn`, `YieldStrategySet` with `bool isPrize`), superseding older single-strategy / 6-event documentation.
