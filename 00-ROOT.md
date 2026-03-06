# 00-ROOT — Documentation constitution v36

This repository is designed so an AI (or human) can implement and evolve the project **without drift** by enforcing strict ownership boundaries and mandatory cascading updates.

## Canonical documents (core)

1. `SPEC.md` — External contract (HTTP, WS, states, errors).  
2. `UI.md` — Client UX contract (screens, reconnection, usage of EP/EV/ERR).  
3. `REDIS_SCHEMA.md` — Storage truth (Redis keyspace, types, TTL policy, invariants).  
4. `SCRIPTS.md` — Atomic behaviors (Lua scripts: signatures + correctness + one-trip model).  
5. `ARCHITECTURE.md` — Non-normative implementation notes (DB, stack, deployment).  
6. `KG.yaml` — Dependency index (nodes + edges only; not a spec).  
7. `CHANGELOG.md` — Version history.

## Ownership rules (what each doc DOES / DOES NOT)

### SPEC.md
DO: client-visible behavior, protocols, states, errors.  
DO NOT: Redis keys, Lua internals, deployment details.

### UI.md
DO: screens/routes, reconnection rules, how UI uses EP/EV/ERR, UX error handling.  
DO NOT: endpoint schemas, Redis keys, Lua internals.

### REDIS_SCHEMA.md
DO: keyspace, types, TTL policy, invariants.  
DO NOT: API/WS contract, UI flows, algorithmic steps.

### SCRIPTS.md
DO: script signatures and atomic behaviors; one-trip assumptions.  
DO NOT: UI flows; Redis schema definitions; deployment.

### ARCHITECTURE.md
DO: implementation guidance (DB, stack, ops).  
DO NOT: define contract behavior (never overrides SPEC/UI).

### KG.yaml
DO: only nodes + edges (IDs + relationships).  
DO NOT: schemas, algorithms, normative rules, prose that could contradict other docs.

## KG.yaml vocabulary (authoritative)

`KG.yaml` is a **non-normative dependency index**. It contains **only** nodes and edges (IDs + relationships). It must never restate schemas or behavior described in other docs.

### Node kinds

- `endpoint` — HTTP endpoint (`EP-###`) defined in `SPEC.md`
- `event` — WebSocket event (`EV-###`) defined in `SPEC.md`
- `error` — Contract error code (`ERR-###`) defined in `SPEC.md`
- `script` — Redis Lua script (`S-###`) defined in `SCRIPTS.md`
- `handler` — Server handler (`H-###`) defined in `ARCHITECTURE.md` (implementation) and referenced by endpoints/events in `SPEC.md`
- `key` — Redis key family (`K-###`) defined in `REDIS_SCHEMA.md`
- `invariant` — Storage invariant (`INV-###`) defined in `REDIS_SCHEMA.md`

### Edge relationships (`rel`)

- `implemented_by`: `EP-### → S-###|H-###` — the primary implementation unit for that endpoint.
- `emits`: `S-###|H-### → EV-###` — the unit can broadcast the event.
- `enforces`: `S-###|H-### → INV-###` — the unit actively maintains the invariant.
- `touches`: `S-###|H-### → K-###` — the unit **reads** (but does not mutate) the key family.
- `writes`: `S-###|H-### → K-###` — the unit **mutates** the key family (writes, deletes, or expires keys). Details live in `SCRIPTS.md`.

## ID taxonomy (stable; never renumber)

IDs exist to make cascading updates mechanical.

- `EP-###` HTTP endpoints
- `EV-###` WS events
- `ERR-###` Error codes
- `S-###` Lua scripts
- `K-###` Redis key families
- `INV-###` Invariants
- `H-###` Application handlers (non-Lua) when needed

Rules:
- IDs are stable, never reused, never renumbered.
- Deleting an entity creates a DEPRECATED stub; do not close the gap.

## AI working procedure (mandatory)

### Read order
1. `00-ROOT.md`
2. `KG.yaml`
3. Target docs based on routing rules

### Routing rules (where to add/change information)
- Change HTTP/WS payloads, status codes, states, errors → `SPEC.md`
- Change screens, reconnection, client error handling → `UI.md`
- Add/modify Redis keys, TTL policy, invariants → `REDIS_SCHEMA.md`
- Add/modify Lua script signatures/atomic behaviors → `SCRIPTS.md`
- Add perf/ops/deployment guidance (non-normative) → `ARCHITECTURE.md`
- Update dependency relationships → `KG.yaml`

### Cascading change checklist (must execute)
When changing:
- Endpoint (EP-*): verify errors (ERR-*), WS events (EV-*), implementation mapping in `KG.yaml`.
- WS event (EV-*): define it in `SPEC.md`, ensure a producer exists, update `KG.yaml`, update UI usage if relevant.
- Script (S-*): update `SCRIPTS.md`, update touched keys (K-*) and enforced invariants (INV-*), update `KG.yaml`.
- Key/TTL (K-*): update `REDIS_SCHEMA.md`, update all scripts that touch it (including cleanup lists), update `KG.yaml`.
- Invariant (INV-*): define in `REDIS_SCHEMA.md`, list enforcement scripts, update `KG.yaml`.

### Output expectation for any change
Any AI/human change must state:
- which IDs changed (EP/EV/ERR/S/K/INV)
- which files were edited
- confirmation that cascading checklist was applied
