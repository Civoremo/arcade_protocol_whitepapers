# 2. Product & Ecosystem Overview

## 2.1 Brand vs. Protocol

- **Arcade Protocol** is the underlying smart contract suite, indexing/validation backend, and EIP-712 signing domain (`Arcade Protocol - Game Session`).
- **PrizeCadia** (`prizecadia.xyz`) is the user-facing arcade web application built on Arcade Protocol, styled as a modern dark-mode cabinet interface (`Games`, `Leaderboards`, `Activity`).

## 2.2 Ecosystem Participants

| Participant | Primary Role | Incentives / Controls |
| --- | --- | --- |
| **Players** | Connect wallet, buy `ARC` credits with USDC, optionally approve relayer, play runs, view leaderboards & payouts, collect/upgrade badges | Transparent USDC prizes, low-friction gameplay, verifiable on-chain scores and `winnersHash` payouts |
| **Game Developers** | Build games (e.g., `arcade-2d-v1` static packages), submit builds/rules/verifiers, ship updates | Automatic 30% revenue share on every paid credit burned in their games (NORMAL/DAILY), settled weekly in USDC |
| **Protocol Treasury** | Receives 30% of every credit purchase immediately upon `buyCredits` | Funds protocol infrastructure, relayer gas sponsorship, and development |
| **Backend & Relayer** | Indexes chain events, manages sessions, runs RNG/validation/replay workers, sponsors meta-transactions, submits scores and payouts | Role-restricted wallets (`SCORE_SUBMITTER_ROLE`, `PAYOUT_EXECUTOR_ROLE`, `BADGE_MINTER_ROLE`) plus user-approved relayer |
| **Admin / Governance** | Registers/updates games, tunes BPS parameters, manages events & yield strategies, upgrades UUPS contracts, reviews developer submissions | `ADMIN_ROLE` and `ArcadeConfigManager` (see [Section 7.5](./07-score-integrity-anti-cheat-and-security-model.md#75-trust-assumptions-governance--risk-disclosures)) |

## 2.3 Competition Modes & Epoch Windows

`ArcadeCore` supports three `PlayMode` values (all burning `paidCredits` only):

| Mode | Enum | Competition Scope | Leaderboard & Rewards | Pool Funding |
| --- | --- | --- | --- | --- |
| **NORMAL** | `0` | Weekly per game | Top 10 winners (default 30%→2% split); requires `minWeeklyActivity` (default 10 credits/week) | Auto-allocated from `prizeReserve` on burn + optional manual allocation/seeding |
| **DAILY** | `1` | Daily per game | Top 5 winners (configurable BPS); no min activity; awards **Player of the Day** points (defaults: 10, 7, 5, 3, 1) | Auto-allocated from `prizeReserve` on burn + optional manual allocation/seeding |
| **EVENT** | `2` | Time-bounded special event per game | Non-overlapping window; replaces NORMAL when active; score-threshold milestone claims (`claimEventMilestone`) after `endTime` | Admin-seeded `poolAmount` + auto-allocated `eventPrizePools[eventId]` |

**Contract-Aligned Time Windows:** Both `ArcadeCore` and the frontend (`period-utils.ts`) derive integer period IDs directly from Unix timestamps:

- **Contract Day:** `floor(timestamp / 86400)` — **00:00:00 UTC → 23:59:59 UTC**.
- **Contract Week:** `floor(timestamp / 604800)` — **Thursday 00:00:00 UTC → Wednesday 23:59:59 UTC** (aligned to Unix epoch, Thursday Jan 1, 1970).

> Note: Frontend mode visibility flags (`NEXT_PUBLIC_SHOW_WEEKLY`, `NEXT_PUBLIC_SHOW_DAILY`) control which modes are surfaced in navigation and homepage views. In `DAILY` mode, burned credits also increment `weeklyPaidCreditsUsed` for weighting, though daily scores do **not** update `weeklyHighScore`.

## 2.4 Live Game Runtime Paths

The player frontend routes each `gameId` to one of three execution surfaces:

1. **Backend RNG (`GameOnePlayArea` — `gameId === "1"`):** Instant-result games such as *RNG Game* (draws an integer from 1 to 999,999). A backend RNG worker generates the result and submits the score automatically; the frontend animates a slot-style reel display and polls until finalization.
2. **Unity WebGL (`UnityGamePlayArea` — `gameId === "2"`):** Legacy WebGL builds such as *Avalanche* (a tetraminos puzzle game with 300s gameplay and 360s max session duration). Compressed `.wasm.gz`, `.framework.js.gz`, and `.data.gz` assets are served with explicit `Content-Encoding: gzip`, decompressed MIME types, and immutable `Cache-Control` headers via Next.js middleware and response headers.
3. **Registry / Developer Games (`GameHostPlayArea` — `game.registry.playUrl` with `scoreMode === "replay"`):** Static HTML5/2D packages published through the developer portal and hosted on the dedicated Arcade play CDN (`*.arcadeprotocol.app`). Runs inside a sandboxed `<iframe>` communicating over the `arcade-2d-v1` `postMessage` bridge.
