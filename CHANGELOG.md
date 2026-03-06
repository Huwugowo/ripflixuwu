# Changelog

## v35 → v36

**Files edited**: `SPEC.md`, `SCRIPTS.md`, `ARCHITECTURE.md`, `UI.md`, `KG.yaml`, `REDIS_SCHEMA.md`, `00-ROOT.md` (version bumps).

- **Fix C1 (remaining<=0 state write — critical)**: `configure.lua` step 6 and `join.lua` step 6 now behave identically to `heartbeat.lua` when the proactive hard-TTL check fires (`remaining <= 0`): they write `HSET s:{sid}:meta state ENDED ended_reason timeout` and return `SESSION_ENDED`. Previously they returned `STATE_CONFLICT` with no state write, leaving meta in SETUP and causing a redirect loop when the client called `GET /state` for error recovery. KG updated: `S-001` and `S-002` now have `writes K-003` edges (tomb is written on this path, consistent with the session end cleanup contract).

- **Fix C2 (leave.lua RUNNING DEL missing p:{pid}:meta — critical)**: `leave.lua` RUNNING branch step 7 now includes `s:{sid}:p:{pid}:meta` in the `DEL` command. Previously this key was deleted in SETUP leave and PRUNE_SETUP but was inadvertently omitted from the RUNNING branch, leaving a dangling hash per departed RUNNING participant. Display name durability is unaffected — names are snapshotted in `participants:names` at configure time. KG comment for S-005 updated to document this explicitly.

- **Fix C3 (B2.3 AUTH_REFRESH omits configure.lua — critical)**: Added `configure.lua` to the B2.3 AUTH_REFRESH script list. It was the only authenticated script absent from the definition, despite KG correctly listing `S-002 enforces INV-003`. Added a note that configure's AUTH_REFRESH is identical to others but includes an additional host check (callerPid == hostPidNow).

- **Fix S1 (hostPid vs hostParticipantId rename — significant)**: The script-layer field `hostPid` is now explicitly documented as requiring a rename to `hostParticipantId` at the application boundary, in EP-002 behavior step 4 (with a new explicit mapping step), EP-003 behavior step 5, EP-006 behavior step 2, and in both `join.lua` and `configure.lua` output signature notes in SCRIPTS.md. All broadcast instructions in SPEC.md now consistently use `hostParticipantId`.

- **Fix S2 (SQLite IN clause array params — significant)**: Added a concrete implementation note to ARCHITECTURE.md pool building query section explaining that SQLite (and `bun:sqlite`) does not support array bind parameters. Implementers must dynamically generate one `?` placeholder per genre ID and pass IDs as individual positional arguments, omitting the clause entirely for empty arrays.

- **Fix S3 ("injected content available" undefined — significant)**: Replaced the vague phrase "injected content is available" in `serve_cards.lua` B3.3 with the explicit Redis check: `LLEN inject:superlike > 0 OR LLEN inject:like > 0`.

- **Fix S4 (EVALUATE_MATCH "return no-op" underspecified — significant)**: All three defensive guard bullets in `EVALUATE_MATCH` B5.0 now return the explicit 4-field shape `{ isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }` instead of the ambiguous "return no-op".

- **Fix M1 (me.lua participantId unset in step 2)**: Added `participantId = pid` (resolved during AUTH_REFRESH in step 1) as the first assignment in me.lua step 2.

- **Fix M2 (WS event table out of order)**: Reordered the `Server → Client events` table in SPEC.md WS section numerically (EV-001 through EV-010). EV-010 was previously listed between EV-007 and EV-008 due to late addition.

- **Fix M3 (keepalive interval in wrong doc)**: Moved the 25–30 second keepalive interval from `SCRIPTS.md B2.1` (wrong ownership) to `SPEC.md` WS `Client → Server messages` table (correct ownership). `SCRIPTS.md` now references SPEC.md for this value. `UI.md` now cites "SPEC.md WS section" explicitly and also states the 25–30s value inline for developer convenience.

- **Fix M4 (I→P alternation ambiguous)**: Made the post-inject serving rule explicit in B3.3: after serving an INJECTED card, **always** attempt PERSONAL next regardless of remaining inject queue depth, enforcing strict 1:1 (P→I→P→I) alternation. "Otherwise" was too broad and could be misread as "fall through to PERSONAL only when inject is empty."

- **Fix M5 (P5 redundant clause)**: Removed "and the pool is fully consumed" from P5's deck_exhausted stop condition. Pool depletion is already implied by `participants:exhausted` set membership (a participant is only added when chunk allocation finds `start >= LLEN pool`). The redundant clause risked an extra `LLEN pool == 0` check being implemented unnecessarily.

- **Fix M6 (isNewMatch/isNewSuperMatch silently dropped)**: Added an explicit note to EP-005 behavior step 2 stating that `isNewMatch` and `isNewSuperMatch` from `vote.lua` output are not forwarded in the HTTP response.

---

## v34 → v35

**IDs changed**: EP-002, EP-003, EP-004, S-001, S-002, S-003, S-005, S-007, H-006 (stub added), KG edges (all `touches` reclassified).  
**Files edited**: `00-ROOT.md`, `SPEC.md`, `SCRIPTS.md`, `ARCHITECTURE.md`, `UI.md`, `KG.yaml`, `REDIS_SCHEMA.md` (version bump).

- **Fix C1 (leave.lua step 10 — critical)**: Added explicit `sessionEnded == false` guard before the `deck_exhausted` check in `leave.lua` B1.5 step 10. Without this guard, a `match_limit` or `supermatch` ended_reason written by `EVALUATE_MATCH` in step 9 could be silently overwritten by `deck_exhausted`. This was documented as fixed in v27→v28 but was never applied to the spec body.
- **Fix C2 (EP-008 pipeline — critical)**: Added `SMEMBERS s:{sid}:matches:invalid` to the `GET /results` step 1 pipeline read. The `valid_supermatch` derivation formula references this set; it was missing from the pipeline, which would have required an extra Redis round trip.
- **Fix C3 (KG — critical)**: Removed erroneous `S-003 touches K-024/K-025/K-027/K-028` edges from KG.yaml. `serve_cards.lua` never reads or writes match structures; those edges were added incorrectly in v34's "KG touches edges expanded for completeness" pass.
- **Fix S1 (impossible error codes)**: Removed `VOTE_CONFLICT` and `MOVIE_NOT_SERVED` from the `ok:false` code unions of `leave.lua`, `serve_cards.lua`, and `me.lua` output signatures. These codes are only reachable from `vote.lua`.
- **Fix S2 (tombstone error code)**: `join.lua` and `configure.lua` step 1 now return `SESSION_ENDED` (not `STATE_CONFLICT`) when `s:{sid}:tomb` exists and meta is missing. Added `SESSION_ENDED` to the `409` error mapping tables for `EP-002` and `EP-003`. Added `SESSION_ENDED` + `endedReason?` to the `ok:false` unions of both script signatures.
- **Fix S3 (missing KG edge)**: Added `EP-004 emits EV-009` and `S-003 emits EV-009` edges to KG.yaml. `serve_cards.lua` can return `sessionEnded:true` (`deck_exhausted`), which triggers a `session_ended` broadcast per B6.
- **Fix S4 (missing KG invariant)**: Added `S-002 enforces INV-003` to KG.yaml. `configure.lua` performs AUTH_REFRESH (token→pid resolution + hard-TTL clamped refresh) but was the only authenticated script missing this invariant edge.
- **Fix M1 (vacuous configure.lua step)**: Removed the empty step 16 ("Initialize results structures — already done in step 7") from `configure.lua` and renumbered steps 17→16 and 18→17.
- **Fix M2 (H-006 stub)**: Added `H-006 | DEPRECATED | —` to the handler table in `ARCHITECTURE.md` and as a node in `KG.yaml`, satisfying the 00-ROOT rule that gaps must have DEPRECATED stubs.
- **Fix M3 (sort spec mismatch)**: Replaced the incomplete 2-criterion sort description in the `EP-008` Notes section with a reference to the canonical 5-criterion sort in step 4.
- **Fix M4 (SDIFF ambiguity)**: Prescribed in-application set difference for `liked:any MINUS matches:all` in `EP-008` step 4 (both sets are already available from the step 1 pipeline).
- **Fix M5 (lastServedSource undocumented)**: Added inline definition of `lastServedSource` values (`"P"` = personal queue, `"I"` = injected queue) to the `EP-004` response description.
- **Fix M6 (inject queue depth UI)**: Documented `injectSuperlikeQueueDepth` and `injectLikeQueueDepth` as debug-only in v0 (not rendered in UI) in `UI.md` Swiping screen section.
- **Fix M7 (create/join failure recovery)**: Added EP-001 success + EP-002 failure recovery path to `UI.md`: retain `sid` and retry EP-002; discard on persistent failure.
- **Fix M8 (no match-found event)**: Added explicit note to the WS section of `SPEC.md` that MATCH and SUPER_MATCH discovery emits no real-time event — results are exclusively surfaced via `GET /results`.
- **Enhancement (KG touches/writes split)**: Split the single `touches` edge relation into two: `touches` (read-only access) and `writes` (any mutation — SET, HSET, RPUSH, SADD, DEL, EXPIRE, etc.). Updated `00-ROOT.md` vocabulary. All KG edges reclassified accordingly. `configure.lua` (S-002) is `writes` on every key it touches (defensive reset DELs + initial population). Read-only skip-rule checks in `serve_cards.lua` (K-015 pass, K-026 matches:valid) remain `touches`.

---

## v33 → v34

- **Fix (TTL source-of-truth)**: TTL config fields in `s:{sid}:meta` are now authoritative and read by all authenticated scripts. `join.lua` no longer receives TTL inputs; it reads `inactive_ttl_seconds`, `hard_ttl_seconds`, and `presence_timeout_seconds` from meta.
- **Fix (mood/energy mapping)**: `mood`/`energy` now have a normative genre-include mapping, plus a strict-include fallback when the strict pool is too small. Pool-size overflow is rejected (no silent truncation).
- **Fix (vote conflict + served guard)**: `/vote` conflict is now a contract error (`VOTE_CONFLICT`), and votes are rejected unless the movie was served to the caller (`MOVIE_NOT_SERVED`). `/vote` response body is fully specified.
- **Fix (cards exhaustion end signal)**: replaced `allExhausted` with standard `sessionEnded` + `endedReason` in `/cards` and `serve_cards.lua`. `deck_exhausted` end is only finalized on a `/cards` call that returns 0 cards (prevents ending while the caller still has fresh buffered cards).
- **Fix (displayName uniqueness)**: `join.lua` enforces unique `displayName` (case-insensitive) via `ERR-015 DISPLAY_NAME_TAKEN`, making `/results.votes` unambiguous.
- **Fix (presence UX)**: added `participant_active` WS event emitted when a previously inactive SETUP participant refreshes presence (via `heartbeat.lua` returning `becameActive:true`).
- **Perf/spec polish**: `/cards` enforces `CARDS_MAX_COUNT` (`INVALID_COUNT`) and requires batched SQLite fetch; KG `touches` edges expanded for completeness.

---

## v32 → v33

- **Fix (NO_SESSION correctness)**: `join.lua` and `configure.lua` now return `NO_SESSION` when neither `s:{sid}:meta` nor `s:{sid}:tomb` exists, aligning script behavior with `ERR-001` and `INV-001`. `EP-002` and `EP-003` map this to `404`.
- **Fix (KG completeness for tombstones)**: `KG.yaml` now links handlers that read/write tombstones (`H-002`, `H-003`, `H-007`) to `K-003` and `K-001`, and records that `H-007` can emit `EV-009` on session meta expiry.
- **Doc consistency**: added `H-###` to the ID taxonomy, documented KG node kinds/edge rels in `00-ROOT.md`, and added a minimal handler registry in `ARCHITECTURE.md`.

---

## v31 → v32

- Documentation split into a **core doc set** (`00-ROOT.md`, `SPEC.md`, `UI.md`, `REDIS_SCHEMA.md`, `SCRIPTS.md`, `ARCHITECTURE.md`) plus an indexed dependency map (`KG.yaml`).
- Introduced stable IDs for cross-referenced entities: **EP-*** (endpoints), **EV-*** (WS events), **ERR-*** (error codes), **S-*** (Lua scripts), **K-*** (Redis key families), **INV-*** (invariants).
- **No behavioral changes** relative to v31.

---

## Changelog v30 → v31

- **Fix #1 (Host repair)**: `join.lua` PRUNE_SETUP and `configure.lua` PRUNE_SETUP now repair `host_pid` if the current host was pruned due to stale presence. Host reassignment is deterministic in-spec: if `host_pid` is empty or not in `participants:setup`, set it to any remaining setup participant (or clear if none). Application broadcasts `host_changed` when this occurs.
- **Fix #2 (Lobby resync)**: WebSocket connect in `SETUP` now emits a `lobby_snapshot` (host + full participant list + active flags). PRUNE_SETUP now returns the pruned pids; application broadcasts `participant_pruned` for each.
- **Fix #3 (Meta/Tomb existence)**: Session existence and authentication are now defined as: session is known if `s:{sid}:meta` **or** `s:{sid}:tomb` exists. Tombstone-only sessions are treated as `ENDED` for auth and WS connect.
- **Fix #4 (True 1-trip hot path)**: Presence + token TTL + session lease refresh are performed **inside** authenticated Lua scripts (auth + refresh + operation). HTTP handlers no longer rely on a pre-validation Redis read. `/cards`, `/vote`, and `/me` are single `EVALSHA` calls.
- **Fix #5 (Hard TTL enforcement)**: Hard-TTL clamping is applied on every authenticated refresh path (HTTP scripts and `heartbeat.lua`), not only WebSocket keepalive.
- **Fix #6 (Configure reset clarity)**: `configure.lua` defensive reset now explicitly deletes only runtime allocation keys for each setup participant (never deletes `p:{pid}:meta` or `p:{pid}:presence`).
- **Fix #7 (Deterministic results ordering)**: `GET /results` liked-not-matched sorting is fully specified with stable tie-breakers (including superlike count and final `movieId` ordering).

---

## Changelog v29 → v30

- **Fix #1**: `B3.5` terminal exhaustion: when a participant becomes exhausted due to pool depletion, clamp `s:{sid}:p:{pid}:solo_remaining` to `0` in Redis before returning. This guarantees coherence with `B3.1` (terminal exhaustion check) and `GET /sessions/{sid}/me`, both of which read `solo_remaining` directly.

## Changelog v28 → v29

- **Fix #1**: `GET /sessions/{sid}/me` Behavior: added explicit step 1 gating on `state == RUNNING` before issuing the pipeline batch. The state restriction was declared in the Auth line but never procedurally enforced in the handler steps.
- **Fix #2**: `leave.lua` B1.5 step 9: removed the now-redundant header parenthetical "(only if `sessionEnded == false`)" — the explicit `if sessionEnded == true: skip` guard added in v28 already covers it. Two identical conditions were stated in two different forms.
- **Fix #3**: B2.3: changed "primary `EVALSHA`" to "primary Redis operation" to correctly cover `GET /me`, which has no `EVALSHA` but still bundles refresh commands with its pipeline read.

## Changelog v27 → v28

- **Fix #1**: `leave.lua` B1.5 step 9: made the "only if not already ENDED" guard explicit in the step body as `if sessionEnded == false`, preventing a deck_exhausted write from overwriting a supermatch or match_limit reason already written by EVALUATE_MATCH in step 8.
- **Fix #2**: Pool building query (Part 4): added an explicit sentence mapping `mainstream_level` to the `:min_vote_count` binding before executing the SQL query. The filter table defined the values but the connection to the query parameter was implicit.
- **Fix #3**: `vote.lua` B5.1 step 4 heading: changed "skip entirely if vetoed" to "return immediately if vetoed" to match the actual semantics (`return { ... }`, not a loop-skip).

## Changelog v26 → v27

- **Fix #1**: `EVALUATE_MATCH` B5.0: three early returns were missing `endedReason:null` from the declared 4-field signature. Added to: the "if neither" early return, and both "SADD matches:all returns 0 (already recorded)" branches (SUPER_MATCH and MATCH).
- **Fix #2**: `vote.lua` B5.1 step 4: the vetoed path ("skip injection and step 5") had no return statement. Added explicit full return: `{ status:"ok", wasValidMatch:false, isNewMatch:false, isNewSuperMatch:false, sessionEnded:false, endedReason:null }`.
- **Fix #3**: `leave.lua` B1.5 note: clarified the misleading statement "its results are not returned to the application layer." Match discovery fields (`isNewMatch`, `isNewSuperMatch`) are discarded; session end fields (`sessionEnded`, `endedReason`) are captured from EVALUATE_MATCH and propagated in step 10.
- **Fix #4**: `GET /sessions/{sid}/me`: restricted to `RUNNING` state only. Returns `409` with `STATE_CONFLICT` if `state != RUNNING`. Fields like `soloRemaining` and `lastServedSource` are only meaningful during RUNNING; the join response already provides `participantId` and `displayName` for SETUP use.
- **Fix #5**: `vote.lua` B5.1: removed `injectedPids` from the output signature and all return statements. The field was populated but never consumed by the application layer. The injection fanout in step 4 still executes in Redis — only the tracking variable is removed. Cascading cleanup: removed from idempotent, conflict, PASS, vetoed, and both step 5 returns; removed "Add recipientPid to injectedPids" from step 4.

## Changelog v25 → v26

- **Fix #1**: B1.2 prose: updated `RUNNING → ENDED` description to reflect that `leave.lua` can end the session with any of `too_few_participants`, `deck_exhausted`, `supermatch`, or `match_limit` — not just the first two.
- **Fix #2**: `vote.lua` B5.1 step 1: `idempotent` and `conflict` early returns now include all declared output fields explicitly (`wasValidMatch:false`, `isNewMatch:false`, `isNewSuperMatch:false`, `injectedPids:[]`, `sessionEnded:false`, `endedReason:null`). Previously these returned a single-field object, leaving callers reading undeclared fields.
- **Fix #3**: `vote.lua` B5.1 step 3 PASS branch return: added the missing `sessionEnded:false` and `endedReason:null` fields to complete the declared output shape. A PASS never ends the session but the fields must be present for uniform consumption by the app layer.
- **Fix #4**: `vote.lua` B5.1 step 5: specified the full return shape when `#activePids < 2` ("return without evaluating" was underspecified). The return carries the accumulated state at that point: `status:"ok"`, `wasValidMatch:false`, `isNewMatch:false`, `isNewSuperMatch:false`, `injectedPids:[...from step 4]`, `sessionEnded:false`, `endedReason:null`.

## Changelog v24 → v25

- **Fix #1/2**: `leave.lua` B1.5: removed residual `matches:[]` from step 7 return (leftover from v23 Fix #1 that removed the `matches` field from the output signature). Removed the stale "collect matches into output array" sentence from step 8. Added explicit capture and assignment of `sessionEnded`/`endedReason` from `EVALUATE_MATCH` return value in step 8.
- **Fix #3**: `leave.lua` output signature: `endedReason` union was missing `"supermatch"` and `"match_limit"`. Both are reachable via `EVALUATE_MATCH` when a participant's departure causes the active set to shrink and a match condition is satisfied. Corrected to `"too_few_participants"|"supermatch"|"match_limit"|"deck_exhausted"|null`.
- **Fix #4**: `GET /results` step 1 pipeline: added `SMEMBERS s:{sid}:matches:all` to the initial Redis read batch. It was missing despite being required for the `liked:any MINUS matches:all` SDIFF in step 4.
- **Fix #5**: `B3.5` terminal exhaustion: both return shapes (allExhausted and non-allExhausted) now include `soloRemaining` and `lastServedSource`, consistent with B3.1 and the declared script output signature.
- **Fix #6**: `POST /sessions/{sid}/cards` response: added `allExhausted` to the JSON example. Clarified that `allExhausted:true` is forwarded to the client in the HTTP response and is the authoritative signal for the triggering participant to navigate to the end screen, complementing the `session_ended` WS broadcast sent to all other participants.

## Changelog v23 → v24

- **Fix #1**: `leave.lua` output signature: removed `matches` field. `EVALUATE_MATCH` is called for its Redis side-effects only (writing to match structures). The results are not returned to the application layer since `match_found`/`supermatch_found` events were dropped in v23. Added clarifying note in B1.5.
- **Fix #2**: `leave.lua` step 9: added explicit `sessionEnded = true` / `endedReason = "deck_exhausted"` assignments before step 10 reads them. Previously the meta write happened but the return values were never set, causing the app layer to never broadcast `session_ended` for this case.
- **Fix #3**: Added JSON response shape for `GET /sessions/{sid}/state` (was missing entirely).
- **Fix #4**: Added `DEL s:{sid}:config` to the `configure.lua` step 4 defensive reset list. Without it, an idempotent re-call with different config parameters could leave stale fields from the prior run.
- **Fix #5**: Specified that the SMEMBERS voter-breakdown calls in `GET /results` steps 3 and 4 must be issued as pipelined batches, consistent with the rest of the performance model.
- **Fix #6**: Removed the veto filter from the `liked_not_matched` derivation. A movie appears in `liked` if it is in `liked:any` and not in `matches:all`, regardless of PASS votes. This correctly surfaces "almost agreed" movies (e.g. 3 LIKE + 1 SUPER_LIKE + 1 PASS in a 5-person room). PASS voters are not shown in the `votes` field. Sorting by positive vote count descending naturally pushes weakly-liked movies to the bottom. Updated derivation logic and prose notes accordingly.
- **Fix #7**: `serve_cards.lua` B3.1 early-return shape fully specified: returns all output fields, not just `cards` and `exhausted`.
- **Fix #8**: Added annotation to `heartbeat.lua` script signature clarifying that the input parameters are values sourced from env vars, not Lua variable names that need to match the env var casing.
- **Fix #9**: Added note explaining why TTL values are stored in `s:{sid}:meta` (observability/debuggability). Scripts always receive them as inputs passed by the application layer from env vars, not by reading them from meta.
- **Fix #10/11**: `POOL_TOO_SMALL` now returns `400` (bad input — filter produced too few results) instead of `409` (which implies a state conflict). Updated both the configure behavior step 4 and the error mapping.

**Open questions (not resolved in v24)**:
- **OQ-1**: `mood` and `energy` → SQL filter mapping is not yet defined. Both fields are accepted and stored in `s:{sid}:config` but have no effect on the pool-building query in v0.
- **OQ-2**: `indie` mainstream filter (`vote_count < 500`) requires a `vote_count < :max_vote_count` clause not present in the current pool-building query template. Deferred to the next spec revision.

---
