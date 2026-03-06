# Specifications (v0)

## Introduction (Project Context)
The goal of this project is to help a couple or a group of friends **choose a movie for tonight** quickly and enjoyably in a swipe-based experience. Instead of browsing endless catalogs together, each participant explores a curated selection of movies by swiping on poster cards, and the system surfaces titles the group genuinely agrees on. The experience is intentionally designed to feel like **independent exploration** rather than a synchronized “everyone sees the same list” flow: each person can browse at their own pace, react honestly, and still converge toward a shared decision. The product focus is therefore not on building long-term user profiles or personalized recommendations across weeks, but on creating a lightweight, session-based tool that makes short-lived group decisions simple, fast, and fun.

---

## 1) Core interaction model
- **Gestures / actions**
  - Swipe left = **PASS**
  - Swipe right = **LIKE**
  - Double tap = **SUPER_LIKE**

- **Session size**
  - Supports **N participants** (v0 target usage: **2–4**).
  - **Simultaneous swiping**.
  - Each participant proceeds at their **own pace**.

- **Outcomes**
  - **MATCH**: consensus using **SUPER_LIKE + LIKE** votes from **all active participants**.
  - **SUPER_MATCH**: consensus using **SUPER_LIKE-only** votes from **all active participants**.
  - **Global veto**: a single **PASS** by any active participant is a veto for everyone.

---

## 2) Independence and overlap requirements
- Participants **must not** see movies in the same order.
- Overlap between participants must be **limited** (not “visibly too much”) but **guaranteed over time** (otherwise matching is impossible).
- No “soft-lock” (no restriction preventing two users from seeing the same movie around the same time).
- No duplicates: a participant must **never** be shown the same movie twice in a session.

---

## 3) Feed mechanics: dynamic queue with injections
Each participant consumes a personal feed, with a controlled mechanism to introduce overlap.

- **Personal feed (default)**
  - Fully **disjoint** sets between participants at allocation time.
  - Purpose: preserve the feeling of independent exploration.

- **Injected candidates (overlap driver)**
  - When a participant votes **SUPER_LIKE** or **LIKE** on a movie, that movie becomes eligible to be **injected** into other participants’ queues (if not already seen and not vetoed).
  - Injection is buffered immediately (enqueue happens right away), but **serving injected items is only allowed after solo ends** and follows an availability-conditioned cadence (see §11).

---

## 4) Initial movie pool selection (fast, API-friendly questions)
The initial candidate pool is computed from a small set of “tonight” questions. Each question must map to:
- a direct filter supported by the movie API (discover/trending), **or**
- a simple ranking adjustment derived from fields returned by the same API response.

### Questions (v0)
1) **Mood tonight**
   - Laugh/light · Chill/comfort · Thrill/tense · Scary · Emotional · Mind-bending · Action/hype · Any  
   - Mapping: mood → a small set of **genre IDs** (static mapping in code/config).

2) **Energy level**
   - Low · Medium · High  
   - Mapping: ranking weights (genre emphasis + runtime preference).

3) **Time budget**
   - <90 · 90–120 · 120–150 · Any  
   - Mapping: runtime filters (where available) and/or local filtering if runtime is present in results.

4) **Mainstream vs Hidden gems**
   - Mainstream · Mixed · Hidden gems  
   - Mapping: tune thresholds/ranking using **popularity**, **vote_count**, optional **vote_average**.

5) **No-go genres**
   - Quick toggles (no Horror, no Romance, etc.)  
   - Mapping: exclude genre IDs.

### Mandatory for swipe cards
- Movies must have a **poster** (skip any item with missing poster path).

---

## 5) Backend architecture choice: Redis as the session state store
### Choice
- Use **Redis** as the authoritative store for all **ephemeral session state** (no long-term user preferences).

### Rationale
- Redis provides very fast reads/writes and atomic updates (useful when many users vote simultaneously).
- TTL aligns with “movie night sessions” (data disappears automatically; no user profiling).
- Redis data structures (SET/LIST/ZSET/HASH) allow efficient membership checks (e.g., “already seen?”) without reading whole collections.

---

## 6) Client platforms: web-first, mobile-compatible backend
### Choice
- Start with a **web app** (easy hosting + iteration).
- Backend remains compatible with later **iOS/Android** clients because it exposes:
  - HTTP endpoints for session actions (join, fetch cards, vote)
  - a real-time channel for live updates (match notifications)

### Session identity (no accounts)

#### 6.1 Participant token — generation and validation
- Participants are identified by a **session-scoped token** issued at join time.
- **Format:** cryptographically random 32-byte value, hex-encoded (64-character string). Generated server-side.
- **Transmission:**
  - HTTP endpoints: `Authorization: Bearer <token>` header.
  - WebSocket: `?token=<token>` query parameter (browser WS APIs do not support custom headers).
- **Validation (every authenticated endpoint):**
  1. Read `s:{sid}:token:{token}` → yields `pid` (or reject `401` if key is missing or expired).
  2. Verify `pid` is a member of `s:{sid}:participants:joined`.
  3. Proceed with the resolved `pid`.
- **Host privilege check** (`POST /sessions/{sid}/configure` only): after resolving `pid` from token, verify `pid == s:{sid}:meta.host_pid`. Reject with `403` otherwise.
- **TTL:** token key TTL mirrors `inactive_ttl_seconds`; refreshed on every authenticated request alongside presence.
- **Revocation:** `POST /sessions/{sid}/leave` deletes the token key immediately.
- **Lost token:** not recoverable in v0. A participant who loses their token must rejoin and receives a new `pid` and token.

---

## 7) Evolutions (tracked but not required for v0)
- Analytics database (v2): store events/swipes for metrics (time-to-match, drop-off, etc.).
- Streaming availability filters: requires additional data/caching and may not be “instant” in v0.
- Awards filters: requires additional data sources (not in the fast API-friendly v0 pool generation).

---

## 8) Session lifecycle, join/leave, and settings

### 8.1 Session creation and joining
- A session is created by a **host** who “creates a room”.
- The backend returns a **shareable join link** containing a session identifier (e.g., `/join/{sessionId}`).
- Participants can join immediately using the link, even while the host is still answering the initial questions.

### 8.2 Session states
- `SETUP`: room exists; host is answering the initial questions; participants may join but cannot swipe yet.
- `RUNNING`: swiping is active (pool built, queues assigned).
- `ENDED`: session is closed; no further cards/votes; results available.

Transition:
- `SETUP -> RUNNING` occurs when the host submits the initial questions.
- `RUNNING -> ENDED` occurs on stop conditions (see §13.1) or inactivity timeout (see §13.2).

### 8.3 Join-before-RUNNING behavior
- Joining is allowed in `SETUP`.
- Joined participants see a waiting/loading UI until the session enters `RUNNING`.
- When the session enters `RUNNING`, initial personal chunks are allocated to **all already-joined participants** (including host).

### 8.4 Room settings immutability
- Room configuration (the “tonight questions” and derived settings) is **fixed** once `RUNNING` starts and cannot be changed mid-session.

### 8.5 Late join behavior (join after RUNNING)
- Late join is allowed during `RUNNING`.
- Late joiners receive:
  1) a fresh disjoint personal chunk (next unassigned 30),
  2) their own solo phase (10 personal swipes),
  3) then they follow the same post-solo serving rules as everyone else (§11), where injected items are served **when available** (not forced).
- Late joiners may receive injected candidates immediately after joining (due to other participants’ SUPER_LIKE/LIKE votes), even while they are still in solo phase; these injected candidates are buffered and only served after solo ends.
- Any “historical” injectable candidates that were liked/superliked before the late joiner joined are discoverable via the bounded refill from `sharedCandidates` during attempts to serve an injected card (§11.1).

### 8.6 Leave behavior
- If a participant leaves, they are removed from the session’s **active participant set**.
- Match/super-match calculations consider **active participants only**.

### 8.7 Presence and active participants
The session uses a standard “soft presence” mechanism so transient disconnects do not block matching.

- A participant is considered **active** if they have been seen within the last `presence_timeout_seconds` (v0: **120s**).
- “Seen” events refresh presence:
  - any HTTP call by the participant (`/cards`, `/vote`, `/state`, `/join`),
  - WebSocket `keepalive` (recommended every 25–30s).
- `/leave` immediately removes the participant from the active set.
- Match / super-match calculations use **active participants only**.

---

## 9) Queues and state model

### 9.1 Session-level collections
- **Global pool chunks (disjoint personal exploration source)**
  - Initial pool size: **210** movie IDs (fetched and stored when the session enters `RUNNING`).
  - The pool is a growing list: when all chunks have been assigned and a new chunk is needed,
    the server fetches a fresh batch of 210 movies using the same query as the initial pool build,
    appends them to `s:{sid}:pool`, and continues chunk allocation.
  - Duplicate IDs across batches are deduplicated before appending.
  - The session maintains a **next-unassigned-chunk index**.
  - Purpose: allocate disjoint personal feeds, support late joiners, and support "give me more cards".
  
- **Active participants**
  - Current set of active participant IDs (used for matching rules).

- **Shared candidates (injectable index)**
  - A collection of movies eligible for injection:
    - has at least one SUPER_LIKE or LIKE vote,
    - has **no** PASS votes (global veto).
  - Purpose:
    - authoritative index of “injectable movies right now”
    - fallback refill source used when the server is attempting to serve an injected card but injected queues are empty (§11.1)
    - resilience against missed fanout delivery (e.g., reconnects), and supports late joiners by making prior injectable candidates discoverable via refill

- **Per-movie vote records (source of truth)**
  - For each movie: record which participants voted SUPER_LIKE, LIKE, PASS.
  - This is the authoritative source to compute veto, MATCH, SUPER_MATCH.

### 9.2 Participant-level queues/sets
Each participant maintains:
- **Personal queue** (LIST): current assigned 30-chunk, **randomly shuffled**.
- **Injected SUPER_LIKE queue** (LIST): FIFO of injected SUPER_LIKE candidates.
- **Injected LIKE queue** (LIST): FIFO of injected LIKE candidates.
- **Seen set** (SET): all movie IDs already shown to this participant (prevents duplicates shown).
- **Per-participant vote record** (HASH): authoritative “what did this participant vote for this movie?”
  - Used to enforce “vote is final” and make idempotency explicit.
- **Solo remaining** (INTEGER): starts at **10** per participant, decreases per served card.
- **Last served source** (STRING): after solo phase, track whether the last served card was Personal (`P`) or Injected (`I`).
  - Used to implement “1-for-1 while injected is available” without forcing injected when empty.

---

## 10) Vote handling, sharedCandidates maintenance, veto, injection, and matching

### 10.1 Vote semantics (v0)
- Votes are **final** (no undo / no edits).
- One vote per participant per movie:
  - If the same vote is received again (client retry), it is a **no-op** and must not produce side effects.
  - If a *different* vote is received later for the same (participant, movie), it is rejected (or treated as no-op with an explicit error flag). v0 default: **reject with 409 Conflict**.
- Vote processing is therefore **explicitly idempotent**.

### 10.2 Global veto (PASS)
- A single PASS by any active participant is a **global veto**:
  - the movie can never become MATCH or SUPER_MATCH,
  - the movie must not be injected in the future.
- On first PASS:
  - record the PASS vote,
  - remove the movie from the shared candidates collection.
- Already-enqueued injected copies do **not** need active removal from injected queues; they are **skipped lazily** at serve time.

### 10.3 sharedCandidates maintenance (explicit)
`sharedCandidates` is maintained on **every vote** as a derived index of injectable movies:
- On **SUPER_LIKE(movieId)**:
  - record the SUPER_LIKE vote,
  - if the movie is not vetoed (PASS count == 0):
    - ensure it exists in `sharedCandidates`,
    - update its priority (see §14.6 score strategy),
  - deliver injection to other participants (see §10.4).
- On **LIKE(movieId)**:
  - record the LIKE vote,
  - if the movie is not vetoed:
    - ensure it exists in `sharedCandidates`,
    - update its priority,
  - deliver injection to other participants (see §10.4).
- On **PASS(movieId)**:
  - record the PASS vote,
  - remove it from `sharedCandidates` immediately (no longer injectable).

### 10.4 Injection rules (delivery buffers)
Injection has a single source of truth (vote records) and a single injectable index (`sharedCandidates`), and uses per-user queues as delivery buffers.

**Solo phase rule (important):** solo phase affects **serving only**, not **enqueueing**.
- A participant may accumulate injected candidates during solo phase, but they must not be shown until solo ends.

**Enqueue (always allowed, even during solo phase):**
- On a **SUPER_LIKE** or **LIKE** vote for `movieId`, for each *other* participant (recipients):
  - SUPER_LIKE → enqueue `movieId` into recipient `inject:superlike`
  - LIKE → enqueue `movieId` into recipient `inject:like`

**Priority (when serving injected):**
- Injected SUPER_LIKE is served before injected LIKE.

**Scope / dedupe:**
- Only enqueue if the movie is not vetoed (no PASS) and not already seen by the recipient.
- To prevent duplicates in injected queues, the server MUST also check `queued_inject`:
  - enqueue is allowed only if `SADD s:{sid}:p:{pid}:queued_inject movieId` returns 1
  - when an injected item is popped from an injected queue (served or discarded), `SREM ...:queued_inject movieId`
- Already-enqueued items do not need active removal on PASS; they are skipped lazily at serve time.


### 10.5 Matching rules
Let **active participants** be the current active set.
**Minimum participant requirement:**
- MATCH and SUPER_MATCH require `activeParticipantCount >= 2`.
- A solo host may swipe freely; no match events are emitted until at least one other 
  participant is active.
- Match conditions are not retroactively evaluated on join; they resolve on the next 
  vote that touches a given movie.
  
- **MATCH(movieId)** when **every active participant** has voted **SUPER_LIKE or LIKE** and no one voted PASS.
- **SUPER_MATCH(movieId)** when **every active participant** has voted **SUPER_LIKE**.

**Atomic deduplication (prevents duplicate match events under concurrent votes):**
- Match conclusion is gated by an atomic SET membership check before any write or broadcast:
  - For MATCH: `SADD s:{sid}:matches:set movieId`
    - returns `1` → proceed: `RPUSH s:{sid}:matches movieId`, broadcast `match_found`
    - returns `0` → already matched, silently do nothing
  - For SUPER_MATCH: `SETNX s:{sid}:supermatch movieId`
    - returns `1` → proceed: broadcast `supermatch_found`
    - returns `0` → already recorded, silently do nothing
- Since `SADD` and `SETNX` are atomic Redis operations, only one concurrent request can get `1` back for a given movie, making duplicate match events impossible without any locking.

---

## 11) Card serving algorithm and no-duplicates guarantee

### 11.1 Serving the next card (per participant)
1) **Solo phase**
   - While `solo_remaining > 0`: serve from personal queue only (ignore injected queues).
   - Decrement `solo_remaining` on each served card.
   - Since personal chunks are fully disjoint (§9.1), no two participants can vote on the 
  same movie during solo phase; concurrent vote races are therefore impossible until 
  post-solo injection begins.

2) **After solo phase (availability-conditioned injection)**
   The system serves injected cards **only when injected content is available**, to avoid repeatedly “checking injected” when it is empty.
   It implements a “1-for-1 while available” behavior using `last_served_source`:

   - If injected content is available **and** `last_served_source == P`, then serve **INJECTED**.
   - Otherwise, serve **PERSONAL**.

   **What counts as “injected content available”:**
   - The participant has items in `inject:superlike` or `inject:like`,
   - OR the server can obtain injected items via the bounded refill from `sharedCandidates` during an injected-serve attempt (see below).

   **PERSONAL serve:**
   - Pop next from personal queue.
   - If personal queue is empty, allocate the next unassigned 30-chunk (shuffled) and continue.

   **INJECTED serve (attempt):**
   - Try `inject:superlike` first; else `inject:like`.
   - If both injected queues are empty at the time of the injected attempt:
     - attempt a **bounded refill** from `sharedCandidates`:
       - Fetch top **K** candidates (v0 default: K=20).
       - For each candidate:
         - route to `inject:superlike` if it has at least one SUPER_LIKE voter, else to `inject:like`,
         - skip vetoed and already-seen items,
         - skip items already enqueued for this participant (check `queued_inject`).
       - Enqueue **all eligible items among the K inspected candidates**, then stop.
     - After refill, retry injected selection once.
   - If still empty after refill, serve PERSONAL (do not stall).

   **State update:**
   - After serving any card, set `last_served_source` to the actual served source (`P` or `I`).

3) **Skip rules**
   - Before serving a candidate:
     - skip if vetoed (PASS exists),
     - skip if already seen by this participant.
   - Continue scanning/popping candidates until a valid one is found (bounded attempts); if none, fall back to the other source.

### 11.2 No duplicates shown (robust + simple)
- Each participant has a **Seen SET** of movie IDs already shown.
- Serve-time dedupe rule:
  - if movie is already in Seen, it is skipped and another candidate is selected.
- Injection-time dedupe rule:
  - do not enqueue injected candidates already in Seen.
- Implementation note (Redis):
  - membership checks on a SET are O(1),
  - a single atomic “add-if-new” operation can combine “check + mark-seen” in one step.

---

## 12) Late joiners, post-solo phase behavior, and leavers

### 12.1 Late joiners and post-solo phase behavior
This section defines how late joiners are integrated and how solo phase completion affects serving.

- On join during `RUNNING`:
  1) allocate next unassigned personal 30-chunk (shuffled),
  2) set `solo_remaining = 10`,
  3) participant swipes personal cards only until solo phase completes (injected queues may still accumulate in the background due to other participants’ votes).

- When a participant completes solo phase (`solo_remaining` reaches 0):
  - No special seeding/backfill step is performed at that moment.
  - From then on, the participant follows the normal serving rules in §11:
    - injected queues become eligible to be served when available (not forced),
    - when the system attempts to serve an injected card and injected queues are empty, the server performs the bounded refill from `sharedCandidates` as specified in §11.1.

### 12.2 Leavers
- Remove leaver from active participants set.
- Match/super-match requirements immediately update to reflect the new active set.

---

## 13) Stop conditions and timeouts

### 13.1 Stop conditions (v0)
- The session stops when either:
  - **1 SUPER_MATCH** is found, or
  - **3 MATCHES** are found,
  whichever comes first.
- After stopping, the session moves to a results/selection screen.

### 13.2 Inactivity timeout
- Session state expires after **60 minutes of inactivity** (no joins, no votes, no card fetch, no realtime keepalive).
- Optional hard cap: session expires after **12 hours** regardless of activity.
- TTL is refreshed on activity.

---

# Implementation Appendix (v0)

## 14) Redis schema (key names + data types)

### 14.1 Key naming convention
- Session prefix: `s:{sid}:...`
- Participant prefix: `s:{sid}:p:{pid}:...`
- Movie prefix: `s:{sid}:m:{mid}:...`
- `{sid}` = session ID, `{pid}` = participant ID, `{mid}` = movie ID (TMDb ID or internal ID).

### 14.2 Session metadata and configuration
- `s:{sid}:meta` — **HASH**
  - `state` = `SETUP|RUNNING|ENDED`
  - `host_pid`
  - `created_at` (timestamp)
  - `chunk_size` = `30`
  - `solo_swipes` = `10`
  - `stop_supermatch` = `1`
  - `stop_match_count` = `3`
  - `inactive_ttl_seconds` = `3600`
  - `hard_ttl_seconds` = `43200` (optional 12h)
  - `presence_timeout_seconds` = `120`
- `s:{sid}:config` — **HASH**
  - `mood`, `energy`, `time_budget`, `mainstream_level`, `no_go_genres` (serialized list), etc.

### 14.3 Participants
- `s:{sid}:participants:joined` — **SET** (all participants who ever joined)
- `s:{sid}:participants:active` — **SET** (cached set of recently-seen participants; presence key is source of truth)

### 14.4 Presence (active participants definition)
Presence is stored using a per-participant key with TTL. This TTL key is the **source of truth** for whether a participant is active.

- `s:{sid}:p:{pid}:presence` — **STRING** (timestamp or `"1"`), with **TTL = presence_timeout_seconds** (v0: 120s)

Write path (refresh presence):
- On any “seen” event (HTTP `/join`, `/cards`, `/vote`, `/state` or WS `keepalive`):
  - `SET s:{sid}:p:{pid}:presence <ts> EX 120`
  - `SADD s:{sid}:participants:active {pid}`

Read path (determine active participants):
- A participant is active iff `EXISTS s:{sid}:p:{pid}:presence` is true.
- When evaluating matches, the server must ignore any pid in `participants:active` whose presence key does not exist (and may `SREM` stale pids as cleanup).

### 14.5 Global pool and chunk allocation
- `s:{sid}:pool` — **LIST** of movie IDs (initial length = 210, grows on refill)
- `s:{sid}:pool:ids` — **SET** of all movie IDs ever added to the pool (used for dedup on refill)
  - populated at pool-build time alongside `s:{sid}:pool`
  - on refill: `SADD s:{sid}:pool:ids {mid}` returns 1 = new, 0 = already present; only append new ones to `s:{sid}:pool`
- `s:{sid}:next_chunk_id` — **STRING/INTEGER**
  - monotonically incrementing chunk counter, allocated via `INCR`.
  - Each chunk corresponds to indices `[chunk_id*30 .. chunk_id*30+29]` in `s:{sid}:pool`.
  - When a new chunk is needed and `chunk_id * 30 >= LLEN s:{sid}:pool`, the server
    triggers a pool refill before proceeding:
    - fetch a fresh 210-movie batch using the same query as the initial pool build,
    - deduplicate against `s:{sid}:pool:ids`,
    - append eligible movies to `s:{sid}:pool` via `RPUSH`.

### 14.6 Shared candidates (injectable index) — maintained on every vote
- `s:{sid}:shared` — **ZSET**
  - members: movie IDs
  - score: injection priority derived from votes (SUPER_LIKE dominates LIKE)
  - **Score strategy (v0):** `score = 100 * superLikeCount + 10 * likeCount`
  - Maintenance rules:
    - On SUPER_LIKE/LIKE (if not vetoed): `ZADD` movieId with updated score.
    - On PASS: `ZREM` movieId (not injectable anymore).

### 14.7 Per-movie votes (source of truth)
- `s:{sid}:m:{mid}:superlike` — **SET** of participant IDs
- `s:{sid}:m:{mid}:like` — **SET** of participant IDs
- `s:{sid}:m:{mid}:pass` — **SET** of participant IDs
Notes:
- Global veto is `SCARD(s:{sid}:m:{mid}:pass) > 0`.
- SUPER_LIKE count is `SCARD(...:superlike)`, LIKE count is `SCARD(...:like)`.

### 14.8 Per-participant vote record (explicit idempotency)
- `s:{sid}:p:{pid}:votes` — **HASH**
  - field: `{mid}`
  - value: `SUPER_LIKE|LIKE|PASS`
Usage:
- On /vote:
  - if `HEXISTS votes mid`:
    - if same value: return ack (no-op)
    - if different value: reject (409 Conflict) in v0

### 14.9 Participant queues and state
- `s:{sid}:p:{pid}:personal` — **LIST** (current 30-chunk, shuffled)
- `s:{sid}:p:{pid}:inject:superlike` — **LIST** (FIFO)
- `s:{sid}:p:{pid}:inject:like` — **LIST** (FIFO)
- `s:{sid}:p:{pid}:queued_inject` — **SET** (movie IDs currently enqueued in either injected queue; prevents duplicates)
- `s:{sid}:p:{pid}:seen` — **SET** (no duplicates shown)
- `s:{sid}:p:{pid}:solo_remaining` — **STRING/INTEGER**
- `s:{sid}:p:{pid}:last_served_source` — **STRING** (`P` or `I`) after solo phase

Rules:
- Any enqueue into `inject:superlike` or `inject:like` MUST be conditioned on `SADD ...:queued_inject movieId == 1`.
- When an injected item is popped from an injected queue (served or discarded), the server MUST `SREM ...:queued_inject movieId`.


### 14.10 Matches / results
- `s:{sid}:matches:set` — **SET** of matched movie IDs
  - Gate for atomic match deduplication (source of truth for "has this movie already matched?")
  - `SADD` returning `1` is the trigger for all match side-effects (list append + broadcast)
- `s:{sid}:matches` — **LIST** of matched movie IDs (in discovery order)
  - Append only when `SADD s:{sid}:matches:set` returns `1`
- `s:{sid}:supermatch` — **STRING** movie ID (written via `SETNX`; empty if no supermatch yet)

### 14.11 TTL strategy
- All session keys should share a common TTL policy:
  - refresh TTL on activity (join, vote, fetch cards, realtime keepalive).
- Implementation guidance:
  - On activity, update expiry for `s:{sid}:meta` and other keys used by the session (pipeline/Lua recommended).
  - On hard cap, do not extend beyond `hard_ttl_seconds` (if enabled).
  
  ### 14.12 Participant token store
- `s:{sid}:token:{token}` — **STRING**, value = `{pid}`
  - TTL = `inactive_ttl_seconds` (refreshed on every authenticated request, same pipeline as presence refresh).
  - Created at join time (`POST /sessions/{sid}/join`).
  - Deleted on explicit leave (`POST /sessions/{sid}/leave`).

---

# 15) Minimal HTTP + WebSocket contract

## 15.1 HTTP endpoints (v0)

### Session ID format
- Session IDs are **short random uppercase codes**, 6 characters, excluding ambiguous characters (0, O, 1, I).
- Example: `AB3K7Z`
- Generated server-side at session creation.

---

### Create session (host)
- `POST /sessions`
- Auth: none
- Behavior:
  1. Generate a unique `sessionId` (6-char uppercase code).
  2. Initialize `s:{sid}:meta` HASH with:
     - `state = SETUP`
     - `created_at = <current timestamp>`
     - `chunk_size = 30`
     - `solo_swipes = 10`
     - `stop_supermatch = 1`
     - `stop_match_count = 3`
     - `inactive_ttl_seconds = 3600`
     - `hard_ttl_seconds = 43200`
     - `presence_timeout_seconds = 120`
     - `host_pid = null` (set on first join, see §6.1)
  3. Set TTL on `s:{sid}:meta` to `inactive_ttl_seconds`.
- Response:
  - `sessionId`
  - `joinUrl` (`https://<domain>/join/{sessionId}`)
  - `state = SETUP`

---

### Join session (host or participant)
- `POST /sessions/{sid}/join`
- Auth: none
- Request (optional):
  - `displayName` (optional)
- Behavior:
  1. Verify session exists; return `404` if not.
  2. Verify `state != ENDED`; return `409` if session is already ended.
  3. Generate `pid` (UUID v4) and `participantToken` (32-byte hex, see §6.1).
  4. If `host_pid` does not exist yet in `s:{sid}:meta`: set `host_pid = pid` (first joiner is the host).
  5. Store `s:{sid}:token:{token}` = `pid` (TTL = `inactive_ttl_seconds`).
  6. Add `pid` to `s:{sid}:participants:joined`.
  7. Store `displayName` if provided (e.g., `s:{sid}:p:{pid}:meta` HASH field `display_name`).
  8. Refresh presence for `pid` (§14.4).
  9. If `state = RUNNING`:
     - Allocate next unassigned 30-chunk from `s:{sid}:pool` (shuffled).
     - Set `s:{sid}:p:{pid}:solo_remaining = 10`.
     - Set `s:{sid}:p:{pid}:last_served_source = P`.
- Response:
  - `participantId`
  - `participantToken`
  - `state` (`SETUP|RUNNING|ENDED`)
  - if `state = SETUP`: `waiting = true`
  - if `state = RUNNING`: `waiting = false`

---

### Submit initial questions and start RUNNING (host only)
- `POST /sessions/{sid}/configure`
- Auth: `participantToken` — server resolves `pid` from token and verifies `pid == host_pid`; rejects with `403` if not host.
- Body:
  - `mood` (one of: `laugh`, `chill`, `thrill`, `scary`, `emotional`, `mind_bending`, `action`, `any`)
  - `energy` (one of: `low`, `medium`, `high`)
  - `time_budget` (one of: `under_90`, `90_120`, `120_150`, `any`)
  - `mainstream_level` (one of: `mainstream`, `mixed`, `hidden_gems`)
  - `no_go_genres` (array of genre IDs, may be empty)
- Behavior:
  1. Verify `state = SETUP`; return `409` if already `RUNNING` or `ENDED`.
  2. Store all answers in `s:{sid}:config` HASH.
  3. Fetch initial movie pool from TMDB using the submitted filters (see OQ-1).
  4. Deduplicate and store up to 210 eligible movie IDs in `s:{sid}:pool` (LIST).
  5. Populate `s:{sid}:pool:ids` (SET) with all stored movie IDs (for future refill dedup).
  6. Set `s:{sid}:next_chunk_id = 0`.
  7. Transition `state -> RUNNING` in `s:{sid}:meta`.
  8. For each participant in `s:{sid}:participants:joined` (including host):
     - Allocate next unassigned 30-chunk (shuffled).
     - Set `s:{sid}:p:{pid}:solo_remaining = 10`.
     - Set `s:{sid}:p:{pid}:last_served_source = P`.
  9. Broadcast `session_running` to all connected WebSocket clients.
  10. Refresh presence for `pid`.
- Response:
  - full `s:{sid}:meta` HASH contents:
    - `state`
    - `host_pid`
    - `created_at`
    - `chunk_size`
    - `solo_swipes`
    - `stop_supermatch`
    - `stop_match_count`
    - `inactive_ttl_seconds`
    - `hard_ttl_seconds`
    - `presence_timeout_seconds`
  - `participantCount` (number of joined participants at transition time)

---

### Fetch next cards
- `POST /sessions/{sid}/cards`
- Auth: `participantToken`
- Body:
  - `count` (integer, default `1`, max `10`)
- Behavior:
  1. Resolve `pid` from token (§6.1).
  2. Verify `state = RUNNING`; return `409` if `SETUP` or `ENDED`.
  3. For each of the `count` requested cards, apply the serving algorithm (§11):
     - Solo phase: serve from personal queue only while `solo_remaining > 0`; decrement `solo_remaining` on each served card.
     - Post-solo: apply availability-conditioned injection logic (`last_served_source`, injected queues, bounded refill from `sharedCandidates`).
     - Skip vetoed or already-seen candidates.
     - If personal queue is exhausted, allocate next unassigned chunk (with pool refill if needed, §14.5).
  4. For each served card: `SADD s:{sid}:p:{pid}:seen movieId`.
  5. Update `s:{sid}:p:{pid}:last_served_source` after each served card.
  6. Refresh presence for `pid`.
- Response:
  - `cards`: list of `{ movieId, title, posterUrl, year?, ...minimal fields }` (see OQ-1 for metadata sourcing)
  - `soloRemaining`: current value of `solo_remaining` after serving
  - if no cards are available: `cards: []` (do not error; client should handle gracefully)
- Note: `POST` is intentional — serving cards has side effects (marks cards as seen, 
  updates `solo_remaining`, refreshes presence).

---

### Vote
- `POST /sessions/{sid}/vote`
- Auth: `participantToken`
- Body:
  - `movieId`
  - `vote`: `PASS|LIKE|SUPER_LIKE`
- Behavior:
  1. Resolve `pid` from token (§6.1).
  2. Verify `state = RUNNING`; return `409` if not.
  3. Enforce idempotency using `s:{sid}:p:{pid}:votes` (§14.8):
     - if `HEXISTS votes mid` and same vote value: return `200 { ack: true, idempotent: true }` immediately (no side effects).
     - if `HEXISTS votes mid` and different vote value: return `409 Conflict` (votes are final).
  4. Write vote to `s:{sid}:p:{pid}:votes` (`HSET votes mid PASS|LIKE|SUPER_LIKE`).
  5. Write vote to per-movie vote SET:
     - SUPER_LIKE → `SADD s:{sid}:m:{mid}:superlike pid`
     - LIKE → `SADD s:{sid}:m:{mid}:like pid`
     - PASS → `SADD s:{sid}:m:{mid}:pass pid`
  6. Maintain `s:{sid}:shared` (§10.3 / §14.6):
     - SUPER_LIKE or LIKE (if not vetoed): `ZADD s:{sid}:shared <score> movieId`
     - PASS: `ZREM s:{sid}:shared movieId`
  7. Deliver injections to other participants (§10.4):
     - only on SUPER_LIKE or LIKE, and only if movie is not vetoed
     - for each other participant: enqueue into their `inject:superlike` or `inject:like` queue
       conditioned on `SADD s:{sid}:p:{pid}:queued_inject movieId == 1`
  8. Evaluate MATCH/SUPER_MATCH using atomic deduplication:
     - read active participants (§14.4); ignore stale pids whose presence key does not exist
     - MATCH condition: every active participant has SUPER_LIKE or LIKE, no PASS exists
       - `SADD s:{sid}:matches:set movieId`
         - returns `1` → `RPUSH s:{sid}:matches movieId`, broadcast `match_found { movieId, matchIndex }`
         - returns `0` → already matched, do nothing
     - SUPER_MATCH condition: every active participant has SUPER_LIKE
       - `SETNX s:{sid}:supermatch movieId`
         - returns `1` → broadcast `supermatch_found { movieId }`
         - returns `0` → already recorded, do nothing
     - concurrent votes on the same movie are safe: only one request can get `1` back
  9. Evaluate stop conditions (§13.1) only if a new match or supermatch was recorded in step 8:
     - if `LLEN s:{sid}:matches >= stop_match_count` or supermatch recorded: transition `state -> ENDED`, broadcast `session_ended`
  10. Refresh presence for `pid`.
- Response:
  - `200 OK` with `{ ack: true }` on success
  - `200 OK` with `{ ack: true, idempotent: true }` for same-vote retries
  - `409 Conflict` for attempted vote change

---

### Leave session
- `POST /sessions/{sid}/leave`
- Auth: `participantToken`
- Behavior:
  1. Resolve `pid` from token (§6.1).
  2. `SREM s:{sid}:participants:active pid`.
  3. Delete `s:{sid}:p:{pid}:presence`.
  4. Delete `s:{sid}:token:{token}` (token immediately revoked).
  5. Broadcast `participant_left` to all connected WebSocket clients.
  6. Re-evaluate any pending MATCH/SUPER_MATCH conditions against the updated active participant set (a departure may cause an existing vote distribution to now satisfy match conditions).
- Response:
  - `200 OK` with `{ ack: true }`

---

### Session state (session-level)
- `GET /sessions/{sid}/state`
- Auth: `participantToken`
- Behavior:
  1. Resolve `pid` from token (§6.1).
  2. Read `s:{sid}:meta`.
  3. Count active participants (check presence keys, §14.4).
  4. Refresh presence for `pid`.
- Response:
  - `state` (`SETUP|RUNNING|ENDED`)
  - `activeParticipantCount`
  - `matches` (ordered list of matched movie IDs)
  - `supermatch` (movie ID or `null`)
  - `stopConditions`:
    - `matchLimit`: `stop_match_count`
    - `matchesFound`: current `LLEN s:{sid}:matches`
    - `superMatchFound`: boolean

---

### Participant state (caller-specific)
- `GET /sessions/{sid}/me`
- Auth: `participantToken`
- Behavior:
  1. Resolve `pid` from token (§6.1).
  2. Read caller's personal state from Redis.
  3. Refresh presence for `pid`.
- Response:
  - `participantId`
  - `displayName` (if set)
  - `soloRemaining`
  - `lastServedSource` (`P` or `I`)
  - `injectSuperlikeQueueDepth` (`LLEN s:{sid}:p:{pid}:inject:superlike`)
  - `injectLikeQueueDepth` (`LLEN s:{sid}:p:{pid}:inject:like`)

---

## 15.2 WebSocket

- Connection: `GET /ws?sid={sid}&token={participantToken}`
- Auth: token is validated before the WebSocket upgrade completes.
  - Invalid or expired token: reject with HTTP `401` (upgrade never completes).
  - Valid token: upgrade proceeds; server resolves `pid` and associates the connection with the participant.

---

### Server → Client events (JSON)

#### `session_state`
Sent immediately on successful connection. Full resync payload so a reconnecting client can resume without additional HTTP calls.
```json
{
  "event": "session_state",
  "session": {
    "state": "RUNNING",
    "activeParticipantCount": 3,
    "matches": ["movieId1", "movieId2"],
    "supermatch": null,
    "stopConditions": {
      "matchLimit": 3,
      "matchesFound": 2,
      "superMatchFound": false
    }
  },
  "me": {
    "participantId": "...",
    "soloRemaining": 4,
    "lastServedSource": "P",
    "injectSuperlikeQueueDepth": 1,
    "injectLikeQueueDepth": 0
  }
}
```

#### `session_running`
Broadcast when host completes `/configure` and session enters `RUNNING`. Clients in `SETUP` transition from waiting UI to swipe UI.
```json
{
  "event": "session_running",
  "activeParticipantCount": 3
}
```

#### `participant_joined`
Broadcast when a new participant joins.
```json
{
  "event": "participant_joined",
  "activeParticipantCount": 3
}
```

#### `participant_left`
Broadcast when a participant leaves or is considered inactive.
```json
{
  "event": "participant_left",
  "activeParticipantCount": 2
}
```

#### `match_found`
```json
{
  "event": "match_found",
  "movieId": "...",
  "matchIndex": 1
}
```

#### `supermatch_found`
```json
{
  "event": "supermatch_found",
  "movieId": "..."
}
```

#### `session_ended`
```json
{
  "event": "session_ended",
  "reason": "supermatch|match_limit|timeout",
  "results": {
    "supermatch": "movieId or null",
    "matches": ["movieId1", "movieId2"]
  }
}
```

---

### Client → Server messages

#### `keepalive`
Sent by the client every 25–30 seconds to refresh presence and prevent session inactivity timeout.
```json
{
  "type": "keepalive"
}
```
Server response: none required. Server refreshes `s:{sid}:p:{pid}:presence` TTL on receipt.

## Open questions

### OQ-1: Movie metadata caching strategy
`/cards` must return `{ movieId, title, posterUrl, year, ... }` but queues only store movie IDs.
Decision pending TMDB endpoint selection: define where and when metadata is fetched and stored before implementation begins.