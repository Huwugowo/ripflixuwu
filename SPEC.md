# Ripflixuwu — SPEC (Contract) v36

**This document is the external contract.** It defines product behavior, HTTP + WebSocket protocols, states, and error semantics.

**This document does:**
- define **client-visible behavior** and protocols (HTTP, WS)
- define the **state machine** and allowed actions per state
- define **error codes** and meanings

**This document does NOT:**
- define Redis keys or TTL implementation details (see `REDIS_SCHEMA.md`)
- define Lua script internals or atomic operations (see `SCRIPTS.md`)
- define implementation structure/deployment details (see `ARCHITECTURE.md`)

## Introduction

The goal of this project is to help a couple or a group of friends **choose a movie for tonight** quickly and enjoyably in a swipe-based experience. Instead of browsing endless catalogs together, each participant explores a curated selection of movies by swiping on poster cards, and the system surfaces titles the group genuinely agrees on.

The experience is intentionally designed to feel like **independent exploration** rather than a synchronized "everyone sees the same list" flow: each person can browse at their own pace, react honestly, and still converge toward a shared decision.

This spec describes the **v0 backend** for that experience: short-lived, session-based, Redis-centric, with WebSocket events for a responsive UI. Movie data is served from a local SQLite database populated from a pre-built dataset — no external API calls on the critical path.

---

---

## Product fundamentals

These are the non-negotiable product constraints that all implementation decisions must satisfy.

### P1 — Gestures and vote values

| Gesture | Vote value |
|---|---|
| Swipe left | `PASS` |
| Swipe right | `LIKE` |
| Super-like action (button / swipe-up) | `SUPER_LIKE` |

Rules:
- A participant can vote **at most once per movie**.
- Votes are **idempotent**: re-sending the same vote is a no-op.
- Conflicting votes (same user, same movie, different value) are rejected in v0.

### P2 — Session size

- v0 supports **2–4 participants**.
- Session size is **frozen at start** (when the host configures and the session enters `RUNNING`): no one new can join after that.
- A participant can still leave during `RUNNING`; this removes them from `participants:frozen` permanently.

**Terminology**
- **Frozen**: the set selected at configure-time (`s:{sid}:participants:frozen`). Only these can act (cards/votes) during `RUNNING` (minus any explicit leavers). Presence expiry does **not** remove a pid from this set.
- **Active**: a frozen participant whose presence key exists (`s:{sid}:p:{pid}:presence`). Derived at runtime; not a durable set.

### P3 — Outcome definitions

Definitions are evaluated against the **active participant set**. Match evaluation is only allowed when `active_count >= 2` — this is a hard prerequisite for any match or supermatch to be recorded.

- **Veto**: any `PASS` on a movie vetoes it globally (it must never be served again and can never match or supermatch). A PASS always wins: if a MATCH or SUPER_MATCH was previously recorded for a movie, it is immediately invalidated when any PASS arrives.
- **MATCH**: `active_count >= 2` and every active participant has voted `LIKE` or `SUPER_LIKE` for the movie, and it is not vetoed.
- **SUPER_MATCH**: `active_count >= 2` and every active participant has voted `SUPER_LIKE` for the movie, and it is not vetoed. A SUPER_MATCH is a strictly stronger MATCH: it satisfies the MATCH condition and is stored identically in the matches data structures, with the additional `supermatch` key set to surface it as a distinct result.

**Disconnection protection**: presence expiry (passive disconnection) never invalidates previously recorded matches or supermatches. The active set shrinks on disconnection, and subsequent match evaluations use the smaller set, but no recorded result is removed as a consequence. Only an explicit `PASS` vote invalidates a previously recorded match.

### P4 — Independence and overlap

- Participants primarily see **personal cards** (from their personal queue).
- Overlap is introduced through **injection**: when a user `LIKE`s or `SUPER_LIKE`s a movie, that movie is injected into **all other frozen participants'** injected queues (unless vetoed / already seen by that participant).
- The intent is that overlap becomes **very likely over time** (especially after the first few likes), while still feeling like independent discovery.

### P5 — Session stop conditions

The session ends (transitions to `ENDED`) when any of the following occur:

- **1 SUPER_MATCH** is found and `stop_supermatch == 1` (v0 default), or
- **`stop_match_count` valid MATCHes** are found (v0 default: 3). A SUPER_MATCH counts as one of these since it is also a MATCH. Valid match count = `SCARD matches:valid`, or
- **All active participants are exhausted**: every active participant (frozen ∩ presence) is in `participants:exhausted` (no remaining cards — pool depletion is implicit in exhaustion set membership), or
- **Too few participants**: `|participants:frozen| < 2` after an explicit leave, or
- **Timeout**: session lease expiry.

A zero-match exhaustion result is valid. The result screen shows an empty matches list.

The `session_ended` event `reason` field reflects which condition triggered: `supermatch`, `match_limit`, `deck_exhausted`, `too_few_participants`, or `timeout`.

### P6 — Initial movie pool (tonight questions)

The host answers a small set of "tonight questions" (`mood`, `energy`, runtime range, `mainstream_level`, `no_go_genres`). These are used to build an **initial movie pool** by querying the local SQLite database (see `ARCHITECTURE.md / Pool building query`).

Pool constraints in v0:
- The pool is a fixed list of movie IDs queried once at configure time. It never grows after that.
- The pool is deduplicated (guaranteed by SQL primary key).
- The pool is **shuffled once at configure time** (Fisher–Yates on the full list before storing). All subsequent chunk allocations are simply sequential slices of this pre-shuffled list.
- If the pool is too small to allocate a meaningful personal queue to each participant at start, the configure request fails (minimum `chunk_size` is 10; see B4.1).

**Enums (normative)**:
- `mood ∈ {"chill","fun","intense","dark"}`
- `energy ∈ {"low","mixed","high"}`
- `mainstream_level ∈ {"mainstream","mixed","indie"}`

**Mood/energy → genre include mapping (normative)**

TMDB genre ids:

- `mood`:
  - `chill` → `[35, 18, 10749]` (Comedy, Drama, Romance)
  - `fun` → `[35, 12, 16]` (Comedy, Adventure, Animation)
  - `intense` → `[28, 53, 80, 878]` (Action, Thriller, Crime, Sci‑Fi)
  - `dark` → `[27, 9648, 53]` (Horror, Mystery, Thriller)

- `energy`:
  - `low` → `[18, 35]` (Drama, Comedy)
  - `mixed` → `[]`
  - `high` → `[28, 12, 53]` (Action, Adventure, Thriller)

Derived parameters:
- `include_genres = union(mood_include, energy_include)` (deduped)
- `auto_no_go_genres = [27]` if `mood == "chill"`, else `[]`
- `no_go_genres_effective = union(no_go_genres, auto_no_go_genres)` (deduped)

**Strict include fallback (normative)**:
- The pool query is executed first with the `include_genres` constraint (if non-empty).
- If the strict result count is `< POOL_STRICT_MIN_RESULTS`, the query is executed **once more** with the include constraint removed (but keeping `no_go_genres_effective`, runtime, and mainstream filters).


### P7 — Platform

- Web-first (desktop + mobile web).
- No user accounts; identity is session-scoped.

### P8 — Evolutions (tracked, not required for v0)

Examples (not implemented in v0):
- persistent profiles and long-term recommendations
- streaming availability filters
- multi-round "tournament" decision
- moderation / reporting
- analytics and A/B experiments

---

---

## API contract

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `REDIS_URL` | — | Redis connection string |
| `PORT` | — | HTTP server port |
| `DB_PATH` | `./movies.db` | Path to SQLite database file |
| `POOL_SIZE_LIMIT` | `500` | Maximum number of movies returned by the pool-building SQL query |
| `POOL_STRICT_MIN_RESULTS` | `80` | Minimum strict pool size; below this, the mood/energy include filter is dropped and the pool query is rerun |
| `CARDS_MAX_COUNT` | `20` | Maximum `count` accepted by `POST /sessions/{sid}/cards` |
| `INACTIVE_TTL_SECONDS` | `3600` | Session inactivity TTL; also used as token TTL |
| `HARD_TTL_SECONDS` | `43200` | Hard session cap (12h) |
| `PRESENCE_TIMEOUT_SECONDS` | `120` | Participant presence TTL |
| `TOMB_TTL_SECONDS` | `600` | Tombstone TTL after session ends |

### Error response envelope

```json
{
  "error": {
    "code": "STRING_CODE",
    "message": "Human readable message"
  }
}
```

### Error codes registry

| ERR ID | Code | Meaning (contract) |
|---|---|---|
| ERR-001 | `NO_SESSION` | Session unknown (neither `meta` nor `tomb`) |
| ERR-002 | `UNAUTHORIZED` | Invalid or expired token |
| ERR-003 | `NOT_HOST` | Caller is not the host (host-only action) |
| ERR-004 | `TOO_MANY_PARTICIPANTS` | Lobby is full |
| ERR-005 | `NOT_ENOUGH_PARTICIPANTS` | Not enough eligible participants to start |
| ERR-006 | `POOL_TOO_SMALL` | Movie pool too small for selected participants / constraints |
| ERR-007 | `POOL_SIZE_LIMIT` | Hard cap exceeded while building the pool |
| ERR-008 | `STATE_CONFLICT` | Action not allowed in the current session state |
| ERR-009 | `NOT_FROZEN` | Caller is not part of frozen participant set (RUNNING-only auth) |
| ERR-010 | `SESSION_ENDED` | Session ended (tombstone-only or ENDED state) |
| ERR-011 | `INVALID_RUNTIME_RANGE` | Invalid runtime range (min > max, etc.) |
| ERR-012 | `VOTE_CONFLICT` | Conflicting vote for the same movie (existing vote differs) |
| ERR-013 | `MOVIE_NOT_SERVED` | Vote rejected because the movie was never served to this participant |
| ERR-014 | `INVALID_COUNT` | Invalid `/cards` count (out of range) |
| ERR-015 | `DISPLAY_NAME_TAKEN` | Display name already used in this lobby (case-insensitive) |
| ERR-016 | `INVALID_TONIGHT_ENUM` | Invalid tonight-question enum value (`mood`/`energy`/`mainstream_level`) |

### HTTP endpoints

#### EP-001 — `POST /sessions` — Create session

Response `201`:
```json
{ "sid": "..." }
```

Creates `s:{sid}:meta` with `state=SETUP`, `created_at`, default stop conditions, TTL configuration fields (`inactive_ttl_seconds`, `hard_ttl_seconds`, `presence_timeout_seconds`), and **TTL = `INACTIVE_TTL_SECONDS`**. An empty session that nobody joins within `INACTIVE_TTL_SECONDS` will expire naturally, triggering the standard keyspace notification cleanup path. `sid` is a cryptographically random URL-safe string (nanoid, 21 characters).

**Important**: The session creator is not automatically added as a participant. They must call `POST /sessions/{sid}/join` separately to participate.

---

#### EP-002 — `POST /sessions/{sid}/join` — Join session

Request:
```json
{ "displayName": "Alice" }
```

Rules:
- `displayName` is trimmed by the server and must be **unique within the session lobby** (case-insensitive).

Response `200`:
```json
{
  "participantId": "...",
  "token": "...",
  "isHost": true,
  "hostParticipantId": "...",
  "state": "SETUP"
}
```

Behavior:
1. Generate `pid` + `token` in application code.
2. Call `join.lua(sid, pid, token, displayName)`.
3. Map `join.lua` errors:
   - `404`: `NO_SESSION`
   - `409`: `STATE_CONFLICT`, `TOO_MANY_PARTICIPANTS`, `DISPLAY_NAME_TAKEN`, `SESSION_ENDED`.
4. Map script output fields: `join.lua` returns `hostPid`; rename to `hostParticipantId` in all broadcasts and the HTTP response.
5. Broadcast (in this order):
   - for each pid in `prunedPids`: `participant_pruned { participantId: pid }`
   - if `hostChanged == true`: `host_changed { participantId: hostParticipantId }`
   - `participant_joined { participantId, displayName }`
---

#### EP-003 — `POST /sessions/{sid}/configure` — Start session (host only)

Auth: `participantToken`.

Request body:
```json
{
  "mood": "chill",
  "energy": "low",
  "runtime_min": 90,
  "runtime_max": null,
  "mainstream_level": "mixed",
  "no_go_genres": [27, 10749]
}
```

`runtime_min` and `runtime_max` are both optional (nullable integers, minutes). Valid combinations:
- `{ "runtime_min": 90 }` — films of at least 90 minutes
- `{ "runtime_max": 100 }` — films up to 100 minutes
- `{ "runtime_min": 90, "runtime_max": 150 }` — films between 90 and 150 minutes
- both null — no runtime filter applied

**Input validation** (before any SQLite or Redis call):
- If both `runtime_min` and `runtime_max` are provided and `runtime_min > runtime_max`: return `400` with code `INVALID_RUNTIME_RANGE`.
- If any of `mood`, `energy`, or `mainstream_level` is not one of the allowed enums (P6): return `400` with code `INVALID_TONIGHT_ENUM`.

Behavior:
1. Validate inputs (see above).
2. Query SQLite with the host's filters (including the mood/energy mapping and strict-include fallback from P6; see `ARCHITECTURE.md / Pool building query`) to obtain `poolMovieIds`.
   - Enforce `POOL_SIZE_LIMIT` by querying with `LIMIT POOL_SIZE_LIMIT + 1`: if more than `POOL_SIZE_LIMIT` rows match, return `400` with code `POOL_SIZE_LIMIT` (do not silently truncate).
3. Call a single script: `EVALSHA configure.lua(sid, hostToken, configFields..., poolMovieIds[])`.
   - The script performs host auth + refresh (B2.3), PRUNE_SETUP + host repair, and transitions to RUNNING.
4. Map errors:
   - `404`: `NO_SESSION`
   - `401`: `UNAUTHORIZED`
   - `409`: `STATE_CONFLICT`, `NOT_HOST`, `NOT_ENOUGH_PARTICIPANTS`, `TOO_MANY_PARTICIPANTS`, `SESSION_ENDED`
   - `400`: `POOL_TOO_SMALL` (host filters produced too few results)
   - `400`: `POOL_SIZE_LIMIT` (host filters are too broad)
   - `400`: `INVALID_TONIGHT_ENUM` (invalid enum input)
5. Map script output fields: `configure.lua` returns `hostPid`; rename to `hostParticipantId` in all broadcasts.
6. Broadcast (in this order):
   - for each pid in `prunedPids`: `participant_pruned { participantId: pid }`
   - if `hostChanged == true`: `host_changed { participantId: hostParticipantId }`
   - `session_running`


Note: `POOL_TOO_SMALL` is only determinable inside `configure.lua`, after PRUNE_SETUP has run and the real post-prune participant count is known. The handler must not attempt this check itself — it does not have an accurate participant count before the script executes.

Note: `POOL_SIZE_LIMIT` is determinable during the SQLite pool query (before Redis) by querying with `LIMIT POOL_SIZE_LIMIT + 1` and rejecting when overflow occurs.

Response `200`:
```json
{
  "state": "RUNNING",
  "participantCount": 3,
  "chunkSize": 52,
  "soloSwipes": 10
}
```

---

#### EP-004 — `POST /sessions/{sid}/cards` — Fetch next cards

Auth: `participantToken`.

Request:
```json
{ "count": 5 }
```

Input validation (before Redis):
- `count` must be an integer in `[1, CARDS_MAX_COUNT]`, else return `400` with code `INVALID_COUNT`.

Behavior:
1. Call a single script: `EVALSHA serve_cards.lua(sid, token, count)`.
   - The script performs auth checks (B2.3), refreshes presence + TTLs with hard-TTL clamp, and returns the next movie IDs.
   - If `ok:false`, map `code` to HTTP (`400`/`401`/`404`/`409`).
2. Fetch metadata from SQLite for all returned movie IDs in a single batched query (`WHERE id IN (...)`) and preserve the Redis order in application code.
3. Respond with cards inlining full metadata.
4. If `sessionEnded == true`: broadcast `session_ended` per B6.
Response `200`:
```json
{
  "cards": [
    {
      "id": 123,
      "title": "Inception",
      "overview": "A thief who steals corporate secrets...",
      "releaseYear": 2010,
      "runtime": 148,
      "genres": ["Action", "Science Fiction"],
      "posterPath": "/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg",
      "voteAverage": 8.4,
      "voteCount": 32000,
      "imdbRating": 8.8
    }
  ],
  "soloRemaining": 4,
  "lastServedSource": "P",
  "exhausted": false,
  "sessionEnded": false,
  "endedReason": null
}
```

`sessionEnded: true` means the session has transitioned to `ENDED` with `endedReason == "deck_exhausted"`. The client receives this in the HTTP response and should treat it as equivalent to receiving a `session_ended` WS event — navigate to the end screen and call `GET /results`. The server also broadcasts `session_ended` per B6, but the HTTP response is the authoritative signal for the participant who triggered the exhaustion.

`lastServedSource`: `"P"` = card came from the participant's personal queue; `"I"` = card came from an injected queue (a movie liked/super-liked by another participant).

**Client guidance**: maintain a local card buffer and call `/cards` proactively when the buffer runs low (recommended: at 2–3 cards remaining). If the response returns an empty `cards` array:
- when `exhausted == true`: there are no more cards for this participant.
- when `exhausted == false`: treat as transient; retry once after a short delay.

---

#### EP-005 — `POST /sessions/{sid}/vote` — Submit a vote

Auth: `participantToken`.

Request:
```json
{ "movieId": 123, "vote": "LIKE" }
```

Behavior:
1. Call a single script: `EVALSHA vote.lua(sid, token, movieId, voteValue)`.
   - The script performs auth checks + refresh (B2.3) and applies the vote.
   - If `ok:false`, map `code` to HTTP (`400`/`401`/`404`/`409`).
2. Broadcast based on script output (only when `ok:true`):
   - `match_invalidated` with `{ movieId }` if `wasValidMatch == true`
   - `session_ended` per B6 if `sessionEnded == true`
   - `isNewMatch` and `isNewSuperMatch` from the script output are **not forwarded** in the HTTP response; they are internal to the script's match recording logic and have no client-visible use in v0.

Response `200`:
```json
{ "ok": true, "status": "ok", "sessionEnded": false, "endedReason": null }
```

Notes:
- `status` is `"ok"` or `"idempotent"`.
- When `sessionEnded == true`, `endedReason` is `"supermatch"` or `"match_limit"`.

Errors:
- `409` with code `VOTE_CONFLICT` when the caller already voted a different value for this movie.
- `400` with code `MOVIE_NOT_SERVED` when the movie was never served to this participant.
---

#### EP-006 — `POST /sessions/{sid}/leave` — Leave session

Auth: `participantToken`.

Behavior:
1. Call a single script: `EVALSHA leave.lua(sid, token)`.
   - The script performs token auth (B2.3) and then branches on session state:
     - `SETUP`: remove from `participants:setup`, revoke token + presence + per-participant keys, reassign host if needed.
     - `RUNNING`: perform RUNNING leave semantics (B1.5), including end-condition checks.
   - If `ok:false`, map `code` to HTTP (`400`/`401`/`404`/`409`).
2. When `ok:true`, broadcast:
   - `participant_left { participantId: pid }`
   - if `leftFrom == "SETUP"` and `hostChanged == true`: `host_changed { participantId: hostParticipantId }`
   - if `leftFrom == "RUNNING"` and `sessionEnded == true`: `session_ended { reason: endedReason }`

Response `200`:
```json
{ "ok": true }
```

---

#### EP-007 — `GET /sessions/{sid}/state` — Session state

Auth: optional.
- If `s:{sid}:meta` exists: return its `state` and `ended_reason` (if any).
- If `s:{sid}:tomb` exists: return `ENDED` with reason from tomb.
- Else: `404`.

Response `200`:
```json
{
  "state": "RUNNING",
  "endedReason": null
}
```
`endedReason` is `null` when `state` is not `ENDED`. When `state == ENDED` (or tombstone), it contains the reason string (`supermatch`, `match_limit`, `deck_exhausted`, `too_few_participants`, or `timeout`).

---

#### EP-008 — `GET /sessions/{sid}/results` — Session results

Auth: none. The `sid` is the access credential. Results are not sensitive.

- Returns `404` if neither `s:{sid}:meta` nor `s:{sid}:tomb` exists.
- Returns `409` if session `state != ENDED` (meta exists and is not ENDED).
- Returns `200` if `state == ENDED` (meta exists) or tombstone exists.

**Tombstone-only case**: when `s:{sid}:meta` has expired but `s:{sid}:tomb` still exists, all match and vote keys are gone. The response is `200` with `endedReason` populated from the tombstone, and all list/set fields empty:
```json
{
  "endedReason": "timeout",
  "matches": [],
  "supermatch": null,
  "liked": []
}
```

**Normal case** behavior:
1. Pipeline read from Redis:
   - `HGET s:{sid}:meta ended_reason` (or from tomb)
   - `LRANGE s:{sid}:matches 0 -1`
   - `SMEMBERS s:{sid}:matches:valid`
   - `SMEMBERS s:{sid}:matches:all`
   - `SMEMBERS s:{sid}:matches:invalid`
   - `GET s:{sid}:supermatch`
   - `SMEMBERS s:{sid}:liked:any`
   - `HGETALL s:{sid}:participants:names`
2. Derive `valid_matches_in_order` and `valid_supermatch` using the standard formula.
3. For each valid match mid, collect voter breakdown in a **single pipelined batch**:
   - For each mid: `SMEMBERS s:{sid}:m:{mid}:superlike` + `SMEMBERS s:{sid}:m:{mid}:like`
   - Resolve pid → displayName via `participants:names`.
4. Derive `liked_not_matched`:
   - `candidateMids = liked:any MINUS matches:all` — compute as an in-application set difference from the step 1 pipeline results (both sets are already fetched; no additional Redis round trip). This excludes movies that ever became a MATCH or SUPER_MATCH (including subsequently invalidated ones). Movies with PASS votes are **not** excluded — the intent is to surface "almost agreed" movies.
   - Collect voter breakdown for all candidate mids in a **single pipelined batch**: for each mid, `SMEMBERS s:{sid}:m:{mid}:superlike` + `SMEMBERS s:{sid}:m:{mid}:like`.
   - Sort deterministically by:
     1) total positive vote count (`LIKE` + `SUPER_LIKE`) desc
     2) `SUPER_LIKE` count desc
     3) `voteAverage` desc (from SQLite)
     4) `popularity` desc (from SQLite, if present)
     5) `movieId` asc (final tiebreaker)
5. Fetch metadata from SQLite for all movie IDs (matches + liked_not_matched) in one query: `SELECT * FROM movies WHERE id IN (...)`.

Response `200`:
```json
{
  "endedReason": "match_limit",
  "matches": [
    {
      "id": 123,
      "title": "Inception",
      "posterPath": "/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg",
      "runtime": 148,
      "genres": ["Action", "Science Fiction"],
      "imdbRating": 8.8,
      "isSupermatch": false,
      "votes": {
        "Alice": "LIKE",
        "Bob": "SUPER_LIKE",
        "Carol": "LIKE"
      }
    }
  ],
  "supermatch": null,
  "liked": [
    {
      "id": 456,
      "title": "Interstellar",
      "posterPath": "/...",
      "runtime": 169,
      "genres": ["Science Fiction"],
      "imdbRating": 8.6,
      "votes": {
        "Alice": "LIKE",
        "Bob": "LIKE"
      }
    }
  ]
}
```

Notes:
- `votes` maps displayName → voteValue for participants who voted **positively** (LIKE or SUPER_LIKE) only. PASS votes are not included. Names sourced from `s:{sid}:participants:names` — durable even for participants who left.
- `displayName` is guaranteed unique within the session (enforced at join time), so this mapping is unambiguous.
- `liked` is sorted using the full 5-criterion sort specified in step 4 above. See step 4 for the complete ordering.
- `liked` excludes movies that ever became a MATCH or SUPER_MATCH (including invalidated ones), but does **not** exclude movies that received PASS votes. The intent is to show "movies people almost agreed on" — a movie with 3 LIKEs and 1 PASS is still surfaced.
- Results remain available until `s:{sid}:meta` TTL expires. Once meta expires and only the tombstone remains, the match data is gone and the tombstone-only response shape applies (see above).

---

#### EP-009 — `GET /sessions/{sid}/me` — Caller's participant state

Auth: `participantToken`. Requires `state == RUNNING`; returns `409` with code `STATE_CONFLICT` if not.

Behavior:
1. Call a single script: `EVALSHA me.lua(sid, token)`.
   - The script performs auth checks + refresh (B2.3) and reads the participant's state.
   - If `ok:false`, map `code` to HTTP (`400`/`401`/`404`/`409`).
2. Return the script's state payload.

Response `200`:
```json
{
  "participantId": "...",
  "displayName": "Alice",
  "soloRemaining": 4,
  "lastServedSource": "P",
  "injectSuperlikeQueueDepth": 1,
  "injectLikeQueueDepth": 0,
  "exhausted": false
}
```
---

#### EP-010 — `GET /health` — Health check

Response `200`: `{ "ok": true }`

---

### WebSocket

#### Connection

`GET /ws?sid={sid}&token={token}`

On connect:
1. Call `heartbeat.lua(sid, token)` once (B2.2). This validates the token and refreshes presence + TTLs with hard-TTL clamp.
2. If `heartbeat.lua` returns:
   - `ok:false, code:"NO_SESSION"` or `UNAUTHORIZED` or `NOT_FROZEN`: close the socket immediately (do not join the room).
   - `ok:false, code:"SESSION_ENDED"`: immediately send `session_ended { reason: endedReason }`, then close the socket.
3. If `ok:true`:
   - join the server-side room keyed by `sid`,
   - start expecting `keepalive` messages,
   - if `state == SETUP`: immediately send a full lobby snapshot:
     - `lobby_snapshot { hostParticipantId, participants:[{ participantId, displayName, active }] }`
     - where `participants` is derived from `SMEMBERS participants:setup`, `displayName = HGET p:{pid}:meta display_name`, and `active = EXISTS p:{pid}:presence` **via a single pipelined Redis batch**.
   - if `state == RUNNING`: send nothing. The client resyncs via `GET /state`, `GET /me`, and `POST /cards` after reconnecting.
#### Server → Client events

| EV ID | Event | Payload | Description |
|---|---|---|---|
| EV-001 | `lobby_snapshot` | `{ hostParticipantId, participants:[{ participantId, displayName, active }] }` | Sent immediately on WS connect when state is SETUP. Canonical lobby state for UI rendering. |
| EV-002 | `host_changed` | `{ participantId }` | Host reassigned (explicit host leave or host repair after PRUNE_SETUP). |
| EV-003 | `session_running` | _(none)_ | Host has configured; session is now RUNNING. |
| EV-004 | `participant_joined` | `{ participantId, displayName }` | A new participant joined during SETUP. |
| EV-005 | `participant_pruned` | `{ participantId }` | A stale (presence-expired) SETUP participant was removed by PRUNE_SETUP. |
| EV-006 | `participant_left` | `{ participantId }` | A participant explicitly left. |
| EV-007 | `participant_inactive` | `{ participantId }` | A participant's presence expired (passive disconnect). |
| EV-008 | `match_invalidated` | `{ movieId }` | A previously valid MATCH was invalidated by a PASS vote. |
| EV-009 | `session_ended` | `{ reason }` | Session ended; client navigates to end screen and calls `GET /sessions/{sid}/results`. |
| EV-010 | `participant_active` | `{ participantId }` | A previously inactive participant refreshed presence and is now active again (SETUP only). |

#### Client → Server messages

| Message | Behavior |
|---|---|
| `keepalive` (no payload) | Triggers `heartbeat.lua` (B2.2). Must be sent every **25–30 seconds** to maintain presence. If the caller was inactive in `SETUP` and becomes active again, the server broadcasts `participant_active`. |

**Note on match discovery**: `MATCH` and `SUPER_MATCH` discovery does not emit a real-time WebSocket event. Matches are exclusively surfaced via `GET /sessions/{sid}/results` after the session ends. The only match-related event is `EV-008 match_invalidated` (emitted when a PASS vote reverses a previously valid match) and `EV-009 session_ended` (emitted when a stop condition is reached). This keeps swiping independent and avoids spoiling other participants' discovery.

---