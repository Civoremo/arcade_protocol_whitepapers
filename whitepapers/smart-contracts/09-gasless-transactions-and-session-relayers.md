# 9. Gasless Transactions & Session Relayers

To deliver a smooth arcade experience without per-game wallet popups, `ArcadeCore` implements a session-based relayer approval mechanism:

```mermaid
sequenceDiagram
    participant P as Player
    participant AC as ArcadeCore
    participant R as Relayer (Pays Gas)
    participant S as Score Submitter

    Note over P,AC: One-time setup (1s to 7 days)
    P->>AC: approveRelayerForSession(relayer, duration)
    AC-->>P: RelayerApproved(player, relayer, expiry)

    Note over P,R: Gasless gameplay loop
    P->>R: Request start game (off-chain auth)
    R->>AC: startGameMeta(player, gameId, mode, nonce)
    AC->>AC: Verify approval, msg.sender == relayer, expiry, nonce == prev + 1
    AC->>AC: Burn paidCredits & create actionId
    AC-->>R: GameStartedMeta(..., actionId, nonce)

    Note over P,S: After session finishes
    S->>AC: submitScoreMeta(player, actionId, score, nonce + 1)
    AC->>AC: Verify SCORE_SUBMITTER_ROLE, active approval, nonce, action owner
    AC-->>S: ScoreSubmittedMeta(..., score, nonce + 1)

    Note over P,AC: Optional instant exit
    P->>AC: revokeRelayer()
    AC-->>P: RelayerRevoked(player, relayer)
```

Key security properties:

- **Bounded blast radius:** Approvals expire automatically after `duration` (`1 second <= duration <= 7 days`) and can be revoked immediately via `revokeRelayer()`.
- **Strict sequential nonces:** `playerNonces[player]` requires `nonce == oldNonce + 1` on both `startGameMeta` and `submitScoreMeta`, eliminating replay and out-of-order execution attacks.
- **Role separation:** `startGameMeta` strictly requires `msg.sender == approval.relayer`, whereas `submitScoreMeta` requires `SCORE_SUBMITTER_ROLE` (decoupled from the relayer address), separating gas sponsorship from score-submission authority.
- **Scope limitation:** Relayers can only start games on behalf of the player; they cannot withdraw USDC, transfer credits, upgrade badges, or claim event milestones.
