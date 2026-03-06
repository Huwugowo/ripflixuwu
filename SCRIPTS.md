# Scripts and atomic behaviors v36

**This document is the atomic execution truth.** It defines Lua scripts, their signatures, and the atomic behaviors they implement.

**This document does:**
- define each Lua script's **inputs/outputs**
- define atomic state transitions and correctness rules
- define performance-critical one-trip execution model assumptions

**This document does NOT:**
- define the external HTTP/WS contract (see `SPEC.md`)
- define the Redis keyspace itself (see `REDIS_SCHEMA.md`)
- define deployment and server structure (see `ARCHITECTURE.md`)

## Script registry (S-IDs)

| S ID | Script |
|---|---|
| S-001 | `join.lua` |
| S-002 | `configure.lua` |
| S-003 | `serve_cards.lua` |
| S-004 | `vote.lua` |
| S-005 | `leave.lua` |
| S-006 | `heartbeat.lua` |
| S-007 | `me.lua` |

---

## Redis execution model

All core operations are implemented as **Lua scripts executed atomically on the Redis server**, or as **pipelined command batches** where atomicity is not required.

### Why Lua scripts

A Lua script sent via `EVALSHA` executes entirely on the Redis server in a single round trip. Because Redis is single-threaded, no other command can interleave during script execution. This eliminates race conditions for:
- join cap enforcement and host assignment
- vote idempotency
- injection fanout
- match discovery and dedup
- card serving loops

### Script registry

| Script | Defined in | Purpose |
|---|---|---|
| `join.lua` | B1.3 | Atomic join: PRUNE_SETUP, repair host if needed, enforce max participants, mint participant metadata, set presence + token TTL, refresh session lease |
| `configure.lua` | B1.2 | Start session atomically: PRUNE_SETUP + host repair, host auth, defensive reset, freeze participants, snapshot names, store config + pool, compute chunk sizing, allocate initial personal queues, init results, set RUNNING |
| `heartbeat.lua` | B2.2 | WebSocket keepalive: token auth + hard-TTL clamp + refresh presence + token TTL + session lease |
| `serve_cards.lua` | B3 | Token-authenticated card-serving loop for N cards in one atomic call (includes runtime chunk allocation and terminal exhaustion) |
| `me.lua` | B7 | Token-authenticated participant state read + refresh (RUNNING only) |
| `vote.lua` | B5.1 | Token-authenticated vote: idempotency check + vote write + result invalidation + liked:any update + injection fanout + calls EVALUATE_MATCH + end condition |
| `leave.lua` | B1.5 | Token-authenticated leave for **both** SETUP and RUNNING (SETUP removal + host reassignment; RUNNING removal + match re-eval + end checks) |

`EVALUATE_MATCH` is a **shared internal subroutine** (defined in B5.0) implemented inside both `vote.lua` and `leave.lua`. It is not a standalone script.


### Round-trip budget

All **authenticated** hot-path operations (`/cards`, `/vote`, `/me`, WS keepalive) are designed for **exactly 1 Redis round trip**: a single `EVALSHA` whose script performs:

1) token → pid resolution + state checks,  
2) presence + token TTL + session lease refresh (with hard-TTL clamp),  
3) the endpoint's primary operation.

There is no application-layer pre-validation Redis read for authenticated endpoints.

### Pipeline rule

Any Redis writes within a single handler that are not covered by a Lua script must be issued as a single pipeline batch. Standalone round trips for presence or TTL refreshes are forbidden; refresh is done inside scripts.

---

---

## Behaviors

### B1 — Session lifecycle

#### B1.1 Session states

A session exists in exactly one of three states:

- `SETUP`: the session exists; the host has not yet started the session; participants may join/leave but cannot swipe.
- `RUNNING`: swiping is active; the movie pool is built and personal queues are assigned.
- `ENDED`: the session is closed; no further cards or votes are accepted; results are available until TTL expiration.

#### B1.2 State transitions and `configure.lua`

- `SETUP → RUNNING`: triggered by the host calling `POST /sessions/{sid}/configure`. Performed inside `configure.lua` atomically (no intermediate state is visible).
- `RUNNING → ENDED`: triggered by a stop condition (P5), by `leave.lua` (any of `too_few_participants`, `deck_exhausted`, `supermatch`, or `match_limit`), or by session timeout.
- No other transitions are valid. Any request that expects a different state receives `409 Conflict`. Once `RUNNING`, no new participants may join.

**`configure.lua` — atomic start of session**

This script transitions the session from `SETUP` to `RUNNING` and performs all Redis-side setup in one atomic operation.

Script signature:
```
Input:
  sid,
  hostToken,
  config fields (mood, energy, runtime_min, runtime_max, mainstream_level, no_go_genres_serialized),
  poolMovieIds[] (array of movie IDs from SQLite query, already deduplicated)

Output:
  { ok: true, participantCount: int, chunkSize: int, soloSwipes: int, hostPid, hostChanged:bool, prunedPids:[...] }
  or { ok: false, code: "NO_SESSION"|"SESSION_ENDED"|"STATE_CONFLICT"|"UNAUTHORIZED"|"NOT_HOST"|"NOT_ENOUGH_PARTICIPANTS"|"TOO_MANY_PARTICIPANTS"|"POOL_TOO_SMALL", endedReason?:string }
```
Note: the application layer renames `hostPid → hostParticipantId` when constructing WS broadcasts.

Script logic (atomic):

1. Resolve session existence + state:
   - `state = HGET s:{sid}:meta state`
   - If meta missing:
     - If `EXISTS s:{sid}:tomb`: return `{ ok:false, code:"SESSION_ENDED", endedReason:(HGET s:{sid}:tomb reason) }`.
     - Else return `NO_SESSION`.
   - If `state != SETUP`: return `STATE_CONFLICT`.

2. PRUNE_SETUP (collect pruned):
   - For each pid in `SMEMBERS s:{sid}:participants:setup` (max 4), if `s:{sid}:p:{pid}:presence` is missing:
     - `SREM s:{sid}:participants:setup pid`
     - `oldToken = HGET s:{sid}:p:{pid}:meta token`
     - If `oldToken` is non-empty: `DEL s:{sid}:token:{oldToken}`
     - `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`
     - append pid to `prunedPids[]`

3. Host repair (after pruning):
   - `hostPid = HGET s:{sid}:meta host_pid`
   - If `hostPid` is empty OR `SISMEMBER s:{sid}:participants:setup hostPid == 0`:
     - `newHost = SRANDMEMBER s:{sid}:participants:setup` (may be nil)
     - If `newHost` exists: `HSET s:{sid}:meta host_pid newHost`
     - Else: `HDEL s:{sid}:meta host_pid`
     - Set `hostChanged = (newHost != hostPid)`
   - Else `hostChanged = false`.

4. `hostPidNow = HGET s:{sid}:meta host_pid`. If empty (no participants), return `NOT_ENOUGH_PARTICIPANTS`.

5. Resolve host token:
   - `callerPid = GET s:{sid}:token:{hostToken}`
   - If missing: return `UNAUTHORIZED`.
   - Verify `callerPid == hostPidNow`, else return `NOT_HOST`.

6. Compute clamped TTL for this activity and refresh host presence + token + session lease:
   - `HMGET s:{sid}:meta created_at inactive_ttl_seconds hard_ttl_seconds presence_timeout_seconds` → `created_at`, `inactive_ttl_seconds`, `hard_ttl_seconds`, `presence_timeout_seconds`
   - `now = redis.call("TIME")[1]`
   - `remaining = min(inactive_ttl_seconds, hard_ttl_seconds - (now - created_at))`
   - If `remaining <= 0`: `HSET s:{sid}:meta state ENDED ended_reason timeout` and return `{ ok:false, code:"SESSION_ENDED", endedReason:"timeout" }` (consistent with `heartbeat.lua` — writes the ENDED state so the keyspace notification cleanup path fires correctly).
   - `SET s:{sid}:p:{callerPid}:presence "1" EX {presence_timeout_seconds}`
   - `EXPIRE s:{sid}:token:{hostToken} {remaining}`
   - `EXPIRE s:{sid}:meta {remaining}`

7. Defensive reset — delete only keys this script is about to write (idempotent from SETUP):
   ```
   DEL s:{sid}:config
   DEL s:{sid}:pool
   DEL s:{sid}:next_chunk_id
   DEL s:{sid}:participants:frozen
   DEL s:{sid}:participants:exhausted
   DEL s:{sid}:participants:names
   DEL s:{sid}:matches
   DEL s:{sid}:matches:all
   DEL s:{sid}:matches:valid
   DEL s:{sid}:matches:invalid
   DEL s:{sid}:supermatch
   DEL s:{sid}:liked:any
   ```
   Additionally, for each pid currently in `s:{sid}:participants:setup`, delete only runtime allocation keys (never delete `p:{pid}:meta` or `p:{pid}:presence`):
   - `DEL s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`

8. Count remaining: `pids = SMEMBERS s:{sid}:participants:setup`.
   - If `len(pids) < 2`, return `NOT_ENOUGH_PARTICIPANTS`.
   - If `len(pids) > 4`, return `TOO_MANY_PARTICIPANTS`.

9. Freeze the participant set for `RUNNING`:
   - `SADD s:{sid}:participants:frozen pids...`

10. Snapshot display names (durable, survives leave cleanup):
   - For each pid: `HSET s:{sid}:participants:names pid (HGET s:{sid}:p:{pid}:meta display_name)`

11. Verify pool size is sufficient:
   - `poolSize = len(poolMovieIds)`
   - `chunk_size = floor(poolSize / len(pids))`
   - If `chunk_size < 10`, return `POOL_TOO_SMALL`.

12. Store config in `s:{sid}:config` (HSET).

13. Shuffle and store pool:
   - Apply Fisher–Yates shuffle to the full `poolMovieIds` array (done once here; no per-chunk shuffling at runtime).
   - `RPUSH s:{sid}:pool` with shuffled IDs.

14. Compute sizing:
    - `solo_swipes = min(10, floor(chunk_size / 2))`
    - `HSET s:{sid}:meta chunk_size ... solo_swipes ...`

15. Allocate initial personal queues:
    - `next_chunk_id` was DELed in step 7; INCR on a missing key returns 1.
    - For each pid in `pids`:
      - `chunkId = INCR s:{sid}:next_chunk_id`
      - `start = (chunkId - 1) * chunk_size`
      - `end = start + chunk_size - 1`
      - `LRANGE s:{sid}:pool start end` → ids
      - `RPUSH s:{sid}:p:{pid}:personal ids...`
      - `SET s:{sid}:p:{pid}:solo_remaining solo_swipes`
      - `SET s:{sid}:p:{pid}:last_served_source "P"`

16. Transition to RUNNING:
    - `HSET s:{sid}:meta state RUNNING`

17. Return `{ ok:true, participantCount:len(pids), chunkSize:chunk_size, soloSwipes:solo_swipes, hostPid:hostPidNow, hostChanged, prunedPids }`.
#### B1.3 Join behavior and `join.lua`

- Allowed only when `state == SETUP`.
- v0 enforces a hard cap of **4** participants (P2). The cap is enforced atomically after pruning stale (presence-expired) lobby members.
- Joining creates: a new `pid` (opaque string), a token that maps to that pid, a presence key, and participant metadata (`display_name`).
- The first joiner becomes host (`host_pid`) if not already set.

**`join.lua` — atomic join (SETUP)**

Script signature:
```
Input:  sid, pid, token, displayName
Output:
  { ok:true, pid, token, isHost:bool, hostPid, hostChanged:bool, prunedPids:[...], state:"SETUP" }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"STATE_CONFLICT"|"TOO_MANY_PARTICIPANTS"|"DISPLAY_NAME_TAKEN", endedReason?:string }
```
Note: the application layer renames `hostPid → hostParticipantId` when constructing the HTTP response and WS broadcasts.

Script logic (atomic):
1. Resolve session existence + state:
   - `state = HGET s:{sid}:meta state`
   - If meta missing:
     - If `EXISTS s:{sid}:tomb`: return `{ ok:false, code:"SESSION_ENDED", endedReason:(HGET s:{sid}:tomb reason) }`.
     - Else return `NO_SESSION`.
   - If `state != SETUP`: return `STATE_CONFLICT`.

2. PRUNE_SETUP (collect pruned):
   - For each `oldPid` in `SMEMBERS s:{sid}:participants:setup` (max 4), if `s:{sid}:p:{oldPid}:presence` is missing:
     - `SREM s:{sid}:participants:setup oldPid`
     - `oldToken = HGET s:{sid}:p:{oldPid}:meta token`
     - If `oldToken` is non-empty: `DEL s:{sid}:token:{oldToken}`
     - `DEL s:{sid}:p:{oldPid}:meta s:{sid}:p:{oldPid}:presence s:{sid}:p:{oldPid}:personal s:{sid}:p:{oldPid}:inject:superlike s:{sid}:p:{oldPid}:inject:like s:{sid}:p:{oldPid}:queued_inject s:{sid}:p:{oldPid}:seen s:{sid}:p:{oldPid}:solo_remaining s:{sid}:p:{oldPid}:last_served_source s:{sid}:p:{oldPid}:votes`
     - append `oldPid` to `prunedPids[]`

3. Host repair (after pruning):
   - `hostPid = HGET s:{sid}:meta host_pid`
   - If `hostPid` is empty OR `SISMEMBER s:{sid}:participants:setup hostPid == 0`:
     - `newHost = SRANDMEMBER s:{sid}:participants:setup` (may be nil)
     - If `newHost` exists: `HSET s:{sid}:meta host_pid newHost`
     - Else: `HDEL s:{sid}:meta host_pid`
     - Set `hostChanged = (newHost != hostPid)` (or true if hostPid was non-empty and removed)
   - Else `hostChanged = false`.

4. Enforce cap: if `SCARD s:{sid}:participants:setup >= 4`, return `TOO_MANY_PARTICIPANTS`.

5. Enforce unique display name (case-insensitive):
   - Define `incomingKey = lower(trim(displayName))`.
   - For each `existingPid` in `SMEMBERS s:{sid}:participants:setup`:
     - `existingName = HGET s:{sid}:p:{existingPid}:meta display_name`
     - If `lower(trim(existingName)) == incomingKey`: return `DISPLAY_NAME_TAKEN`.

6. Compute clamped TTL for this activity and refresh session lease:
   - `HMGET s:{sid}:meta created_at inactive_ttl_seconds hard_ttl_seconds presence_timeout_seconds` → `created_at`, `inactive_ttl_seconds`, `hard_ttl_seconds`, `presence_timeout_seconds`
   - `now = redis.call("TIME")[1]`
   - `remaining = min(inactive_ttl_seconds, hard_ttl_seconds - (now - created_at))`
   - If `remaining <= 0`: `HSET s:{sid}:meta state ENDED ended_reason timeout` and return `{ ok:false, code:"SESSION_ENDED", endedReason:"timeout" }` (consistent with `heartbeat.lua` — writes the ENDED state so the keyspace notification cleanup path fires correctly).
   - `EXPIRE s:{sid}:meta {remaining}`

7. Mint participant:
   - `SADD s:{sid}:participants:setup pid`
   - `HSET s:{sid}:p:{pid}:meta display_name displayName token token`
   - `SET s:{sid}:token:{token} pid EX {remaining}`
   - `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`

8. Host assignment (first joiner):
   - If `HGET s:{sid}:meta host_pid` is empty, set it to `pid` and return `isHost=true`, else `isHost=false`.
   - Always return `hostPid = HGET s:{sid}:meta host_pid`.

#### B1.4 Leave behavior (SETUP)

Leaving during SETUP is handled by `leave.lua` (single leave script for both states). The script detects `state == SETUP` and performs:

- resolve `token → pid` (must exist),
- `SREM s:{sid}:participants:setup pid`,
- delete token, presence, and all per-participant keys (same key set as PRUNE_SETUP),
- if the leaver was the host: reassign `host_pid` to any remaining setup participant (or clear if none),
- return `{ ok:true, leftFrom:"SETUP", pid, hostChanged:bool, hostPid }`.

The application broadcasts:
- `participant_left { participantId: pid }`
- if `hostChanged == true`: `host_changed { participantId: hostPid }`


#### B1.5 Leave behavior (SETUP + RUNNING) and `leave.lua`

**`leave.lua` — atomic leave (branches by state)**

Script signature:
```
Input:  sid, token
Output:
  { ok:true,
    pid,
    leftFrom:"SETUP"|"RUNNING",
    hostPid?:string,
    hostChanged?:bool,
    sessionEnded?:bool,
    endedReason:"too_few_participants"|"supermatch"|"match_limit"|"deck_exhausted"|null
  }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"UNAUTHORIZED"|"NOT_FROZEN"|"STATE_CONFLICT", endedReason?:string }
```

**Note**: `EVALUATE_MATCH` is called during RUNNING leave for its Redis side-effects (writing to match structures). Match discovery fields are discarded — there are no match broadcast events to emit. Only `sessionEnded` / `endedReason` is propagated to the application for `session_ended` broadcasting (B6).

Script logic (atomic):

1. Resolve session existence + state:
   - `HMGET s:{sid}:meta state ended_reason` → `state`, `ended_reason`
   - If meta missing:
     - If `EXISTS s:{sid}:tomb`: return `{ ok:false, code:"SESSION_ENDED", endedReason:(HGET tomb reason) }`
     - Else return `{ ok:false, code:"NO_SESSION" }`
   - If `state == ENDED`: return `{ ok:false, code:"SESSION_ENDED", endedReason:ended_reason }`

2. Resolve token:
   - `pid = GET s:{sid}:token:{token}`
   - If missing: return `{ ok:false, code:"UNAUTHORIZED" }`

3. If `state == SETUP` (SETUP leave branch):
   - `SREM s:{sid}:participants:setup pid`
   - `DEL s:{sid}:token:{token}`
   - `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`
   - Host reassignment:
     - `hostPid = HGET s:{sid}:meta host_pid`
     - If `pid == hostPid`:
       - `newHost = SRANDMEMBER s:{sid}:participants:setup` (may be nil)
       - If `newHost` exists: `HSET s:{sid}:meta host_pid newHost`
       - Else: `HDEL s:{sid}:meta host_pid`
       - return `hostChanged:true`, `hostPid:newHost|null`
     - Else `hostChanged:false`, `hostPid:hostPid`
   - Return `{ ok:true, pid, leftFrom:"SETUP", hostPid, hostChanged, sessionEnded:false, endedReason:null }`.

4. If `state != RUNNING`: return `{ ok:false, code:"STATE_CONFLICT" }`.

5. RUNNING leave branch:
   - Require `SISMEMBER s:{sid}:participants:frozen pid == 1`, else return `{ ok:false, code:"NOT_FROZEN" }`.

6. Remove from frozen set and exhausted set:
   - `SREM s:{sid}:participants:frozen pid`
   - `SREM s:{sid}:participants:exhausted pid`

7. Revoke identity and clear per-participant runtime keys:
   - `DEL s:{sid}:token:{token}`
   - `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`
   - Note: `p:{pid}:meta` is deleted here (unlike PRUNE_SETUP in SETUP, where it was never written during RUNNING). Display name is already durably captured in `participants:names` at configure time and is not affected by this deletion.

8. Check too_few_participants:
   - If `SCARD s:{sid}:participants:frozen < 2`:
     - `HSET s:{sid}:meta state ENDED ended_reason too_few_participants`
     - Return `{ ok:true, pid, leftFrom:"RUNNING", sessionEnded:true, endedReason:"too_few_participants" }`.

9. Re-evaluate matches (departure shrinks the active set and may satisfy match conditions):
   - Compute active set: `activePids = filter(SMEMBERS participants:frozen where EXISTS presence)`.
   - Compute candidate movie IDs for evaluation:
     - `candidateMids = union of positive-voted movies of all activePids` (the bounding set).
     - For each `mid` in `candidateMids`: call `EVALUATE_MATCH(mid, activePids)` for Redis side-effects only.
   - Capture `sessionEnded` and `endedReason` from the last `EVALUATE_MATCH` call that returned `sessionEnded:true` (if any).

10. Check deck_exhausted — **only if `sessionEnded == false` from step 9** (prevents overwriting a `match_limit` or `supermatch` reason already written by EVALUATE_MATCH):
   - Recompute `activePids` (frozen ∩ presence).
   - If `#activePids > 0` and every pid in `activePids` is in `s:{sid}:participants:exhausted`:
     - `HSET s:{sid}:meta state ENDED ended_reason deck_exhausted`
     - Return `{ ok:true, pid, leftFrom:"RUNNING", sessionEnded:true, endedReason:"deck_exhausted" }`.

11. Return `{ ok:true, pid, leftFrom:"RUNNING", sessionEnded, endedReason }` (using values captured from step 9, or `sessionEnded:false, endedReason:null` if step 9 produced no end).
#### B1.6 Identity — participant tokens

Participants have no accounts. Identity is established at join time and lives only within the session.

- **Token format**: cryptographically random 32-byte value, hex-encoded (64-character string). Generated server-side at join time.
- **Transmission**:
  - HTTP: `Authorization: Bearer <token>`
  - WebSocket: `GET /ws?sid=<sid>&token=<token>` (browser APIs do not support custom headers)
- **Validation** (applied on every authenticated operation, inside Lua scripts — see B2.3):
  - A session is considered **known** if `s:{sid}:meta` **or** `s:{sid}:tomb` exists.
  - If only tombstone exists: treat as `ENDED` (ended reason from tomb).
  - Scripts resolve `token → pid` and enforce required state and membership constraints (`participants:frozen` when required).
  - Scripts return explicit error codes that the application maps to HTTP:
    - `NO_SESSION` → `404`
    - `UNAUTHORIZED` / `NOT_FROZEN` → `401`
    - `STATE_CONFLICT` / `SESSION_ENDED` → `409`

- **Host check** (`/configure` only): verified inside `configure.lua` by comparing resolved pid to `host_pid`.

- **TTL / lease refresh**: presence + token TTL + session lease (`s:{sid}:meta` TTL) are refreshed inside authenticated Lua scripts using the clamped TTL formula (hard-TTL enforced). The application must not perform separate refresh calls.

- **Revocation**: `POST /sessions/{sid}/leave` deletes the token key immediately via `leave.lua` (works in both SETUP and RUNNING).
- **Lost token**: not recoverable in v0. The participant must rejoin and receives a new `pid` and token.

#### B1.7 Session timeout

Two timeouts apply:

- **Participant presence timeout** (short): a participant is considered inactive when their presence key expires (see B2).
- **Session inactivity TTL** (long): if no session activity occurs for `INACTIVE_TTL_SECONDS` (3600s), the session expires.

A hard cap of `HARD_TTL_SECONDS` (43200s = 12h) applies regardless of activity.

**Lease-key model**: the session "lease" is the TTL of `s:{sid}:meta`. The initial TTL is set at session creation (`POST /sessions`) to `INACTIVE_TTL_SECONDS`. Authenticated scripts refresh it on activity (B2.3). Most other session keys do not have individual TTLs; they are cleaned up when the lease expires.

**Timeout signaling and cleanup**: when `s:{sid}:meta` expires (keyspace notification, B2.2), the server — regardless of session state at the time:
1. broadcasts `session_ended` with `reason: "timeout"` (trigger only — no match data) to any connected WebSocket clients,
2. writes tombstone `s:{sid}:tomb` with `reason=timeout` and `ended_at`,
3. best-effort scan-and-delete `s:{sid}:*`.

---

### B2 — Presence and active participant resolution

#### B2.1 Active participant definition

During `RUNNING`, a `pid` is **eligible** to act (cards/votes/WS) iff it is in the frozen set:
`SISMEMBER s:{sid}:participants:frozen pid == 1`

A participant is **active** if and only if it is eligible AND its presence key `s:{sid}:p:{pid}:presence` exists.

The active set is always **derived at runtime**: `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`. There is no durable "active" set.

**Presence expiry vs explicit leave — behavioral asymmetry**:

| Event | Effect on `frozen` | Effect on `active` | Re-evaluation fires? |
|---|---|---|---|
| Presence expires (passive disconnect) | None | Removed | No — the next incoming vote naturally evaluates against the now-smaller active set |
| Explicit `/leave` | Removed | Removed | Yes — `leave.lua` re-evaluates because no future vote will naturally trigger it |

This asymmetry is intentional: passive disconnection does not block the group. A participant whose phone dies stops being counted for match requirements, and the remaining participants can reach a decision without them.

The presence key has TTL = `PRESENCE_TIMEOUT_SECONDS` (120s) and is refreshed on:
- any authenticated HTTP call (`/cards`, `/vote`, `/me`)
- WebSocket `keepalive` (via `heartbeat.lua`)

The required keepalive interval is defined in SPEC.md (WS `Client → Server messages` section).

#### B2.2 Keyspace notifications and `heartbeat.lua`

Keyspace notifications are enabled at startup: `CONFIG SET notify-keyspace-events KEx`.

The server opens a dedicated Redis subscriber connection and subscribes to `__keyevent@0__:expired`.

On every key expiry event:

- **If key matches `s:*:p:*:presence`**: parse `{sid}` and `{pid}`. Participant is now inactive. Broadcast `participant_inactive` with `{ participantId: pid }` to all connected clients for that sid (mandatory).

When an inactive participant becomes active again during `SETUP`, the server broadcasts `participant_active` based on `heartbeat.lua` returning `becameActive:true`.

- **If key matches `s:*:meta`**: parse `{sid}`. Session lease expired. This represents an inactivity timeout. Broadcast `session_ended` with `{ reason: "timeout" }`, write tombstone, best-effort scan-and-delete `s:{sid}:*`.

**`heartbeat.lua` — WebSocket keepalive**

This is the canonical refresh path: it validates the token, enforces hard-TTL clamping, and refreshes presence + token TTL + session lease in one atomic call.

Script signature:
```
Input:  sid, token
Output:
  { ok:true, state:"SETUP"|"RUNNING", becameActive:bool }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"UNAUTHORIZED"|"NOT_FROZEN", endedReason?:string }
```

Script logic (atomic):
1. Read meta:
   - `HMGET s:{sid}:meta state created_at inactive_ttl_seconds hard_ttl_seconds presence_timeout_seconds ended_reason`
2. If meta missing:
   - If `EXISTS s:{sid}:tomb`: return `{ ok:false, code:"SESSION_ENDED", endedReason:(HGET tomb reason) }`.
   - Else return `{ ok:false, code:"NO_SESSION" }`.
3. If `state == ENDED`: return `{ ok:false, code:"SESSION_ENDED", endedReason:ended_reason }`.
4. `pid = GET s:{sid}:token:{token}`. If missing: return `{ ok:false, code:"UNAUTHORIZED" }`.
5. Membership:
   - If `state == RUNNING`: require `SISMEMBER s:{sid}:participants:frozen pid == 1`. If not: return `{ ok:false, code:"NOT_FROZEN" }`.
   - If `state == SETUP`: require `SISMEMBER s:{sid}:participants:setup pid == 1`. If not: return `{ ok:false, code:"UNAUTHORIZED" }`.
6. Compute clamped TTL:
   - `now = redis.call("TIME")[1]` (seconds).
   - `remaining = min(inactive_ttl_seconds, hard_ttl_seconds - (now - created_at))`.
   - If `remaining <= 0`: `HSET s:{sid}:meta state ENDED ended_reason timeout` and return `{ ok:false, code:"SESSION_ENDED", endedReason:"timeout" }`.
7. Refresh:
   - `wasPresent = EXISTS s:{sid}:p:{pid}:presence`
   - `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`
   - `EXPIRE s:{sid}:token:{token} {remaining}`
   - `EXPIRE s:{sid}:meta {remaining}`
8. Return `{ ok:true, state, becameActive:(wasPresent == 0) }`.


#### B2.3 Auth + refresh inside scripts (AUTH_REFRESH)

All authenticated Lua scripts (`configure.lua`, `serve_cards.lua`, `vote.lua`, `me.lua`, `leave.lua`, and `heartbeat.lua`) MUST start with the same auth + refresh logic:

- Resolve session existence as: session is known if `s:{sid}:meta` **or** `s:{sid}:tomb` exists.
- Treat tombstone-only sessions as `ENDED` (`endedReason` from tomb).
- Resolve `token → pid` inside the script.
- Enforce required `state` and membership constraints (`participants:frozen` when required).
- Refresh presence + token TTL + session lease with the clamped TTL calculation (hard-TTL enforced).

Note: `configure.lua`'s AUTH_REFRESH (steps 5–6) is structurally identical to the others but includes an additional host check (step 5 verifies `callerPid == hostPidNow` after resolving the token).

Presence/TTL refresh must never be issued as a standalone round trip by the application layer.

---

### B3 — Card serving (`serve_cards.lua`)

`serve_cards.lua` is the hot-path script that serves up to `count` cards to a participant in one atomic Redis call.

Script signature:
```
Input:  sid, token, count
Output:
  { ok:true,
    cards:[mid, ...],
    soloRemaining:int,
    lastServedSource:"P"|"I",
    exhausted:bool,
    sessionEnded:bool,
    endedReason:"deck_exhausted"|null
  }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"UNAUTHORIZED"|"NOT_FROZEN"|"STATE_CONFLICT", endedReason?:string }
```

Preconditions (checked inside script via AUTH_REFRESH, B2.3):
- `state == RUNNING`
- resolved `pid ∈ s:{sid}:participants:frozen`
- presence + token TTL + session lease refreshed with hard-TTL clamp

**Step 0 — AUTH_REFRESH**
- Resolve `token → pid`, require `state == RUNNING` and `pid ∈ participants:frozen`.
- Refresh presence + token TTL + session lease with hard-TTL clamp (B2.3).
- If any check fails: return `{ ok:false, code:... }`.

#### B3.1 Terminal exhaustion check (at script start)

If `SISMEMBER s:{sid}:participants:exhausted pid == 1`, immediately return:
```
{
  ok: true,
  cards: [],
  exhausted: true,
  sessionEnded: false,
  endedReason: null,
  soloRemaining: GET s:{sid}:p:{pid}:solo_remaining,
  lastServedSource: GET s:{sid}:p:{pid}:last_served_source
}
```
All fields must be populated — the client uses `soloRemaining` and `lastServedSource` to render state.

#### B3.2 Solo phase

While `solo_remaining > 0`:
- Only PERSONAL serving is allowed.
- `LPOP s:{sid}:p:{pid}:personal`
- If personal is empty: attempt runtime chunk allocation (B4). If pool fully depleted: proceed to terminal exhaustion (B3.5).
- Apply skip rules (B3.4). If invalid, keep popping.
- On valid candidate: `DECR s:{sid}:p:{pid}:solo_remaining`, `SADD seen`, set `last_served_source = P`, append to result list.

Note: the solo phase reduces early collisions but does not eliminate all concurrency (injection can occur during solo; solo affects only serving, not enqueueing).

#### B3.3 Post-solo serving

After `solo_remaining == 0`, alternates between PERSONAL and INJECTED based on `last_served_source`.

Decision logic:
- If `last_served_source == P` and (`LLEN s:{sid}:p:{pid}:inject:superlike > 0` OR `LLEN s:{sid}:p:{pid}:inject:like > 0`) → attempt INJECTED.
- Otherwise → attempt PERSONAL. In particular, after serving an INJECTED card (`last_served_source == I`), **always** attempt PERSONAL next — regardless of remaining inject queue depth. This enforces strict 1:1 alternation (P→I→P→I...).

**PERSONAL serve**:
1. `LPOP personal`. If empty: attempt runtime chunk allocation (B4). If pool depleted: proceed to terminal exhaustion (B3.5).
2. Apply skip rules (B3.4).
3. On valid candidate: `SADD seen`, set `last_served_source = P`, append.

**INJECTED serve attempt**:
1. `LPOP inject:superlike`, else `LPOP inject:like`.
2. On pop: `SREM queued_inject movieId`.
3. Apply skip rules (B3.4). If invalid, discard and retry from step 1.
4. If both injected queues are empty: fall back to PERSONAL serve.
5. On valid injected candidate: `SADD seen`, set `last_served_source = I`, append.

#### B3.4 Skip rules

Before yielding any candidate:
- Skip if vetoed: `SCARD s:{sid}:m:{mid}:pass > 0`
- Skip if already seen: `SISMEMBER s:{sid}:p:{pid}:seen mid`
- Skip if already a valid match: `SISMEMBER s:{sid}:matches:valid mid`

#### B3.5 Terminal exhaustion

When the selection loop cannot produce any more cards and the pool is fully depleted (chunk allocation in B4 found `start >= LLEN pool`):

**Rule (critical for UX correctness)**:
- If this call has already produced at least 1 card, the script MUST **not** mark the participant exhausted and MUST **not** end the session in this call. (The caller still has fresh cards to swipe/vote. Exhaustion is only finalized on the next `/cards` call that returns 0 cards.)
- Exhaustion (and potential `deck_exhausted` end) is only finalized when the script returns **0 cards**.

If `cards` is empty at the moment depletion is detected:

1. `SADD s:{sid}:participants:exhausted pid`
2. `SET s:{sid}:p:{pid}:solo_remaining 0` (clamp for coherence — `/me` and B3.1 read the stored value)
3. Compute `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`.
4. If `#activePids > 0` and every pid in `activePids` is in `participants:exhausted`:
   - `HSET s:{sid}:meta state ENDED ended_reason deck_exhausted`
   - return `{ ok:true, exhausted:true, sessionEnded:true, endedReason:"deck_exhausted", cards:[], soloRemaining:0, lastServedSource: GET s:{sid}:p:{pid}:last_served_source }`
5. Else:
   - return `{ ok:true, exhausted:true, sessionEnded:false, endedReason:null, cards:[], soloRemaining:0, lastServedSource: GET s:{sid}:p:{pid}:last_served_source }`

The application broadcasts `session_ended` per B6 when `sessionEnded: true`.

---

### B4 — Chunking and allocation

#### B4.1 Configure-time chunk sizing

```
chunk_size = floor(poolSize / participantCount)
solo_swipes = min(10, floor(chunk_size / 2))
```

Both values stored in `s:{sid}:meta`. If `chunk_size < 10`, configure fails with `POOL_TOO_SMALL`.

#### B4.2 Runtime chunk allocation (inside `serve_cards.lua`)

When a participant's personal queue is empty at runtime:

1. `chunk_size = HGET s:{sid}:meta chunk_size`
2. `current_id = GET s:{sid}:next_chunk_id` (treat as 0 if missing)
3. `start = current_id * chunk_size`
4. If `start >= LLEN s:{sid}:pool`: pool is fully depleted. Return to caller (B3.5 handles terminal exhaustion). **Do not INCR** — the slot must not be consumed if allocation cannot proceed.
5. `INCR s:{sid}:next_chunk_id` (claim the chunk atomically)
6. `LRANGE s:{sid}:pool start start+chunk_size-1` → slice
7. `RPUSH s:{sid}:p:{pid}:personal` with slice IDs

`solo_remaining` and `last_served_source` are not reset by runtime allocation.

---

### B5 — Vote processing

#### B5.0 — Shared subroutine: `EVALUATE_MATCH`

Implemented identically inside both `vote.lua` and `leave.lua`. Encapsulates all match/supermatch recording logic including dedup gates and stop condition checks.

```
EVALUATE_MATCH(sid, mid, activePids) → { isNewMatch, isNewSuperMatch, sessionEnded, endedReason }
```

**Preconditions** (caller's responsibility):
- `#activePids >= 2`
- movie is not vetoed (`SCARD m:{mid}:pass == 0`)
- movie is not in `matches:invalid`

**Defensive guards** (inside `EVALUATE_MATCH`, mandatory):
- If `#activePids < 2`: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- If vetoed (`SCARD m:{mid}:pass > 0`): return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- If `SISMEMBER s:{sid}:matches:invalid mid == 1`: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.

**Read votes:**
```
superlikers = SMEMBERS s:{sid}:m:{mid}:superlike
likers      = SMEMBERS s:{sid}:m:{mid}:like
voted       = union(superlikers, likers)
```

**Compute:**
```
allSuperLiked = (activePids ⊆ superlikers)
allLiked      = (activePids ⊆ voted)
```

If neither: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.

**SUPER_MATCH branch** (evaluated first):

If `allSuperLiked`:
- `SADD s:{sid}:matches:all mid`. If returns 0 (already recorded): return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- If returns 1:
  - `RPUSH s:{sid}:matches mid`
  - `SADD s:{sid}:matches:valid mid`
  - `SETNX s:{sid}:supermatch mid`
  - set `isNewSuperMatch = true`, `isNewMatch = true`
- If `HGET s:{sid}:meta stop_supermatch == 1`:
  - `HSET s:{sid}:meta state ENDED ended_reason supermatch`
  - return `{ isNewMatch:true, isNewSuperMatch:true, sessionEnded:true, endedReason:"supermatch" }`
- Fall through to match_limit check.

**MATCH branch** (only if `allLiked` and not `allSuperLiked`):

- `SADD s:{sid}:matches:all mid`. If returns 0: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- If returns 1:
  - `RPUSH s:{sid}:matches mid`
  - `SADD s:{sid}:matches:valid mid`
  - set `isNewMatch = true`

**match_limit check** (after either branch, when `isNewMatch == true` and not already ENDED):

If `SCARD s:{sid}:matches:valid >= HGET s:{sid}:meta stop_match_count`:
- `HSET s:{sid}:meta state ENDED ended_reason match_limit`
- return `{ isNewMatch, isNewSuperMatch, sessionEnded:true, endedReason:"match_limit" }`

Return `{ isNewMatch, isNewSuperMatch, sessionEnded:false, endedReason:null }`.

---

#### B5.1 — `vote.lua`

Script signature:
```
Input:  sid, token, movieId, voteValue ("SUPER_LIKE"|"LIKE"|"PASS")
Output:
  { ok:true,
    status:"ok"|"idempotent",
    isNewMatch:bool,
    isNewSuperMatch:bool,
    wasValidMatch:bool,
    sessionEnded:bool,
    endedReason:"supermatch"|"match_limit"|null
  }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"UNAUTHORIZED"|"NOT_FROZEN"|"STATE_CONFLICT"|"VOTE_CONFLICT"|"MOVIE_NOT_SERVED", endedReason?:string }
```

`wasValidMatch` is `true` when `voteValue == "PASS"` and the movie was in `matches:valid` before this vote — used by the application layer to emit `match_invalidated`.

Preconditions (checked inside script via AUTH_REFRESH, B2.3):
- `state == RUNNING`
- resolved `pid ∈ s:{sid}:participants:frozen`
- presence + token TTL + session lease refreshed with hard-TTL clamp

**Step 0 — AUTH_REFRESH**
- Resolve `token → pid`, require `state == RUNNING` and `pid ∈ participants:frozen`.
- Refresh presence + token TTL + session lease with hard-TTL clamp (B2.3).
- If any check fails: return `{ ok:false, code:... }`.

**Step 1 — Served guard (mandatory)**

- If `SISMEMBER s:{sid}:p:{pid}:seen movieId == 0`: return `{ ok:false, code:"MOVIE_NOT_SERVED" }`.

**Step 2 — Idempotency check**
- `existingVote = HGET s:{sid}:p:{pid}:votes movieId`
- If `existingVote == voteValue`: return `{ ok:true, status:"idempotent", wasValidMatch:false, isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- If `existingVote` exists and differs: return `{ ok:false, code:"VOTE_CONFLICT" }`.

**Step 3 — Vote write**
- `HSET s:{sid}:p:{pid}:votes movieId voteValue`
- Write to per-movie vote set:
  - `SUPER_LIKE` → `SADD s:{sid}:m:{mid}:superlike pid`
  - `LIKE` → `SADD s:{sid}:m:{mid}:like pid`
  - `PASS` → `SADD s:{sid}:m:{mid}:pass pid`

**Step 4 — liked:any update and result invalidation**

On `LIKE` or `SUPER_LIKE`:
- `SADD s:{sid}:liked:any movieId`

On `PASS`:
- `wasValidMatch = SISMEMBER s:{sid}:matches:valid movieId` (capture before removal)
- `SADD s:{sid}:matches:invalid movieId`
- `SREM s:{sid}:matches:valid movieId`
- `matches` (LIST) and `matches:all` (SET) are never modified on invalidation.
- Return `{ ok:true, status:"ok", wasValidMatch, isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.

**Step 5 — Injection fanout** (LIKE/SUPER_LIKE only; return immediately if vetoed)

If vetoed (`SCARD s:{sid}:m:{mid}:pass > 0`): return `{ ok:true, status:"ok", wasValidMatch:false, isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.

- `candidateRecipients = SMEMBERS s:{sid}:participants:frozen`
- For each `recipientPid` where `recipientPid != pid`:
  - Skip if `SISMEMBER s:{sid}:p:{recipientPid}:seen movieId`
  - Dedup: `SADD s:{sid}:p:{recipientPid}:queued_inject movieId` must return 1
  - `SUPER_LIKE` → `RPUSH ...:inject:superlike movieId`; `LIKE` → `RPUSH ...:inject:like movieId`

**Step 6 — Match evaluation** (LIKE/SUPER_LIKE only, not vetoed)

- `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`
- If `#activePids < 2`: return `{ ok:true, status:"ok", wasValidMatch:false, isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- Call `EVALUATE_MATCH(sid, movieId, activePids)` and propagate its output fields into the final return: `{ ok:true, status:"ok", wasValidMatch:false, isNewMatch, isNewSuperMatch, sessionEnded, endedReason }`.

---

### B6 — Session end broadcasting

Whenever a script returns `sessionEnded:true`, the application layer MUST:
1. Derive `ended_reason` from the script output.
2. Broadcast `session_ended` with `{ reason }` to all connected WebSocket clients in the session room.

The `session_ended` event is a **trigger signal only** — it carries the reason but not match data. The client responds by navigating to the end screen and calling `GET /sessions/{sid}/results` to fetch the full result payload. This keeps the WS event lightweight and makes `GET /results` the single authoritative source of end-screen data for both the "just ended" case and the "reconnected after end" case.

This applies whether the session was ended by `vote.lua`, `leave.lua`, or `serve_cards.lua`.

---

---

### B7 — Participant state (`me.lua`)

`me.lua` returns the caller's participant state during RUNNING and refreshes presence + TTLs (B2.3).

Script signature:
```
Input:  sid, token
Output:
  { ok:true,
    participantId,
    displayName,
    soloRemaining:int,
    lastServedSource:"P"|"I",
    injectSuperlikeQueueDepth:int,
    injectLikeQueueDepth:int,
    exhausted:bool
  }
  or { ok:false, code:"NO_SESSION"|"SESSION_ENDED"|"UNAUTHORIZED"|"NOT_FROZEN"|"STATE_CONFLICT", endedReason?:string }
```

Script logic (atomic):
1. AUTH_REFRESH with required `state == RUNNING` (B2.3). If not RUNNING, return `ok:false, code:"STATE_CONFLICT"`.
2. Read fields:
   - `participantId = pid` (resolved during AUTH_REFRESH in step 1)
   - `displayName = HGET s:{sid}:p:{pid}:meta display_name`
   - `soloRemaining = GET s:{sid}:p:{pid}:solo_remaining` (default 0 if missing)
   - `lastServedSource = GET s:{sid}:p:{pid}:last_served_source` (default "P" if missing)
   - `injectSuperlikeQueueDepth = LLEN s:{sid}:p:{pid}:inject:superlike`
   - `injectLikeQueueDepth = LLEN s:{sid}:p:{pid}:inject:like`
   - `exhausted = SISMEMBER s:{sid}:participants:exhausted pid`
3. Return payload.