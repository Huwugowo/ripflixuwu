# Architecture and implementation notes v36

**This document is non-normative implementation guidance.** It exists to help build the contract efficiently.

**This document does:**
- describe the movie database (SQLite) and pool-building implementation options
- describe tech stack choices and deployment setup
- describe operational concerns (startup/shutdown, services)

**This document does NOT:**
- define client-visible behavior (see `SPEC.md`)
- define Redis keyspace and TTL truth (see `REDIS_SCHEMA.md`)
- define atomic script behaviors (see `SCRIPTS.md`)

---


## Server handlers (H-IDs)

The backend includes a small set of non-Lua server handlers (HTTP endpoints, WS connect, and keyspace notification processing). These are indexed in `KG.yaml` as `H-###`.

| H ID | Handler | Responsibility |
|---|---|---|
| H-001 | create_session handler | Implements `EP-001` (create `s:{sid}:meta` with TTL and initial state). |
| H-002 | state handler | Implements `EP-007` (reads `meta` or `tomb` and returns state). |
| H-003 | results handler | Implements `EP-008` (reads results when ended; supports tombstone-only). |
| H-004 | health handler | Implements `EP-010`. |
| H-005 | ws_connect handler | Implements WS connect: validates via `heartbeat.lua`, joins room, emits `EV-001` snapshot when `SETUP`, or `EV-009` when ended. |
| H-006 | DEPRECATED | — |
| H-007 | keyspace_expiry notifier | Subscribes to Redis keyspace `expired` events (B2.2): emits `EV-007` on presence expiry and `EV-009` on session meta expiry; writes tombstone and best-effort deletes `s:{sid}:*`. |

---

## Movie database (SQLite)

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
CREATE INDEX idx_runtime              ON movies(runtime);
CREATE INDEX idx_vote_count           ON movies(vote_count);
CREATE INDEX idx_popularity           ON movies(popularity);
CREATE INDEX idx_original_language    ON movies(original_language);
CREATE INDEX idx_release_year         ON movies(release_year);
CREATE INDEX idx_movie_genres_genre_id ON movie_genres(genre_id);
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

At `/configure` time, the application queries the database with the host's filter parameters to retrieve the pool of movie IDs.

**Bindings derived from config (normative behavior lives in `SPEC.md / P6`)**:
- `:runtime_min`, `:runtime_max` from the request.
- `:min_vote_count` from `mainstream_level`:
  - `"mainstream"` → `1000`
  - `"mixed"` → `100`
  - `"indie"` → `0`
- `:max_vote_count` from `mainstream_level`:
  - `"indie"` → `500` (apply `vote_count < :max_vote_count`)
  - otherwise → NULL (omit clause)
- `:no_go_genre_ids` = `no_go_genres_effective` (user no-go plus `mood` auto no-go).
- `:include_genre_ids` = `include_genres` (union of mood/energy include sets).

**Strict include query (first pass)**

```sql
SELECT id FROM movies
WHERE (:runtime_min IS NULL OR runtime >= :runtime_min)
  AND (:runtime_max IS NULL OR runtime <= :runtime_max)
  AND vote_count >= :min_vote_count
  AND (:max_vote_count IS NULL OR vote_count < :max_vote_count)
  /* no-go genres */
  AND id NOT IN (
    SELECT movie_id FROM movie_genres WHERE genre_id IN (:no_go_genre_ids)
  )
  /* include genres (only when :include_genre_ids not empty) */
  AND EXISTS (
    SELECT 1 FROM movie_genres mg
    WHERE mg.movie_id = movies.id
      AND mg.genre_id IN (:include_genre_ids)
  )
LIMIT :pool_size_limit_plus_one;
```

Notes:
- `pool_size_limit_plus_one = POOL_SIZE_LIMIT + 1`. If the query returns more than `POOL_SIZE_LIMIT` rows, reject with `ERR-007 POOL_SIZE_LIMIT` (do not truncate).
- When `no_go_genres_effective` is empty, omit the `id NOT IN (...)` clause entirely.
- When `include_genres` is empty, omit the `EXISTS (...)` clause entirely.
- **SQLite `IN` clause with arrays**: SQLite does not support array bind parameters. For each `IN (...)` clause, dynamically construct one `?` placeholder per genre ID and pass the IDs as individual positional arguments. Example: `genre_id IN (?, ?, ?)` with `[27, 10749, 53]`. Guard against empty arrays by omitting the clause entirely (already noted above). `bun:sqlite` follows the same rules.

**Strict include fallback (second pass)**

If the strict include query returns fewer than `POOL_STRICT_MIN_RESULTS`, execute the same query **once more** with the include `EXISTS (...)` clause removed (still applying `no_go_genres_effective`, runtime, and mainstream filters).

The result is a flat list of integer IDs passed directly to `configure.lua`. No SQL-level ordering is applied — `configure.lua` performs the sole Fisher–Yates shuffle.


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

### Standard movie object (for `/cards`)

Every card served by `POST /sessions/{sid}/cards` includes the full standard movie object:

```json
{
  "id": 123,
  "title": "Inception",
  "overview": "A thief who steals corporate secrets...",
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

### Result movie object (for `/results`)

The results screen uses a distinct, smaller shape. Both `matches` and `liked` items share this base:

```json
{
  "id": 123,
  "title": "Inception",
  "posterPath": "/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg",
  "runtime": 148,
  "genres": ["Action", "Science Fiction"],
  "imdbRating": 8.8,
  "votes": {
    "Alice": "LIKE",
    "Bob": "SUPER_LIKE"
  }
}
```

`votes` maps displayName → voteValue for participants who voted **positively** (LIKE or SUPER_LIKE) on that movie. PASS votes are not included. Names are sourced from `s:{sid}:participants:names` — durable even for participants who left.

`displayName` is unique within a session (enforced by `join.lua`), so this mapping is unambiguous.

`matches` items add one field:
```json
{ "isSupermatch": false }
```

`voteAverage` is used internally as a sort tiebreaker for `liked` items (see `GET /results` step 4) but is not included in the response.

**Important — liked list includes PASSed movies**: the `liked` list is not filtered by PASS votes. A movie where some participants liked it and others passed still appears, because the intent is to surface "movies people almost agreed on." Only positive voters appear in the `votes` field; PASS is invisible in the UI. Sorting by positive vote count descending naturally pushes weakly-liked movies to the bottom.

---

---

## Tech stack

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

---

## Deployment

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