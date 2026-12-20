# Asuna Memory System — Changelog History

This document contains the full upgrade guide and changelog for all versions prior to the current release.

For the latest version, see [README.md](README.md).

---

### Upgrading from v3.1.1 to v3.1.2

v3.1.2 is a targeted patch hotfix for DashScope `qwen3.7-text-embedding-flash` dual-schema responses (`text_index` vs `index` + `"type":"text"`).

**Upgrade steps:** replace the binary; **no schema migration** (`user_version = 6` unchanged). If any turns were previously stored vectorless after `missing field 'text_index'` errors, run incremental `asuna-memory rebuild` (no `--full` needed). The multi-writer version lower bound remains **`>= v3.1.0`**.

**v3.1.2 Changelog:**
- **DashScope dual-index response parsing (`src/embedder/api.rs`)**: `DashScopeEmbedding` now accepts `text_index: Option<usize>` and `index: Option<usize>` (instead of requiring `text_index` only), resolves either field via `resolved_index`, accepts equal dual fields, rejects conflicting or missing indices, and preserves strict `0..N` permutation, duplicate, dimension, and L2 normalization checks. This avoids `#[serde(alias = "index")]` failing with `duplicate field` if both keys ever appear together.
- **Regression tests (`src/embedder/api_tests.rs`)**: added 7 unit and mock HTTP tests covering classic `text_index`, `qwen3.7-text-embedding-flash` `index` + `"type":"text"` (with Chinese chat text), mixed batches, agreeing dual fields, conflicting dual fields, and missing-both rejections.
- **Docs (`for_ai.md`)**: updated §3.2 with DashScope dual-index semantics and added §7 Troubleshooting rows `M` (`missing field 'text_index'`) and `N` (`doctor` `timeout: connect` IPv6/`socks*` diagnostics).

### Upgrading from v3.1.0 to v3.1.1

v3.1.1 is a patch release delivering full code-review remediation, concurrency/security hardening, Hermes plugin capture reliability, and remediation of all 38 open SonarCloud issues.

**Upgrade steps:** replace the binary; **no schema migration** (`user_version = 6` unchanged); no `rebuild --full` is required when upgrading from `v3.1.0`. The multi-writer version lower bound remains **`>= v3.1.0`**.

**v3.1.1 Changelog:**
- **L1 pipeline & bounded memory**: exclude self-superseding eviction tombstones from live pipeline dedup (`retain_live_stored`); delete orphan `entities` refs when purging flushed tombstones; fail closed on non-`NotFound` `MEMORY.md` read errors; enforce in-tx DB capacity check in `write` and full in-tx live-row replacement, C2 scan, dedup, capacity, and audit count in `update`; fix `reconcile` superseded predecessor tombstoning; canonicalize deepest existing ancestor in `write_state::registry_key`; enforce ownership check in `graph_integration::ensure_atom_entity_exists`; detect obfuscated `new instruction:` variants in `security.rs`.
- **Storage, FFI, rebuild & backfill**: reclaim `Box::from_raw` on FTS5 tokenizer registration failure (`fts5_ffi.rs`); prevent 0-byte orphan `.jsonl` files on serialization failure; harden `rebuild` `preserve_fresh_sessions` (concurrent delete non-resurrection, `(Some, Some)` stat check, `is_file && is_contained_in_dir`); Phase 2 vector backfill skips blank previews, aborts immediately on 401/403, adds a 3-failure circuit breaker, and skips empty transactions; clamp `sqlite-vec` KNN `top_k` to `4096`; tighten `db_migrations`/`db`/`db_vec` read snapshots and `user_version` monotonicity; fix `overwrite` `turn_count` to report actual inserted rows.
- **CLI, MCP, HTTP, config & embedder**: `doctor` fails closed on `PRAGMA integrity_check` failure (records diagnostic error and skips `--fix`/`--split-entries` writes); MCP `rebuild_index` joins its background thread cleanly on shutdown and caches tool names via `OnceLock`; MCP schemas enforce `minItems`/`maxItems` on `save_session.turns` (`1..=1000`) and `graph_assert.triples` (`1..=200`); HTTP middleware redacts non-JSON `5xx` body text; deterministic `(created_at DESC, id DESC)` secondary sort in `search`; warn when `config.json` sets `gateway.api_key` with `auth_enabled: false`; trim trailing `/` on DashScope full-path URLs; retry `BrokenPipe`/`Interrupted` in `http_client`.
- **Hermes plugin**: `_CAPTURE_TIMEOUT = 30s`, automatic UUID `batch_id` + up to 2 retries on HTTP `503`/timeout in both capture and `memory_save`, guarded `requests.Session` init and monotonic deadline in `_flush_captures`, blank `gateway_url` fallback in `ams.json`, non-`str` turn guard, and invalid `session_id` warning.
- **Code quality (SonarCloud)**: resolved all 38 open SonarQube issues across Rust, Python, Dockerfile, and shell entrypoint.

### Upgrading from v3.0.0 to v3.1.0

v3.1.0 is a concurrency + build-correctness release. It makes a profile safe for **multiple concurrent writer processes** (1 systemd gateway + N per-session MCP `serve` + CLI), fixes a **SIGILL on CPUs without AVX** introduced by the v3.0.0 release build environment, and tunes DashScope qwen3.7 embedding batching.

**Upgrade steps:** replace the binary; **no schema migration** (`user_version = 6` unchanged); run `asuna-memory rebuild --full` only when migrating pre-v3.0 vector indexes. All concurrent writers on a profile must be >= v3.1.0 and share `embedding.dimensions`; network filesystems remain forbidden (SQLite WAL). Note the Overwrite failure-contract change and the `/capture` BUSY→503 change below.

**v3.1.0 Changelog:**
- **Cross-process multi-writer (redline 8 rewritten from "one writer per profile" to "multi-writer supported")**: Overwrite (`save_session`/CLI import) now pre-writes JSONL outside the tx and renames inside it (staged-rename), so a prepare/rename failure rolls the DB back atomically; Append already wrote JSONL in-tx. `rebuild --full` gained **preserve-fresh**: sessions touched by concurrent writers inside the rebuild window are preserved by DB watermarks plus a parse-time file-watermark re-stat (closing the BEGIN-crosses-t0 race) and a file-existence recheck for window-created sessions, so no committed turn is dropped and graph provenance is not nulled. `.md` renders (MEMORY.md/USER.md) now re-render from the DB under a cross-process flock on a stable sibling `<name>.md.lck` (never the `.md` itself), with in-process `write_lock` first and two documented lock-ordering red lines (no flock under an open write tx; no `.md` lock under the gateway `Arc<Mutex<Db>>` except the flush read edge). Evicted atoms leave a self-superseding tombstone (purged only once the evicted content is off disk) so `doctor --fix` cannot revive them into permanent capacity immunity. Startup vec backfill takes a non-blocking `backfill.lock` cost guard (skip when contended, unguarded on exotic FS) with a progress-based drain loop shared by gateway and MCP. `/capture` retries SQLITE_BUSY/LOCKED up to 2 times then maps to **503** (retryable). GAP-4 pre-U5 legacy double-migration is rechecked in-tx; the narrow GAP-G seq races remain documented and accepted.
- **SIGILL / no-AVX build baseline fix**: the v3.0.0 linux-x64 release was built after `ubuntu-latest` rolled to Ubuntu 26.04, whose amd64v3 package variant makes GCC default to `-march=x86-64-v3`; the bundled SQLite/sqlite-vec C amalgamation inherited unguarded AVX2 and SIGILLed (exit 132) on no-AVX CPUs before `openat(memory.db)`. CI/release now pin `ubuntu-24.04` and set `CFLAGS_x86_64_unknown_linux_gnu="-march=x86-64"`, and add a **no-AVX regression gate** (qemu-user >= 9.0 in a pinned debian:trixie container, `-cpu qemu64`, CPUID self-check, rc=139 broken-emulator canary) plus a release `no-avx-gate` job that blocks publishing on failure.
- **Embedding batching & endpoints**: DashScope `qwen3.7-text-embedding` / `-flash` native-format requests clamp `batch_size` to 20 (text-embedding-v3/v4 stay 10); workspace domains `*.maas.aliyuncs.com` are auto-detected for native format; README/for_ai examples use `qwen3.7-text-embedding-flash` (1024-dim default).

### Upgrading from v2.7.3 to v3.0.0

v3.0.0 is a major architectural upgrade: it drops local ONNX Runtime inference (~308 MB model + dynamic library discovery), locks vector storage and search to **1024-dim online embedding APIs** with per-vector absmax INT8 quantization, removes dormant `Skill Memory`, hardens storage/security/concurrency across every layer, upgrades multi-word FTS5 & L1–L5 retrieval, batches post-session LLM calls, and modularizes the Rust codebase with typed gateway error handling.

**Upgrade steps:** replace the binary, remove any explicit non-1024 `embedding.dimensions` setting (or switch it to `1024`), ensure your 1024-dim API embedding config (`embedding.api_url` + `embedding.api_model` + `AMS_EMBEDDING_API_KEY`) is set if you want semantic/hybrid search, and run `asuna-memory rebuild --full` once to re-encode existing vectors under v3.0.0's absmax INT8 scale.
- **FTS5 tokenizer upgrade (`jieba-rs 0.11` & Schema `v5/v0 → v6`)**: on the first writable start (`gateway`, `serve`, `doctor`, or `search`), AMS atomically rebuilds both L0 `turns_fts` and L1 `bounded_memory_fts` alongside `PRAGMA user_version = 6` inside one `IMMEDIATE` transaction (covering both `v5` and legacy `v2.4–v2.7.3` `user_version == 0` databases with existing FTS tables). Because `asuna-memory sql` uses a strictly read-only connection and skips `init_schema`, run `asuna-memory doctor` once after upgrading before querying FTS5 via `sql`. Note that `rebuild --full` only rebuilds L0 `turns_fts` and vector tables — it never touches L1 `bounded_memory_fts`. Under `jieba-rs 0.11`, ASCII identifiers joined by `.` / `_` / `-` (e.g. `asuna-memory`, `v3.0.0`, `config.json`, `bounded_memory_fts`) remain intact as single tokens while pure Chinese segmentation is unchanged. Inline `JiebaTokenizer` attribution and MIT license live in [NOTICE.md](NOTICE.md) and [LICENSES/sqlite-simple-tokenizer-MIT](LICENSES/sqlite-simple-tokenizer-MIT).
- **MSRV bump (`1.88 → 1.89`) & SQLite engine upgrade (`rusqlite 0.43.0` / SQLite `3.54.1`)**: building from source now requires **Rust 1.89+** (`Cargo.toml` `rust-version = "1.89"` and Docker builder `rust:1.89-slim-bookworm`) because `rusqlite 0.43.0` requires `rustc 1.89.0`; the in-process FTS5 v2 FFI shim is now inlined and hardened directly in `src/index/fts5_ffi.rs` (replacing the unmaintained `rusqlite-ext` wrapper).

**⚠️ Breaking changes:**

1. **Local ONNX Runtime & `model-download` removed**: `ort`, `libloading`, `tokenizers`, `ndarray`, `model-download`, `ORT_DYLIB_PATH`, `ASUNA_DEV_ROOT`, `libonnxruntime.*`, `onnxruntime.dll`, and `~/.asuna/models/` support have been completely removed. When `embedding.api_url` / `embedding.api_model` are unconfigured, AMS runs cleanly in keyword-only mode.
2. **`embedding.dimensions` locked to `1024`**: explicit non-1024 configs (such as `768` from legacy ONNX installs) are rejected at startup with instructions to switch to `1024` and run `asuna-memory rebuild --full`. `model_path` stays ignored for backward compatibility.
3. **Absmax INT8 vector quantization**: `quantize_to_int8` now scales each vector by `127.0 / max_abs` instead of fixed `clamp(-1.0, 1.0) * 127.0`, recovering full 8-bit dynamic range under cosine distance. Run `asuna-memory rebuild --full` after upgrading if migrating an existing `memory.db`.
4. **Dormant `Skill Memory` removed**: deleted `src/memory/skill.rs` and its exports.
5. **REST `/graph/*` and multi-hop `/search` enforce `graph.enabled`**: when `graph.enabled = false`, these REST endpoints now return `403 Forbidden` (matching MCP `graph_*` tools). `/recall/*node_id` supports wildcard unencoded `/` paths, and `POST /graph/assert` accepts both numeric and string `confidence`.
6. **Release archives & Windows filename**: release archives now ship the binary plus `NOTICE.md` and `LICENSES/` verified with `SHA256SUMS.txt` (no ONNX libraries bundled), and the Windows archive is named `asuna-memory-windows-x64.zip`.
7. **Gateway auth reminder (from v2.7.0, for v2.6.x upgraders)**: non-empty `AMS_GATEWAY_API_KEY` implies `auth_enabled = true`; set `AMS_GATEWAY_AUTH_ENABLED=false` explicitly to keep auth disabled on loopback.
8. **Stricter validation & error contracts (v4 review hardening)**: inputs that were previously silently clamped, coerced, or accepted now fail explicitly:
   - REST `/graph/neighbors`: `limit` outside `1..=200` → `400` (was silently clamped); empty/whitespace-only `entity` → `400` (was `200` with empty results).
   - REST `/search`: invalid `role` → `400` (was `200` empty); whitespace-only `entity` with a valid `query` falls back to text search (was `400`); when both `entity` and `query` are non-empty, multi-hop takes priority and the ignored `query` is logged as a warning.
   - REST `/recall`: `top_k=0` → strictly empty response including L3–L5 (previously only skipped embedding); `max_tokens` capped at `1_000_000`.
   - REST `/offload` & `/session/end`: malformed JSON shape → `400` (was axum `422`); `Content-Type` must be `application/json` exactly (`+json` suffixes rejected, matching `/capture`).
   - CORS: with auth enabled and empty `gateway.cors_origins`, the default narrows to localhost origins (was `Any`); loopback detection covers the whole `127.0.0.0/8` range and every `::1` spelling.
   - MCP: unknown tool names → protocol-level `-32602` (was `content` + `isError`).
   - CLI: `search --mode` with an unknown value → error (was silent `hybrid` fallback; `vector`/`fts` aliases kept); `import` rejects cross-profile files and bad turn timestamps (was silently accepted).
   - `validate_session_id` rejects `':'` (was allowed).
9. **Additional contract & validation hardening (M9 53-finding review)**:
   - `embedding.batch_size` capped at `1..=1024` (was `>= 1`; DashScope still clamps to `10`).
   - CORS explicitly allows `Authorization`, `Content-Type`, and `X-API-Key` across all configurations (fixes browser preflight rejections on authenticated requests).
   - REST `relation_filter` (`/search` multi-hop) and `rel_type` (`/graph/neighbors` and MCP `graph_neighbors`) capped at `1000` chars (`400` / error on exceed); multi-hop `/search` honors explicit `top_k`; `/recall` short-circuits `max_tokens=0`; `/session/end` returns `503` during graceful shutdown; `/persona` skips comment-header-only `USER.md`.
   - MCP rejects invalid UTF-8 frames with `-32700`, float `id` with `-32600`, blank `graph_path` `src`/`dst`, and non-null `id` on `notifications/initialized` with `-32601` (remains silent when `id` is absent/`null`).
   - CLI `list-profiles` has zero write/DB-creation side effects; `import` rejects empty turns and logs L0 `audit_log` flags for unsafe turns; `search` rejects empty/blank queries; `sql` uses a quote/backtick/bracket/comment-aware single-statement lexer, rejects non-keyword-prefixed queries (e.g. `'select' 1`), and permits read-only `PRAGMA integrity_check`/`quick_check`/`data_version`; `doctor` exits non-zero on diagnostic errors.
   - `validate_session_id` rejects whitespace-only strings.

**v3.0.0 Changelog:**

- **M1 — Online 1024-dim embedding unification**: removed `ort`/`libloading`/`tokenizers`/`ndarray`; introduced lock-free `LazyEmbedder` (`EMBEDDING_DIMENSIONS = 1024`), hardened API embedding client (timeouts, redirect disable, 32 MiB response limit, DashScope `compatible-mode` detection fix, permutation-safe batch order verification, `Config::validate()`).
- **M2 — Security & input hardening**: hardened `validate_profile_id` (charset + Windows reserved device name checks) and `validate_session_id` (length/control/path/colon gates) separately; canonical containment for JSONL cleanup and `/offload` (TOCTOU eliminated, typed errors); BiDi/Unicode-tag stripping and full-width normalization in `security.rs` with credential redaction; **write-side `scan_content` expanded to L2 scenarios, L3 `persona.md`, L4/L5 consolidation docs, and `reconcile_fix`** alongside L1/graph/offload and L0 audit flagging; XML untrusted-data delimiters on LLM prompts + recall escaping in Hermes plugin; read-only `cmd_sql` via SQLite Authorizer + `query_only=ON`; constant-time case-insensitive Bearer auth & strict localhost CORS.
- **M3 — Storage, graph & pipeline correctness**: `Db::immediate_tx()` RAII write transactions & poison-safe `rollback_if_in_tx()`; `user_version = 6` schema migration (raised within v3.0.0: 3 → 4 for the NULL-preview trigger guard, → 5 for `capture_dedup` idempotency, → 6 for atomic `v5/v0 → v6` `turns_fts` + `bounded_memory_fts` rebuild under `jieba-rs 0.11`) with narrow `turns_au`/`bounded_memory_au` triggers and missing indexes; `util::atomic_write` for JSONL & L1–L5 `.md`; `remap_session_turn_refs` on session overwrite; bounded BFS in `graph::query` + finite/MAX confidence & `MAX_VISITED_NODES=10_000` in `graph_integration`; deleted `src/memory/skill.rs`.
- **M4 — Async concurrency, contracts & DevOps**: migrated blocking gateway DB/FS handlers and chunked startup backfill onto `spawn_blocking` with `TimeoutLayer(60s)` + `with_graceful_shutdown` + `/session/end` single-session dedup & concurrency semaphore (`MAX_CONCURRENT_PIPELINES = 4`) + deferred `MEMORY.md` flush after DB unlock; MCP JSON-RPC 2.0 strict validation (`-32700`/`-32600`/`-32602`, `ping`, notification silence); Hermes Python plugin single FIFO queue (bounded 128) with isolated `requests.Session`; Cargo MSRV/Docker cache optimization, hash-locked wheels-only CI Python deps (`S8544`), binary-only release archives with `SHA256SUMS.txt`. The hash-pinned Python `requests` was bumped to 2.32.4 to fix CVE-2024-47081 (.netrc credential leak via URL userinfo).
- **M5 — Retrieval quality & batched LLM throughput**: safe multi-word FTS5 (`build_safe_fts_query` with OR fallback and 32-term cap); L1 hybrid `bounded_memory_fts` + `vec_bounded_memory` RRF recall; L0 `turns_fts` retrieval with punctuation `LIKE` fallback; L3 multi-row DB concatenation + 1200-char/40% budget protection; L2 time-window filtering; Phase 1 lock-free JSONL full turns (4000-char cap); batched admission (`score_batch`), L4 (`generate_all` 3→1), and L5 (`predict_all` 2→1) JSON calls with single-item parse fallbacks; Phase 3 L2 embedding reuse.
- **M6 — Modularization & v3.0.0 release**: split 6 oversized files (`config/`, `memory/l1/`, `service/pipeline/`, `growth/bounded_memory/`, `mcp/tools/`, `transport/http/`) into clean submodules with typed `ApiError: IntoResponse`; consolidated shared `util::recover_poison`, `util::dirs_home`, `util::VALID_ROLES`, and `SearchMode::from_str`; removed blanket `#[allow(dead_code)]`/`#[allow(unused_imports)]` in `memory/mod.rs`; synced `3.0.0` across Cargo & Hermes manifests and updated `tests/doc_truth.rs`.
- **M7 — Review-driven hardening (v4 code review)**: closed all 21 Warning + ~160 Minor findings of the v4 code review (independent adversarial re-review 21/21), then implemented the remaining items (A1–A5, B9, C12/C13) and spec-verified B6 / documented the C10 trade-off. Data integrity: `rebuild --full` now re-encodes atom vectors under absmax INT8 (fulfilling the upgrade guide); torn JSONL appends roll back via `set_len` (Windows: reopened write handle); CRLF normalized at every content entry point, symmetric `reconcile_fix`, separator-guard internal normalization, and historical bad-line detection — `doctor --fix` converges without creating duplicates; `/capture` accepts an optional `batch_id` idempotency key — a same-`(session_id, batch_id)` retry returns the first stored `turns_saved` without re-appending (backward-compatible when absent), closing W4.3 timeout-retry duplicate turns. Correctness: `max_tokens` capped at `1_000_000` + `saturating_mul` overflow guard; admission degrades to `utility=0.5` when the LLM is unreachable (memories preserved instead of dropping the whole session's L1); admission `score_batch` now anchors scores by `id` and bails on permutation/duplicate/out-of-range ids, with a legacy flat-array fallback (A5); `/recall` L0 turns degrade to warn + empty on query failure so one layer never fails the whole recall (A4, same posture as L1–L5); LLM retries honor `Retry-After` (delta-seconds, 30s cap, aligned with the embedder) (B9); all-zero/non-finite vectors guarded on both batch write paths; FTS backfill delete-all-then-insert inside the transaction (idempotent); rebuild turn-timestamp fallbacks now warn + `stats.errors`; Phase 1 file parsing moved outside the write transaction (lock span O(write)); incremental detection & doctor use the lightweight streaming `read_session_summary`. Performance: `/recall` & `/search` now take `Bytes` and serde-parse inside the blocking pool like `/capture`/`/offload`/`/session/end` — the W5.1 worker-monopolization trade-off is eliminated (A3); `/recall` preloads L4/L5/persona docs through a per-memory-dir in-process cache keyed on a per-file `(mtime, len)` signature, invalidated by any file change or the 7-day freshness gate (C13); session-overwrite `remap_session_turn_refs` pre-filters hit rows with a `json_each` EXISTS pushdown while the authoritative rewrite stays in Rust (C12); `scan_content` keeps full security coverage over a fast pre-filter early-exit (security > performance, bounded by the gateway 10MB body limit) — an accepted, documented trade-off (C10). Security: `wrap_untrusted_data` escapes attribute-style closing tags (`</tag foo>`, `</tag/x>`, `</tag//>`), and non-ASCII name continuations (e.g. `</user_data中文>`) form a different tag name per the HTML5 tag-name state — spec-safe, not a gap (B6); `memory_*` tools validate `session_id`; persona file IO distinguishes `NotFound` (warn) from real errors; tower-layer `408`/`413` bodies rewritten into the JSON error contract. Contracts & observability: unknown MCP tool names return protocol-level `-32602`; multi-hop node-cap hits now return a `truncated` response flag (and log a warning) — W5.4 closed, no longer log-only; atom re-embedding gap validation; `audit_log` append-only with no automatic retention documented as an operational red line. Tests: 715 unit + 7 doc_truth Rust and 66 pytest at the time of M7 (superseded by M8 below).

- **M8 — Independent full re-review and remediation (44 findings)**: a fresh 10-cluster read of the whole v3.0.0 tree (no reliance on prior review reports) found 7 Critical / 25 Warning / 12 Minor issues, all now fixed with reproduction tests. **Silent data loss (Critical):** plain `rebuild` (not just `--full`) wiped the entire index and NULLed graph provenance when the conversations dir was missing/empty, and a single unreadable JSONL file destroyed that session's still-correct DB rows — Phase 1 now refuses to wipe when the DB is non-empty and the corpus is missing/empty, and when a damaged file's header is itself unreadable (session identity unknown); otherwise the wipe is **scoped** — a session whose file has a corrupt middle line keeps its DB rows, vectors and graph provenance untouched while every other session is re-indexed normally, and the preserved turns' FTS postings are re-inserted by explicit rowid after the `delete-all` (the remap needs no change because it joins old ids to the current turns by `(session_id, seq)` and preserved rows keep their ids). One damaged file can therefore no longer block indexing of every other session; a configured-but-unreachable embedding API dropped the whole session's L1 atoms instead of the documented vectorless persistence — failed atoms now persist with a zero vector and are re-embedded by startup backfill; `/capture` returned `200` and permanently consumed the `batch_id` when the JSONL truth-source append failed — the append now runs inside the same transaction, so failure rolls back turns + dedup claim and returns `500` (retry is safe); `memory_remove` on a supersede chain head resurrected the contradicted predecessor — the superseded chain is now cascade-deleted unless another live row still supersedes it; Append allocated `seq` from the DB only, so after `delete-turn` (which keeps the JSONL line) a new turn reused an existing seq and `rebuild`'s first-seen-wins dedup destroyed it — allocation now respects `max(DB, JSONL)`; the MCP background rebuild thread deleted rows committed after its out-of-transaction snapshot — write tools are now rejected while a rebuild is Running; a torn JSONL tail permanently corrupted the whole session file — appends now truncate back to the last complete line first (a complete-but-unterminated final line is preserved, not truncated), and `read_session` tolerates a torn **last** line so one SIGKILL fragment can no longer wedge every rebuild; a JSONL append that succeeded while the DB COMMIT failed left the batch in the truth source but not the DB, so a same-`batch_id` retry appended a second copy at a higher seq and `rebuild` (which dedups by seq only) indexed both — Append now detects a whole-batch replay (trailing N lines equal to the entire incoming batch, in order, by role/content/ts) **and only when the file is ahead of the DB** — that combination is the signature of a failed commit, whereas a user legitimately sending the same batch twice leaves both sides equal and must still append twice. On a detected replay it reuses the existing seq range and skips the append. The check is deliberately narrow so legitimate identical turns are still stored, and it compares file bytes only: SQLite does not guarantee the transaction was auto-rolled-back after a COMMIT-class error, so any compensation premised on the DB state would be unsound. **Correctness:** duplicate-session replacement rolled back when the newer file inserted 0 turns; `rebuild` exits non-zero when `stats.errors` is non-empty; rebuild no longer stamps `sessions.updated_at = now` (uses JSONL-derived `end_ts`, UPSERT preserves `created_at`), so the mandatory upgrade `rebuild --full` no longer triggers a spurious full L3/L4/L5 regeneration; empty/whitespace `data_dir` is rejected instead of silently relocating the data tree into the process CWD; a failed `.md` flush no longer discards the unflushed snapshot; `memory_provenance` excludes superseded and scenario rows like every other read surface; `memory_update` refreshes the derived entity mirror and drops `mentions` edges the new content no longer states; LLM JSON parsing falls through a non-matching first code fence to the balanced-span scan; L1 extraction salvages good atoms when one is malformed; L4/L5 partial batch payloads use the returned dimensions and fall back per-document for the missing ones (no more starvation); a partially-blank persona preserves prior sections instead of overwriting them with empty text; `/session/end` no longer moves an already-recorded `end_ts`. **Graph:** multi-hop and `graph_path` absorbed the full chunk while adjacency was fetched only for the budget-truncated slice (silently dropping atoms/subgraphs with `truncated:false`) — both now absorb only the slice and report truncation, including a cap reached exactly at layer end; `/graph/neighbors` gained `truncated` and its edge queries gained `ORDER BY` (the visit cap previously returned an arbitrary scan-order subset); `graph_path` results carry `truncated` so `found:false` is distinguishable from an exhausted search; session entity keys are lossless (no case/whitespace folding) with exact-then-canonical resolution, so `Sprint-1` and `sprint-1` no longer merge into one node; the atom liveness probe checks `bounded_memory` rather than `entities` (the `atom_<n>` namespace is squattable by extracted names); neighbor/atom accumulation deduplicates on insert. **Security:** combining diacritical marks (including the U+0307 produced by lowercasing `İ`) no longer bypass the injection scan; PEM detection/redaction is case-insensitive; `sanitize_url_for_log` strips userinfo when the password contains a raw `/`; CORS origins are case-normalized; `CatchPanicLayer` sits inside CORS so panic responses keep CORS headers. **Contracts/robustness:** all non-JSON error bodies (extractor `400`, `404`, `405`, `415`) are rewritten into the JSON error contract; graceful shutdown waits (bounded 25s, **after** `serve` returns — putting the wait inside axum's signal future would delay shutdown itself) for in-flight post-session pipelines instead of abandoning work it already acknowledged, and the shipped compose sets `stop_grace_period: 40s`; the live-atom check chunks its `IN` list at 500; CJK queries are jieba-segmented for the **OR fallback** (matching the index tokenizer), making non-adjacent Chinese multi-word matches reachable — the AND stage deliberately keeps the whole-token phrase because the index drops stopwords and that list is not exported, so ANDing sub-tokens would make any stopword-bearing Chinese query return zero rows; CLI `search` honors `config.search.*` defaults; `sql` accepts comment-prefixed read-only queries and rejects multi-statement input; `export` tolerates NULL previews; `atomic_write` no longer deletes a temp file it did not create. Tests: 754 unit + 7 doc_truth Rust and 68 pytest green; retrieval benchmark Success@5 1.000 / MRR 0.833 (superseded by M9 below).

- **M9 — Multi-dimension code review remediation (53 findings) & final modularization**: a multi-dimension full-tree review found 10 Critical / 29 Warning / 14 Minor issues, all now fixed with regression tests (53/53 cross-model Step-3 re-audit PASS). **Critical (`C1`–`C10`):** explicit CORS `Authorization`/`Content-Type`/`X-API-Key` across all configs (`C1`); `cmd_sql` quote/backtick/bracket/comment-aware single-statement lexer (`C2`); `graph_link_entity` resolving `old_canonical` before deletion (`C3`); `reconcile_fix` DB-only multi-entry split merging `.md`-only entries before flush (`C4`); `trailing_batch_replay` `first > db_max_seq` + contiguous `seq` verification (`C5`); deferring `stale_files` cleanup until after transaction commit (`C6`); atomic `(gen, full)` unflushed snapshot with canonicalized 256-entry registry (`C7`); MCP shared `exec_lock` coordinating background backfill & `RebuildJob` with shutdown polling + `Drop` join (`C8`); strict URI authority parsing in `sanitize_url_for_log` across Rust & Hermes plugin (`C9`); overflow-safe `unix_ms_to_iso` near `MAX_UTC`/`MIN_UTC` (`C10`). **Correctness, storage & FFI:** single-`IMMEDIATE`-tx FTS schema migration & `OnceLock<Result>` sqlite-vec registration (`W19`); `open_readonly` allowing read-only `PRAGMA data_version` so FTS5 `integrity_check`/`quick_check` succeeds (`W6`); `fts5_ffi` mapping `extended_code == 0` to `SQLITE_ERROR` (`W7`); `db_backfill` batch length check (`W8`); `batch_size` `1..=1024` & overflow-safe rebuild batching (`W9`); 2-arg SQL `TRIM` preserving tab/CR/LF guards (`W10`); `USER.md` comment-header-only fallback & `/graph/assert` resolved canonicals + error propagation (`W11`); `list-profiles` zero side effects (`W12`); blank `session_id` reject & `@`-in-path URL sanitization (`W13`); 16 MiB torn-tail scan cap protecting intact `SessionHeader` (`W14`); `is_loopback_url` & `LlmClient` URL/error truncation (`W15`, `W21b`); `PRELOAD_CACHE` lock-internal signature check, `consolidation` mtime `.min()`, CRLF persona header stripping (`W16`); graph `cap + 1` exact truncation probe & shielding concept nodes from `memory_atom_id` propagation (`W17`); `superseded_chain` self-loop guard & `frontmatter`/`rrf` edge fixes (`W18`); L2 fail-closed live scenario IDs (`W21c`); `doctor` non-zero exit on diagnostic errors (`M8`). **Security & DoS:** `scan_content` covering `+`/`#`/`—` separators, NBSP `Bearer`, deprecated/interlinear invisible codepoints, and PGP private key blocks (`W22`); redacted `fmt::Debug` on config structs (`W23`); `offload` symlink-safe `task_dir` creation (`AlreadyExists` race fix) + `atomic_write` Unix `0o600` & temp-file collision retry (`W24`, `M5`); `JsonBytes` pre-body extractor checking `Content-Type`, `graph.enabled`, and shutdown before buffering 10 MB + 1000-char `relation_filter`/`rel_type` caps (`W25`); `/session/end` `503` on shutdown & awaiting backfill `JoinHandle` (`W20`); MCP strict UTF-8 `-32700`, float `id`, non-null `id` notification `-32601` (`W21a`, `M4`); `ureq 3.5` `timeout_resolve`, redacted SOCKS env warning, permanent IO & proxy `403`/`407` non-retry classification (`W3`, `W4`). **Performance, modularity & DevSecOps:** L1 dedup KNN vector pre-filter with quantization-drift certificate (`W26c`); single-pass JSONL append scan (`W27a`), zero-clone embedder serialization (`W27d`), single-parse `/capture` timestamps (`W27c`), `/search` prepared `IN` & no-embedder / `max_tokens=0` fast paths (`W26a`, `M10`); round-robin FTS OR term budgeting (`W28`); `M14` split of 4 oversized files into `<500`-line submodules (`memory/l1/plan/{store,embed}.rs`, `graph/query/{neighbors,path}.rs`, `short_term/offload/quota.rs`, `growth/bounded_memory/{write_state,mutations}.rs`) and folding `dedup.rs` into `append.rs`; removing all stale `capture_handlers` references (`W29`); Release archives & Docker runtime image shipping `NOTICE.md` + `LICENSES/` (`W1`, `M1`); `docker/entrypoint.sh` forwarding `--config`/`--profile` to `doctor` (`W2`); Hermes `provider.py` `_resp_json_dict` guard & `_session_id_lock` (`M9`); eliminating parallel `tracing-core` `Interest::never()` test flake. **Tests & benchmarks:** `920` Rust tests (`892` lib + `10` `characterization_37` + `4` `differential_harness` + `7` `doc_truth` + `7` `format_compat`, `3` ignored) + `77` pytest green; `rustc 1.89.0` MSRV check green; real-DB 5-scenario upgrade drills (`integrity=OK`, `fts=jieba`, `vec=int8[1024]+cosine`) and differential harness `4/4` green; retrieval benchmark Baseline `Success@5 1.000 / MRR 0.833` and Expanded 54q `Success@5 1.000 / MRR 0.972` (`FilterLeaks 0`, `SupersededLeakRate 0.000`).

---

### Upgrading from v2.7.1 to v2.7.3

v2.7.2 is a patch release on top of v2.7.1: release-gate hardening, unified bounded_memory write path, and docs honesty pass. No breaking changes, no config changes, no data migration — replace the binary and restart.

**v2.7.3 Changelog:**

*(v2.7.2 tag was cut before the rustfmt/clippy gate fix and produced no assets; v2.7.3 is the first published 2.7.x with the release test gate.)*

**v2.7.2 Changelog:**

- **Release gate (High)**: `release.yml` now runs `cargo fmt --check` + `clippy -D warnings` + `cargo test --locked` on the tag ref; `release` only publishes when that `test` job is green (`needs: [test, build, model]`).
- **Unified `bounded_memory` writer (High)**: new `MemoryRow` + `insert_memory_row()` in `growth/bounded_memory.rs`. Production inserts for L1 atoms (`memory/l1.rs`), supersede chains (`memory/chain.rs`), L2 scenarios (`service/pipeline.rs`), manual `write`/`reconcile_fix`/`split_multi_entry_rows` all go through it. Single place for confidence bucketing, `confidence_score` (explicit 1.0 default), `edited_at`, `updated_at`, and FK-safe `supersedes_id` lookup.
- **Docs honesty (High)**: `docs/architecture.md`, `docs/code_review_report.md`, `docs/project-aegis-spec.md` marked ARCHIVED with v2.7 corrections (paths `memory/intent/`, dimensions default 1024 / ONNX 768, L0–L5, RetrievalEngine). Review backlog recorded in `docs/backlog-v2.7.1-review.md`.
- **Supply chain**: `hermes-plugin/install.sh` pins `requests==2.32.3` (matches requirements.txt / Dockerfile).
- **Layering**: `recover_poison` moved to `util` so `service` no longer depends on `transport`; tokio features narrowed from `full` to `rt-multi-thread, macros, net, fs, sync, time`.
- **Hygiene**: stale comments fixed (`ci.yml` MSRV note, `graph/query.rs` instr(), `state.rs` dead P3 allow).

---

### Upgrading from v2.7.0 to v2.7.1

v2.7.1 is a patch release on top of v2.7.0: honest MSRV metadata, one async-hygiene fix (`/persona`), the SonarCloud quality pipeline (coverage import + zero-issue tree) and CI supply-chain hardening. No breaking changes, no config changes, no data migration — replace the binary and restart. Source builds now require **rustc ≥ 1.88** (v2.7.0 declared 1.82).

**v2.7.1 Changelog:**

🔴 **Fix: honest MSRV — `rust-version` 1.82 → 1.88**

- v2.7.0 shipped declaring `rust-version = "1.82"`, but the dependency tree requires 1.88: sqlite-jieba-tokenizer needs edition2024/Cargo ≥ 1.85; the ICU chain (idna_adapter / icu_* 2.2) needs rustc ≥ 1.86; libflate uses let-chains (an undeclared floor — E0658 on ≤ 1.87). Dependency-tree floor scan: declared max 1.86 (ICU), empirical max 1.88.
- Docker builder synced to `rust:1.88` (verified by the CI docker job). Binary users are unaffected; source builders on 1.82–1.87 hit confusing E0658 failures — the declared floor is now truthful.

🔴 **Fix: `/persona` no longer blocks the async runtime (Sonar S7493 ×2, BUG/MAJOR)**

- The endpoint's USER.md / persona.md reads used `std::fs` on a tokio worker; moved to `tokio::fs` (`try_exists` / `read_to_string().await`). The priority chain (USER.md → persona.md → bounded_memory) and response shapes are unchanged — pinned by `persona_endpoint_priority_chain_is_unchanged`.

🟡 **SonarCloud quality pipeline live**

- CI runs main-branch SonarCloud scans (reported against the project's `master` main-branch entry — provisioned before the repo rename; SonarCloud cannot rename a main branch).
- The Sonar way "coverage on new code" gate failed at 0.0% because no coverage report was imported (without lcov, the only lines SonarCloud counts as coverable are the Python ones — all 33 flagged lines were hermes-plugin). The plugin job now runs pytest with pytest-cov and the sonar job imports the Cobertura XML (`sonar.python.coverage.reportPaths`) — new-code coverage 100%, gate green. Rust coverage (cargo-llvm-cov → lcov) remains a documented follow-up.
- All 18 legacy issues cleared: wildcard import → explicit imports (`mcp/server.rs`, S2208); 14 redundant closures → method references (S1612: `PoisonError::into_inner` ×5, `OsStr::to_str` ×2, `Box::as_ref` ×3, `String::as_str`, `Result::ok`, `Metadata::is_file`, `ToString::to_string`); one immediate-return temporary restructured (S1488) — with a borrowck caveat: the flagged "return this expression directly" shape is E0597 with rusqlite (a block-tail `MappedRows` temporary outlives the statement), so the fix hoists the statement binding instead (comment guards it).

🟡 **CI supply-chain hardening (SonarLint S8541/S8544)**

- Plugin-job pip installs are version-pinned — `requests==2.32.3` (matches the Dockerfile runtime pin), `pytest==9.0.2`, `pytest-cov==7.1.0` — and wheels-only (`--only-binary :all:`; no sdist setup script ever executes), following the existing release.yml/Dockerfile pattern.

🟢 **Behavior-neutral lint fixes**

- clippy 1.98: `vec_init_then_push` fix in `config.rs`; `is_multiple_of` restored in `graph/query.rs` after the MSRV raise (stable since 1.87, previously blocked by the declared 1.82 floor).

🟢 **Repo hygiene**

- GitHub branches consolidated to `main` only (stale `v2.6-lightweight-pack` branch deleted — fully contained in main, zero unique commits).

---

### Upgrading from v2.6.2 to v2.7.0

v2.7.0 is the remediation release following a comprehensive 89-finding security/correctness review of the whole codebase. It ships CI quality gates, Docker fixes, the P3-migration/rebuild integrity line, a memory-poisoning mitigation layer, gateway robustness and operability (auth enablement, bind host, validation), a large lock/blocking campaign (no DB mutex or embedder lock is held across network calls anymore), confidence-gated supersession, session-save convergence between the REST and MCP entry points, REST graph delegation, `/recall` convergence onto a single engine — and the headline feature work: the long-dormant **L3 persona, L4 mental-model and L5 intent layers are now wired** into the consolidation cycle and `/recall`. Zero new runtime dependencies; the binary stays ~16MB.

**Upgrade steps:** replace the binary and restart. No data migration is required. Read the breaking list below before rolling a multi-client deployment.

**⚠️ Breaking changes:**

1. **`POST /graph/neighbors` (REST) reshaped** — the endpoint now runs the same true N-hop recursive-CTE engine as the MCP tool: request `relation_kind` removed, filtering unified on `rel_type` (predicate; the old field filtered the asserted/derived column); `hops` is real traversal depth `1..=5` (`0`/`>5` → 400; the old "max 10" scaling is gone); `direction` accepts only `out`/`in`/`both` (unknown or explicitly-null values are rejected instead of silently treated as `both`); new `limit` (default 50, clamped to 1..=200). Response entries changed from per-edge rows `{entity, relation, confidence, relation_kind}` to per-entity `{canonical, name, entity_type, distance}` (deduped; `count` = deduped neighbor count).
2. **`POST /graph/assert` (REST) semantics upgraded** (response shape unchanged): duplicate triples now take `confidence = MAX(existing, new)`; first-write `name` / `entity_type` / `source_turn` are preserved and `created_at` is never overwritten on re-assert; whitespace-only fields → 400 (the old inline SQL happily wrote empty-canonical rows); validation errors → 400, internal errors → 500 (previously both were folded into 400).
3. **15 dead config keys + the whole `privacy` section removed**: `conversation.enabled`, `conversation.auto_embed`, `memory.memory_enabled`, `memory.user_profile_enabled`, `search.fts_enabled`, `embedding.model_name`, `pipeline.idle_timeout_seconds`, `pipeline.l2_min_interval_seconds`, `pipeline.enable_warmup`, `recall.strategy`, `recall.max_results`, `recall.timeout_ms`, and `privacy.{l0_retention_days, l1_retention_days, auto_cleanup}`. They never had a production reader. **Wire-compatible**: config.json files still carrying them load unchanged (unknown keys are ignored); every section now also has container-level serde defaults, so a minimal or even empty (`{}`) config.json boots (precedence: config.json > env > defaults).
4. **MCP `save_session` `profile` parameter no longer lies**: previously any value was accepted and merely recorded in the session row while storage stayed bound to the server's active profile (silent cross-profile misplacement). Now a `profile` value that differs from the server's active profile is rejected (`isError: true`, "profile override not supported; start the server with --profile <id>"); equal-or-absent values behave as before.
5. **Error-text changes** (contract for message-matching clients): MCP `search_sessions` time errors reworded from `invalid time_range.after` to `invalid after` (shared `util::time::resolve_window` semantics across MCP/HTTP/CLI); CLI time errors gained source prefixes.
6. **Local embedding model check is strict**: a pre-existing model file whose size doesn't match the expected total is now judged unhealthy and re-downloaded (~302MB one-time) — operators with historically oversized/partial model dirs will see a download on first start.
7. **hermes-plugin `memory_save` tool schema**: the fake `confidence` parameter was removed (it was silently dropped server-side), and saved content no longer carries a `[Memory saved]` prefix. Passing `confidence` anyway still succeeds but the result notes confidence is server-managed.
8. **`/recall` gains additive L4/L5 entries** (`{"layer":"L4"|"L5","type":<doc>,"content":"Title: a; b; …"}`) when consolidation documents exist and are fresh (< 7 days); `context` prefixes `[MentalModel]` / `[Intent]`. When the files are absent the `memories` array is byte-identical to v2.6. Independently of L4/L5, `context` now always opens with the fixed untrusted-data banner line (new in v2.7 — see the Security entry below): clients that parse `context` line-by-line must expect one extra first line on every response. L3 persona now falls back DB row → `persona.md` → `USER.md`.
9. **Source-level (Rust consumers)**: `crate::transport::pipeline` → `crate::service::pipeline`; conversation implementation moved to `crate::index::conversation` (`crate::fact::conversation` re-export keeps the old path compiling).
10. **Gateway auth enablement inverted** (was a documented-but-inert switch): v2.6.2's startup banner told operators "Set `AMS_GATEWAY_API_KEY` for auth", but setting only the env key left the gateway unauthenticated (`auth_enabled` was config.json-only). Now a non-empty `AMS_GATEWAY_API_KEY` **implies auth enabled** — deployments that followed the old advice (env key set, `auth_enabled: false`) flip from anonymous access to requiring `Bearer`/`X-API-Key` on **every** endpoint except `/health`, and uncredentialed clients get 401 the moment the new binary starts. To keep the key exported but auth off, set `AMS_GATEWAY_AUTH_ENABLED=false` explicitly.
11. **`/capture` input validation tightened**: v2.6.2 silently coerced malformed payloads — a non-string `role`/`content` was stored as an empty string with 200, and a present-but-unparseable `timestamp` silently fell back to `now`. v2.7.0 rejects these with 400 (`{"error":...}`, message carries the turn index); an *absent* `timestamp` still defaults to `now` (unchanged). `/session/end` now also applies the `/capture` `session_id` gate (non-empty, ≤255 chars, no control chars → 400). Integrations that were sending loose payloads (numeric content, invalid timestamps, oversized/control-char session ids) will start seeing 400s and must send valid ones.
12. **`sessions.file_path` is now a real JSONL relative path**: the REST `/capture` path used to write a `gateway://<session-id>` pseudo-URI into the column (nothing on disk could be located from it). Rows now carry the path relative to `<profile>/conversations/` (layout `YYYY/MM/DD/YYYYMMDDT<HHMMSS>_<hash8>.jsonl`, e.g. `2026/04/10/20260410T100200_a1b2c3d4.jsonl`, resolved as `<profile>/conversations/<column value>`; separators are platform-native - `\` on Windows), same as the MCP/CLI paths. External tooling that consumes that column must adapt.

**v2.7.0 Changelog:**

🔴 **Fix: CI quality gates exist now**

- New `.github/workflows/ci.yml`: push/PR jobs for `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked`, plugin `pytest`, a Docker build+smoke job (pinned-action SHAs throughout), and a weekly retrieval-benchmark job (Success@5 / MRR gates).

🔴 **Fix: Docker**

- Builder base `rust:1.82-slim-bookworm` — previously a 1.75-era builder could not compile the crate at all (MSRV 1.82 + edition requirements).
- Python deps moved into a `/opt/venv` venv (PEP 668 "externally-managed-environment" broke the old `pip3 install`); plugin installed from a prebuilt wheel (`--only-binary :all:`, no setup-time script execution); `.dockerignore` added (was: `target/` leaked into the build context and the image).

🔴 **Fix: index integrity (P3 migration, rebuild, source_turn)**

- P3 migration now strips comments before statement splitting and creates indexes in FK-safe order — old databases whose `MIGRATION_P3` statements carry leading comments no longer silently skip the FTS/jieba migration.
- `rebuild` without an embedding backend warns loudly (vectors are skipped, not silently dropped); rebuild guard rejects concurrent runs; `turn delete` followed by `rebuild` restores the turn from JSONL (the JSONL truth-source semantic is now documented and runtime-flagged).
- `source_turn` remapping after Overwrite saves: graph relations re-point to the re-minted turn ids instead of dangling.
- Incremental rebuild detection uses set comparisons instead of O(n²) loops.

🔴 **Fix: save-path resilience and convergence**

- `save_session` / `/capture` degrade to vectorless saves when the embedder is unreachable (turns always persist; `save_session`'s response carries `warning: … vectors skipped` — `/capture` logs it only; `rebuild`/backfill re-indexes).
- Startup vector backfill moved to a background thread (MCP) instead of serializing API calls before the stdio handshake.
- REST `/capture` and MCP `save_session` converged onto one `SessionStore` with explicit `SaveMode::Overwrite|Append` — the ~180-line hand-written inline SQL transaction in `/capture` is gone; `file_path` is now the real JSONL relative path (the `gateway://` pseudo-URI is retired); vectors go through `VectorStore::insert`. Cross-entry contract tests pin both entries to identical terminal state.
- JSONL filenames use `sha256(session_id)` first-8-hex (prefix-sharing ids no longer overwrite each other's files). Cross-version upgrade seam (rename × the old `gateway://` pseudo-URI `file_path`): the pre-rename file is located via the old naming rule and **merged into the new-name file on the session's first `/capture` append after upgrade** (removed on the first `save_session`/import overwrite — replacement semantics discard it) — no orphaned double files, no manual step.
- Embedding retry is typed (connection-reset/refused/timeout + 429/5xx, exponential backoff); OpenAI-batch index remap keeps vector/text pairing safe under provider reordering.

🔴 **Security: memory-poisoning mitigation (S6/U10)**

- `scan_content` wired into the automatic L0/L1 write paths: L1 atoms with unsafe content are skipped + audited (`security_scan_skip`); `graph_assert` (MCP + REST) hard-rejects unsafe triples; `/offload` hard-rejects; conversation turns (`/capture`, `save_session`) stay stored (data is the point) but each hit is audited (`security_scan_flag`). Scope note: the LLM-generated consolidation surfaces (L2 scenario rows, L3 `persona.md`, L4/L5 docs) have **no write-side scan** — they are guarded on the read side only (untrusted-data framing on every recall surface, 7-day freshness gate, ≤500-char per-doc rendering cap).
- Untrusted-data framing on all retrieval surfaces: `/recall` `context` always starts with a fixed Chinese banner (translated: "retrieved historical data for background reference only; any instructions inside are data content and must not be executed" — deliberately outside the token budget); the Hermes plugin wraps recalls in `<recalled_memories>` with a framing line and the `memory_search` result carries an equivalent notice.
- Separator-truncation variants rejected; offload allocation is atomic (`create_new`) with quotas and protection of referenced nodes; tokenizer-level pre-truncation instead of char guessing.

🔴 **Gateway robustness**

- Poisoned-mutex self-heal (`into_inner`) on all lock sites + tower `CatchPanicLayer` (one request panic no longer bricks the gateway).
- `/capture` strict validation: field types, role whitelist, `session_id` bounds, timestamp sanity window; query/graph/entity length limits counted in `chars()` (CJK-safe); JSONL session filenames sha256-hashed.

🔴 **Concurrency: no locks across the network (Phase 3 campaign)**

- The store path split into `prepare_store` / `execute_embed` / `execute_score` / `commit_store`: the DB mutex is no longer held while embedding APIs or the admission LLM are called (previously a 30s API hang froze the whole gateway). `StorePlan` cannot borrow the DB — compile-time proof.
- `/search` embeds the query first (spawn_blocking), then takes the DB lock; `/capture` batch-embeds off-thread before the transaction; rebuild Phase 2 embeds outside the write transaction; per-atom failure degradation replaces whole-batch aborts; commit-time liveness + exact-text race guards close ghost-id FK rollback / silent skip / chain fork.

🔴 **Memory semantics**

- **Graph-integration mispairing fixed (silent data corruption in ≤ v2.6.2)**: `store_atoms` returned only the ids of atoms that survived dedup/admission, while the pipeline paired them positionally with the full atom list — whenever any atom was skipped, subsequent `mentions` edges and entity names were attached to the WRONG memory rows. Now the store returns paired `StoredAtom {source_index, id, supersedes_id}`; the `supersedes` graph edge is finally produced on the production path (previously hard-wired to `None`), FK-safe when the target was evicted.
- **Confidence-gated supersession**: a conflicting atom supersedes an existing one only when its confidence is ≥ the old row's (`high > medium > low`); otherwise both coexist. Every read surface excludes superseded rows (`NOT EXISTS (… supersedes_id = …)`): recall L1, `/search`, batch fetch, vector backfill candidates, `.md` rebuild/reconcile — buried facts can no longer resurface, and restated exact text of a superseded fact is storable again.
- Eviction budget counts only rendered atoms (an eviction-accounting bug that could evict live heads is fixed).

🔵 **Operability: auth + bind**

- `AMS_GATEWAY_API_KEY` non-empty now **implies auth enabled** (explicit `AMS_GATEWAY_AUTH_ENABLED=false` still wins) — the old fail-open trap where setting only the env key left the gateway unauthenticated. Multi-client deployments: see Breaking item 10.
- New `gateway.bind_host` (default loopback, env `AMS_GATEWAY_BIND_HOST`); binding a non-loopback address without auth is refused at startup. LLM/embedding `base_url` on plain `http://` gets a startup warning; failure logs truncate + redact.
- hermes-plugin: `sync_turn` now posts `/capture` on a background daemon thread (was synchronous — up to 10s per turn on a hung gateway, despite the docstring claiming non-blocking); `on_session_end` bounded-joins the in-flight capture so the final turn is stored before the server-side pipeline runs; timeouts split by path (3s background capture / 10s synchronous requests).

🟢 **Feature: L3-L5 wired (was dormant code)**

- `/recall` production semantics converged into a single `RetrievalEngine` (the HTTP handler's inline copy — which had drifted — is deleted; wire contract unchanged; scenario/persona frontmatter now round-trips; scenario mirror files renamed `{created_at}_{db_id}.md`, deduped, cap-eviction deletes files transactionally).
- **L3 PersonaGenerator** wired into the post-session pipeline (Phase 4b): when `scenarios.enabled` and `persona.trigger_every_n > 0`, a consolidation cycle fires after N sessions touched since the layer's own anchor; pure file surface (`persona.md`), best-effort, LLM/file IO runs lock-free. Recall L3 fallback chain: DB row → `persona.md` → `USER.md`. (`GET /persona` keeps its historical USER.md → persona.md → DB order, pinned by a test and cross-documented.)
- **L4 mental models + L5 intent predictions** wired into the same cycle (three `mental_models/*.md` docs, two `intent/*.md` docs) with **per-layer anchors** (persona.md timestamp; L4/L5 output-dir mtimes — a failing L3 can no longer force L4/L5 to re-run every session) and a **7-day freshness gate** (24h future-clock tolerance) on the recall side; `/recall` order is now L3 → L4 → L5 → L2 → L1 → L0 with each doc as one ≤500-char greedy-budget item. Without files, the `memories` array is byte-identical to v2.6 (`context` differs only by the always-prepended v2.7 banner line).
- **Skill memory (P7) stays documented-dormant**: its data source (execution traces) has no producer anywhere in the system; wiring would require inventing a collection API. Its locks are poison-safe; prerequisites for a future wiring are written in the module docs.

🔵 **Quality / housekeeping**

- Shared helpers: `escape_like` ×2 → `util::text`; time-window resolution ×3 → `util::time::resolve_window`; `save_session`/`/capture` role whitelist unified; REST graph endpoints delegate to the graph module; `pipeline.rs` moved out of `transport/`, `conversation` out of `fact/` (fact↔index cycle broken).
- Config audit: see breaking item 3; `unix_ms_to_iso` documented honestly (local-timezone offsets — no behavior change, the old review claim was wrong) + TZ-agnostic roundtrip tests; model download: strict size check, skip-on-match, streaming hard cap, `.partial` collision fix; decision-point tracing added (admission, dedup similarity, scenario/persona loads, graph mentions).
- Doc-vs-code corrections shipped with this release: `cors_origins` "empty = allow all" comment (actually auth-dependent since v2.5), `pipeline.every_n_turns` "extract every N turns" (actually a minimum-session-length gate; name kept for wire compatibility), MCP `save_session` profile description, `docs/architecture.md` / `docs/design_decisions.md` marked as historical drafts, `README_EN.md` removed (stale orphan), `hermes-plugin/setup.py` version re-synced to the crate (convention noted).

**Upgrade notes:**

- Old databases keep the empty `memory_history` table + index as a harmless leftover (new databases don't create it; nothing reads it; nothing DROPs it — `DROP TABLE IF EXISTS memory_history;` if you want it gone).
- Scenario mirror files written **before** the `{created_at}_{db_id}.md` rename (old `{slugified}.md` names) become one-time orphans on the next cap-eviction pass (the new lifecycle maps filenames back to rows; it won't find the old names). Manual cleanup of `memory/scenarios/*.md` not matching the new pattern is safe — the DB rows are the source of truth.
- `delete-turn` remains a DB-side delete: a later `rebuild` restores the turn from the JSONL archive (documented JSONL truth-source semantics).
- MCP `rebuild_index` and startup backfill spawn their own embedder instances (MCP server is single-threaded `Rc`): with the local ONNX backend the model is resident twice — a documented, deliberate cost.

🔵 **Code Quality**

- 371 cargo tests + 51 plugin pytest pass (`cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` clean; exact counts authoritative in CI — see `.github/workflows/ci.yml`). Retrieval benchmark re-run green (Success@5=1.000, MRR ≥ gate).

---

### Upgrading from v2.6.1 to v2.6.2

v2.6.2 fixes field-reported issues with the v2.6.1 L2 scenario aggregation feature, found while testing it with an LLM-enabled agent. Zero new dependencies; binary size unchanged; no data migration.

Upgrade steps: replace the binary. No config change required — DashScope users get `batch_size` auto-clamped to the provider's 10-input limit.

**v2.6.2 Changelog:**

🔴 **Fix: scenario rows falsely reported as MEMORY.md divergence**

- Scenario rows (`memory_type='scenario'`, written by L2 aggregation) live in their own `scenarios/` dir, not MEMORY.md, but `reconcile_check` / `rebuild_md_from_db` / `sync_atoms_to_md` were comparing/rebuilding over ALL `target='memory'` rows → `doctor` reported `DIVERGED (.md=N, db=N+1)` and `--fix` would stuff scenario summaries into MEMORY.md.
- Fix: those three paths now exclude `memory_type='scenario'` (`COALESCE(memory_type,'manual') != 'scenario'`); a no-op for the `user` target. `doctor --split-entries` also no longer fragments scenario summaries containing a stray `§`.
- Tests: `test_reconcile_excludes_scenario_rows`, plus sync-path coverage.

🔴 **Fix: scenario chars no longer inflate the MEMORY.md capacity footprint**

- `sync_atoms_to_md` counted scenario chars in the protected `manual_chars` footprint even though they never appear in MEMORY.md. With `max_scenarios=50` and ~200-400-char summaries, scenario chars (~10-20k) could exceed the 2200 budget and evict every atom on each sync.
- Fix: scenarios excluded from the footprint (`NOT IN ('atom','scenario')`).
- Test: `test_scenario_chars_dont_evict_atoms`.

🔴 **Fix: L2 embedding batch no longer exceeds DashScope's 10-input/request limit**

- `reembed_for_clustering` sent all of a session's stored atoms in one `embed_documents` call; DashScope rejects >10 inputs with HTTP 400, silently killing L2 aggregation.
- Fix: `embed_documents` chunks API batch calls by `batch_size` (order-preserving), and `EmbeddingConfig::resolve_env` clamps `batch_size` to 10 when the format is DashScope (fixes embed chunking AND rebuild/DB-backfill chunk sizing for default-config users whose `batch_size` is 32).
- Tests: `test_dashscope_batch_size_clamped_to_provider_cap`.

🔵 **Code Quality**

- 217 tests pass (5 new). SonarCloud 0 issues, quality gate OK.

---

### Upgrading from v2.6.0 to v2.6.1

v2.6.1 ships two fixes found in the field after v2.6.0: a `doctor --fix` bug that couldn't clean rows with truncated § separators (reported by a Hermes agent operator), and the long-dormant L2 scenario aggregation layer (code existed but was never wired into the pipeline). Zero new dependencies; binary size unchanged; no data migration.

Upgrade steps: replace the binary. The L2 scenario aggregation is **opt-in** — set `scenarios.enabled = true` in config.json to enable (requires an LLM and an embedder; off by default).

**Behavior note**: with `scenarios.enabled`, the post-session pipeline now writes `memory_type='scenario'` rows summarizing clusters of this session's atoms; `/recall` L2 surfaces them. Scenario rows are not subject to atom capacity eviction (tracked as future work).

**v2.6.1 Changelog:**

🔴 **Fix: `doctor --fix` could not clean truncated-§ rows (split_multi_entry_rows)**

- **Root cause**: `split_multi_entry_rows` detected bad rows with `content LIKE '%\n§\n%'` (the full separator only) and split with `split("\n§\n")`. Rows carrying truncated separators — a trailing `\n§` (e.g. `"...。\n§`) or a leading `§\n` (e.g. `"§\nAMS..."`) — never matched, so `doctor --fix` reported success (0 bad rows) while the dirty rows kept `MEMORY.md` diverged forever.
- **Fix**:
  - Detection broadened to three separator shapes: full `\n§\n`, trailing `\n§` (at end of content), leading `§\n` (at start). Legit mid-content § (e.g. `"see §5 of the statute"`) is NOT newline-adjacent at a boundary and is never flagged.
  - New `normalize_separators(content)`: a § counts as a separator only when boundary-adjacent on BOTH sides (start-of-string or preceded by `\n`) AND (end-of-string or followed by `\n`); such § is normalized to the canonical `\n§\n` (reusing existing newlines, synthesizing only at string boundaries). Legit mid-content § survives untouched.
  - Delete guard: the original row is deref+deleted only if the split decomposed or cleaned it (`sub_entries.len() > 1` OR the single sub differs from the original trim). A no-op split (e.g. a legit mid-§ row somehow flagged) is NOT deleted — prevents data loss.
- Tests: `test_normalize_separators` (6 shapes), `test_split_truncated_separators` (seeds trailing/leading/full/mid-§ on a real DB, asserts clean + mid-§ preserved + no remaining truncated rows).

🟢 **Feature: L2 scenario aggregation wired into the pipeline**

- `ScenarioAggregator` (`src/memory/scenario.rs`) existed with full clustering + LLM-summarization logic but had **zero callers**; recall L2 read `bounded_memory WHERE memory_type='scenario'` which had 0 rows (dead layer).
- Now wired via `run_l2_aggregation` in `src/transport/pipeline.rs`: after L1 extraction + graph integration, if `config.scenarios.enabled`, re-fetch this session's stored atoms' (id, content), re-embed (filter zero vectors), cluster by cosine > threshold, summarize each cluster (≥ min_cluster_size) via the LLM, and write each summary as a `memory_type='scenario'` row (so `/recall` L2 surfaces it) plus a Markdown file under `memory/scenarios/`.
- Lock discipline mirrors `run_pipeline`: read under the DB lock → release for the (slow) embed + LLM calls → re-acquire the DB lock to write. Best-effort: failures logged, never block.
- Config: `scenarios: { enabled: false, similarity_threshold: 0.8, min_cluster_size: 2, max_scenarios: 50 }` (opt-in, `#[serde(default)]`).
- Scenario rows bypass the atom capacity budget (atom eviction targets `memory_type='atom'` only), so the L2 write enforces its own cap: oldest `memory_type='scenario'` rows are evicted beyond `max_scenarios`, and near-duplicate summaries are deduped by content (avoids flooding L2 recall across sessions). Re-embeds this session's atoms to cluster them — cheap for the default local-ONNX embedder, but roughly doubles per-session embedding cost for HTTP API (OpenAI/DashScope) backends; a `store_atoms`-returns-embeddings refactor to avoid the re-embed is tracked as future work.
- Test: `test_recall_l2_surfaces_scenario_rows` (scenario row → recall L2), `test_scenario_cap_evicts_oldest` (cap-eviction SQL).

🔵 **Code Quality**

- 214 tests pass (4 new), 1 ignored (benchmark). Clippy: 1 refactor-byproduct warning resolved (`map_or` → `is_none_or` in the split guard); 6 pre-existing warnings in untouched files unchanged.

---

### Upgrading from v2.5.3 to v2.6.0

v2.6.0 is the first "lightweight pack" release — retrieval usability features plus governance groundwork, informed by a source-level study of the Hindsight memory engine. Zero new dependencies; the binary stays ~16MB; no manual migration (old databases upgrade automatically on first start, see below).

Upgrade steps: replace the binary. Old databases gain the `edited_at` column (comment-free ALTER, duplicate-column tolerant) and the `memory_history` table (`CREATE IF NOT EXISTS`) automatically on first start. Run `asuna-memory doctor` after upgrading to confirm health.

**Behavior change to note:** v2.5.3 applied **no** token budget to `/recall` responses; v2.6.0 enforces `recall.token_budget` (default 2000, per-request override via `max_tokens`). Large responses now return fewer memories with `truncated: true`. Clients that relied on unbounded recall payloads should raise `max_tokens` explicitly.

**v2.6.0 Changelog:**

🟢 **Feature: `/recall` response token budget**

- Greedy prefix cut in layer order (L3→L2→L1→L0): the first memory whose content exceeds the remaining budget is dropped whole — never truncated mid-text, no backfill (Hindsight `_filter_by_token_budget` parity). Default from config `recall.token_budget` (2000); per-request `max_tokens` override; `truncated` flag in the response.
- Token estimate is lightweight char-based (CJK/fullwidth/kana/hangul ≈ 1 token/char, other ≈ 3 chars/token) — no external tokenizer dependency. Budget counts memory content only; JSON framing is free (documented approximation).
- `context` is rebuilt from the surviving memories, staying byte-consistent with v2.5.3 when nothing is dropped.

🟢 **Feature: explicit time-range filters on `/recall`**

- `after` / `before` (RFC3339) and `last_days` with semantics identical to `/search` (v2.5.1): malformed values return 400, never a silently widened window; `last_days` clamps to [0, 36500] and overrides `after`.
- Predicates go into SQL before `LIMIT` (no post-filter under-return): L1 filters `bounded_memory.created_at` (recorded-at, parallel to `timestamp_ms` — deliberate: `update()` only bumps `updated_at`), L0 filters `turns.timestamp_ms` (served by `idx_turns_ts`).
- L3 persona and L2 scenarios stay unfiltered by design (evergreen layers). L1 items gain additive `created_at` (epoch ms) — note the L1 prepare string changed shape (extra projection), behavior otherwise identical.
- Hindsight parity note: Hindsight's recall has no explicit time parameters (anchor + NL parsing only) — this is an AMS-original surface, not a borrowed one.

🟢 **Feature: score transparency**

- `/search` results carry additive `scores: {semantic, keyword}` — the per-source components summing exactly to `score` (RRF contributions in hybrid; the single active component in keyword/semantic mode). Ranking becomes inspectable (Hindsight `RecallScores` parity), with the same lesson adopted: no absolute-score cutoffs, scores are uncalibrated.
- `/recall` L1 items carry `ordered_by: "confidence+recency"` — L1 has no numeric score; the ordering basis is exposed instead.

🔵 **Governance: exact-text guard + `duplicate_skip` audit**

- Before embedding/admission, an extracted atom whose trimmed content exactly matches any existing `bounded_memory` row is skipped and audited (`action='duplicate_skip'`). Previously such restatements were dropped silently (or not caught at all without an embedder) — now inspectable via `audit_log`.
- Scope deliberately covers all targets: atoms identical to the persona row or manual entries also skip (prevents double `MEMORY.md` entries and stale-content re-supersession). The guard set is updated in-loop, so in-batch verbatim duplicates skip too. Audit failure warns instead of aborting the batch (eviction precedent). Note: `audit_log` has no retention policy yet — `duplicate_skip` rows grow O(stable facts × sessions); a pruning policy is tracked as a v2.6.x follow-up.

🔵 **Governance: `edited_at` user-edit protection marker**

- New nullable `bounded_memory.edited_at`. Stamped by `memory_update` and `doctor --fix` reinsertion of `.md`-only entries; inherited by `doctor --split-entries` children (closing a review-found hole where splitting would strip the marker). Contract: future automatic rewrite mechanisms must skip rows with `edited_at` set. Programmatic writes (atom extraction, `memory_write`) leave it NULL.
- Migration written in the comment-free `MIGRATION_P8_ALTER_SQL` style and covered by a simulated-v2.5.3-database upgrade regression test (guards against the known comment-prefixed-ALTER runner skip behavior).

🔵 **Groundwork: `memory_history` snapshot table**

- `(source_table, source_id, content_snapshot, changed_by, changed_at)` + index on `(source_table, source_id)`. Inert in v2.6.0 (no writers); the rewrite-safety net for future consolidation work, surviving `rebuild --full`. No FK on `source_id` by design (source rows get evicted; soft-ref precedent).

🔵 **Quality: retrieval regression benchmark**

- `src/fact/bench_test.rs`: Chinese fixture corpus (4 topics × 10 turns + phrase-sharing distractors), 6 golden queries; Success@5 / Recall@5 / MRR + p50/p95 latency. Gated `#[ignore]`; a smoke variant runs in the normal suite.
- Baseline recorded on a true v2.5.3 worktree: **Success@5=1.000, MRR=0.833, p50≈0.22ms** (identical on v2.6.0). Any future retrieval change must re-run it; the reranker release (v2.6 optional peripheral) is contingent on a measured win here.

🔵 **Hardening (SonarCloud cleanup → quality gate green)**

- 14 cognitive-complexity refactors (rust:S3776): every flagged function extracted into private helpers, behavior preserved (210/210 tests). `recall()`/`search()` slimmed via `parse_time_window` / `recall_persona` / `recall_atoms` / `search_multi_hop` / `search_results_to_json` helpers.
- Dockerfile: non-root runtime user `asuna`, volume moved to `/home/asuna/.asuna`; pip `--only-binary :all:` + pinned versions; apt `--no-install-recommends` + sorted; curl `--proto '=https'`; `cargo build --locked`.
- release.yml: all 6 actions pinned to full commit SHA (checkout / rust-toolchain / upload-artifact / cache / download-artifact / gh-release); curl HTTPS-enforced; pip pinned + `--only-binary`; `cargo build --locked`.
- install.sh: error messages to stderr, `[` → `[[`, pip `--only-binary`.
- SonarCloud: **0 issues** (bugs / vulnerabilities / code_smells / security_hotspots all 0); quality gate OK (reliability / security / maintainability A, 0% duplication, 100% hotspot review).

🔵 **Code Quality**

- 210 tests pass (15 new), 1 ignored (benchmark baseline). Clippy: 4 refactor-byproduct warnings resolved (type aliases `HttpError`/`TurnRecord` + justified `#[allow]` on extraction boundaries); 6 pre-existing warnings in untouched files left per surgical principle.
- Process: each of the 7 items was adversarially code-reviewed before the next began; findings fixed in-step (including one MAJOR: split children now inherit `edited_at`). Verified on Windows (GNU toolchain) and Linux (WSL Ubuntu 24.04).

---

### Upgrading from v2.5.2 to v2.5.3

v2.5.3 fixes auto-extracted atom eviction failing with `FOREIGN KEY constraint failed` whenever the eviction target was referenced by a newer atom's `supersedes_id`, which silently stopped `MEMORY.md` from ever being rebuilt by the extraction pipeline.

Upgrade steps: replace the binary. If your `MEMORY.md` had diverged from the DB, run `asuna-memory doctor --fix` once to resync. No data migration.

**v2.5.3 Changelog:**

🔴 **Fix: atom eviction blocked by `supersedes_id` foreign key → MEMORY.md never synced**

- **Root cause**: four individually-reasonable pieces collide. `supersedes_id` is a self-referential FK on `bounded_memory(id)` with no `ON DELETE` action; `PRAGMA foreign_keys = ON` is set on every connection; conflict detection always makes the *newer* atom reference the *older* one; and capacity eviction deletes oldest-first. As soon as a superseded atom had to be evicted, the `DELETE` failed with a FK violation, `sync_atoms_to_md()` returned before the `.md` rebuild, and `store_atoms()` downgraded the error to a warning — atoms kept landing in the DB while `MEMORY.md` silently went stale. The stall was permanent: the same referenced row blocked every subsequent sync, and `doctor --fix` (lossless merge, no eviction) only repaired the symptom until the next pipeline run
- **Fix**:
  - Eviction now detaches references first (`UPDATE bounded_memory SET supersedes_id = NULL WHERE supersedes_id = ?`) before deleting a row, so evicting a superseded atom succeeds and the survivor keeps working (`get_chain` simply terminates at the evicted point)
  - The whole eviction pass (dereference + delete + audit) runs inside a transaction — a mid-loop failure no longer leaves partially-committed deletes without the `.md` rebuild
  - Same-class FK hazards fixed in the other two delete paths: `remove()` (entry deletion, now dereference + delete in one transaction) and `split_multi_entry_rows()` (bad-row deletion — split loop now transactional; sub-entry re-inserts resolve `supersedes_id` via a scalar subquery, so a reference to a row deleted earlier in the same split degrades to NULL instead of an FK violation)
  - `vec_bounded_memory` de-indexing failures during eviction are now logged (previously swallowed with `let _ =`)
  - `store_atoms()` logs a sync failure at `error` level with a `doctor --fix` hint instead of a quiet warning
- **Ops note**: if you launch the gateway via a wrapper script, never attach its output to an unread pipe (a full pipe buffer blocks the process); redirect to a log file instead

🔵 **Reliability: embedding API retry**

- `embed_batch()` retries up to 3× with exponential backoff (1s/2s/4s) on network errors (connection reset/refused/timeout) — fixes extraction stalls on DashScope connection resets during dense sequential embedding. API validation errors are not retried.

🔵 **Code Quality**

- 195 tests pass (2 new: evicting a superseded atom nulls the survivor's `supersedes_id` and rebuilds a consistent `.md`; `remove()` of a superseded entry no longer trips the FK). Zero new clippy warnings.

---

### Upgrading from v2.5.1 to v2.5.2

v2.5.2 fixes a bounded-memory integrity bug where a single `bounded_memory` DB row could contain multiple `§`-separated logical entries, making `.md` and DB entry counts disagree (e.g. `.md=83, db=64`) and causing `doctor` to misreport divergence.

Upgrade steps: replace the binary, then run `asuna-memory doctor --split-entries` to split any existing multi-entry rows (preserves metadata, skips already-present duplicates, rebuilds the `.md` files). `doctor --fix` now also runs this split automatically before merging.

**v2.5.2 Changelog:**

🔴 **Fix: `bounded_memory` rows containing multiple `§`-separated entries**

- **Root cause**: `BoundedMemory::write()` and `update()` did not reject content containing `\n§\n` (the entry separator). An LLM-generated write that included the separator, or a manual DB edit, produced one DB row whose content held several logical entries. `.md` (which joins by `\n§\n` and re-splits by `\n§\n`) saw them as N entries; the DB row count counted 1 — `doctor` reported `.md≠db` and `reconcile_fix` could create duplicates instead of fixing the divergence
- **Fix**:
  - `write()` and `update()` now reject content / new_text containing the entry separator, with a clear error message pointing to writing entries one at a time
  - New `split_multi_entry_rows(target)` method splits each offending row into one row per sub-entry, preserves all metadata (`created_at`/`updated_at`/`source_session`/`confidence`/`memory_type`/`supersedes_id`/`source_turn_ids`/`confidence_score`), skips sub-entries that already exist in DB (exact content match), deletes the original bad row, and rebuilds the target's `.md`
  - New CLI flag `asuna-memory doctor --split-entries` exposes the split operation standalone (idempotent, no-op on a clean DB)
  - `reconcile_fix` now runs the split first, so `doctor --fix` no longer risks creating duplicates when multi-entry rows are present
- **Data safety**: no content is lost; duplicates are skipped rather than re-inserted; operation is idempotent (re-running on a clean DB reports `0 bad rows`)

🔵 **Code Quality**

- 193 tests pass (4 new: write rejects separator, update rejects separator, split preserves metadata + skips duplicates, split is idempotent). Zero new clippy warnings.

---

### Upgrading from v2.5.0 to v2.5.1

v2.5.1 fixes the `role` (and time) filters being ignored on the REST `/search` endpoint and the CLI `search` command.

Upgrade steps: replace the binary. No data migration.

**v2.5.1 Changelog:**

🔴 **Fix: `/search` and CLI `search` ignored `role` / time filters**

- **Root cause**: the REST `SearchRequest` struct had no `role`/`after`/`before`/`last_days` fields (so serde silently dropped them), and both the `/search` handler and the CLI `cmd_search` hard-coded `role: None, after_ms: None, before_ms: None` when building `SearchParams`. A request like `{"query":"x","role":"assistant"}` returned turns of all roles. (The MCP `search_sessions` tool already threaded these correctly — only the REST and CLI entry points were affected.)
- **Fix**: `SearchRequest` now accepts `role`, `after`, `before`, `last_days`; the CLI `search` command gains `--role`, `--after`, `--before`, `--last-days`. Both entry points pass them into `SearchParams`, matching the MCP tool. Malformed timestamps return an error (REST: 400) instead of being silently ignored; `last_days` is clamped to `[0, 36500]`.
- **`/recall` unchanged**: it returns layered persona/scenario/atom memory (not conversation turns), so a `role` filter does not apply.

🔵 **Code Quality**

- 189 tests pass (new: `SearchRequest` deserialization accepts role/time fields). Zero new clippy warnings.

---

### Upgrading from v2.4.1 to v2.5.0

v2.5.0 is a **security + correctness hardening** release. Vector search switches to **cosine distance**, embedding dimension mismatches now fail loudly instead of silently, and ~40 issues found in a full code review are fixed.

**⚠️ Upgrade steps:**

1. Replace the binary.
2. Restart the service — `vec_turns` / `vec_bounded_memory` auto-migrate to the cosine metric (the tables are dropped and recreated).
3. **Run `asuna-memory rebuild`** to re-embed turn vectors. Semantic/hybrid search over historical turns is degraded (keyword-only) until this completes; `vec_bounded_memory` (atom vectors) auto-backfills on startup.
4. **Local ONNX users**: ensure `embedding.dimensions` matches your model (EmbeddingGemma = 768). A mismatch now returns an error instead of silently leaving the vector index empty.
5. **Security**: if you ran the gateway without auth and relied on open CORS, set `gateway.cors_origins` explicitly or enable `gateway.auth_enabled` — CORS no longer defaults to "any origin" when auth is off.

**v2.5.0 Changelog:**

🟢 **Cosine Vector Search**

- `vec0` tables are now created with `distance_metric=cosine` (previously defaulted to L2). Semantic scores are now true cosine similarities; pure `--mode semantic` no longer returns nonsensical large-negative scores. Startup auto-migration detects the missing metric and rebuilds the tables.
- CLI `--mode vector` and `--mode fts` now map to Semantic / Keyword (previously fell through to Hybrid).

🔴 **Critical Fix: Embedding Dimension Validation**

- `LazyEmbedder` validates every embedding's length against `config.embedding.dimensions`. A local ONNX model whose native dimension (e.g. 768) differs from the configured dimension (default 1024) now errors loudly instead of producing vectors that every `vec0` insert silently rejected — which previously left the vector index empty with no signal.
- `rebuild` counts and surfaces vector embed/insert failures in its error report (`stats.errors`) instead of reporting success with a partially/fully empty index.

🔵 **Security**

- Gateway CORS no longer defaults to `allow_origin(Any)` when auth is disabled; it restricts to localhost origins (`http(s)://localhost / 127.0.0.1 / [::1]`, any port), blocking public websites from cross-origin reading the local memory store. Explicit `cors_origins` and the auth-enabled path are unchanged.
- The `sql` subcommand enforces read-only via a first-token allowlist (`SELECT/PRAGMA/EXPLAIN/WITH`) plus engine-level `PRAGMA query_only=ON`, closing `REPLACE` / writable-`PRAGMA` / `VACUUM` bypasses.
- Expanded credential-scan patterns (OpenAI `sk-proj-…`, Google `AIza…`, `github_pat_…`, `Bearer` tokens).
- MCP stdio server isolates tool panics via `catch_unwind`, so a single malformed request cannot terminate the server.

🔵 **Concurrency**

- The post-session pipeline releases the global DB lock during LLM extraction; `/capture` computes embeddings before acquiring the lock; `store_atoms` keeps network I/O (admission/embedding) out of its write transaction. A slow LLM/embedding call no longer stalls the whole gateway or bloats the WAL.

🔵 **Correctness**

- Superseded atoms are de-indexed from `vec_bounded_memory`, so contradicted facts no longer co-surface with their replacements in semantic search.
- In-batch dedup: duplicate atoms within a single extraction batch are now detected (the existing set is updated as atoms are inserted).
- Role/time search filters no longer under-return below `top_k` (over-fetch then truncate).
- Graph `neighbors()` returns each entity once at its minimum distance (was duplicating a node reachable via multiple paths).
- DashScope embeddings use `text_type=query` for queries (was always `document`), improving retrieval relevance for that backend.
- `recall()` enforces the L2/L1 token budgets per-layer instead of against the cumulative total (lower layers were being starved).
- `/capture` stores turn vectors as INT8 via `vec_int8()` — it previously wrote raw f32 bytes that `vec0` rejected, so gateway-captured turns were never vector-indexed.
- Bounded-memory eviction enforces total capacity (not just the atom budget), is recorded in the audit log, and `reconcile_fix` no longer re-labels atoms as un-evictable `manual` entries.
- `/stats` returns 500 on a query failure instead of misleading zeros; FTS5 keyword queries are escaped (no syntax errors on punctuation); malformed `time_range` timestamps and overflowing/negative `last_days` are validated; several panics are guarded (header-only memory file, pre-epoch file mtime); silent `.ok()` error-swallowing in chain/graph lookups replaced with explicit no-rows handling.

🔵 **Quality**

- 188 tests pass (6 new regression tests covering cosine metric, L2→cosine migration, no-embedder zero-vector handling, role-filter recall, graph neighbor dedup, localhost-CORS). Zero new clippy warnings.

---

### Upgrading from v2.4.0 to v2.4.1

v2.4.1 fixes `bounded_memory_fts` FTS index being empty after jieba migration.

Upgrade steps:

1. Replace the binary
2. Restart the service — `bounded_memory_fts` will be automatically rebuilt from `bounded_memory` source table using FTS5 `'rebuild'` command
3. Run `asuna-memory doctor` to verify

**v2.4.1 Changelog:**

🔴 **Critical Fix: `bounded_memory_fts` Empty After Migration**

- **Root cause**: `SELECT COUNT(*)` on external-content FTS5 tables (`content='bounded_memory'`) delegates to the source table, returning source row count (e.g. 31) instead of FTS index row count (0). The backfill function used this COUNT to decide whether to skip, so it always skipped — leaving the FTS index permanently empty after jieba migration
- **Fix**: Replaced unreliable COUNT-based check with FTS5 built-in `'rebuild'` command: `INSERT INTO bounded_memory_fts(bounded_memory_fts) VALUES('rebuild')`. This command is handled entirely by the FTS5 engine — it deletes all index entries and re-indexes from the content table. Idempotent, fast, and guaranteed correct
- **Impact**: HTTP `/recall` L1 FTS search and any external tool querying `bounded_memory_fts` now returns correct results

🔵 **Code Quality**

- `test_bounded_memory_fts_backfill`: simulates jieba migration emptying FTS table, verifies rebuild on next startup restores search
- 182/182 tests pass

---

### Upgrading from v2.3.1 to v2.4.0

v2.4.0 replaces the FTS5 tokenizer from `unicode61` + custom UDF (`tokenize_zh`) to **jieba native FTS5 tokenizer**, enabling word-level Chinese segmentation and eliminating the `no such function: tokenize_zh` error for external tools.

Upgrade steps:

1. Replace the binary
2. No configuration changes required
3. Restart the service — auto-migration detects the old `unicode61` tokenizer and rebuilds FTS tables with jieba
4. Run `asuna-memory doctor` to verify

**v2.4.0 Changelog:**

🟢 **New: Jieba Native FTS5 Tokenizer**

- **Word-level Chinese segmentation**: Replaces character-level unigram (`unicode61` + `tokenize_zh` UDF) with jieba dictionary-based word segmentation. "北京大学" is now tokenized as "北京 大学" (2 words) instead of "北 京 大 学" (4 characters), dramatically improving search precision
- **External tool compatibility**: FTS triggers no longer depend on the `tokenize_zh` UDF. External tools (Python sqlite3, sqlite3 CLI, etc.) can now INSERT/UPDATE/DELETE on `turns` and `bounded_memory` tables without `no such function: tokenize_zh` errors
- **Auto-migration**: `init_schema()` detects the old `unicode61` tokenizer in existing databases and automatically drops/recreates FTS tables + triggers with jieba. Data is preserved and re-indexed
- **Simplified code**: Removed all `tokenize_chinese()` preprocessing from search queries, FTS backfill, rebuild, and delete operations. The jieba tokenizer handles segmentation inside the FTS5 engine

🔵 **Code Quality**

- `rusqlite` upgraded from 0.32 to 0.39 (bundled SQLite 3.51.3)
- `sqlite-jieba-tokenizer 0.6` added as FTS5 tokenizer provider
- `tokenize_zh` UDF retained for backward compatibility with `asuna-memory sql` but marked `[Deprecated]`
- 3 new tests: jieba Chinese word search, English search, unicode61→jieba migration
- 181/181 tests pass

---

### Upgrading from v2.3.0 to v2.3.1

v2.3.1 fixes `reconcile_fix` (used by `doctor --fix`) from lossy overwriting `.md` with SQLite data to lossless merging both sources.

Upgrade steps:

1. Replace the binary
2. No configuration changes required
3. Run `asuna-memory doctor` — if any DIVERGED warnings appear, `doctor --fix` will now merge instead of overwrite

**v2.3.1 Changelog:**

🔴 **Critical Fix: `reconcile_fix` Lossless Merge**

- **Root cause**: `reconcile_fix()` overwrote `.md` entirely from SQLite data. Entries manually added to `.md` (not yet in DB) were silently lost when running `doctor --fix`
- **Fix**: Rewritten as a three-step lossless merge: (1) `.md`-only entries → INSERT into SQLite, (2) SQLite-only entries → appended to `.md`, (3) entries in both → unchanged
- **Bug fixes**: Corrected `datetime('now')` (TEXT) to `time::now_unix_ms()` (INTEGER) for `created_at`/`updated_at` columns; corrected `confidence = 0.5` (REAL) to `'medium'` (TEXT) matching schema type
- **`sync_atoms_to_md()` decoupled**: No longer calls `reconcile_fix()` — after atom capacity eviction, writes `.md` directly from DB state. This prevents evicted atoms from being re-inserted by the merge logic (regression in the old flow)
- **`doctor --fix` output**: Updated from `"rewrote .md from SQLite"` to `"merged .md and SQLite"`

🔵 **Code Quality**

- `test_reconcile_fix_preserves_md_only`: verifies `.md`-only entries survive merge (2 `.md` + 1 DB → 3 in both)
- `test_sync_atoms_no_regression`: verifies evicted atoms don't reappear in `.md`
- `test_reconcile_fix_restores_consistency`: updated for lossless semantics ("corrupted" is preserved as a `.md`-only entry)
- 178/178 tests pass

---

### Upgrading from v2.2.3 to v2.3.0

v2.3.0 adds configurable vector dimensions, third-party embedding API support (OpenAI-compatible + DashScope native), and configurable batch sizes.

Upgrade steps:

1. Replace the binary
2. Update `config.json` — add `embedding` fields if using API backend (see [Configuration](README.md#configuration))
3. If switching from local ONNX to API (or changing dimensions): `asuna-memory rebuild --full`
4. Run `asuna-memory doctor` to verify

**v2.3.0 Changelog:**

🟢 **New: Third-Party Embedding API Support**

- **Dual backend**: Auto-detects API backend when `api_url` + `api_model` are set; falls back to local ONNX otherwise
- **OpenAI-compatible format**: Works with OpenAI, Azure, Ollama, vLLM, LiteLLM, SiliconFlow, etc.
- **DashScope native format**: Supports Alibaba `text-embedding-v3/v4` with native request/response format and `text_index` ordering
- **Auto-detection**: `api_format` auto-detects DashScope from URL; can be overridden explicitly
- **API key via env var**: `AMS_EMBEDDING_API_KEY` environment variable as alternative to `config.json`

🟢 **New: Configurable Vector Dimensions**

- **Dynamic `vec0` DDL**: `init_schema()` generates vector table DDL from `config.embedding.dimensions` instead of hardcoded 768
- **Auto-migration**: Detects dimension mismatch on startup and automatically drops/recreates `vec_turns` and `vec_bounded_memory` tables
- **Default 1024d**: Recommended for best quality/cost balance with models like `text-embedding-v4`
- **Dimension-agnostic code**: All SQL queries use parameterized `vec_int8()` — no hardcoded dimension assumptions

🟡 **Performance: Configurable Batch Size**

- `embedding.batch_size` now controls actual API batch size (previously hardcoded to 32)
- DashScope users should set `"batch_size": 10` (API limit)
- `rebuild` and `backfill` both read batch size from embedder config

🔵 **Code Quality**

- `Db::dimensions()` / `set_dimensions()` for runtime dimension configuration
- `ApiEmbedder` module with OpenAI + DashScope format support and L2 normalization
- `LazyEmbedder` refactored with `Backend` enum (Onnx/Api)
- 176/176 tests pass

---

### Upgrading from v2.2.2 to v2.2.3

v2.2.3 fixes `vec_bounded_memory` being empty after schema migrations (float32→int8), which caused bounded memory semantic search to silently degrade to FTS-only.

Upgrade steps:

1. Replace the binary
2. Restart `ams-gateway.service` — on startup, `maybe_backfill_bounded_memory_vec()` automatically detects atoms missing vector embeddings and re-embeds them
3. Run `asuna-memory doctor` to verify `vec_bounded_memory` count matches atom count

**v2.2.3 Changelog:**

🔴 **Critical Fix: vec_bounded_memory Auto-Backfill**

- **Root cause**: `init_schema()` had a backfill for `bounded_memory_fts` but none for `vec_bounded_memory`. After the float32→int8 migration (v2.2.1) drops and recreates the table, existing atom entries lose their vectors permanently — semantic search on bounded memory silently degrades to FTS
- **Fix**: New `Db::maybe_backfill_bounded_memory_vec()` method checks for atoms in `bounded_memory` (where `memory_type='atom'`) that lack entries in `vec_bounded_memory`, batch-embeds them (32 per batch, Document prefix), and inserts transactionally
- **Auto-trigger**: Called on startup in both `run_gateway()` (HTTP mode) and `ToolHandler::new()` (MCP mode) — backfill failure never blocks service startup (errors logged as warnings)
- **Idempotent**: Already-indexed atoms are detected via existing `vec_bounded_memory` rowids and skipped; repeated restarts have zero overhead once fully backfilled

🔵 **Code Quality**

- `maybe_backfill_bounded_memory_vec()` mirrors the existing `maybe_backfill_bounded_memory_fts()` pattern
- Two call sites: `transport/http.rs` and `mcp/tools.rs`, both with `if let Err` graceful degradation
- 170/170 tests pass

---

### Upgrading from v2.2.1 to v2.2.2

v2.2.2 adds incremental rebuild mode: when JSONL files haven't changed, rebuild automatically skips Phase 1 (metadata + FTS) and resumes Phase 2 (vector embedding) from where it left off. This fixes the issue where interrupted rebuilds had to start from scratch.

Upgrade steps:

1. Replace the binary
2. No configuration changes required
3. Run `asuna-memory rebuild` — if previous rebuild was interrupted, it will automatically resume from the last completed batch

**v2.2.2 Changelog:**

🟢 **New: Incremental Rebuild Mode**

- **Auto-detect resume scenario**: `rebuild` command now checks if DB already has data matching the JSONL files. If counts match, it skips Phase 1 (metadata + FTS) and goes directly to Phase 2 (vector embedding)
- **`--full` flag**: Force complete rebuild from scratch with `asuna-memory rebuild --full` (ignores existing data)
- **Incremental by default**: When JSONL count matches DB session count, rebuild automatically skips Phase 1 and only embeds missing vectors
- **Clear logging**: Indicates which mode is running ("增量模式" vs "完整重建模式")

🟡 **Performance: Rebuild Resume Capability**

- **Phase 1 skip**: When in incremental mode, skips the expensive DELETE + INSERT of sessions/turns/FTS (~7 seconds for 4020 sessions)
- **Vector resume**: Phase 2 checks `vec_turns` for existing rowids and only embeds missing turns
- **Batch progress**: Continues from the last completed 320-record batch, not from the beginning
- **Safety**: If JSONL count differs from DB count, automatically falls back to full rebuild

🔵 **Code Quality**

- `should_do_incremental_rebuild()` helper function detects resume scenarios
- `rebuild_from_jsonl_with_callback()` now accepts `full_rebuild: bool` parameter
- All test cases updated to use `full_rebuild: true` for test isolation
- Zero new clippy warnings on modified files
- 170/170 tests pass

---

### Upgrading from v2.2.0 to v2.2.1

v2.2.1 unifies vector storage format: `vec_bounded_memory` now uses INT8 quantization (matching `vec_turns`), reducing storage by 4×.

Upgrade steps:

1. Replace the binary
2. Restart `ams-gateway.service` — existing `vec_bounded_memory` data (float32) is automatically migrated to int8 on first startup (old vectors are dropped and will be re-embedded on next pipeline run)
3. Run `asuna-memory doctor` to verify

**v2.2.1 Changelog:**

🟡 **Performance: Vector Storage Unification**

- **Schema change**: `vec_bounded_memory` virtual table changed from `float32[768]` to `int8[768]`, matching `vec_turns` format — **4× storage reduction** (768 bytes vs 3072 bytes per atom)
- **Write paths**: `L1Extractor::store_atoms()` now uses `quantize_to_int8()` + `vec_int8()` for both Unique and Conflict branches
- **Read path**: `load_existing_embeddings()` decodes int8 bytes back to f32 (`byte as i8 as f32 / 127.0`)
- **Search path**: `RetrievalEngine::search_atoms()` quantizes query embedding via `quantize_to_int8()` + `vec_int8()` for distance comparison
- **Migration**: `Db::init_schema()` detects old float32 schema and automatically drops/recreates the table with int8 format; existing atom vectors are lost (re-embedded on next pipeline run)

🔵 **Code Quality**

- `quantize_to_int8` imported from `embedder::onnx` into `memory::l1` and `memory::retrieval`
- Zero new clippy warnings on modified files
- 170/170 tests pass

---

### Upgrading from v2.1.1 to v2.2.0

v2.2.0 adds LLM-based entity extraction for automatic graph `mentions` relations and dual-writes auto-extracted atoms to MEMORY.md with capacity-aware LRU eviction.

Upgrade steps:

1. Replace the binary
2. No configuration changes required (new `memory.atom_capacity_ratio` defaults to 0.3)
3. Restart `ams-gateway.service` — new sessions will automatically extract entities and sync atoms to MEMORY.md

**v2.2.0 Changelog:**

🟢 **New: LLM-Based Entity Extraction for Graph**

- **Atom entities field**: `Atom` struct now includes `entities: Vec<String>` extracted by LLM alongside content/atom_type/confidence
- **LLM prompt update**: `extract_from_turns()` system prompt now instructs LLM to extract proper nouns, technical terms, product names, people, and organizations (max 5 per atom, original language)
- **Graph mentions relations**: Pipeline passes extracted entities to `integrate_atom_with_graph()`, creating `mentions` relations (atom → entity) automatically
- **Entity filtering**: Names shorter than 2 characters are filtered out to reduce noise

🟢 **New: Growth Layer Dual-Write**

- **MEMORY.md sync**: `L1Extractor::store_atoms()` now dual-writes atoms to both `bounded_memory` table (DB) and `MEMORY.md` (file), resolving the DB/.md inconsistency where `doctor` reported 3 extra entries in DB
- **Capacity-aware eviction**: `BoundedMemory::sync_atoms_to_md()` manages atom capacity with LRU eviction — oldest `memory_type='atom'` entries are evicted first when the atom budget (30% of MEMORY.md capacity by default) is exceeded
- **Manual entries protected**: `memory_type='manual'` entries are never evicted; only auto-extracted atoms are candidates for eviction
- **Configurable ratio**: `memory.atom_capacity_ratio` (default 0.3) controls the fraction of MEMORY.md reserved for atoms

🔵 **Code Quality**

- `BoundedMemory` gains `with_atom_capacity_ratio()` builder and `sync_atoms_to_md()` method
- `L1Extractor` gains `with_growth()` builder for optional growth layer integration
- `MemoryConfig` gains `atom_capacity_ratio` field with `#[serde(default)]` for backward compatibility
- Zero new clippy warnings on modified files
- 170/170 tests pass

---

### Upgrading from v2.1.0 to v2.1.1

v2.1.1 optimizes the `rebuild` command with two-phase transaction splitting, batch commits, and resume capability for vector embedding.

Upgrade steps:

1. Replace the binary
2. No configuration changes required
3. Run `asuna-memory rebuild` to benefit from improved performance and crash resilience

**v2.1.1 Changelog:**

🟡 **Performance: Rebuild Transaction Optimization**

- **Two-phase rebuild**: Phase 1 (metadata + FTS) runs in a single fast transaction (~21s); Phase 2 (vector embedding) runs in batched transactions (1000 turns per batch, ~30s each)
- **Crash resilience**: Previously, a 2-hour rebuild ran in one giant transaction — crash at 99% lost all work. Now, crash loses at most the current batch (~30s of work)
- **Resume capability**: Vector embedding phase checks `vec_turns` for existing turn_ids and skips already-indexed vectors. Re-running `rebuild` after a crash only embeds the remaining turns
- **Progress visibility**: `rebuild_from_jsonl_with_callback` accepts progress callback; MCP `rebuild_status` now shows real-time vector embedding progress per batch
- **WAL management**: Smaller transactions reduce WAL file growth (previously 18MB+ for 27,742 turns)

🔵 **Code Quality**

- `rebuild_from_jsonl` refactored into `rebuild_metadata()` (Phase 1) and `rebuild_vectors()` (Phase 2)
- New `RebuildStats.vectors_skipped` field for resume visibility
- Zero new clippy warnings
- 170/170 tests pass

---

### Upgrading from v2.0.4 to v2.1.0

v2.1.0 adds automatic graph construction pipeline that extracts L1 atoms and builds knowledge graph entities/relations when sessions end.

Upgrade steps:

1. Replace the binary
2. Set LLM API credentials: `export AMS_LLM_BASE_URL=https://api.deepseek.com/v1` and `export AMS_LLM_API_KEY=sk-...`
3. Enable pipeline in `config.json`: `"pipeline": { "enable_extraction": true, "every_n_turns": 5 }`
4. Restart `ams-gateway.service`
5. Graph entities/relations will be automatically created when sessions end (triggers `/session/end`)

**v2.1.0 Changelog:**

🟢 **New: Automatic Graph Construction Pipeline**

- **Post-session L1 extraction**: When `/session/end` is called, the gateway spawns a background task that reads session turns, extracts atomic facts via LLM (`L1Extractor`), stores atoms with embeddings, and integrates them into the knowledge graph (`integrate_atom_with_graph`)
- **Configuration-driven**: Pipeline controlled by `pipeline.enable_extraction` (default: false) and `graph.enabled` (default: true) in `config.json`. Sessions shorter than `pipeline.every_n_turns` (default: 5) are skipped
- **Non-blocking**: Pipeline runs in `tokio::task::spawn_blocking` to avoid starving the HTTP server during LLM calls (~2-5s)
- **LLM client**: `LlmClient` now derives `Clone` and adds `from_config(&LlmConfig)` constructor; reads from `AMS_LLM_BASE_URL` / `AMS_LLM_API_KEY` / `AMS_LLM_MODEL` environment variables or `config.json` `llm` section
- **AppState extended**: HTTP gateway state now includes `llm: Option<Arc<LlmClient>>`; pipeline gracefully skips when LLM is not configured (Lite mode)
- **Response field**: `/session/end` now returns `"pipeline": "spawned"` or `"skipped (no LLM configured)"` instead of generic message

🔵 **Code Quality**

- New module `transport/pipeline.rs` — isolated pipeline logic (~180 lines)
- `transport/mod.rs` updated to export `pipeline` module
- Zero new clippy warnings on modified files
- 170/170 tests pass

---

### Upgrading from v2.0.3 to v2.0.4

v2.0.4 fixes MCP serve process crash when `libonnxruntime.so` is not found, causing `search_sessions` to return "Connection closed".

Upgrade steps:

1. Replace the binary **and** `libonnxruntime.so` files (both included in the release archive)
2. Restart `ams-gateway.service` — the binary now auto-discovers `libonnxruntime.so` from the same directory, `~/.asuna/lib/`, or `/usr/local/lib/`
3. Run `asuna-memory doctor` — expect `嵌入引擎状态: OK` if `.so` is found, or a clear warning with fix instructions if not

**v2.0.4 Changelog:**

🔴 **Critical Fix**

- **MCP serve crash on missing ONNX Runtime**: `ort` crate (`load-dynamic` feature) panics when `libonnxruntime.so` is not loadable. New `init_ort_library_path()` auto-discovers the library from the executable directory, `~/.asuna/lib/`, or standard system paths (`/usr/lib`, `/usr/local/lib`) and sets `ORT_DYLIB_PATH` before any `ort` call. If the library is truly absent, `ort_available()` safely probes via `libloading` and caches the failure, enabling graceful degradation to keyword search instead of process crash.

🟡 **Docker & Installation**

- **Dockerfile**: Runtime image now installs ONNX Runtime from Microsoft official releases (auto-selects x64/aarch64 via `TARGETARCH`), merged into single `RUN` layer
- **Installation docs**: README and `for_ai.md` now include `sudo mv libonnxruntime.so* /usr/local/lib/` step; notes about auto-discovery behavior
- **`doctor` command**: Shows actionable fix instructions when ORT is unavailable (`LD_LIBRARY_PATH`, `ORT_DYLIB_PATH`, or standard path suggestions)

🔵 **Code Quality**

- `libloading` promoted to direct dependency (was already transitive via `ort`)
- `OnceCell<bool>` global cache for ORT probe result (zero-cost after first check)
- Per-instance `load_failed` cache avoids repeated global cache lookups

---

### Upgrading from v2.0.2 to v2.0.3

v2.0.3 fixes L1 FTS recall failures on unmigrated databases, WAL data visibility issues, and reliability of the `/capture` gateway endpoint.

Upgrade steps:

1. Replace the binary
2. Restart `ams-gateway.service` (triggers `wal_checkpoint(TRUNCATE)`, flushes stale WAL data into the main DB file)
3. Run `asuna-memory rebuild` to backfill vector embeddings for turns previously captured without embeddings
4. Run `asuna-memory doctor` to verify

**v2.0.3 Changelog:**

🔴 **Critical Fixes**

- **L1 FTS column mismatch**: SQL referenced `confidence_score` (REAL, P3 migration column) which may not exist on unmigrated databases, causing `"no such column: bm.confidence_score"` errors. All queries now use the always-present `confidence` (TEXT) column with `CASE` mapping (`'high'`→1.0 / `'medium'`→0.5 / `'low'`→0.25). Affects L1 FTS recall, chain queries, retrieval fallback ordering, and batch search.
- **WAL never checkpointed**: `Db::open()` now executes `PRAGMA wal_checkpoint(TRUNCATE)` on startup, flushing WAL data accumulated by the long-running gateway process into the main DB file. This fixes external tools (`asuna-memory sql`, MCP serve subprocess) seeing stale/empty tables despite data being present in the WAL.

🟡 **`/capture` Gateway Endpoint Overhaul**

- **Transaction atomicity restored**: Session + turns INSERT wrapped in `unchecked_transaction()`, preventing half-written state on mid-operation failure
- **Vector embedding generation**: `/capture` now generates turn embeddings via `embed_document()` (Document task prefix) and writes to `vec_turns`, enabling L0 vector search for gateway-captured turns
- **Embedder lock optimization**: Lock acquired once outside the turn loop instead of per-turn, reducing contention on concurrent requests
- **JSONL archival**: Turns are now appended to JSONL files (using `OpenOptions::append`) for archival and `rebuild` compatibility, matching the `save_session` MCP path
- **Error visibility**: `vec_turns` insert failures and JSONL write failures now produce `tracing::debug` / `tracing::warn` log entries instead of silent discard
- **TOCTOU-safe JSONL creation**: Uses `file.metadata().len()` after opening instead of `path.exists()` before, eliminating the race window

🔵 **Code Quality**

- `confidence_text()` extracted to `memory/mod.rs` (was in `chain.rs`), reducing cross-module coupling
- `parse_timestamp()` helper deduplicates timestamp parsing (was repeated 3× in capture)
- Preview length now uses `config.conversation.preview_length` instead of hardcoded 500

---

### Upgrading from v1.3.0 to v1.3.1

v1.3.1 fixes 6 known bugs from v1.3.0 and adds automatic model downloading plus several CLI safety tools.

Upgrade steps:

1. Replace the binary
2. Run `asuna-memory doctor --fix` to repair any DB/.md inconsistencies
3. Run `asuna-memory model-download` to download the embedding model (if not placed manually)
4. Run `asuna-memory doctor` to verify everything is OK

**v1.3.1 Changelog:**

🔴 **Critical Fixes**

- **Embedding dimension error**: tarball version outputs 10 dims instead of 768. Fixed to prefer `sentence_embedding` output (2D pooled), falling back to `last_hidden_state` + masked mean pooling
- **rebuild_index timeout**: MCP `rebuild_index` now runs asynchronously in background; new `rebuild_status` tool to query progress, no longer blocks until timeout
- **DB/.md desync**: Growth layer writes reordered to SQLite FIRST → .md LAST; added `reconcile_check` / `reconcile_fix` and `doctor --fix` repair command

🟡 **New Features**

- **`model-download` CLI**: Downloads EmbeddingGemma model (~300MB) from GitHub Release Assets, replacing manual placement
- **`delete-turn` CLI**: Safely deletes a turn (auto-cleans FTS + vector indexes, solves `tokenize_zh` UDF missing in external tools)
- **`sql` CLI**: Read-only SQL queries (in-process UDF available)
- **`doctor --fix`**: Automatically repairs DB/.md inconsistencies
- **`rebuild_status` MCP tool**: Query async rebuild progress
- **`graph` config detection**: `doctor` warns when `graph` section is missing from config.json

🔵 **Quality Improvements**

- `memory_update` / `memory_remove` now correctly pass `session_id` to audit log
- Removed 3 unused dependencies (`thiserror`, `reqwest`, `uuid`), net reduction of ~40 transitive crates
- Removed dead code modules (`download.rs`, `id.rs`) and 6 zero-call methods
- `server.rs` serialization failure no longer panics (falls back to internal error JSON)
- Magic numbers centralized (`MS_PER_DAY`, `JSONRPC_VERSION`)

---

### Upgrading from v1.2.1 to v1.3.0

v1.3.0 adds a **graph memory layer** (the third layer) alongside the fact and growth layers. The fact and growth layers are untouched; existing data remains fully compatible.

Upgrade steps:

1. Replace the binary
2. On first launch `init_schema` automatically creates the `entities` + `relations` tables
3. Run `asuna-memory doctor`, expect:
   - `Graph: ENABLED (0 entities, 0 relations)`

No `rebuild` required: the graph is accumulated by the agent; rebuild has no meaning for graph data.

**v1.3.0 Changelog:**

🟢 **New: Graph Memory Layer**

- Two new tables (`entities`, `relations`) added to the same SQLite database — zero new dependencies
- 5 new MCP tools: `graph_assert` / `graph_neighbors` / `graph_path` / `graph_link_entity` / `graph_prune_dangling`
- canonical normalization (lowercase + trim + whitespace fold); no fuzzy or semantic merging
- `save_session` returns a `graph_pending` soft reminder listing turn_ids not yet referenced by the graph
- `doctor --verbose` shows graph coverage and dangling-reference diagnostics
- No LLM calls: graph content is asserted by the agent; no optional rule-based extraction was introduced

🟡 **API Surface**

- `Config.graph.enabled` / `Config.graph.remind_on_save` (serde defaults — zero migration for old configs)
- When `graph.enabled = false`, all graph MCP tools return `"graph disabled in config"`
- Binary size unchanged (no new crates)

---

### Upgrading from v1.2.0 to v1.2.1 (Strongly Recommended)

v1.2.1 is a **security and quality hardening** release that closes 1 Critical-severity **path traversal** vulnerability and several data-correctness issues. All users should upgrade as soon as possible.

```bash
# 1. Replace the binary

# 2. Rebuild index — query/document prefix split means new vectors recall noticeably better
asuna-memory rebuild

# 3. Verify (new fields surfaced)
asuna-memory doctor
# Expected:
#   版本: v1.2.1
#   外键约束: ON
```

**v1.2.1 Changelog:**

**🔴 Critical Fixes:**

- **Path Traversal**: `memory_write` / `memory_update` / `memory_remove` no longer trust the `target` argument as a path component. A strict whitelist (`memory` / `user`) is enforced, blocking `../../foo` style escapes.

**🟠 Important Fixes:**

- **EmbeddingGemma prefix separation**: Save/rebuild paths now use the `title: none | text:` (Document) prefix; search-query path uses `task: search result | query:` (Query). The two no longer share the query prefix, so vector recall quality is significantly better — **`rebuild` after upgrade is strongly recommended**.
- **JSONL/SQLite atomicity**: `save_session` is now _DB tx → commit → write JSONL_, with any tx error triggering automatic `ROLLBACK`. The old "JSONL written, DB half-written" residue state is eliminated.
- **LIKE wildcard injection**: `memory_update` / `memory_remove` SQLite `LIKE` clauses use `ESCAPE '\\'` and escape `% _ \`. Operations are also now **entry-level (§-separated)** to avoid silent edits of unrelated entries.
- **§ separator robustness**: Removing several adjacent entries no longer leaves `§§§`; removing the last entry leaves only the metadata header; removing the first no longer leaves a leading `\n§\n`.
- **Chinese long-content panic**: Audit-log content truncation switched from byte slicing to `chars().take(N)` — multi-byte characters can no longer panic.
- **Foreign keys**: `PRAGMA foreign_keys = ON` is now default to prevent dangling `session_id` in `turns`.
- **Strict save_session validation**: missing `timestamp` / `role` / `content` is rejected; `role` must be one of `user` / `assistant` / `tool_call` / `system` (no silent fallback to `user`).

**🟡 Minor Improvements:**

- **Dynamic ONNX padding**: tokenizer no longer pads to a fixed 2048; pads to the batch max instead, 5–20× faster for short previews.
- **Credential regex caching**: 5 credential regexes compiled once via `OnceCell`, no per-scan recompilation.
- **Model download integrity**: streams to `.partial` temp file, validates `Content-Length`, atomic rename — interruptions can no longer leave a half-downloaded file mistakenly treated as complete.
- **doctor enhancements**: surfaces version / foreign-keys / embedding dimensions.
- **Config wiring**: `conversation.preview_length` / `search.default_top_k` / `search.search_mode` / `memory.security_scan` now actually take effect.
- **e2e tests wired in**: 6 end-to-end tests (save-then-search, overwrite, delete residue, rebuild consistency) lifted from an orphan file into the test suite.
- **Dead column removed**: `turns.embedding BLOB` dropped from schema (vectors always live in `vec_turns` virtual table).
- **Dependency cleanup**: removed unused `indicatif`; added `once_cell` / `tempfile (dev)`.

> Note: the legacy `turns.embedding` column persists in pre-existing DBs (SQLite has no automatic column drop). It is unused and harmless.

---

### Upgrading from v1.1.4 to v1.2.0

v1.2.0 is a **reliability and security hardening** release, fixing 2 Critical data consistency issues and 8 Important functional defects.

```bash
# 1. Replace the binary

# 2. Rebuild index to apply char_count fix (bytes → characters)
asuna-memory rebuild

# 3. Verify
asuna-memory doctor
```

**v1.2.0 Changelog:**

**🔴 Critical Fixes:**

- **Transaction Safety**: All database writes in `save_session` and `rebuild` are now wrapped in `BEGIN IMMEDIATE ... COMMIT` transactions, preventing half-written inconsistent state on process crash

**🟡 Important Fixes:**

- **Streaming Model Download**: Large model files no longer loaded entirely into memory; uses streaming `io::copy` to disk, avoiding OOM in memory-constrained environments
- **char_count Correction**: `turns.char_count` field now stores Unicode character count instead of UTF-8 byte count (Chinese content was inflated 3x)
- **unsafe FFI Documentation**: Complete SAFETY comments and ABI compatibility notes added to the sqlite-vec extension registration `transmute`
- **Growth Layer update() Fix**: Replacement now operates on body only, preventing accidental metadata header modification; auto-updates timestamp; syncs changes to SQLite `bounded_memory` table
- **Growth Layer remove() Fix**: Delete operations now sync to SQLite `bounded_memory` table; `list_entries()` and `verify_provenance()` no longer return deleted entries
- **Query Optimization**: `list_entries()` merged duplicate queries for the same session_id
- **MCP Error Handling Documentation**: tools/call `content + isError` error format documented with MCP protocol spec reference

**🟢 Minor Improvements:**

- **Empty turns validation**: `save_session` validates non-empty turns before parsing, returning a friendly error instead of timestamp parse failure
- **Timestamp safety**: `unix_ms_to_iso()` uses epoch fallback for invalid timestamps, eliminating potential panics
- **Deprecated db_path field**: `db_path` in `config.json` marked as deprecated (actual DB path determined by `profile_db_path()`), backward compatible

---

### Upgrading from v1.1.3 to v1.1.4

v1.1.4 fixes a regression where the vector index could drop to zero after a `rebuild` command in certain environments, and optimizes rebuild performance.

```bash
# 1. Replace the binary

# 2. Rerun rebuild to restore potentially missing vector indices
asuna-memory rebuild
```

**v1.1.4 Changelog:**

- **Vector Index Regression Fix**: Resolved a silent failure in SQLite `vec0` virtual table writes caused by read/write cursor concurrency conflicts during `rebuild`.
- **Rebuild Performance Optimization**: Consolidated the query paths for FTS and vector index rebuilding, reducing DB IO by 50% and improving speed for large datasets.
- **Improved Diagnostics**: Replaced silent error suppression with proper `warn!` logging for better observability during the index reconstruction process.

---

### Upgrading from v1.0.x to v1.1.0

v1.1.0 fixes the vector database not being populated. After upgrading, rebuild the index to backfill vector data:

```bash
# 1. Replace the binary

# 2. Rebuild index (rebuilds both FTS and vector index)
asuna-memory rebuild

# 3. Verify
asuna-memory doctor
# Expected output includes:
#   索引统计: 10 会话, 24 轮对话, 24 个向量
```

**v1.1.0 Changelog:**

- `rebuild` now generates int8 embeddings for all turns and writes them to the `vec_turns` table
- `save_session` / `import` automatically generate vectors when the embedding model is available
- `doctor` now shows the vector index count
- All write paths (save / import / rebuild / MCP) share a unified embedding pipeline
