# UI contract v36

**This document defines the client UX flows and how the frontend uses the contract.**

**This document does:**
- define screens/routes and navigation rules
- define client persistence + reconnection behavior
- define which endpoints/events are used in each screen
- define user-facing handling for contract error codes

**This document does NOT:**
- define endpoint schemas (see `SPEC.md`)
- define Redis keys or TTL logic (see `REDIS_SCHEMA.md`)
- define Lua script internals (see `SCRIPTS.md`)

## Client persistence

- Persist `{ sid, token }` in localStorage once `EP-002 (join)` succeeds.
- On explicit leave (`EP-006` success) or when user clicks “Reset session”, delete `{ sid, token }`.

## Reconnect / cold start

On app load:
1. If no `{sid, token}`: show Landing.
2. If `{sid, token}` exists:
   - open WS: `GET /ws?sid={sid}&token={token}`
   - call `EP-007 (GET /state)` to choose the route:
     - If `EP-007` returns `404`: clear localStorage and show Landing with “Session expired”.
     - `SETUP` → Lobby
     - `RUNNING` → Swiping
     - `ENDED` → End screen (then call `EP-008 /results`)

Notes:
- If WS connects and server sends `EV-001 lobby_snapshot`, it is the canonical lobby state.
- If WS immediately sends `EV-009 session_ended`, navigate to End screen and call `EP-008`.

## Screens

### Landing
- Actions: Create session (EP-001), Join session (enter sid → EP-002).

### Create / Join
- Create: call `EP-001`, then display sid and proceed to Join.
- Join: call `EP-002` with `displayName`.
  - On success: persist `{sid, token}` and open WS, then navigate based on returned `state`.
  - **EP-001 success + EP-002 failure**: retain the `sid` and retry `EP-002`. On persistent failure, discard the `sid` and show a generic error — the orphaned session will expire naturally via `INACTIVE_TTL_SECONDS`.

Error handling:
- `ERR-001 NO_SESSION`: show “Session not found or expired”.
- `ERR-004 TOO_MANY_PARTICIPANTS`: show “Lobby is full”.
- `ERR-015 DISPLAY_NAME_TAKEN`: show “Name already taken in this lobby”.
- `ERR-008 STATE_CONFLICT`: call `EP-007 /state` and redirect to the correct screen.

### Lobby (SETUP)
Data sources:
- WS: `EV-001 lobby_snapshot` (required on connect)
- WS deltas: `EV-004 participant_joined`, `EV-005 participant_pruned`, `EV-002 host_changed`, `EV-006 participant_left`, `EV-007 participant_inactive`, `EV-010 participant_active`

Host-only actions:
- Configure/start: call `EP-003 /configure` with tonight question answers.

Error handling:
- `ERR-003 NOT_HOST`: show “Only the host can start”.
- `ERR-005 NOT_ENOUGH_PARTICIPANTS`: show “Need at least 2 participants”.
- `ERR-006 POOL_TOO_SMALL` / `ERR-007 POOL_SIZE_LIMIT`: show “Adjust filters” and remain in Lobby.

### Swiping (RUNNING)
Data sources:
- `EP-009 /me` to hydrate header state on entry (`soloRemaining`, `exhausted`). `injectSuperlikeQueueDepth` and `injectLikeQueueDepth` are returned but are **debug-only in v0**: they are not rendered in the UI. Do not poll `/me` during swiping — call it once on screen entry to initialise state.
- `EP-004 /cards` to fill the swipe deck.
- WS:
  - `EV-008 match_invalidated` (optional UI toast)
  - `EV-009 session_ended` (required)

Behavior:
- Keep a local deck buffer (e.g., 8–16 cards) and prefetch via `EP-004` when buffer low.
- Vote submission: call `EP-005 /vote` immediately on swipe (fire-and-forget with retry once on network error).

Error handling:
- `ERR-014 INVALID_COUNT`: treat as a client bug (do not retry); clamp request count.
- `ERR-009 NOT_FROZEN` or `ERR-008 STATE_CONFLICT`: call `EP-007 /state` and redirect.
- `ERR-010 SESSION_ENDED`: navigate to End screen and call `EP-008`.

### End screen (ENDED)
Data sources:
- Call `EP-008 /results` on entry (or after `EV-009`).

Actions:
- “Start new session” clears localStorage and returns to Landing.

## UI performance rules (hard requirements)
- Never block rendering on network I/O: use skeletons/spinners and optimistic UI for votes.
- Keep WS connected while in Lobby/Swiping; send `keepalive` every 25–30 seconds (see SPEC.md WS `Client → Server messages` for the authoritative interval).
- Avoid rerender storms: debounce lobby list updates; do not recompute deck UI on every WS tick.
