# Redis schema v36

**This document is the storage truth.** It defines Redis keys, types, TTL policy, and storage invariants.

**This document does:**
- define keyspace, types, and TTL policy
- define invariants that must always hold

**This document does NOT:**
- define HTTP/WS contract (see `SPEC.md`)
- define UI flows (see `UI.md`)
- define script algorithms beyond their storage effects (see `SCRIPTS.md`)

---


## Key registry (K-IDs)

| K ID | Pattern | Redis type |
|---|---|---|
| K-001 | `s:{sid}:meta` | HASH |
| K-002 | `s:{sid}:config` | HASH |
| K-003 | `s:{sid}:tomb` | HASH |
| K-004 | `s:{sid}:participants:setup` | SET |
| K-005 | `s:{sid}:participants:frozen` | SET |
| K-006 | `s:{sid}:participants:exhausted` | SET |
| K-007 | `s:{sid}:participants:names` | HASH |
| K-008 | `s:{sid}:p:{pid}:meta` | HASH |
| K-009 | `s:{sid}:p:{pid}:presence` | STRING |
| K-010 | `s:{sid}:token:{token}` | STRING |
| K-011 | `s:{sid}:pool` | LIST |
| K-012 | `s:{sid}:next_chunk_id` | STRING/INT |
| K-013 | `s:{sid}:m:{mid}:superlike` | SET |
| K-014 | `s:{sid}:m:{mid}:like` | SET |
| K-015 | `s:{sid}:m:{mid}:pass` | SET |
| K-016 | `s:{sid}:p:{pid}:personal` | LIST |
| K-017 | `s:{sid}:p:{pid}:inject:superlike` | LIST |
| K-018 | `s:{sid}:p:{pid}:inject:like` | LIST |
| K-019 | `s:{sid}:p:{pid}:queued_inject` | SET |
| K-020 | `s:{sid}:p:{pid}:seen` | SET |
| K-021 | `s:{sid}:p:{pid}:solo_remaining` | STRING/INT |
| K-022 | `s:{sid}:p:{pid}:last_served_source` | STRING |
| K-023 | `s:{sid}:p:{pid}:votes` | HASH |
| K-024 | `s:{sid}:matches` | LIST |
| K-025 | `s:{sid}:matches:all` | SET |
| K-026 | `s:{sid}:matches:valid` | SET |
| K-027 | `s:{sid}:matches:invalid` | SET |
| K-028 | `s:{sid}:supermatch` | STRING |
| K-029 | `s:{sid}:liked:any` | SET |

---

## Invariants (INV-IDs)

| INV ID | Definition |
|---|---|
| INV-001 | A session is **known** iff `s:{sid}:meta` **or** `s:{sid}:tomb` exists. |
| INV-002 | In `SETUP`, `host_pid` must be empty (no participants) or be a member of `participants:setup`. |
| INV-003 | Token authentication resolves `token → pid` via `s:{sid}:token:{token}`; authenticated operations must refresh presence + TTLs with hard-TTL clamp. |
| INV-004 | Chunk allocation uses the global `next_chunk_id` cursor; allocated slices are disjoint. |
| INV-005 | Hard TTL clamp applies to **every** authenticated refresh path (HTTP and WS keepalive). |
| INV-006 | Terminal exhaustion sets `solo_remaining = 0` and adds pid to `participants:exhausted`. |
| INV-007 | Client-visible matches must be derived from `matches` list filtered by `matches:valid`, excluding any in `matches:invalid`. |

---

## Redis data model (detailed)

### Key naming convention

All keys are prefixed by `s:{sid}:` to make session cleanup, debugging, and TTL policy straightforward.

### Session metadata

| Key | Type | Description |
|---|---|---|
| `s:{sid}:meta` | HASH | Session configuration and runtime state |
| `s:{sid}:config` | HASH | Tonight question answers (immutable after `RUNNING`) |
| `s:{sid}:tomb` | HASH | Short-lived tombstone for expired/ended sessions (`reason` + `ended_at`) |

**`s:{sid}:meta` fields**

| Field | Value |
|---|---|
| `state` | `SETUP` \| `RUNNING` \| `ENDED` |
| `ended_reason` | `supermatch` \| `match_limit` \| `deck_exhausted` \| `too_few_participants` \| `timeout` (present only when ENDED or tombstone) |
| `host_pid` | pid of the host |
| `created_at` | Unix timestamp |
| `chunk_size` | `floor(poolSize / participantCount)` |
| `solo_swipes` | `min(10, floor(chunk_size / 2))` |
| `stop_supermatch` | `1` |
| `stop_match_count` | `3` |
| `inactive_ttl_seconds` | from env (`INACTIVE_TTL_SECONDS`) |
| `hard_ttl_seconds` | from env (`HARD_TTL_SECONDS`) |
| `presence_timeout_seconds` | from env (`PRESENCE_TIMEOUT_SECONDS`) |

**Note on TTL fields in meta**: `inactive_ttl_seconds`, `hard_ttl_seconds`, and `presence_timeout_seconds` are stored in `s:{sid}:meta` and are the **authoritative** TTL configuration for the session. All authenticated scripts read these fields from meta to compute the hard-clamped refresh TTL.

**`s:{sid}:config` fields**: `mood`, `energy`, `runtime_min` (nullable integer, minutes), `runtime_max` (nullable integer, minutes), `mainstream_level`, `no_go_genres` (serialized array).

### Participants

| Key | Type | Description |
|---|---|---|
| `s:{sid}:participants:setup` | SET | Current lobby members (SETUP only). Pruned on stale presence by PRUNE_SETUP in `join.lua` and `configure.lua`. No history. |
| `s:{sid}:participants:frozen` | SET | Eligible pids selected at configure-time. Cannot grow after `RUNNING`. Shrinks only on explicit `/leave` (not on presence expiry). |
| `s:{sid}:participants:exhausted` | SET | Terminally exhausted pids. |
| `s:{sid}:participants:names` | HASH | pid → displayName. Snapshot of all frozen participants' display names taken at configure time. Immutable after `RUNNING`. Survives `/leave` cleanup — used by `/results` to attribute votes to names even for participants who left. |
| `s:{sid}:p:{pid}:meta` | HASH | Participant metadata (`display_name`, `token`). Deleted on leave. The `token` field enables PRUNE_SETUP to revoke tokens deterministically. |
| `s:{sid}:p:{pid}:presence` | STRING | `"1"`, TTL = `PRESENCE_TIMEOUT_SECONDS`. Expiry makes participant inactive but does NOT remove them from `participants:frozen`. |
| `s:{sid}:token:{token}` | STRING | value = `pid`, TTL = `INACTIVE_TTL_SECONDS`. |

The **active set** is not a stored key. It is always derived at runtime:
`activePids = filter(SMEMBERS participants:frozen, EXISTS p:{pid}:presence)`

### Global pool and chunk index

| Key | Type | Description |
|---|---|---|
| `s:{sid}:pool` | LIST | Global pool, pre-shuffled at configure time. Fixed size — never grows after session start. Sequential slices are allocated as chunks. |
| `s:{sid}:next_chunk_id` | STRING/INT | Number of chunks already claimed (missing = 0). The next chunk index is the current value. |

### Per-movie vote records

For each movie `mid` that receives any vote:

| Key | Type |
|---|---|
| `s:{sid}:m:{mid}:superlike` | SET (pids) |
| `s:{sid}:m:{mid}:like` | SET (pids) |
| `s:{sid}:m:{mid}:pass` | SET (pids) |

### Per-participant state

| Key | Type | Description |
|---|---|---|
| `s:{sid}:p:{pid}:personal` | LIST | Current chunk — sequential slice of the pre-shuffled global pool. |
| `s:{sid}:p:{pid}:inject:superlike` | LIST | Injected SUPER_LIKE FIFO. |
| `s:{sid}:p:{pid}:inject:like` | LIST | Injected LIKE FIFO. |
| `s:{sid}:p:{pid}:queued_inject` | SET | Dedup guard for inject queues. |
| `s:{sid}:p:{pid}:seen` | SET | Served movie IDs. |
| `s:{sid}:p:{pid}:solo_remaining` | STRING/INT | Initialized to `solo_swipes`, decremented by `serve_cards.lua`. |
| `s:{sid}:p:{pid}:last_served_source` | STRING | `P` or `I`. |
| `s:{sid}:p:{pid}:votes` | HASH | movieId → voteValue. |

**Important — Lua cleanup list**: The scripts that remove participants (`join.lua` PRUNE_SETUP, `configure.lua` PRUNE_SETUP, `leave.lua`) each issue an explicit `DEL` of all known per-participant keys. If a new per-participant key is added to this data model, it **must** also be added to the participant-delete `DEL` call in all relevant scripts. Note: `s:{sid}:participants:names` is NOT a per-participant key and is NOT deleted on leave — it is a session-level snapshot.

### Results

| Key | Type | Description |
|---|---|---|
| `s:{sid}:matches` | LIST | All matched movie IDs in discovery order (both MATCHes and SUPER_MATCHes). Append-only; never modified. |
| `s:{sid}:matches:all` | SET | Dedup gate: ensures a movie is appended to `matches` at most once. A movie is in this set iff it has ever become a MATCH or SUPER_MATCH. |
| `s:{sid}:matches:valid` | SET | Currently valid matches. Added to on MATCH or SUPER_MATCH; removed on PASS. Also serves as the stop condition counter: `SCARD matches:valid >= stop_match_count` triggers `match_limit`. |
| `s:{sid}:matches:invalid` | SET | Permanently invalidated movies (any PASS adds a mid here and it is never re-validated). |
| `s:{sid}:supermatch` | STRING | movieId of the supermatch (SETNX; once set, never changed). |
| `s:{sid}:liked:any` | SET | All movie IDs that received at least one LIKE or SUPER_LIKE from any participant. Updated in `vote.lua` on every positive vote. Used by `/results` to build the "liked but not matched" section. |

**Why three match sets?**
- `matches` (LIST): preserves discovery order for client display.
- `matches:all` (SET): O(1) dedup gate so a movie is never appended to `matches` twice, even across re-evaluations in `leave.lua`.
- `matches:valid` (SET): live validity filter and stop condition counter. Removing a movie on PASS is the complete invalidation mechanism.
- `matches:invalid` (SET): permanent veto record, ensuring a movie once invalidated can never re-enter `matches:valid` even under re-evaluation.

A SUPER_MATCH movie is written into all four match structures identically to a regular MATCH, and additionally sets the `supermatch` key. It therefore appears in `valid_matches_in_order` and as `valid_supermatch`.

**Client-visible result derivation** (mandatory — used by all WS events and HTTP responses):
```
valid_matches_in_order = [mid in s:{sid}:matches where SISMEMBER matches:valid mid]
valid_supermatch = GET supermatch, only if NOT SISMEMBER matches:invalid supermatch_mid
```

Any result payload MUST use this derivation and MUST exclude invalidated IDs.

### TTL policy

v0 uses a **lease-key** approach:

- `s:{sid}:meta` carries a TTL set at session creation (`POST /sessions`) and refreshed on activity (see B2.3), clamped by `HARD_TTL_SECONDS`. The initial TTL at creation equals `INACTIVE_TTL_SECONDS`. This means an empty session that nobody ever joins expires naturally without any special handling.
- Participant `presence` and `token` keys have their own TTLs, refreshed on activity.
- Other session keys (pool, votes, seen sets, per-movie sets, etc.) are created without individual TTLs for performance; they are cleaned up when the lease expires.

When the lease expires (`meta` expires), the server — regardless of whether the session was in `SETUP` or `RUNNING` at the time:
1. emits a `session_ended` event with `reason: "timeout"` to any still-connected WebSocket clients,
2. writes a short-lived tombstone `s:{sid}:tomb` (`reason=timeout`, `ended_at`) with TTL = `TOMB_TTL_SECONDS`,
3. best-effort deletes remaining keys by scanning and deleting `s:{sid}:*`.

The tombstone (TTL `TOMB_TTL_SECONDS`, default 600s) serves two purposes: returning a meaningful `ENDED` reason to late callers, and debuggability.

---