# 7. Special Events & Milestone Rewards

Special events are managed by `ArcadeEventManager` and provide time-boxed, milestone-based USDC rewards for a single game.

- **Configuration (`setEvent`):** `ADMIN_ROLE` specifies `eventId`, `gameId` (must be active), `startTime`, `endTime` (`startTime < endTime`), and `poolAmount`. If `poolAmount` exceeds the existing value, the delta is transferred from the admin to `ArcadeCore`.
- **Non-overlap enforcement:** Events may run concurrently across **different** games, but overlapping intervals for the **same** game are rejected via `_checkNoOverlappingEvents` (gas-limited loop over IDs `0..99`, stopping early if `< 10%` of gas remains). Active event lookup in `EventHelpers.findActiveEvent` scans IDs `0..1000`.
- **Dual Funding:** Total claimable event liquidity equals `event_.poolAmount` (admin-seeded) plus `eventPrizePools[eventId]` (auto-allocated from `EVENT`-mode credit burns). Event funds are kept liquid in `ArcadeCore` (not automatically deposited to yield).
- **Milestones (`addEventMilestone`):** `ADMIN_ROLE` attaches unique `(milestoneId, scoreThreshold, rewardAmount)` tiers (`> 0`).
- **Claims (`claimEventMilestone`):** Manual, player-initiated, `nonReentrant`, and **first-come, first-served**:
  - Event must have ended (`block.timestamp > event_.endTime`).
  - One claim per `(eventId, milestone, player)`.
  - Player's `bestEventScore[eventId][player]` must be `>= milestone_.scoreThreshold` (a single qualifying run can unlock multiple milestones).
  - Total pool (`poolAmount + eventPrizePools[eventId]`) must be `>= claimedAmount + rewardAmount`.
