# Specifications (v21)

---

## Part 1 — Introduction

The goal of this project is to help a couple or a group of friends **choose a movie for tonight** quickly and enjoyably in a swipe-based experience. Instead of browsing endless catalogs together, each participant explores a curated selection of movies by swiping on poster cards, and the system surfaces titles the group genuinely agrees on.

The experience is intentionally designed to feel like **independent exploration** rather than a synchronized "everyone sees the same list" flow: each person can browse at their own pace, react honestly, and still converge toward a shared decision.

This spec describes the **v0 backend** for that experience: short-lived, session-based, Redis-centric, with WebSocket events for a responsive UI. Movie data is served from a local SQLite database populated from a pre-built dataset — no external API calls on the critical path.

---

## Part 2 — Product Fundamentals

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
- **All active participants are exhausted**: every active participant (frozen ∩ presence) has no remaining cards and the pool is fully consumed, or
- **Too few participants**: `|participants:frozen| < 2` after an explicit leave, or
- **Timeout**: session lease expiry.

A zero-match exhaustion result is valid. The result screen shows an empty matches list.

The `session_ended` event `reason` field reflects which condition triggered: `supermatch`, `match_limit`, `deck_exhausted`, `too_few_participants`, or `timeout`.

### P6 — Initial movie pool (tonight questions)

The host answers a small set of "tonight questions" (mood, energy, time budget, mainstream level, no-go genres). These are used to build an **initial movie pool** by querying the local SQLite database (Part 4).

Pool constraints in v0:
- The pool is a fixed list of movie IDs queried once at configure time. It never grows after that.
- The pool is deduplicated (guaranteed by SQL primary key).
- The pool is **shuffled once at configure time** (Fisher–Yates on the full list before storing). All subsequent chunk allocations are simply sequential slices of this pre-shuffled list.
- If the pool is too small to allocate a meaningful personal queue to each participant at start, the configure request fails (minimum `chunk_size` is 10; see B4.1).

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

## Part 3 — Redis Data Model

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
| `inactive_ttl_seconds` | from env |
| `hard_ttl_seconds` | from env |
| `presence_timeout_seconds` | from env |

**`s:{sid}:config` fields**: `mood`, `energy`, `time_budget`, `mainstream_level`, `no_go_genres` (serialized array).

### Participants

| Key | Type | Description |
|---|---|---|
| `s:{sid}:participants:setup` | SET | Current lobby members (SETUP only). Pruned on stale presence by PRUNE_SETUP in `join.lua` and `configure.lua`. No history. |
| `s:{sid}:participants:frozen` | SET | Eligible pids selected at configure-time. Cannot grow after `RUNNING`. Shrinks only on explicit `/leave` (not on presence expiry). |
| `s:{sid}:participants:exhausted` | SET | Terminally exhausted pids. |
| `s:{sid}:participants:names` | HASH | pid → displayName. Snapshot of all frozen participants' display names taken at configure time. Immutable after `RUNNING`. Survives `/leave` cleanup — used by `/results` to attribute votes to names even for participants who left. |
| `s:{sid}:p:{pid}:meta` | HASH | Participant metadata (e.g., `display_name`). Deleted on leave. |
| `s:{sid}:p:{pid}:presence` | STRING | `"1"`, TTL = `presence_timeout_seconds`. Expiry makes participant inactive but does NOT remove them from `participants:frozen`. |
| `s:{sid}:token:{token}` | STRING | value = `pid`, TTL = `inactive_ttl_seconds`. |

The **active set** is not a stored key. It is always derived at runtime:
`activePids = filter(SMEMBERS participants:frozen, EXISTS p:{pid}:presence)`

### Global pool and chunk index

| Key | Type | Description |
|---|---|---|
| `s:{sid}:pool` | LIST | Global pool, pre-shuffled at configure time. Fixed size — never grows after session start. Sequential slices are allocated as chunks. |
| `s:{sid}:next_chunk_id` | STRING/INT | Global chunk cursor (zero-based, incremented via INCR). |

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

**Important — Lua cleanup list**: The four scripts that remove participants (`join.lua` PRUNE_SETUP, `configure.lua` PRUNE_SETUP, `setup_leave.lua`, `leave.lua`) each issue an explicit `DEL` of all known per-participant keys. If a new per-participant key is added to this data model, it **must** also be added to the DEL call in all four scripts. Note: `s:{sid}:participants:names` is NOT a per-participant key and is NOT deleted on leave — it is a session-level snapshot.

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

- `s:{sid}:meta` carries a TTL and is refreshed on activity (see B2.3), clamped by `hard_ttl_seconds`.
- Participant `presence` and `token` keys have their own TTLs, refreshed on activity.
- Other session keys (pool, votes, seen sets, per-movie sets, etc.) are created without individual TTLs for performance; they are cleaned up when the lease expires.

When the lease expires (`meta` expires), the server:
1. emits a `session_ended` event with `reason: "timeout"` to any still-connected WebSocket clients,
2. writes a short-lived tombstone `s:{sid}:tomb` (`reason=timeout`, `ended_at`) with TTL = `tomb_ttl_seconds`,
3. best-effort deletes remaining keys by scanning and deleting `s:{sid}:*`.

The tombstone (TTL `tomb_ttl_seconds`, default 600s) serves two purposes: returning a meaningful `ENDED` reason to late callers, and debuggability.

---

## Part 4 — Movie Database

### Source

The movie database is populated from the **alanvourch/tmdb-movies-daily-updates** dataset on Kaggle (`kaggle.com/datasets/alanvourch/tmdb-movies-daily-updates`). This dataset combines TMDB and IMDb data, is updated daily, and contains ~1M movies. It is the single source of truth for all movie metadata.

Poster images are served directly from the TMDB image CDN (`https://image.tmdb.org/t/p/`), which is public and unmetered. The database stores the raw `poster_path` (e.g. `/abc123.jpg`); clients or the server construct the full URL by prepending the base and a size variant (e.g. `w500`).

### Schema

```sql
CREATE TABLE movies (
  id              INTEGER PRIMARY KEY,  -- TMDB movie ID
  imdb_id         TEXT,
  title           TEXT    NOT NULL,
  overview        TEXT,
  release_year    INTEGER,
  runtime         INTEGER,              -- minutes
  genres          TEXT,                 -- JSON array of genre name strings
  poster_path     TEXT,                 -- TMDB CDN path
  vote_average    REAL,                 -- TMDB rating
  vote_count      INTEGER,              -- TMDB vote count
  imdb_rating     REAL,
  imdb_votes      INTEGER,
  popularity      REAL,
  original_language TEXT
);

CREATE TABLE movie_genres (
  movie_id  INTEGER NOT NULL REFERENCES movies(id),
  genre_id  INTEGER NOT NULL,
  genre_name TEXT NOT NULL,
  PRIMARY KEY (movie_id, genre_id)
);
```

`movie_genres` is a normalized join table used for efficient genre exclusion queries (`no_go_genres`). The `genres` field on `movies` stores a JSON array of genre name strings for direct inclusion in API responses without a join.

### Indexes

```sql
CREATE INDEX idx_runtime          ON movies(runtime);
CREATE INDEX idx_vote_count       ON movies(vote_count);
CREATE INDEX idx_popularity       ON movies(popularity);
CREATE INDEX idx_original_language ON movies(original_language);
CREATE INDEX idx_release_year     ON movies(release_year);
```

### Initial setup

1. Download the dataset CSV from Kaggle (requires a free Kaggle account).
2. Import into SQLite:

```bash
sqlite3 movies.db < schema.sql
sqlite3 movies.db ".mode csv" ".import /path/to/movies.csv movies_raw"
```

3. Populate from raw import:

```sql
INSERT INTO movies (id, imdb_id, title, overview, release_year, runtime,
                    genres, poster_path, vote_average, vote_count,
                    imdb_rating, imdb_votes, popularity, original_language)
  SELECT id, imdb_id, title, overview,
         CAST(strftime('%Y', release_date) AS INTEGER),
         runtime, genres, poster_path, vote_average, vote_count,
         imdb_rating, imdb_votes, popularity, original_language
  FROM movies_raw
  WHERE runtime IS NOT NULL
    AND runtime > 0
    AND vote_count > 10
    AND poster_path IS NOT NULL
    AND title IS NOT NULL;

DROP TABLE movies_raw;
```

4. Populate `movie_genres` from the `genres` JSON column (done via a small migration script that parses the JSON array and inserts rows).

5. Run `VACUUM` and `ANALYZE` after import.

### Pool building query

At `/configure` time, the application queries the database with the host's filter parameters to retrieve the pool of movie IDs. The query structure is:

```sql
SELECT id FROM movies
WHERE runtime BETWEEN :runtime_min AND :runtime_max
  AND vote_count >= :min_vote_count
  AND id NOT IN (
    SELECT movie_id FROM movie_genres WHERE genre_id IN (:no_go_genre_ids)
  )
  -- additional filters for mood/energy mapped to genre inclusions (OQ-1)
ORDER BY RANDOM()
LIMIT :pool_size_limit;
```

`pool_size_limit` is a server-side constant (e.g. 500) ensuring the pool does not grow unboundedly. The result is a flat list of integer IDs passed directly to `configure.lua`.

### Tonight questions → SQL filter mapping

| Field | SQL condition |
|---|---|
| `time_budget: "short"` | `runtime BETWEEN 60 AND 90` |
| `time_budget: "medium"` | `runtime BETWEEN 90 AND 120` |
| `time_budget: "long"` | `runtime BETWEEN 120 AND 180` |
| `time_budget: "any"` | no runtime filter |
| `mainstream_level: "mainstream"` | `vote_count >= 1000` |
| `mainstream_level: "mixed"` | `vote_count >= 100` |
| `mainstream_level: "indie"` | `vote_count < 500` |
| `no_go_genres: [id, ...]` | `id NOT IN (SELECT movie_id FROM movie_genres WHERE genre_id IN (...))` |
| `mood`, `energy` | mapping to genre inclusions/exclusions — **OQ-1: not yet defined** |

### Daily sync (optional for v0)

The dataset is updated daily by its maintainer. A cron job can re-download and upsert:

```sql
INSERT INTO movies (...) VALUES (...)
ON CONFLICT(id) DO UPDATE SET
  title = excluded.title,
  runtime = excluded.runtime,
  ...;
```

For v0, manual re-import is acceptable. The dataset as a snapshot is sufficient for launch.

### Metadata served to clients

Every endpoint that returns movie data (primarily `/cards` and `/results`) fetches metadata from SQLite by ID and inlines it in the response. The standard movie object shape is:

```json
{
  "id": 123,
  "title": "Inception",
  "overview": "A thief who steals...",
  "releaseYear": 2010,
  "runtime": 148,
  "genres": ["Action", "Science Fiction", "Adventure"],
  "posterPath": "/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg",
  "voteAverage": 8.4,
  "voteCount": 32000,
  "imdbRating": 8.8
}
```

Clients construct the full poster URL: `https://image.tmdb.org/t/p/w500` + `posterPath`.

---

## Part 5 — Redis Execution Model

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
| `join.lua` | B1.3 | Atomic join: PRUNE_SETUP, enforce max participants, mint participant metadata, set presence, optionally assign host |
| `setup_leave.lua` | B1.4 | Atomic SETUP leave: remove from participants:setup, revoke token + presence, reassign host if needed |
| `configure.lua` | B1.2 | Start session atomically: PRUNE_SETUP, freeze participants, snapshot names, store config + pool, compute chunk sizing, allocate initial personal queues, init results, set RUNNING |
| `heartbeat.lua` | B2.2 | WebSocket keepalive: refresh presence + token + session lease TTL |
| `serve_cards.lua` | B3 | Full card-serving loop for N cards in one atomic call (includes runtime chunk allocation and terminal exhaustion) |
| `vote.lua` | B5.1 | Idempotency check + vote write + result invalidation + liked:any update + injection fanout + calls EVALUATE_MATCH + end condition |
| `leave.lua` | B1.5 | Atomic RUNNING participant removal + calls EVALUATE_MATCH on candidates + deck_exhausted check + too_few_participants check |

`EVALUATE_MATCH` is a **shared internal subroutine** (defined in B5.0) implemented inside both `vote.lua` and `leave.lua`. It is not a standalone script.

### Round-trip budget

The hot path for an HTTP handler is designed for **1 Redis round trip**: a single pipeline that contains the presence + TTL refresh commands (B2.3) and the handler's primary `EVALSHA`.

### Pipeline rule

Any Redis writes within a single handler that are not covered by a Lua script must be issued as a single pipeline batch.

Presence/TTL refresh **must not consume an extra round trip**: when the handler's primary operation is an `EVALSHA`, the refresh commands are sent in the **same pipeline batch** as the `EVALSHA`.

Standalone round trips for presence or TTL refreshes are forbidden.

---

## Part 6 — Behaviors

### B1 — Session lifecycle

#### B1.1 Session states

A session exists in exactly one of three states:

- `SETUP`: the session exists; the host has not yet started the session; participants may join/leave but cannot swipe.
- `RUNNING`: swiping is active; the movie pool is built and personal queues are assigned.
- `ENDED`: the session is closed; no further cards or votes are accepted; results are available until TTL expiration.

#### B1.2 State transitions and `configure.lua`

- `SETUP → RUNNING`: triggered by the host calling `POST /sessions/{sid}/configure`. Performed inside `configure.lua` atomically (no intermediate state is visible).
- `RUNNING → ENDED`: triggered by a stop condition (P5), by `leave.lua` (too few participants or deck exhausted), or by session timeout.
- No other transitions are valid. Any request that expects a different state receives `409 Conflict`. Once `RUNNING`, no new participants may join.

**`configure.lua` — atomic start of session**

This script transitions the session from `SETUP` to `RUNNING` and performs all Redis-side setup in one atomic operation.

Script signature:
```
Input:
  sid,
  hostToken,
  config fields (mood, energy, time_budget, mainstream_level, no_go_genres_serialized),
  poolMovieIds[] (array of movie IDs from SQLite query, already deduplicated)

Output:
  { ok: true, participantCount: int, chunkSize: int, soloSwipes: int }
  or { ok: false, code: "STATE_CONFLICT"|"NOT_HOST"|"NOT_ENOUGH_PARTICIPANTS"|"TOO_MANY_PARTICIPANTS"|"POOL_TOO_SMALL" }
```

Script logic (atomic):

1. Verify `HGET s:{sid}:meta state == SETUP`, else return `STATE_CONFLICT`.
2. `hostPid = GET s:{sid}:token:{hostToken}` (silent defensive check — application-layer validation guarantees this exists).
3. Verify `hostPid == HGET s:{sid}:meta host_pid`, else return `NOT_HOST`.
4. PRUNE_SETUP: for each pid in `s:{sid}:participants:setup` (max 4), if `s:{sid}:p:{pid}:presence` is missing → `SREM s:{sid}:participants:setup pid` and `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes` (one DEL call; token expires naturally via its own TTL).
5. Count remaining: `pids = SMEMBERS s:{sid}:participants:setup`.
   - If `len(pids) < 2`, return `NOT_ENOUGH_PARTICIPANTS`.
   - If `len(pids) > 4`, return `TOO_MANY_PARTICIPANTS`.
6. Freeze the participant set for `RUNNING`:
   - `DEL s:{sid}:participants:frozen`
   - `SADD s:{sid}:participants:frozen pids...`
   - `DEL s:{sid}:participants:exhausted`
7. Snapshot display names (durable, survives leave cleanup):
   - For each pid: `HSET s:{sid}:participants:names pid (HGET s:{sid}:p:{pid}:meta display_name)`
8. Verify pool size is sufficient:
   - `poolSize = len(poolMovieIds)`
   - `chunk_size = floor(poolSize / len(pids))`
   - If `chunk_size < 10`, return `POOL_TOO_SMALL`.
9. Store config in `s:{sid}:config` (HSET).
10. Shuffle and store pool:
    - Apply Fisher–Yates shuffle to the full `poolMovieIds` array (done once here; no per-chunk shuffling at runtime).
    - `RPUSH s:{sid}:pool` with shuffled IDs.
11. Compute sizing:
    - `solo_swipes = min(10, floor(chunk_size / 2))`
    - `HSET s:{sid}:meta chunk_size ... solo_swipes ...`
12. Allocate initial personal queues:
    - `next_chunk_id` does not yet exist; INCR on a missing key returns 1.
    - For each pid (order does not matter — pool is already shuffled):
      - `next_id = INCR s:{sid}:next_chunk_id` → `chunk_id = next_id - 1`
      - `start = chunk_id * chunk_size`
      - `LRANGE s:{sid}:pool start start+chunk_size-1` → slice
      - `RPUSH s:{sid}:p:{pid}:personal` with slice
      - `SET s:{sid}:p:{pid}:solo_remaining solo_swipes`
      - `SET s:{sid}:p:{pid}:last_served_source P`
    - After N participants, `next_chunk_id == N` naturally — runtime allocations continue from here.
13. Initialize results:
    - `DEL s:{sid}:matches s:{sid}:matches:all s:{sid}:matches:valid s:{sid}:matches:invalid s:{sid}:supermatch s:{sid}:liked:any`
14. Transition to RUNNING:
    - `HSET s:{sid}:meta state RUNNING`
15. Return `{ ok:true, participantCount:len(pids), chunkSize:chunk_size, soloSwipes:solo_swipes }`.

#### B1.3 Join behavior and `join.lua`

- Allowed only when `state == SETUP`.
- v0 enforces a hard cap of **4** participants (P2). The cap is enforced atomically after pruning stale (presence-expired) lobby members.
- Joining creates: a new `pid` (opaque string), a token that maps to that pid, a presence key, and participant metadata (`display_name`).
- The first joiner becomes host (`host_pid`) if not already set.

**`join.lua` — atomic join (SETUP)**

Script signature:
```
Input:  sid, pid, token, displayName, inactive_ttl_seconds, presence_timeout_seconds
Output:
  { ok:true, pid, token, isHost:bool, state:"SETUP" }
  or { ok:false, code:"STATE_CONFLICT"|"TOO_MANY_PARTICIPANTS" }
```

Script logic (atomic):
1. Verify `HGET s:{sid}:meta state == SETUP`, else return `STATE_CONFLICT`.
2. PRUNE_SETUP: for each pid in `s:{sid}:participants:setup` (max 4), if `s:{sid}:p:{pid}:presence` is missing → `SREM s:{sid}:participants:setup pid` and `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes` (one DEL call; token expires naturally via its own TTL).
3. Enforce cap: if `SCARD s:{sid}:participants:setup >= 4`, return `TOO_MANY_PARTICIPANTS`.
4. Mint participant:
   - `SADD s:{sid}:participants:setup pid`
   - `HSET s:{sid}:p:{pid}:meta display_name displayName`
   - `SET s:{sid}:token:{token} pid EX {inactive_ttl_seconds}` (at join time `now == created_at` so `inactive_ttl_seconds` equals the clamped value)
   - `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`
5. Host assignment:
   - If `HGET s:{sid}:meta host_pid` is empty, set it to `pid` and return `isHost=true`, else `isHost=false`.

#### B1.4 Leave behavior (SETUP) and `setup_leave.lua`

**`setup_leave.lua` — atomic leave (SETUP only)**

Script signature:
```
Input:  sid, token
Output: { ok:true } or { ok:false, code:"STATE_CONFLICT" }
```

Script logic (atomic):
1. Verify `HGET s:{sid}:meta state == SETUP`, else return `STATE_CONFLICT`.
2. `pid = GET s:{sid}:token:{token}` (silent defensive check — see B1.6).
3. `SREM s:{sid}:participants:setup pid`
4. `DEL s:{sid}:token:{token}`
5. `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`
6. If `pid == HGET s:{sid}:meta host_pid`:
   - If `SCARD s:{sid}:participants:setup > 0`: set `host_pid` to `SRANDMEMBER s:{sid}:participants:setup`.
   - Else: `HDEL s:{sid}:meta host_pid`.
7. Return `{ ok:true }`.

#### B1.5 Leave behavior (RUNNING) and `leave.lua`

**`leave.lua` — atomic RUNNING participant removal**

Script signature:
```
Input:  sid, token
Output: {
  ok: bool,
  matches: [{ movieId, type: "match"|"supermatch" }],
  sessionEnded: bool,
  endedReason: "too_few_participants"|"supermatch"|"match_limit"|"deck_exhausted"|null
}
```

Script logic (atomic):

1. Verify `HGET s:{sid}:meta state == RUNNING`, else return `ok:false`.
2. `pid = GET s:{sid}:token:{token}` (silent defensive check — see B1.6).
3. Require `pid ∈ s:{sid}:participants:frozen`, else return `ok:false`.
4. Remove from frozen set and exhausted set:
   - `SREM s:{sid}:participants:frozen pid`
   - `SREM s:{sid}:participants:exhausted pid`
5. `DEL s:{sid}:token:{token}` (immediate revocation).
6. `DEL s:{sid}:p:{pid}:meta s:{sid}:p:{pid}:presence s:{sid}:p:{pid}:personal s:{sid}:p:{pid}:inject:superlike s:{sid}:p:{pid}:inject:like s:{sid}:p:{pid}:queued_inject s:{sid}:p:{pid}:seen s:{sid}:p:{pid}:solo_remaining s:{sid}:p:{pid}:last_served_source s:{sid}:p:{pid}:votes`
7. Check too_few_participants:
   - If `SCARD s:{sid}:participants:frozen < 2`:
     - `HSET s:{sid}:meta state ENDED ended_reason too_few_participants`
     - Return `{ ok:true, sessionEnded:true, endedReason:"too_few_participants", matches:[] }`.
8. Re-evaluate matches (departure shrinks the active set and may satisfy match conditions):
   - Compute active set: `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`.
   - If `#activePids < 2`: skip re-evaluation.
   - Build candidate movie set: iterate `HGETALL s:{sid}:p:{anyActivePid}:votes` (pick any one active pid), collect all movieIds where that pid voted `LIKE` or `SUPER_LIKE`. This is a valid bounding set: any movie that could now match must have a positive vote from every active pid, so any single pid's positive votes are a superset of all possible matches.
   - For each candidate mid:
     - Skip if vetoed (`SCARD s:{sid}:m:{mid}:pass > 0`).
     - Skip if already in `matches:invalid`.
     - Call `EVALUATE_MATCH(sid, mid, activePids)` (see B5.0).
     - If `sessionEnded`: stop iterating.
     - Collect any newly recorded matches into the output `matches` array as `{ movieId: mid, type: isNewSuperMatch ? "supermatch" : "match" }`.
9. Check `deck_exhausted` (only if not already ENDED):
   - Recompute `activePids` (frozen ∩ presence).
   - If `#activePids > 0` and every pid in `activePids` is in `s:{sid}:participants:exhausted`:
     - `HSET s:{sid}:meta state ENDED ended_reason deck_exhausted`.
10. Return `{ ok:true, matches:[...], sessionEnded:bool, endedReason:... }`.

After `leave.lua` returns, the application layer broadcasts:
- `participant_left`
- `supermatch_found` or `match_found` for each entry in `matches` (use `type` field to determine which)
- `session_ended` per B6 if `sessionEnded == true`

#### B1.6 Identity — participant tokens

Participants have no accounts. Identity is established at join time and lives only within the session.

- **Token format**: cryptographically random 32-byte value, hex-encoded (64-character string). Generated server-side at join time.
- **Transmission**:
  - HTTP: `Authorization: Bearer <token>`
  - WebSocket: `GET /ws?sid=<sid>&token=<token>` (browser APIs do not support custom headers)
- **Validation** (applied on every authenticated endpoint):
  1. Read `HGET s:{sid}:meta state`. Reject `404` if session does not exist.
  2. Read `s:{sid}:token:{token}` → yields `pid`. Reject `401` if missing or expired.
  3. If `state == RUNNING` or `state == ENDED`: verify `SISMEMBER s:{sid}:participants:frozen pid == 1`. Reject `401` if not. This ensures only original session participants can access authenticated endpoints — no modifying endpoints accept `ENDED` state, so this is a defense-in-depth check for that case.
  4. Proceed with resolved `pid` and `state`.

  **Important**: This application-layer validation always executes before any Lua script is called. Lua scripts receive an already-validated `token` and `pid`. Token resolution steps inside Lua scripts are silent defensive checks — they do not return error codes for a missing token, as that condition should never occur if the application layer ran correctly.

- **Host check** (`/configure` only): verified inside `configure.lua` by comparing resolved pid to `host_pid`.
- **TTL**: the token key TTL equals `inactive_ttl_seconds` and is refreshed on every authenticated request in the same pipeline batch as the handler's primary Redis operation (B2.3). Hard-TTL clamping is applied only inside `heartbeat.lua`, which reads `created_at` from Redis directly. In the pipeline path, `inactive_ttl_seconds` is used raw — a slightly over-lived token on an expired session is harmless since meta expiry invalidates the session at validation step 1.
- **Revocation**: `POST /sessions/{sid}/leave` deletes the token key immediately via `setup_leave.lua` (SETUP) or `leave.lua` (RUNNING).
- **Lost token**: not recoverable in v0. The participant must rejoin and receives a new `pid` and token.

#### B1.7 Session timeout

Two timeouts apply:

- **Participant presence timeout** (short): a participant is considered inactive when their presence key expires (see B2).
- **Session inactivity TTL** (long): if no session activity occurs for `inactive_ttl_seconds` (3600s), the session expires.

A hard cap of `hard_ttl_seconds` (43200s = 12h) applies regardless of activity.

**Lease-key model**: the session "lease" is the TTL of `s:{sid}:meta`. Handlers refresh it on activity (B2.3). Most other session keys do not have individual TTLs; they are cleaned up when the lease expires.

**Timeout signaling and cleanup**: when `s:{sid}:meta` expires (keyspace notification, B2.2), the server:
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

The presence key has TTL = `presence_timeout_seconds` (120s) and is refreshed on:
- any authenticated HTTP call (`/cards`, `/vote`, `/me`)
- WebSocket `keepalive` (via `heartbeat.lua`)

Clients must send a WebSocket `keepalive` every 25–30 seconds.

#### B2.2 Keyspace notifications and `heartbeat.lua`

Keyspace notifications are enabled at startup: `CONFIG SET notify-keyspace-events KEx`.

The server opens a dedicated Redis subscriber connection and subscribes to `__keyevent@0__:expired`.

On every key expiry event:

- **If key matches `s:*:p:*:presence`**: parse `{sid}` and `{pid}`. Participant is now inactive. Broadcast `participant_inactive` to all connected clients for that sid (mandatory).

- **If key matches `s:*:meta`**: parse `{sid}`. Session lease expired. Broadcast `session_ended` with `reason: "timeout"` (no match data — client calls `GET /results`), write tombstone, best-effort scan-and-delete `s:{sid}:*`.

**`heartbeat.lua` — WebSocket keepalive**

Script signature:
```
Input:  sid, token, presence_timeout_seconds, inactive_ttl_seconds, hard_ttl_seconds
Output: { ok:true } or { ok:false, code:"SESSION_ENDED"|"NOT_FROZEN" }
```

Script logic (atomic):
1. `HMGET s:{sid}:meta state created_at` → `state`, `created_at`.
2. If `state == ENDED`, return `ok:false, code:"SESSION_ENDED"`.
3. `pid = GET s:{sid}:token:{token}` (silent defensive check).
4. If `state == RUNNING`: require `pid ∈ s:{sid}:participants:frozen`. If not, return `ok:false, code:"NOT_FROZEN"`.
5. Compute `remaining_ttl = min(inactive_ttl_seconds, hard_ttl_seconds - (now - created_at))`.
6. Refresh:
   - `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`
   - `EXPIRE s:{sid}:token:{token} {remaining_ttl}`
   - `EXPIRE s:{sid}:meta {remaining_ttl}`
7. Return `{ ok:true }`.

#### B2.3 Presence refresh write path

On every authenticated HTTP request, presence + session lease are refreshed in the **same Redis pipeline batch** as the handler's primary `EVALSHA`.

Commands:
- `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`
- `EXPIRE s:{sid}:token:{token} {inactive_ttl_seconds}`
- `EXPIRE s:{sid}:meta {inactive_ttl_seconds}`

Hard-TTL clamping is not applied in the pipeline path. `heartbeat.lua` is the only place proper clamped TTL math is done. In the pipeline path, `inactive_ttl_seconds` is used raw — a slightly over-lived token on an expired session is harmless since meta expiry causes a 404 at validation step 1.

Presence refresh must never be issued as a standalone round trip.

---

### B3 — Card serving (`serve_cards.lua`)

`serve_cards.lua` is the hot-path script that serves up to `count` cards to a participant in one atomic Redis call.

Script signature:
```
Input:  sid, pid, count
Output: {
  cards: [mid, ...],
  soloRemaining: int,
  lastServedSource: "P"|"I",
  exhausted: bool,
  allExhausted: bool
}
```

Preconditions (checked inside script):
- `HGET s:{sid}:meta state == RUNNING`
- `SISMEMBER s:{sid}:participants:frozen pid == 1`

#### B3.1 Terminal exhaustion check (at script start)

If `SISMEMBER s:{sid}:participants:exhausted pid == 1`, immediately return `{ cards:[], exhausted:true }`.

#### B3.2 Solo phase

While `solo_remaining > 0`:
- Only PERSONAL serving is allowed.
- `LPOP s:{sid}:p:{pid}:personal`
- If personal is empty: attempt runtime chunk allocation (B4). If pool fully depleted: proceed to terminal exhaustion (B3.5).
- Apply skip rules (B3.4). If invalid, keep popping.
- On valid candidate: decrement `solo_remaining`, `SADD seen`, set `last_served_source = P`, append to result list.

Note: the solo phase reduces early collisions but does not eliminate all concurrency (injection can occur during solo; solo affects only serving, not enqueueing).

#### B3.3 Post-solo serving

After `solo_remaining == 0`, alternates between PERSONAL and INJECTED based on `last_served_source`.

Decision logic:
- If `last_served_source == P` and injected content is available → attempt INJECTED.
- Otherwise → attempt PERSONAL.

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

1. `SADD s:{sid}:participants:exhausted pid`
2. Compute `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`.
3. If `#activePids > 0` and every pid in `activePids` is in `participants:exhausted`:
   - `HSET s:{sid}:meta state ENDED ended_reason deck_exhausted`
   - return `{ allExhausted: true, exhausted: true, cards: [...any already collected] }`
4. Else: return `{ exhausted: true, cards: [...any already collected] }`.

The application broadcasts `session_ended` per B6 when `allExhausted: true`.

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

If neither: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false }`.

**SUPER_MATCH branch** (evaluated first):

If `allSuperLiked`:
- `SADD s:{sid}:matches:all mid`. If returns 0 (already recorded): return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false }`.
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

- `SADD s:{sid}:matches:all mid`. If returns 0: return `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false }`.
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
Output: {
  status: "ok"|"idempotent"|"conflict",
  injectedPids: [pid, ...],
  isNewMatch: bool,
  isNewSuperMatch: bool,
  sessionEnded: bool,
  endedReason: "supermatch"|"match_limit"|null
}
```

Preconditions (checked inside script):
- `HGET s:{sid}:meta state == RUNNING`
- `pid = GET token` (silent defensive check). Require `pid ∈ participants:frozen`.

**Step 1 — Idempotency check**
- `existingVote = HGET s:{sid}:p:{pid}:votes movieId`
- If `existingVote == voteValue`: return `{ status: "idempotent" }`.
- If `existingVote` exists and differs: return `{ status: "conflict" }`.

**Step 2 — Vote write**
- `HSET s:{sid}:p:{pid}:votes movieId voteValue`
- Write to per-movie vote set:
  - `SUPER_LIKE` → `SADD s:{sid}:m:{mid}:superlike pid`
  - `LIKE` → `SADD s:{sid}:m:{mid}:like pid`
  - `PASS` → `SADD s:{sid}:m:{mid}:pass pid`

**Step 3 — liked:any update and result invalidation**

On `LIKE` or `SUPER_LIKE`:
- `SADD s:{sid}:liked:any movieId`

On `PASS`:
- `SADD s:{sid}:matches:invalid movieId`
- `SREM s:{sid}:matches:valid movieId`
- `matches` (LIST) and `matches:all` (SET) are never modified on invalidation.
- Return `{ status:"ok", isNewMatch:false, isNewSuperMatch:false, injectedPids:[] }`.

**Step 4 — Injection fanout** (LIKE/SUPER_LIKE only; skip entirely if vetoed)

If vetoed (`SCARD s:{sid}:m:{mid}:pass > 0`): skip injection and step 5.

- `candidateRecipients = SMEMBERS s:{sid}:participants:frozen`
- For each `recipientPid` where `recipientPid != pid`:
  - Skip if `SISMEMBER s:{sid}:p:{recipientPid}:seen movieId`
  - Dedup: `SADD s:{sid}:p:{recipientPid}:queued_inject movieId` must return 1
  - `SUPER_LIKE` → `RPUSH ...:inject:superlike movieId`; `LIKE` → `RPUSH ...:inject:like movieId`
  - Add `recipientPid` to `injectedPids`

**Step 5 — Match evaluation** (LIKE/SUPER_LIKE only, not vetoed)

- `activePids = filter(SMEMBERS participants:frozen, EXISTS presence)`
- If `#activePids < 2`: return without evaluating.
- Call `EVALUATE_MATCH(sid, movieId, activePids)` and propagate its output.

---

### B6 — Session end broadcasting

Whenever a script returns `sessionEnded:true`, the application layer MUST:
1. Derive `ended_reason` from the script output.
2. Broadcast `session_ended` with `reason` only to all connected WebSocket clients in the session room.

The `session_ended` event is a **trigger signal only** — it carries the reason but not match data. The client responds by navigating to the end screen and calling `GET /sessions/{sid}/results` to fetch the full result payload. This keeps the WS event lightweight and makes `GET /results` the single authoritative source of end-screen data for both the "just ended" case and the "reconnected after end" case.

This applies whether the session was ended by `vote.lua`, `leave.lua`, or `serve_cards.lua`.

---

## Part 7 — API Contract

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `REDIS_URL` | — | Redis connection string |
| `PORT` | — | HTTP server port |
| `DB_PATH` | `./movies.db` | Path to SQLite database file |
| `POOL_SIZE_LIMIT` | `500` | Maximum number of movies returned by the pool-building SQL query |
| `inactive_ttl_seconds` | `3600` | Session inactivity TTL; also used as token TTL |
| `hard_ttl_seconds` | `43200` | Hard session cap (12h) |
| `presence_timeout_seconds` | `120` | Participant presence TTL |
| `tomb_ttl_seconds` | `600` | Tombstone TTL after session ends |

### Error response envelope

```json
{
  "error": {
    "code": "STRING_CODE",
    "message": "Human readable message"
  }
}
```

### HTTP endpoints

#### `POST /sessions` — Create session

Response `201`:
```json
{ "sid": "..." }
```

Creates `s:{sid}:meta` with `state=SETUP`, `created_at`, and default stop conditions. `sid` is a cryptographically random URL-safe string (nanoid, 21 characters).

---

#### `POST /sessions/{sid}/join` — Join session

Request:
```json
{ "displayName": "Alice" }
```

Response `200`:
```json
{
  "participantId": "...",
  "token": "...",
  "isHost": true,
  "state": "SETUP"
}
```

Behavior:
1. Generate `pid` + `token` in application code.
2. Call `join.lua(sid, pid, token, displayName, inactive_ttl_seconds, presence_timeout_seconds)`.
3. Map script errors to `409`: `STATE_CONFLICT`, `TOO_MANY_PARTICIPANTS`.
4. Broadcast `participant_joined` (with `participantId` and `displayName`) to all clients in the session room.

---

#### `POST /sessions/{sid}/configure` — Start session (host only)

Auth: `participantToken`.

Request body:
```json
{
  "mood": "chill",
  "energy": "low",
  "time_budget": "90_120",
  "mainstream_level": "mixed",
  "no_go_genres": [27, 10749]
}
```

Behavior:
1. Query SQLite with the host's filters (Part 4 — Pool building query) to obtain `poolMovieIds`.
2. In a **single Redis pipeline batch**, send:
   - presence + TTL refresh commands (B2.3), and
   - `EVALSHA configure.lua` with sid, host token, config fields, and pool movie IDs.
3. Map `configure.lua` errors to `409`: `STATE_CONFLICT`, `NOT_HOST`, `NOT_ENOUGH_PARTICIPANTS`, `TOO_MANY_PARTICIPANTS`, `POOL_TOO_SMALL`.
4. Broadcast `session_running`.

Note: `POOL_TOO_SMALL` is only determinable inside `configure.lua`, after PRUNE_SETUP has run and the real post-prune participant count is known. The handler must not attempt this check itself — it does not have an accurate participant count before the script executes.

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

#### `POST /sessions/{sid}/cards` — Fetch next cards

Auth: `participantToken`.

Request:
```json
{ "count": 5 }
```

Behavior:
1. In a **single Redis pipeline batch**, send:
   - presence + TTL refresh commands (B2.3), and
   - `EVALSHA serve_cards.lua(sid, pid, count)`.
2. Fetch metadata from SQLite for each returned movie ID.
3. Respond with cards inlining full metadata.
4. If `allExhausted == true`: broadcast `session_ended` per B6.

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
  "exhausted": false
}
```

**Client guidance**: maintain a local card buffer and call `/cards` proactively when the buffer runs low (recommended: at 2–3 cards remaining). If the response returns an empty `cards` array and `exhausted` is `false`, the participant's personal queue and inject queues are temporarily empty — retry after a short delay.

---

#### `POST /sessions/{sid}/vote` — Submit a vote

Auth: `participantToken`.

Request:
```json
{ "movieId": 123, "vote": "LIKE" }
```

Behavior:
1. In a **single Redis pipeline batch**, send:
   - presence + TTL refresh commands (B2.3), and
   - `EVALSHA vote.lua`.
2. Broadcast based on script output:
   - `vote_recorded` (optional)
   - `injection_enqueued` for each recipient in `injectedPids` (optional)
   - `supermatch_found` if `isNewSuperMatch`, else `match_found` if `isNewMatch` (mutually exclusive — emit only one)
   - `session_ended` per B6 if `sessionEnded`

Response:
- `200` on ok/idempotent
- `409` on conflict

---

#### `POST /sessions/{sid}/leave` — Leave session

Auth: `participantToken`.

Behavior:
- If `state == SETUP`: call `setup_leave.lua(sid, token)`. Broadcast `participant_left`.
- If `state == RUNNING`: call `leave.lua(sid, token)`. Broadcast `participant_left`, match events, and `session_ended` per B6 if applicable.

Response `200`:
```json
{ "ok": true }
```

---

#### `GET /sessions/{sid}/state` — Session state

Auth: optional.
- If `s:{sid}:meta` exists: return its `state` and `ended_reason` (if any).
- If `s:{sid}:tomb` exists: return `ENDED` with reason from tomb.
- Else: `404`.

---

#### `GET /sessions/{sid}/results` — Session results

Auth: none. The `sid` is the access credential. Results are not sensitive.

- Returns `404` if neither `s:{sid}:meta` nor `s:{sid}:tomb` exists.
- Returns `409` if session exists and `state != ENDED`.
- Returns `200` if `state == ENDED` (from meta) or tomb exists.

Behavior:
1. Pipeline read from Redis:
   - `HGET s:{sid}:meta ended_reason` (or from tomb)
   - `LRANGE s:{sid}:matches 0 -1`
   - `SMEMBERS s:{sid}:matches:valid`
   - `GET s:{sid}:supermatch`
   - `SMEMBERS s:{sid}:liked:any`
   - `HGETALL s:{sid}:participants:names`
2. Derive `valid_matches_in_order` and `valid_supermatch` using the standard formula.
3. For each valid match mid:
   - `SMEMBERS s:{sid}:m:{mid}:superlike` + `SMEMBERS s:{sid}:m:{mid}:like` → vote breakdown, resolve pid → displayName via `participants:names`
4. Derive `liked_not_matched`:
   - `candidateMids = liked:any MINUS matches:all` (SDIFF in Redis or in application)
   - For each candidate mid: skip if vetoed (`SCARD m:{mid}:pass > 0`). Collect vote breakdown.
   - Sort by total positive vote count descending.
5. Fetch metadata from SQLite for all movie IDs (matches + liked_not_matched) in one query: `SELECT * FROM movies WHERE id IN (...)`.

Response `200`:
```json
{
  "endedReason": "match_limit",
  "matches": [
    {
      "id": 123,
      "title": "Inception",
      "overview": "...",
      "releaseYear": 2010,
      "runtime": 148,
      "genres": ["Action", "Science Fiction"],
      "posterPath": "/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg",
      "voteAverage": 8.4,
      "voteCount": 32000,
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
      "voteAverage": 8.6,
      "votes": {
        "Alice": "LIKE",
        "Bob": "LIKE"
      }
    }
  ]
}
```

Notes:
- `votes` maps displayName → voteValue for all participants who voted positively on that movie. Names sourced from `s:{sid}:participants:names` — durable even for participants who left.
- `liked` is sorted by number of positive votes descending, then by `vote_average` as tiebreaker.
- `liked` excludes vetoed movies and movies already in `matches`.
- Results remain available until `s:{sid}:meta` TTL expires. The tombstone does not store match data, so once meta expires results are gone. This is acceptable for a "movie tonight" use case.

---

#### `GET /sessions/{sid}/me` — Caller's participant state

Auth: `participantToken`.

Behavior: issue a **single pipeline batch**:
- `HGETALL s:{sid}:p:{pid}:meta`
- `GET s:{sid}:p:{pid}:solo_remaining`
- `GET s:{sid}:p:{pid}:last_served_source`
- `LLEN s:{sid}:p:{pid}:inject:superlike`
- `LLEN s:{sid}:p:{pid}:inject:like`
- `SISMEMBER s:{sid}:participants:exhausted pid`
- `SET s:{sid}:p:{pid}:presence "1" EX {presence_timeout_seconds}`
- `EXPIRE s:{sid}:token:{token} {inactive_ttl_seconds}`
- `EXPIRE s:{sid}:meta {inactive_ttl_seconds}`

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

#### `GET /health` — Health check

Response `200`: `{ "ok": true }`

---

### WebSocket

#### Connection

`GET /ws?sid={sid}&token={token}`

On connect: validate token → pid, join server-side room keyed by sid, start expecting `keepalive` messages. If `state == ENDED` at connect time, the server immediately sends a `session_ended` event with the reason so the client can navigate to the end screen and call `GET /results`.

#### Server → Client events

| Event | Description |
|---|---|
| `session_running` | Host has configured; session is now RUNNING |
| `participant_joined` | A new participant joined during SETUP |
| `participant_left` | A participant explicitly left |
| `participant_inactive` | A participant's presence expired (passive disconnect) |
| `cards_served` | Optional; server-push of new cards |
| `match_found` | A new valid MATCH was recorded (not a supermatch) |
| `supermatch_found` | A SUPER_MATCH was recorded |
| `session_ended` | `{ reason: "..." }` — trigger only; client calls `GET /results` for full data |

All events that include match data MUST use the client-visible derivation formula from Part 3.

#### Client → Server messages

| Message | Behavior |
|---|---|
| `keepalive` (no payload) | Triggers `heartbeat.lua` (B2.2) |

---

## Part 8 — Tech Stack

### Runtime

Bun 1.x (`bun.sh`). Drop-in Node.js compatibility with faster startup and native SQLite support via `bun:sqlite`.

### HTTP framework

Fastify with `@fastify/websocket` for WebSocket upgrade on the same server.

### Database

`bun:sqlite` — native SQLite driver, no npm dependency. The `movies.db` file is opened read-only by the application at startup.

### Redis client

ioredis — two connections:
- main connection for commands and scripts
- subscriber connection for keyspace notifications

### WebSocket

`ws` via `@fastify/websocket` — per-session rooms held in memory.

### Startup sequence

1. Open SQLite database (`movies.db`) in read-only mode. Verify it is accessible.
2. Connect to Redis main and subscriber connections.
3. Enable keyspace notifications: `CONFIG SET notify-keyspace-events KEx`.
4. Subscribe to `__keyevent@0__:expired`.
5. Load all Lua scripts via `SCRIPT LOAD`; store SHAs. Hot paths use `EVALSHA`. On `NOSCRIPT` error: `SCRIPT LOAD` then retry once.
6. Start Fastify.

### CORS

Allow local dev origins; tighten to production domain(s) before deployment.

### Project structure

```
src/
  http/        routes
  ws/          websocket event handlers
  redis/       Lua scripts + helpers
  db/          SQLite query layer (pool building, metadata fetch)
scripts/
  import-movies.ts    one-time dataset import
  sync-movies.ts      daily sync (optional)
movies.db             SQLite database (not in repo — populated at setup)
```

---

## Part 9 — Deployment

### Infrastructure

Single Hetzner CAX21 VPS (Ampere ARM, 4 vCPU, 8GB RAM, ~€5.5/month). All services run on the same host — Redis and SQLite are local, so all inter-service latency is sub-millisecond.

### Services on the VPS

- **Bun app**: managed by `systemd` or `pm2`.
- **Redis**: self-hosted, persistence via AOF (`appendonly yes`). Bound to localhost only.
- **Caddy**: reverse proxy + automatic HTTPS. Terminates TLS, proxies to Bun on localhost.
- **SQLite**: `movies.db` file on disk, opened read-only by the app.

### Setup steps

1. Provision VPS, install Bun, Redis, Caddy.
2. Download and import the movie dataset (Part 4 — Initial setup).
3. Configure Caddy for the production domain.
4. Set environment variables (`REDIS_URL`, `PORT`, `DB_PATH`, etc.).
5. Start Redis, then the Bun app.

### Local development

`docker-compose.yml` runs Redis + the Bun app. SQLite `movies.db` is volume-mounted. No other services needed.

### Graceful shutdown

1. Stop accepting new connections.
2. Close WebSocket server.
3. Close Redis connections.
4. Close SQLite (read-only, no flush needed).
