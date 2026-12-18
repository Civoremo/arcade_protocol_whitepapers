# 8. Open Developer Platform & Isolated Game Hosting

Arcade Protocol includes a full self-service developer platform (v1 live, v2 version updates & WASM loading implemented behind feature flags) allowing third-party studios to submit, preview, verify, and publish games.

## 8.1 Isolated Portal & Submission Lifecycle

Developer routes live under `/developer/*` on `admin-service` with a **completely separate JWT secret and audience** (`DEVELOPER_JWT_SECRET`, 12-hour TTL), dedicated EIP-712 login, and isolated rate limiting.

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> fee_pending : game metadata & build complete
    fee_pending --> fee_paid : 10 USDC fee verified on-chain
    fee_paid --> awaiting_verifier : verifier attached
    awaiting_verifier --> ready_for_review : verifier complete & fee paid
    ready_for_review --> approved : governance approves (with contentHash)
    ready_for_review --> rejected : changes requested (max 3 rounds)
    rejected --> ready_for_review : resubmitted
    approved --> registering : register triggered
    registering --> registered : on-chain addGame + registry published
    registered --> [*]
```

- **Submission fee:** `10 USDC` (`10_000_000` raw units, configurable via `SUBMISSION_FEE_AMOUNT`), verified on-chain to `SUBMISSION_FEE_TREASURY` (`submission_fee_payments`).
- **Review cap:** Up to `3` review rounds per submission (`SUBMISSION_MAX_REVIEW_ROUNDS`).
- **Upload limits (defaults):** Build zip `50 MiB` (`200 MiB` uncompressed, max `2,000` files), verifier artifact `10 MiB` (`5 MiB` extracted `.wasm`), rules config `16 KiB`, up to `5` cover images (`5 MiB` each).
- **Pre-review sample replay:** Developers can test input tapes against their staged or published WASM verifier via `admin-service`, which dispatches an internal BullMQ job to `validation-service` so guest code never runs in `admin-service`.

## 8.2 Hash Identity, Registry Versioning & Reuse

- **Dual hash tracking:** When a verifier zip upload completes, the backend records both the archive's `sha256` and the extracted `verifier.wasm`'s `tree_hash`. Every downstream hop—`verifier.artifact_hash`, `game_registry.verifier_artifact_hash`, and `assertWasmHash` during replay—pins the **extracted WASM SHA-256**.
- **Published family reuse:** `verifier_families` (migration `027`) supports write-once ownership and allows a second game listing to reuse an already-published verifier family by copying its `artifact_sha256`.
- **Immutable registry history:** Publishing a game writes to `game_registry` and appends an immutable snapshot to `game_registry_history`. In v2 (`kind = 'version_update'`), studios can ship new builds/rules without creating a new `gameId`, and admins can roll back to any prior snapshot by republishing it as a new version (invalidating game caches via `invalidateGameCaches`). Active sessions remain pinned to the version they started on.
- **Feature flags (default `false`):** `SUBMISSION_REGISTER_ENABLED`, `SUBMISSION_VERSION_UPDATES_ENABLED`, and `WASM_VERIFIER_LOADER_ENABLED`.

## 8.3 Origin-Isolated Game Hosting (`infra/play-worker`)

Published game builds and catalog images are served from Cloudflare R2 via a lightweight Cloudflare Worker (`infra/play-worker`) enforcing **one browser origin per game**:

```text
https://g{chainId}-{gameId}.{PLAY_DOMAIN}/{version}/...  ──► R2: games/{chainId}/{gameId}/{version}/...
https://g{chainId}-{gameId}.{PLAY_DOMAIN}/images/{n}.png ──► R2: games/{chainId}/{gameId}/images/{n}.png
```

Security and caching controls applied to every response:

- **Strict CSP:** `default-src 'self'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'; frame-ancestors <ALLOWED_EMBEDDERS | 'none'>`. Because each game runs on its own origin and cannot make outbound network requests (`connect-src 'self'`), a malicious game cannot read cookies/storage from the main dApp or other games, nor exfiltrate data.
- **Hardening headers:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Resource-Policy: cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`.
- **Cache semantics:** Write-once build assets are cached with `public, max-age=31536000, immutable`. HTML responses and catalog images use `public, max-age=60, must-revalidate` so updated `frame-ancestors` CSP rules and replaced cover images propagate promptly.
- **Staging previews:** Governance reviewers inspect un-published builds through `admin-service`'s `/preview/builds` proxy using **300-second signed preview tokens** (since sandboxed iframes cannot send admin JWTs).
