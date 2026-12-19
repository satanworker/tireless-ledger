# Changelog

## Unreleased

### pi-memoryd links with lld (2026-12-20)

- The Nix build of pi-memoryd links with lld instead of GNU ld. GNU ld needed more than
  2 GB to link the Lance library and pushed a 7.5 GB host into swap until it froze; lld
  links it in about 10 s at about 1.2 GB.

### Read-only stores (2026-12-19)

- A stores line can end in `ro` (Home Manager: `programs.tireless.readOnly`). The CLI
  only searches such a store: `sync`/`watch` and `Client.Ingest` refuse to write to it.
  Our machines mark the Valantis store read-only, since its server accepts ingest
  from any tailnet device.

### Filtered recall and read-only local ingest (2026-11-20)

- Hybrid queries run the vector and the text search separately and fuse them in Go
  (RRF on row id, k=60) instead of Lance's native RRF, which failed with 502
  `expected column _distance not found in rank` when a filter left the vector side
  empty (`-project grokbot-legal tax` on home-satan).
- A filtered IVF-PQ search that returns fewer than K rows is retried as a flat scan:
  the index search dropped filtered rows far from the query (196 grokbot-legal chunks,
  0 returned).
- `POST /v1/memory/ingest` answers 403 to callers on the server's own host (loopback
  or any of its addresses), so agents running there can read but not write. Ingest
  from other tailnet devices is unchanged.

### X DMs as a chat source (2026-11-16)

- Chat platforms are one source class (`isChatSource`: `telegram`, `x`); the parser,
  lead-in, header and per-moment hit grouping key on source + container. `x` objects
  live at `<host>/x/<conversation_id>/<yyyy-mm>.jsonl`; extra line fields go to attrs.
  Telegram records are byte-identical (VAL-2548).
- `tireless-upload --chat <source>=<dir>` (repeatable), with `--telegram` and the new
  `--x` / `TIRELESS_X_DIR` as aliases; a chat walk skips a top-level folder named after
  another chat source (VAL-2549).
- `/v1/raw/status` gains a per-source `sources` map. Skill lists `x` and `docs`.

### omp voice turns (2026-11-15)

- omp `/live` turns (`custom_message` / `live-delegation`) are indexed as user
  messages with `author_name` `user (voice)`, by the server parser and by
  `tireless sync`. Before, a session driven by voice only had the agent's replies
  indexed, and those replies had no `Re:` prompt.
- Parser version `contextual-v2`: a store re-parses every object; only messages
  whose embedded text changes (new voice turns and the replies after them) are
  re-embedded.

### Contextual recall (2026-10-30)

- Every record is embedded as a header + body unit (`context.go`): chat or session
  title, project, author; Telegram messages with up to two earlier lines and the
  replied-to line instead of 1,200-character windows; agent answers with the prompt
  they answer. Long messages repeat the header on every chunk.
- Claude Code Bash calls with a description are indexed as `kind=tool`; bb CRM summarizer sessions
  are skipped. `POST /v1/memory/ingest` embeds records sent without a vector, so
  the CRM pushes company notes and summaries as plain text (`source=crm`).
- The server embeds queries (`"embed": true`, advertised by `/-/ready`) and
  replaces wrong-size client vectors; the CLI uses it when offered. The model is
  configuration: `PI_MEMORYD_QUERY_PREFIX`, `_DOC_PREFIX`, `_CHUNK_TOKENS`.
- Results drop chunks whose body repeats a better hit and keep one Telegram hit
  per chat per 10 minutes.
- Parser version `contextual-v1`: a store re-derives every object.
- The flake builds `pi-memoryd` (CGO, patched lancedb-go and the published
  `liblancedb_go.a`), so Nix hosts no longer need the Docker release binary.

### Multi-store recall CLI and shared skill (2026-10-29)

- `tireless` reads named stores from `~/.config/tireless/stores` (`tireless init
  personal=HOST valantis=HOST`; server `:8090`, embedder `:8091`). `query`,
  `container` and `sessions` ask every store in parallel (or `-store NAME`),
  label each item with its store and alternate query hits by rank. A failing
  store is reported on stderr; the rest still answer. `sync`/`watch` need
  `-store` when several are configured. No stores file = previous behaviour.
- Output is the compact agent digest (what the omp extension and grok-box jq
  used to render); `-json` keeps raw JSON. Query words no longer need quoting.
- The agent skill lives in `cmd/tireless/skill/SKILL.md`, is embedded in the
  binary (`tireless init` installs it into `~/.agents/skills` and
  `~/.claude/skills`) and is exported with the CLI by the flake's
  `homeManagerModules.default` (`programs.tireless.{enable,stores,package}`).
- `make release-cli` builds `tireless-{darwin,linux}-{arm64,amd64}` for
  machines without Nix.

### Time-ranged session listing (2026-10-27)

- `GET /v1/memory/sessions?since=&until=&host=&source=&project=` lists every
  container with messages in the window (counts, first/last timestamp, first user
  prompt), for daily digests. CLI: `tireless sessions -since 24h` (also unix
  seconds or RFC3339; `-until`, `-host`, `-source`, `-project`). Read-only; the
  server needs a new `pi-memoryd` release.

### Telegram exporter package (2026-10-26)

- `flake.nix` exports `tireless-telegram`: `cmd/tireless-telegram` with
  Python + Telethon, so hosts run the exporter from the flake input instead of
  a host-side `telethon-python` wrapper. home-satan runs it on a timer.
- Lance container walk: a timestamp-only cursor (`after_ts` without `after_id`)
  is inclusive, like the raw walk, so walking from a hit's ts starts at the hit.

### Fix: v4 migration duplicated messages (2026-10-26)

- `--migrate-from` kept v4 paths `<session>/message/<turn>` as ids, but the raw
  parser emits `<session>/<turn>`, so the post-cutover re-scan re-embedded
  those messages under a second id. They now map to `<session>/<turn>`; where v4
  held both forms of one turn (59,604 pairs), the `/message/` row wins and the
  plain twin is skipped. The collision check counts rows net of skipped twins.
  Production moved to `session-recall-lance-generic-v2`; `generic-v1` is the
  duplicated store.

### One source for the CLI and uploader (2026-10-26)

- The `tireless` CLI moved here as `cmd/tireless` (was copied in
  `home-satan/packages/tireless` and `satanworker/pkgs/tireless`). `flake.nix`
  exports `tireless` and `tireless-upload` for Linux and macOS; host repos use
  the `tireless-ledger` flake input. Removed the legacy `mac/` Python client.

### Generic record schema and Telegram (2026-10-26)

- One schema for every source, so personal and Valantis deployments run the
  same code: `source, host, container_id, container_kind, container_title,
  project, author_id, author_name, kind, reply_to, timestamp, text, attrs,
  content_hash`; chunks add `message_id, chunk_index, chunk_count, vector`.
  Dropped: `scope`, `file_path`, `file_hash`, `parent_id`, `role`, `harness`,
  `session_id`, `project_name`, `record_kind`, `forward_content`. Titles, todos
  and tasks keep their `kind` in Lance instead of being stored as `message`.
- IDs are readable and host-owned: `<host>/<source>/<container>/<native id>`,
  chunks `<message id>#<i>` (were sha256 hashes).
- HTTP API (clean cutover): `text` replaces `forward_content`; query filters
  `source, host, container_id, container_kind, project, author_id, kind`;
  `GET /v1/memory/container?container_id=` replaces `/v1/memory/session`.
  Clients updated: `tireless` CLI (`query -container/-source/-kind`, `container`
  subcommand), omp `tireless_recall`/`tireless_session`, `mac/` scripts.
- Telegram: `cmd/tireless-telegram` (Telethon) exports every chat or an
  allowlist to `<dir>/<chat_id>/<yyyy-mm>.jsonl`; `tireless-upload --telegram`
  (`TIRELESS_TELEGRAM_DIR`) uploads it as `<host>/telegram/...`. Consecutive
  DM/group messages within 10 minutes share one embedded window; channel posts
  stand alone; a new or edited message re-embeds only its window.
- `--migrate-from <v4 storage URL>` / `make migrate-generic` copies the v4
  tables with their vectors and seeds the dedup state, so the raw re-scan
  embeds nothing. Removed the legacy `turns` table mode, `--migrate-split`,
  `PI_MEMORYD_SPLIT_TABLES` and `PI_MEMORYD_DUAL_WRITE_SPLIT`. Compose default
  prefix is now `session-recall-lance-generic-v2`.

### Grok Bot harness (2026-10-12)

- `tireless-upload --grokbot <dir>` (`TIRELESS_GROKBOT_SESSIONS`) mirrors Grok
  Bot chat exports to `<host>/grokbot/<file>.jsonl`. It is empty by default, so
  existing uploaders skip it.
- `pi-memoryd` accepts the `grokbot` harness and parses it with the Pi/OMP
  session parser: the session ID is the agent ID, the project is the `cwd` slug,
  and millisecond timestamps become seconds. Rows keep `harness=grokbot`.

### Lance 13 and disk-cache first-touch promotion (2026-10-10)

- The Rust library moves to lancedb v0.40.0 (Lance 13, object_store 0.14;
  `lance-lib-0.40.0-r1`). lancedb 0.40.0 references `Error::Http` outside its
  `remote` feature, so the library is built with `aws,remote`. Everything Lance
  13 writes (compacted data, the IVF_PQ index, FTS appends) was read back by the
  Lance 10 binary at the same recall, so rollback to 0.2.2 stays possible.
- The disk cache widens a file's first footer read: index files up to
  `LANCE_DISK_CACHE_PROMOTE_BYTES` (default 64 MiB) are fetched whole, data
  files get their last 8 MiB, so the dependent reads that follow are local.
  Identical in-flight block fetches are shared. `LANCE_DISK_CACHE_WARM=0`
  disables the background table copy. Measured on the IVF_PQ layout with an
  empty cache: first query after a restart 2.4 s → 1.4 s (11 → 8 round trips);
  index-only re-warm after an optimize 1.4 → 1.06 s.
- Lance 13 on the same layout, no cache: startup 27 → 25 round trips, first
  hybrid query 291 → 261 requests; no change in bytes.

### Single-partition IVF_PQ, refine, two-step row fetch (2026-10-10)

- The vector index is one IVF_PQ partition (96 sub-vectors, 34 MB; was
  IVF_FLAT with 512 partitions, 509 MB) searched with refine factor 4. A
  cold search reads the whole index in a few requests instead of 128
  partitions two at a time. Recall@5 against brute force on production data:
  1.000 vector / 0.987 hybrid (was 0.973 / 0.977 at 128 probes).
- `--drop-vector-index` drops by column, so it removes the old
  `vector_ivf_flat` too. `--optimize` folds new rows into the PQ index (19 s
  for 15 fragments) instead of needing a drop and retrain each run.
- New tables set `lance-encoding:dict-divisor` on `parent_id`, `file_hash`,
  `file_path`, `session_id` and `structural-encoding=miniblock` on
  `forward_content`. Existing tables need a one-off metadata commit (see the
  cold-search task file); the next `--optimize` rewrites the data with it.
  This removes ~20 MB of page dictionaries from every cold query.
- Hybrid, vector and text searches rank reading only `parent_id`, keep the
  best row per parent up to the request limit, then read the output columns
  for those rows by `_rowid`. Falls back to one select if rows moved between
  the two reads.
- Measured fully cold through a logging proxy, hybrid, 10 queries: 48.6 MB,
  407 requests, 28 sequential waves, 3.5 s (was 218.7 MB, 779, 83, 11.2 s).
  With the disk cache: first query after a restart 2.4 s, all local after
  about 5 s (was 2.1 s / 10 s). `PI_MEMORYD_VECTOR_NPROBES` defaults to 1.

### Block disk cache, table warm-up, 512 IVF partitions (2026-10-06)

- Every immutable read now goes through the disk cache. Before, only batched
  `get_ranges` reads with an exactly repeated range were cached; whole-file
  GETs and single-range GETs went straight to R2. A read-only logging proxy
  counted 45 R2 requests per repeated hybrid search and 140–200 per fresh one,
  in up to 8 sequential round trips (0.64 s of a 0.82 s search).
- The cache stores aligned 256 KiB blocks plus a small per-object metadata
  record, so any read inside an already-fetched region is served locally.
  Whole-object GETs up to 8 MiB are cached; conditional and versioned reads,
  manifests, and listings still go to R2.
- The first read of a table starts a background warm-up that copies its index
  files, then its data files while indexes plus data fit in half the cache
  cap; larger tables keep data on demand. Production's `chunks` table warms
  1.78 GB in about 11 s.
- Lance's in-memory index cache grows from 256 MiB to 1 GiB, so the 537 MiB
  vector index stays resident.
- The vector index uses 512 partitions (was 64); production searches 128.
  Against numpy brute force on a local copy (30 queries), 512/128 matched the
  previous 64/32 recall@5 (0.99) at about 60% of the vector time.
- Measured over R2 from an empty cache with the 512/128 index, after warm-up:
  0 R2 requests per search; fresh hybrid 0.06–0.09 s (was 0.63–0.67 s), fresh
  keyword 0.029 s (0.40–0.45 s), fresh vector 0.048 s, repeated hybrid
  0.055 s (0.27–0.30 s), 0.09 CPU-s per hybrid search (0.34–0.38).
- `--exact-vector-search` is ignored once a vector index exists: Lance still
  probes `PI_MEMORYD_VECTOR_NPROBES` partitions. With no index, searches are a
  real flat scan.

### IVF vector search at 32 probes (2026-10-05)

- At 325,975 chunks the exact flat scan reads and decodes all 501 MB of
  vectors per query (~0.45 CPU-s; the distance math itself is ~0.03 s), and
  hybrid queries pay it about twice.
- The 64-partition IVF-Flat index was recreated on production `chunks`
  (35 s, 537 MiB under `_indices`); it survives `--optimize`.
- Production config moves to `PI_MEMORYD_EXACT_VECTOR_SEARCH=false` and
  `PI_MEMORYD_VECTOR_NPROBES=32`. Measured on production after the switch
  (10 fresh + 10 repeated queries per mode, three rounds): hybrid fresh median
  0.84 s → 0.63–0.67 s, hybrid repeat 0.56 s → 0.27–0.30 s, vector repeat
  0.38 s → 0.17–0.22 s, hybrid CPU per query 0.85 s → 0.34–0.38 s. Recall@5
  against an exact scan before the switch (20 queries): 0.98 vector, 0.93
  hybrid. 16 probes dropped hybrid recall to 0.73.
- home-satan's optimize timer now drops the IVF index, compacts, and rebuilds
  it on every compaction run (drop 1 s, optimize 15 s, build 9 s on a local
  copy), so centroids track corpus growth with no manual step. A failed build
  leaves no index and queries fall back to an exact scan.
- `pi-memoryd` start now runs one warm-up hybrid query (`ExecStartPost`); the
  first cold query otherwise took 4.8–21.9 s loading the index from R2.

### Maintenance command output

- Send daemon diagnostics to stderr so `--fragment-counts` keeps stdout machine-readable.
- Keep the optimizer tolerant of startup logs from the currently pinned production binary while parsing its final JSON line.

### Prebuilt Lance library (2026-09-30)

- The patched `liblancedb_go.a` is built once (`make lance-lib`, ~100 min on
  home-satan) and downloaded by the Dockerfile `lance-lib` stage by URL and
  SHA-256. Normal builds only compile and link Go: `make release-linux`
  produced both Nix release binaries in 3m49s from an empty Go cache.
- The rebuilt `pi-memoryd` opened the production R2 tables read-only
  (`--fragment-counts`).

### Claude Code session ingestion (2026-09-30)

- `tireless-upload` now also mirrors `~/.claude/projects` (`--claude`,
  `TIRELESS_CLAUDE_SESSIONS`) to `<host>/claude/...` in the raw prefix.
- `pi-memoryd` parses the `claude` harness: user/assistant text messages,
  one title row per distinct `ai-title`/`custom-title`/`summary`, `TodoWrite`
  todo snapshots, and synchronous `Agent`/`Task` results. Subagent transcripts
  are indexed as separate `agent-<id>` sessions. Pi, Codex, and OMP output is
  unchanged, so the parser version was not bumped and nothing is reindexed.

### Persistent Lance range cache (2026-09-03)

- R2-backed Lance data, index, and deletion-object ranges now use a bounded,
  persistent read-through cache on the daemon data volume. Mutable manifests,
  listings, and writes continue to use R2 directly; object mutations invalidate
  cached ranges.
- Docker Compose enables a 2 GiB hard cap at `/data/lance-cache`. Set
  `PI_MEMORYD_LANCE_CACHE_BYTES=0` to disable it or set another byte limit.
- An unrestricted exact-vector benchmark (`limit=5`) populated 396 MiB across
  271 cache files. Ten subsequent calls measured 0.37s median, 0.39s mean, and
  0.51s p95, down from the earlier 2.82s median and 2.88s mean over R2.
- After a daemon restart, the cache reopened all 396 MiB without fetching new
  vector ranges. The first SSD scan took 2.83s; subsequent calls returned to
  0.28–0.46s as the kernel page cache warmed.

### Exact vector serving (2026-08-25)

- Vector and hybrid queries now default to Lance's exhaustive flat scan via
  `PI_MEMORYD_EXACT_VECTOR_SEARCH=true`. At roughly 116,000 searchable chunks,
  this was faster over R2 than probing every partition of IVF_FLAT and provides
  exact nearest-neighbor recall.
- Production's derived 170 MiB IVF index was dropped; source vectors, indexed
  text, canonical messages, and raw session files were not removed. The index
  remains recreatable with `--create-vector-index` if future corpus growth and
  measured recall justify approximate search.
- The first post-restart vector query fell from roughly 11 seconds to 2.04
  seconds. Idle production measured 1.11–1.48 seconds for vector and 1.15–1.55
  seconds for hybrid, with occasional 5–6 second R2 outliers still observed.

### Decisions (2026-08-18) — session recall

**Goal**
- Recall only. New pi session asks the server and pulls relevant context from all sessions (any harness, host, folder).
- Not building session resume/replay (`pi`/`codex` --resume from original jsonl). Deferred.

**Store**
- Machines are disposable. Recall source of truth is OpenData Vector on S3/B2, not the Mac.
- OpenData Vector is the engine: ANN (fuzzy) + BM25 on `Text` fields. Hybrid = two queries, client-side merge. Docs: https://www.opendata.dev/docs/vector
- Every Vector record still requires a dense vector (collection dims, default 384). No BM25-only insert.
- One OpenData Vector writer per S3 folder (VPS). Clients HTTP only. Two writers on the same folder is invalid.
- Same embed model and dims for ingest and query.

**Document shape**
- Not one Vector row per whole session file (files are 16–169 MB). Split into documents (turn or chunk).
- First ingest slice: user + assistant turns, with indexed `session_id` (plus host/harness) so dig-deeper is filter/get-by-id over HTTP.
- Summaries-only rejected (cannot dig into the thread).
- Tool results optional later. token_count / reasoning not in the first index.
- Unlimited recall is not one ANN query (ANN is top-k). Round 2+ walks neighbors in that session.

**Before v0 (context, not the target)**
- This repo is `pi-memoryd` (tireless-ledger): ingest/query HTTP funnel. Does not embed. Query is vector + scope + project_name only.
- Queue 10000 non-blocking (full drops). Flush 500 or 300s. Dedup file_path→file_hash local. ID max 64 bytes.
- B2 is not capped at 800 MB; that number was an index-size estimate for user+assistant+tools.

**Measured this Mac (2026-08-18)**
- pi `~/.pi/agent/sessions/`: ~709 jsonl, ~357 MB, ~5k user / 33k assistant / 37k toolResult
- Codex `~/.codex/sessions/`: ~895 jsonl, ~932 MB; one file 169 MB; function_call_output ~345 MB
- Combined JSONL ~1.3 GB, ~390k events. `logs_2.sqlite` ~495 MB is not the transcript.

### Implemented (2026-08-18) — tireless-mac v0

**Daemon (`main.go`)**
- `ingest` metadata now accepts optional `session_id`, `host`, `harness`, `role` — stored as indexed String fields.
- `forward_content` schema type changed from String to Text (BM25).
- Query accepts `query_vector` and/or `query_text`; optional filters `scope`, `project_name`, `session_id`, `host`, `harness`.
- Both vector and text present → two OpenData searches, RRF merge (k=60) in the daemon. Vector-only or BM25-only also work.
- Filters are optional (empty filter if none supplied).
- OpenData Vector stores one database in one folder in the B2 bucket (today that folder is `vector-index/`). That folder already has a schema: `forward_content` is a plain String. Word search (BM25) only works if that field is type Text. You cannot change a field's type in an existing folder. Point the daemon at a **new empty folder** (example: `session-recall/`) via `PI_MEMORYD_S3_PREFIX`, start Vector once, and ingest there. If `vector-index/` was never written to, you can keep using it — there is no old schema yet. Do not run two Vector writers against the same folder.

**Mac indexer (`mac/`)**
- `parse.py` extracts user+assistant turns from `~/.pi/agent/sessions` and `~/.codex/sessions`.
- Skips toolResult, Codex `event_msg` dupes, AGENTS.md dumps, thinking parts, short text.
- Model: BAAI/bge-small-en-v1.5 (384-d), query prefix on query only.
- `cli.py` commands: `parse`, `ingest`, `query`.

**Tests**
- `go test` (RRF + filter); `python3 mac/test_parse.py`.

**Still not done**: no embedder on server, no jsonl archive, no auth, no tool ingest, no resume.

**Deferred**
- jsonl archive next to the index (only needed for resume or reindex-from-source)
- indexer/embedder — v0 landed; polish later
- BM25 + hybrid + session_id query — v0 landed; polish later
- code_memory / codebase indexing
- auth on :8090 (none today; do not expose publicly)

### Implemented (2026-08-18) — local smoke

- `memory://` storage: daemon uses an in-RAM index (no B2, no OpenData binary). For Mac testing only.
- GET /v1/memory/session?session_id=… lists turns in that session (time order in RAM; BM25+filter against OpenData).
- mac/cli.py: ingest streams in batches of 100; `session` command added.
- `make recall-local` starts the RAM daemon on :8090. `make test` runs go tests + parse self-check.
