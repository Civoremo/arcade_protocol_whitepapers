# 5. Games, Play Modes & Session Lifecycle

## 5.1 Game Registry

Games are registered and updated by `ADMIN_ROLE` using a minimal on-chain struct; display metadata (title, artwork, descriptions, binary URLs) lives off-chain:

```solidity
struct Game {
    bool active;
    uint256 creditCost;
    address developerWallet;
}
```

- `addGame(gameId, creditCost, developerWallet)` creates an active game (rejects already-active IDs and zero developer addresses).
- `updateGame(gameId, active, creditCost, developerWallet)` toggles status, adjusts cost, or updates the developer payout wallet.
- Inactive games cannot be started (`onlyActiveGame` reverts with `GameNotActive`).

## 5.2 Play Modes

Arcade Protocol defines three `PlayMode` values with distinct competitive and economic behavior:

| Mode | Credits Burned | Credit Activity Counters Updated | Prize Pool Target | Dev Pool Target | High Score Updated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`NORMAL`** | `paidCredits` | `weeklyPaidCreditsUsed` | `weeklyPrizePools[week][gameId]` | `weeklyDeveloperPools[week][gameId]` | `weeklyHighScore` |
| **`DAILY`** | `paidCredits` | `weeklyPaidCreditsUsed` & `dailyPaidCreditsUsed` | `dailyPrizePools[day][gameId]` | `weeklyDeveloperPools[week][gameId]` | `dailyHighScore` |
| **`EVENT`** | `paidCredits` | `weeklyPaidCreditsUsed`* | `eventPrizePools[eventId]` | *None* | `bestEventScore` |

**Hybrid `DAILY` Model:** Daily plays contribute economically to the game's weekly activity and developer pool (helping games reach `minWeeklyActivity`), but **do not** write to `weeklyHighScore`. Weekly leaderboards remain strictly `NORMAL`-mode competition.

*\*Note on `EVENT` mode:* In `ArcadeCore._startGame`, `weeklyPaidCreditsUsed[week][gameId]` is incremented whenever `paidCreditsBurned > 0` across all modes, while automatic developer allocation is explicitly skipped for `EVENT`. Also, enforcing that an active event replaces `NORMAL` play is handled at the application/frontend layer; `ArcadeCore` itself does not revert `NORMAL` starts during an event.

## 5.3 Time Periods, Sessions & Score Submission

Time periods are derived deterministically from Unix `block.timestamp`:

$$
\text{week} = \left\lfloor \frac{\text{block.timestamp}}{604{,}800} \right\rfloor, \qquad \text{day} = \left\lfloor \frac{\text{block.timestamp}}{86{,}400} \right\rfloor
$$

1. **Session Start:** Calling `startGame(gameId, mode)` (or `startGameMeta` via a relayer) burns `creditCost` credits, performs allocations, mints a sequential `actionId` (from `actionIdCounter` for `NORMAL`/`DAILY`, or `eventActionIdCounter` for `EVENT`), and stores:
   ```solidity
   struct Action {
       address player;
       uint256 gameId;
       uint256 week;
       uint256 day;
       PlayMode mode;
   }
   ```
2. **Off-Chain Gameplay:** The player plays the session in the game client (web/Unity) linked to `actionId`.
3. **Score Submission:** A backend service holding `SCORE_SUBMITTER_ROLE` submits the verified score:
   - `submitScore(actionId, score)` (or `submitScoreMeta`): Requires `action.week == currentWeek`; for `DAILY`, also requires `action.day == currentDay`. Updates `weeklyHighScore` or `dailyHighScore` only if `score` strictly exceeds the stored score.
   - `submitEventScore(eventActionId, score)`: Resolves the currently active event for `action.gameId` (reverting if outside `[startTime, endTime]`) and updates `bestEventScore[eventId][player]` if strictly greater.
