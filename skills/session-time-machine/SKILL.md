---
name: session-time-machine
description: Use when digging through past agent sessions and conversation transcripts across harnesses (Hermes, OpenCode, Cline, Codex, Antigravity, Omp, Pi).
---

# Session Time Machine

A single, deterministic CLI (`scripts/sessions.py`) that inspects, searches, filters, and exports **complete** AI conversations from every installed harness. It normalizes each harness into one row shape, then runs every command through a shared filter + printer layer, so behavior is identical whether you're reading Hermes or Antigravity. Read-only everywhere (every DB is opened `mode=ro`).

## Quick start
`S` is the skill's own script — resolve it relative to this `SKILL.md` (the path
differs per agent: `~/.claude/skills/session-time-machine/`, `.agents/skills/…`, etc.).
```bash
S=./scripts/sessions.py          # from the skill directory
python3 $S hermes --list 20
python3 $S hermes --peek <ID>                 # size + fidelity; streams, does not load
python3 $S hermes --tail <ID> 20              # last rows only (no full load)
python3 $S hermes --chunks <ID> 8             # map a big session into 8 bounded reads
python3 $S hermes --jsonl <ID> | head -40     # lossless, content=null where lost
python3 $S hermes --md <ID>                   # full, for read_file(offset=N)
```
Tests: `python3 scripts/test_sessions.py` → **335 checks** (live: 329 pass) · **332/332**
(fixture corpus, `tests/run_fixtures.sh`, what CI runs). Re-run after any harness change.
The 6 live failures are **environment gaps, not reader bugs**: five omp assertions on a box
whose only omp sessions carry no tool calls, and one agy usage-ratio assertion. Each
reproduces identically on the pre-change script. (The seventh — an indexed-search miss on a
session newer than the index — was a real bug and is fixed: see *The search index*.)

## Normalized row (one shape for every harness)
```
{role, seq, ts, epoch, kind, tag, content|null, reasoning_chars, tool_names,
 tool_call_id, model, provider, is_error, attachments, unrecovered[], ...}
```
`kind` ∈ `message | tool_call | tool_output | reasoning | empty | lifecycle | error | attachment`.
`content` is **always** the verbatim string or `null` (never `""`, never invented).

`role` follows the harness's own convention, consistently across all seven: `user` = the human, `assistant` = the model's own prose/reasoning/tool_call, `developer` = injected system context, `system` = lifecycle/error rows, **`tool` = every `tool_output` row**. A tool result is never `role=assistant` — that mislabel makes a transcript read as if the model had narrated the tool output.

### The one hallu­ci­nation trap the tagger prevents
An assistant turn that invoked tools has `content==null` (its payload is the tool call, not prose). The tagger labels it instead of leaving a blank `[assistant]` line:
- `[ok]` — real message content.
- `[tool-call-step]` — assistant invoked tools; prints the real function name parsed from `tool_calls` (OpenAI+Anthropic shapes).
- `[tool-output]` — tool result.
- `[thinking:N — CoT, not the reply]` — reasoning/CoT is labeled and must not be read as the reply.
- `[empty: … — DO NOT FABRICATE]` — content/tool_calls/reasoning/api_content all absent: genuinely unrecoverable, `content=null`.
- `[lifecycle]` — harness bookkeeping (Codex `world_state`/`turn_context`, Agy run steps); hidden by default, shown with `--include-lifecycle`.
- **context state** (Hermes) — every row carries one of three states, in the `tags` field of `--json`/`--jsonl`:
  - `live` — the row is in the model's live context right now.
  - `compacted` — the row was **superseded by a context compaction**. Its content is still in the database, but the model no longer sees it; a summary replaced it.
  - `retained` — older row, kept, not compacted, just outside the current window.

  This matters when reading a long session: a compacted session is **not** a straight-line conversation of what the model had in context. `--context live` shows only what the model currently sees; `--context compacted` shows only what it no longer sees. `--peek` prints the split.

## The search index (`--reindex`)
`--search` used to be a linear scan of every session file in every harness. On this box that is 264,738 rows across the sqlite stores plus 5.8 MB of JSONL, and a search took **8.8 seconds**.

`--reindex` builds a local FTS5 index at `~/.cache/session-time-machine/index.db` (override with `STM_INDEX_DIR`). The same search then takes **0.55 seconds** — 16x faster.

The rules that keep it honest, each one added because a test caught the opposite:
- **The index is a cache, never a source of truth.** It stores the *redacted* text, so it cannot become a plaintext copy of your transcripts. Deleting it loses nothing; the search falls back to the scan.
- **An incomplete index is never used.** `--index-limit` (or `STM_INDEX_LIMIT`) builds a partial index, and a partial index would silently *lose* results — so it is marked incomplete and searches use the scan instead. `--index-status` says which you have.
- **It is tied to the corpus it was built from.** The harness data roots are fingerprinted into the index; if they change (a fixture directory, a different db), the index does not describe what you are searching, so it is not used.
- **The rebuild is incremental.** Each row carries a fingerprint; only changed rows are re-indexed. A second run over an unchanged corpus re-indexes almost nothing. Agy sessions are the exception — their transcripts are live-appended, so their rows do change.
- **FTS5 tokenizes, the scan does substring matching.** So the FTS5 match is only a *candidate* set; the authoritative substring check runs inside the index. The index can make a search faster, never change what it finds.
- **Freshness is checked on every search, not just at build time.** "complete" only ever meant "covered the whole corpus *when it was built*". The build stores a cheap watermark (`meta.stamp`: store maxima + a timestamp). A search compares it back: Hermes/OpenCode append-only rowid ranges find appended messages, and a small registry/mtime scan finds in-place edits and file-based harnesses. Those sessions are re-read from source and their index rows are **ignored** — a rewrite or deletion since the build must not survive as a hit. More than 50 changed sessions (or an unreadable one) falls back to the full scan: a delta that big is not a delta.
- **An empty FTS result is not "no matches".** It triggers the authoritative scan whenever the stamp is missing (index from an older version), a probe failed, a changed session could not be re-read, or the build skipped a session as too large. That last case mattered: a query for text written after the last reindex used to print "no matches" instantly — the early `return` fired before the scan could run. `--index-status` now reports *NO WATERMARK*, *STALE — N sessions changed / M too large to index*, *INCOMPLETE*, or *complete and up to date*.

`STM_NO_INDEX=1` forces the linear scan, which is also what you want if you distrust the index.

### One vocabulary for counts

`rows`, `messages` and *window rows* are different granularities of the same session — they
must never share one label:

| Where | What the number means |
|---|---|
| `--peek` / `--json` `counts` / fidelity | **rows in the whole session** (every tool call, tool output and reasoning line is its own row) |
| `## TRANSCRIPT` / `## TAIL` / `## PREVIEW` header | **rows in this view** — a window when `N` was given; the header tally is recomputed on the printed window, so it cannot say "2 rows" beside a session-wide dict |
| `--chunks` map column | **messages** for Hermes/OpenCode (the chunk unit), **rows** for file-based harnesses that can only plan over rows |
| `## CHUNK` / `## TAIL` detail | rows in that slice |

`counts()` uses the key `rows`, never `msgs`. `stm ls` still prints `msgs:` because that one
really is the harness's raw `message_count` column.

## Inspecting without reading (`--summary`, `--diff`)
`--summary ID` prints the shape of a session: row count, content and reasoning size, a role/kind breakdown with percentages, the tool-usage histogram, the fidelity verdict, and the opening prompt plus the closing answer. It is computed from row metadata, so it never puts the transcript in your context. On the 2,898-row sample session the summary is ~1.5 KB against a 2.8M-char transcript.

`--diff ID_A ID_B` compares two sessions of the same harness:
- **STRUCTURE** — rows, kind breakdown, content chars, with deltas.
- **TOOL USAGE** — every tool whose call count differs.
- **MODIFIED TOOL CALLS** — the tools called in *both* sessions but with *different arguments*. The argument hash ignores the volatile call ids, so the same call with a new id is not a modification. (Grouping by tool, not by arghash: two different sessions almost never share an arghash, so listing those said nothing.)
- **PROMPT DRIFT** — the human's own messages compared: whether the opening intent changed, and the first message where they diverged. Harness-injected rows are skipped, as in the handoff pack.

## Reading a big session in pieces (`--tail`, `--chunks`, `--chunk`)
Every verb used to cost the same: `--peek` on a 34 MB opencode session took 118 MB of RAM
and 0.7 s because it built the whole row graph to count it. Three reads now avoid the load:

- **`--tail ID N`** walks messages **backwards** in small streamed pages and stops once N
  rows exist, so cost is set by N, not by the session (34 MB session: **32 MB / 0.11 s**,
  was 118 MB / 0.72 s). It prints a stderr line saying it read a window, because its counts
  then describe the printed rows, not the session. `--peek` has session-wide counts.
- **`--peek ID`** streams the rows through a tally and drops them (`_StreamStats`). Same
  numbers as a full load (pinned by a test), **37 MB / 0.25 s** on the same session.
- **`--chunks ID N`** prints the map without loading content; **`--chunk ID I/N`** loads
  exactly one slice (**~38 MB / 0.2 s** each).

A chunk is a contiguous **message** range, never a split message (its parts belong to it),
and boundaries balance *raw bytes*, so chunks cost about the same even when the session is
dominated by a few enormous tool outputs. Planning reads only `length()` in SQL — no JSON
parsing, no content materialized:

```
## CHUNKS ses_fd1808… | harness=opencode | 8 chunk(s) | 587 messages | 34.2 MB raw
    #  messages      from -> to                           raw  read it with
    1  0-94          08-23 17:31 IST -> 08-23 20:03 IST   4.6 MB  stm opencode --chunk ses_… 1/8
    ...
    8  518-586       08-24 18:39 IST -> 08-26 00:36 IST   4.0 MB  stm opencode --chunk ses_… 8/8
```

Rules that make it usable rather than approximate:
- **Chunked reading is lossless.** A test reads every chunk back and compares it to a full
  load: all 1607 rows of the 34 MB session are identical (only `seq` is window-local).
- **The map is reproducible.** `--chunks ID N` and `--chunk ID I/N` compute the same
  boundaries from the same data, so the `I/N` printed in the map is the one to ask for.
  That is also why `--chunk` refuses row filters: a filter changes which rows exist, and
  the boundaries would move under the reader.
- **It says when it had to give you fewer chunks.** One message that is most of a session
  cannot be split, so asking for 8 can yield 1 — the map prints the real count.
- **Sized to the reader, not guessed by the tool.** A small-context agent asks for more
  chunks; a large-context one asks for fewer. `--chunk-size BYTES` derives the count and
  lets `--chunk` take a bare `I`.
- **Native where the data allows it.** opencode v2 and hermes plan and read from SQL
  windows. File-based harnesses (cline/codex/agy/omp/pi) have one transcript file per
  session and no row window, so they plan over loaded rows — the size gate applies there.
  Legacy-schema opencode sessions also use the full-load path (they are old and small).

## The handoff pack (`--handoff`)
When a session dies and you need to start a new one that knows what you were doing, `--handoff` builds one block of text to paste into the fresh session:

```
# HANDOFF - hermes session <id>
- source / session size / context split / tail token count
## LAST INTENT     the human's own last request
## IN PROGRESS     tool call batches that never got a result
## TAIL            the last N rows, token-budgeted, tail-preserving
```

Two things it gets right that a naive tail would not:
- **The last intent is not the last user message.** In a compacted session the last user rows are Hermes' own `[CONTEXT COMPACTION ...]` notices. Seeding a new session with one of those is useless, so injected rows are skipped — but if every user row is injected, the pack still reports the last one and says so.
- **Unfinished tool calls are found by batch, not by row.** One assistant message with N tool calls becomes N consecutive `tool_call` rows sharing a call id, and their results come *after* the run of calls. A batch is finished if tool_output rows follow it before the next message.

The tail is token-budgeted (`--handoff-budget`, default 4000) and keeps the **end** — the question is "what happened before it died". The whole pack goes through the same redaction and the same untrusted-content fence as `--transcript`, because it is a transcript excerpt.

## Commands (all harnesses)
```
harness = hermes|opencode|cline|codex|agy|omp|pi|all
python3 $S <harness> --list [N]
python3 $S <harness> --peek ID
python3 $S <harness> --transcript ID [N] | --tail ID N | --preview ID [N]
python3 $S <harness> --chunks ID N | --chunk ID I/N | --chunk-size BYTES
python3 $S <harness> --md ID | --jsonl ID | --json ID
python3 $S <harness> --export ID --out FILE --format md|jsonl|json|txt
python3 $S <harness> --search TERM
python3 $S <harness> --path ID        # raw file/db on disk
python3 $S all --harnesses            # detected harnesses + counts + storage
python3 $S all --logs N               # agy run logs only
```
`all --list` and `all --search TERM` fan out across all seven harnesses. Unsupported combos exit non-zero with a message instead of silent no-ops.

### The human verb layer (`stm` on PATH)
`install.sh --cli` symlinks this script to `~/.local/bin/stm`, which accepts ergonomic verbs instead of flags. Same engine, same output — prefer `stm` when driving a terminal, `$S <harness> --flag` when the canonical form is clearer.
```
stm ls [N]              stm peek <id|last>      stm cat <id|last>
stm tail <id|last> [N]  stm preview <id|last>   stm search <query>
stm chunks <id|last> N  stm chunk <id|last> I/N stm chunk <id> I --chunk-size BYTES
stm summary <id|last>   stm diff <id1> <id2>    stm handoff <id|last>
stm path <id|last>      stm harnesses           stm version
stm status              stm reindex             stm completion bash|zsh|fish
```
Prefix a harness to scope it: `stm codex tail last 5`. Bare `stm` == `stm ls 10`.

### Session-id resolution
- **`last`** (aliases `@last`, `latest`, `-1`) resolves to the newest session, globally or within the given harness. It honours `--source`, so it never returns a session `stm ls` would have hidden (default scope excludes `cron`; use `--source cron` / `--source all`).
- **Prefixes** work when unique. A prefix matching two sessions exits **2** as ambiguous — never a coin flip. Pass ≥8 chars or a full id.
- **A miss exits 2** with `error: no session matching '<id>'` on stderr and empty stdout, for every id-taking verb. Never assume a zero-message session means success. `stm codex peek <hermes-id>` is a miss, not a cross-harness fallback.
- **A session too big to load exits 3**, `out of memory during the load` exits 4 — both with a message on stderr and empty stdout, never a traceback. `STM_MAX_SESSION_MB` (default **100**, `0` disables) is the pre-load size gate: it refuses a session whose raw data is bigger instead of inflating it in RAM. The gate guards **loading only** — `--peek`, `--tail`, `--chunks` and `--chunk` deliberately still work on a refused session (that is what the gate is for), and the exit-3 message says so. `--path` still works too. An individual chunk larger than the limit also exits 3, naming the chunk. This exists because one 486 MB cline transcript took an embedded caller's whole service down three times; see the gotcha below.
- `@session:<harness>/<id>` and `<harness>/<id>` are accepted (the form `--handoff` emits).

## Composable filters (AND semantics; applied before printing)
Filters SELECT rows only — they never mutate a row, so a surviving row is identical with or without filters. Active filters are reported on stderr; stdout stays machine-parseable.
```
--no-tools            drop tool_call/tool_output rows
--reindex             update the local FTS5 search index (incremental)
--reindex-force       rebuild the search index from scratch
--index-status        what is in the search index
--index-limit N       index at most N sessions per harness
--summary ID          session shape, token footprint, tool usage --
                      without reading the transcript
--diff ID_A ID_B      compare two sessions: structure, modified tool
                      calls, prompt drift
--handoff ID          build a handoff pack: last intent, unfinished
                      tool calls, and a token-budgeted tail, ready to
                      seed a fresh session
--handoff-budget N    token budget for the handoff tail (default 4000)
--handoff-tail N      max rows considered for the tail (default 40)
--chunks ID N         map a session into N message-range chunks (no load)
--chunk ID I/N        print chunk I of N (one bounded read)
--chunk-size BYTES    target raw bytes per chunk; --chunk then takes I
--context live       hermes: only the rows in the model's live context
--context compacted  hermes: only the rows compacted away (content kept)
--include-lifecycle   un-hide [lifecycle] rows (default: hidden)
--role user,assistant,...      keep roles
--kind message,tool_call,...   keep kinds
--model <substr>    --provider <substr>   substring match on the row's model/provider
--contains <text>    case-insensitive substring over content + reasoning
--tool <name>        keep tool_call/tool_output rows that invoked <name>
--errors             keep only is_error rows
--since DAYS --until DAYS --date YYYY-MM-DD   epoch-based, IST (host) time
--clip N             truncate each text row to N chars with an explicit "… [+M clipped]" marker (default: no clipping — full fidelity)
```
Date filters use `epoch`, normalized per harness (Hermes seconds, OpenCode milliseconds, Codex/session_meta timestamps, Agy step idx→file mtime). `--no-tools` and `--include-lifecycle` are honored on **every** output path (transcript/tail/preview/md/jsonl/json/export). `--peek` always reports the full counts (it is a summary, not a transcript).

## Data roots (env-overridable)
Each harness's data root can be overridden, which is what lets the test suite run
against a fixture corpus instead of live data:
`STM_HERMES_DB`, `STM_OPENCODE_DB`, `STM_CLINE_DB`, `STM_CODEX_DIR`, `STM_AGY_BRAIN`,
`STM_AGY_DIR`, `STM_OMP_SESSIONS`, `STM_PI_SESSIONS`. See `tests/run_fixtures.sh`.

Load safety: `STM_MAX_SESSION_MB` (default `100`, `0` disables) is a pre-load size
gate — a session whose raw data is bigger is refused with exit 3 rather than
inflated in RAM. It applies to every path that loads a whole session, including
the linear search fallback and one oversized chunk. Streaming verbs (`--peek`,
`--tail`, `--chunks`, `--chunk`) and `--path` still work on a refused session.

`STM_MAX_SNAPSHOT_MB` (default `1024`, `0` disables) caps the other copy: when a
database is locked by a live writer, `ro()` falls back to copying it into `/tmp`.
That fallback is O(file) on disk and I/O, so past the cap it now fails with a
reason instead of duplicating a multi-GB file for a read that may need five rows.

## Harness coverage (verified 2026-10-22)
| Capability | Hermes | OpenCode | Cline | Codex | Agy | Omp | Pi |
|---|---|---|---|---|---|---|---|
| list / peek | ✅ | ✅ | ✅ | ✅ | ✅ (+ `--logs`) | ✅ | ✅ |
| complete transcript | ✅ | ✅ | ✅ | ✅ | ✅ (plaintext `transcript_full.jsonl`) | ✅ (event-sourced jsonl) | ✅ (same format) |
| `--no-tools`, `--role`, `--model`, `--errors` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| search | ✅ (content+tool_calls) | ✅ (`part.text` **and** v2 inline content) | ✅ | ✅ (rollout text) | ✅ (plaintext transcript) | ✅ (raw line scan) | ✅ (same) |
| export md/jsonl/json/txt | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| fidelity report | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Chunked reading (`--chunks`/`--chunk`) is native for Hermes and opencode v2 (SQL windows);
for the file-based harnesses it plans over loaded rows, so the load gate applies there.

- **Hermes** — `~/.hermes/state.db` (epoch **seconds**). `api_content` recovered for interrupted responses (tagged `[empty: … response interrupted …]`); never fabricated.
- **OpenCode** — `~/.local/share/opencode/opencode.db` (epoch **ms**). **TWO schemas live in that one file**:
  - **v1 (legacy)** — `session` / `message` / `part`. `message` is metadata, `part` is one content row each. `--search` queries the `part` table (`json_extract(data,'$.text')`), which the prior version searched `message.data` (metadata-only → always empty). Model parsed from `session.model` JSON.
  - **v2 (opencode ≥ 1.19)** — `session_v2` (registry) + `session_message` (messages, **parts stored inline** in `data.content`). A v2 tool part is `{type:"tool", name, state:{status,input,content:[{type:"text",text}]}}` — the tool NAME is `name`, not `tool`, and the OUTPUT is `state.content[]`, not `state.output`. A reader that only knows v1 sees **none** of the sessions created since the upgrade: they do not list, do not load, and are skipped by the search index. Both schemas are read; v2 rows are tagged `[v2]` in `--list`. `session_part` is used to fill gaps if a future opencode moves parts out of the inline blob.
- **Cline** — `~/.cline/data/db/sessions.db`; each session's transcript lives in an external JSON file referenced by `messages_path`. Three recoveries: (1) `tool_result.content` (a JSON **list** of blocks) is flattened by a recursive block extractor — a prior `_block_texts` called itself on a single block dict (it only handled lists) and silently dropped every structured result; (2) tool results — Cline stores them as `role:"user"` `tool_result` blocks — are emitted as `tool_output` rows paired to their call via `tool_use_id` (previously misfiled as empty user messages); (3) per-turn `thinking` blocks are emitted as `reasoning` rows (a `think` char-count was computed then discarded) and `tool_use.input` is carried on the `tool_call` row so argument values survive.
- **Codex** — `~/.codex/sessions/*/*/rollout-*.jsonl` (Responses-API). `world_state`/`turn_context` emitted as `[lifecycle]` (hidden by default) — no longer leak as fake `[ok]` assistant messages. Session id taken from the rollout filename.
| **Agy** — Antigravity CLI keeps a plaintext, structured `brain/<convId>/.system_generated/logs/transcript_full.jsonl` (one JSON step per line: `type`/`source`/`status`, `content`, `tool_calls[{name,args}]`, `thinking`, RFC3339 `created_at`). This is the **primary** source and yields `fidelity.complete:true` (lossless: tool calls/args, thinking, status, timestamps all recovered). The per-conversation SQLite `gen_metadata` protobuf is decoded **only for metadata** — field 1→field 19 = `model_id`, and usage fields 1→4→{2 uncached-input, 3 output-incl-thinking, 5 cache-read} — reported as a session-level `session.usage` dict (these totals are not summed into the transcript rows and are clearly labeled). Per-generation blobs that fail the plausibility gate (missing input/output fields) are counted out, never summed, and surfaced as `session.usage.gen_skipped` so nothing is silently lost. The DB `step_payload` protobuf is a **fallback** only when a brain transcript is absent (then `fidelity.complete:false`), disclosed as protobuf-string-extracted, never schema-decoded.
- **Omp / Pi** — [Pi](https://github.com/earendil-works/pi) (badlogic/pi-mono) and [OMP](https://github.com/can1357/oh-my-pi) (a fork of Pi) share a session format: `~/.omp/agent/sessions/<project>/<ISOts>_<uuid>.jsonl` (OMP) and `~/.pi/agent/sessions/<project>/<ISOts>_<uuid>.jsonl` (Pi). The file is **event-sourced** — every line is an event with `id`/`parentId`. `message` events carry `role=user|assistant|toolResult` and a `content` list of parts (`text`/`thinking`/`toolCall`/`image`). A tool result is a *separate* `role=toolResult` message carrying the same `toolCallId` as the call, so calls and results pair exactly. `custom`/`custom_message` events (tool_execution_start, async-result, session_exit) become lifecycle/developer rows. `model_change` → model; `model_usage` → session-level usage. The `session` header holds the authoritative start time (the `title` event's `updatedAt` is the *rename* time, not the start). A tool call with no result is reported in `fidelity.unrecovered`.

## What "complete" means here
`--md` / `--jsonl` / `--json` are lossless (full bodies). `--transcript` / `--tail` / `--preview` are readable previews; use `--clip N` to make truncation explicit (otherwise transcript bodies are full). A session is flagged `fidelity.complete:false` whenever anything could not be recovered. **Precisely:** `complete` is *transcript-parsing completeness* — true iff every source record parsed and mapped to a row with no unrecoverable gap (each gap listed in `session.fidelity.unrecovered`, e.g. the two `[response interrupted]` Hermes rows, or Agy's protobuf-fallback bytes). Two things are **always separate** from `complete`: (1) session-level `session.usage` token totals (decoded from Agy `gen_metadata`, never summed into transcript rows); (2) the protobuf DB path, used only for metadata and itself flagged `complete:false` as a fallback. `content` is `null`, never invented.

## Output safety
Three guards, all on by default, all overridable:

- **Redaction** (`--no-redact` to disable) — secret-shaped substrings are scrubbed on
  the way OUT: GitHub/OpenAI/Anthropic/Google/AWS/Slack tokens, JWTs, bearer headers,
  `password=`/`api_key=` assignments, URL credentials, and secret-looking env vars.
  Placeholders (`your_key_here`, `AKIAIOSFODNN7EXAMPLE`, `${VAR}`) are left alone.
  Redaction never touches the parsed row — `content` stays verbatim in memory (that is
  the fidelity contract) — and what was scrubbed is always reported on stderr.
- **Fencing** (`--no-fence` to disable) — replayed transcripts are wrapped in an
  explicit untrusted-data banner. Tool output can contain text crafted to look like
  instructions; the fence tells the reader it is data, not commands.
- **Context budget** (`--budget N`, default 120000 chars; `--budget 0` = unlimited) —
  `--transcript`/`--md`/`--preview`/`--chunk` cap the printed body and state exactly how
  much was left out. `--json`/`--jsonl`/`--export` stay lossless.
  On **`--tail`** the budget now **clips an oversized row** instead of trimming the row
  set. `--tail N` is a promise about *which* rows (the last N), so a character budget
  must not silently change that to "the last N after dropping everything before some
  offset" — which is what it used to do, with a marker row the legend did not mention.

The budget exists because the tool's own failure mode is the one it must not cause:
a 2.8M-char dump into an agent's context is what killed the 2026-10-21 session.

## Gotchas
- **Never paste a whole `--json` dump into your context.** A single Hermes session is ~3.5 MB of JSON; two or three of those will overflow a small-context model and kill the session (this is exactly how the 2026-10-21 session died: context overflow on `kc/poolside/laguna-s-2.1:free`, auto-reset). Aggregate in Python instead — `execute_code` with `json.loads` + `Counter`, print only the summary. The same rule applies to any transcript: `--peek` first, then `--jsonl | head -40`, then `--md` + `read_file(offset=N)` for the part you actually need.
- **Time units differ:** Hermes `messages.timestamp` = epoch **seconds** (float); OpenCode = **milliseconds**. Filters derive `epoch` per-harness — never hand-merge without normalizing.
- **tz:** host is UTC; `ts` is rendered IST (`+5:30`) per `config.timezone` + `gateway.message_timestamps`. All `--since/--until/--date` filters compare on the normalized `epoch`, so tz can't drift the filter.
| **Agy schema:** the plaintext transcript's `type` field is a **closed enum** (SpecStory §3.2) — 16 values observed live: `USER_INPUT`, `PLANNER_RESPONSE`, `GENERIC`, `SYSTEM_MESSAGE`, `CHECKPOINT`, `CONVERSATION_HISTORY`, `ERROR_MESSAGE`, `EPHEMERAL_MESSAGE`, `RUN_COMMAND`, `VIEW_FILE`, `CODE_ACTION`, `GREP_SEARCH`, `LIST_DIRECTORY`, `FIND`, `INVOKE_SUBAGENT`, `MCP_TOOL`. Rows are classified from `type` + `source` (never from content sniffing): `source=USER_EXPLICIT`→user; `source=MODEL` + `PLANNER_RESPONSE`→assistant (thinking/content/tool_calls); `source=MODEL` + any other type→**tool_output**; `SYSTEM_MESSAGE`/`EPHEMERAL_MESSAGE`→developer; `CHECKPOINT`/`CONVERSATION_HISTORY`→lifecycle; `ERROR_MESSAGE`→error (`is_error`). A result is paired to its call via the type→tool map (`RUN_COMMAND`→`run_command`, `VIEW_FILE`→`view_file`, `CODE_ACTION`→`write_to_file`/`replace_file_content`/`multi_replace_file_content`, `LIST_DIRECTORY`→`list_dir`, `FIND`→`find_by_name`, `MCP_TOOL`→`call_mcp_tool`, …); `GENERIC` has no dedicated type and pairs to the oldest unmatched call. An unknown `type` is kept as a lifecycle row **and** listed in `fidelity.unrecovered` — never guessed. A brain transcript is required for full fidelity; sessions without one fall back to protobuf string-extraction (`complete:false`). Status `INVALID` (observed in the wild, not in SpecStory's docs) is treated as `is_error`.
- **Multimodal:** attachments are recorded (model/path) but their bytes are not decoded; they appear as `[attachment]` rows with metadata, not rendered pixels.
- **A bad session id exits 2, it does not print an empty session.** `_resolve_session` used to fall through and return the raw string when nothing matched, so `stm peek typo` emitted a phantom zero-message session and exited 0 — indistinguishable from a real-but-empty session to a caller. Any id-taking verb (`peek`/`summary`/`handoff`/`tail`/`transcript`/`preview`/`md`/`jsonl`/`json`/`export`/`path`/`diff`) now writes `error: no session matching '<id>'` to stderr and exits 2. Prefix matching is intentional: a 3-char id that matches two sessions exits 2 as *ambiguous*, so scripts should pass ≥8 chars or a full id. Scope matters too — `stm codex peek <hermes-id>` is a miss (exit 2), not a cross-harness fallback.
- **`last` respects `--source`, so it agrees with `ls`.** `last` resolves to the newest session *within the current source filter*, not the newest overall. Default (`--source` unset) hides `cron`, so `stm peek last` will not hand you a cron run; use `--source cron` for those or `--source all` for everything regardless. This is a fix for the earlier divergence where `--source cli last` could return an excluded cron session.
- **The installed skill copies are copies, not symlinks.** `install.sh` rsync-style copies `skills/session-time-machine/` into every agent's skills dir (`~/.hermes/skills/devops/…`, `~/.codex/skills/…`, `~/.config/opencode/skills/…`, and the rest of the `AGENTS` list). Editing the repo checkout does **not** update the copy an agent actually loads; the `stm` CLI on `PATH` is a symlink to the repo, so the two can drift. After changing the repo, either re-run `./install.sh --agent hermes-agent` or `cp -p` the touched files into the loaded copy, then diff to confirm.
- **A harness can change its schema without changing its name, and a reader that knows only the old shape fails SILENTLY.** opencode 1.19 started writing new sessions to `session_v2` + `session_message` (parts inline in `data.content`) and left the legacy `session`/`message`/`part` tables holding only the old ones. The reader still pointed at the legacy tables, so it listed nothing new, loaded nothing new, `last` resolved to a month-old session, and the FTS index skipped every session created since the upgrade — with **no error anywhere**. It looked exactly like "there are no sessions". The tell: `stm <harness> --list` newest-first should have today's date at the top. **Check the newest row's date first** whenever a harness reports nothing. Every path that touches a harness's session registry must read *all* the schemas that registry has, from ONE shared helper — a per-path `select … from session` is how the gap survives a refactor.
- **A guard on one entry point guards nothing.** The load-size gate was first written into `_get_rows`, which is where `peek`/`summary`/`tail`/`export`/the indexer all arrive — it looked complete and its docstring promised `exit 3`. But the OOM it was written for entered through `cline_search` → `_cline_rows`, a direct load that never touches `_get_rows`, so the guard could not fire on the only path that had ever crashed. Before trusting any gate, **enumerate the call sites of the primitive** (`grep -n '_cline_rows('`) and then **prove it by tripping it** (`STM_MAX_SESSION_MB=1 stm opencode --json <id>` — you should get exit 3, one stderr line, no traceback; use `--json`, not `--peek`, because `--peek` now streams and is *supposed* to succeed). Reading the diff tells you what the author intended; forcing the limit tells you what the code does. Same rule for the memory-safety exit codes: a docstring saying "exit 3" is not an `except` clause.
- **Resolving a session by loading it costs a second full load on every verb.** `_resolve_session` used to confirm an id by calling `_get_rows` and looking at the result — so `--tail 5` on a 34 MB session read and inflated the whole session once to learn it exists, then again to render. Resolution now goes through the **session registry** (`_all_session_ids`), with a load fallback only for a harness whose ids are not enumerable (codex file metadata). Corollary: any "is this id real?" check must not be implemented as a parse.
- **An optimization is only as good as its worst page.** `--tail` first walked backwards with `fetchall()` on a 64-message page. Peak memory stayed at 118 MB for `--tail 40` because one page could be most of the session's bytes — the *rows* were bounded, the *page* was not. The fix was a cursor plus a 4–16 message page and stopping the *parse* (not just the append) once N rows exist. Measure the verb you claim to have fixed, at the N values people use; a 5-row test hid this.
- **Three copies of a format loop is how half a fix ships.** The v1-vs-v2 tool-part difference (`tool`/`state.output` vs `name`/`state.content`) was fixed in the full loader and missed in the preview path, twice, because each path had its own copy of the expansion loop. Part expansion (`_oc_part_rows`), hermes row shaping (`_hermes_msg_rows`) and the counts tally (`_count_add`) now live in exactly one place; `_opencode_load`/`_hermes_rows` are thin list wrappers over the same generators the windowed readers use. When adding a windowed read, reuse the expander — do not write "basically the same" code.
- **Iterating a `set` makes output non-deterministic.** `KINDS` is a `set`, and `{k: 0 for k in KINDS}` gave `fidelity.by_kind` a different key ORDER on every process (Python randomizes string hashes). Two identical `--json` runs were not byte-comparable, which breaks diffing and golden tests. Any dict built from a set that reaches output must be `sorted()` first. It surfaced only because a golden-diff harness ran the same command twice.
- **"No results from the cache" is not "no results".** `_do_indexed_search` used to `print("no matches")` and `return` whenever FTS returned zero candidates — before the authoritative scan ran. A session written after the last reindex was invisible to search, silently, while `--index-status` still printed "complete" because that fingerprint was only checked at build time. The symptom looked like a tokenizer bug or an MCP pass-through bug; it was an early `return`. Any cache that can lag its source needs (a) a watermark checked at READ time and (b) an empty-result path that defers to the source. Reindexing masks the bug for a day; it does not fix it.
- **Same-looking numbers at different granularities are a labeling bug, even when every number is right.** `--peek` counted normalized rows, `--chunks` counted source messages, and a windowed `--transcript 3` printed a session-wide dict beside "3 rows" — three honest counts, one confusing vocabulary. Worse, the window header's dict was computed *before* the slice. Fix both: name the unit (`rows` / `messages` / *rows in this view*) and recompute counts on the rows actually printed. A count is not self-describing; the label is part of the contract.
- **Docs drift faster than the code, and the drift is always in the same direction: numbers too low, flags invented.** A 2026-10-23 audit found README advertising a `--raw` flag that never existed (the real one is `--no-redact`, stated 7 lines later), claiming `pathlib` where the code uses `os.path` 94x, showing `--since 7d` when the arg is `type=int`, test counts ~2.5x stale, and SKILL.md listing 6 harnesses with omp/pi missing plus none of the human verbs. Sweep before any release with: `grep -nE '\b(91|98|109|116)\b|--raw|pathlib|all five' README.md skills/*/SKILL.md`, and check every advertised flag exists — `for f in --path --harnesses …; do grep -q "\"$f\"" scripts/sessions.py || echo "MISSING $f"; done`. Re-run both suites and take the counts from the actual output, never from the last time you looked.

## Testing
`scripts/test_sessions.py` is data-driven: it discovers a real session per harness at runtime (including a tool-bearing one) and asserts, against the **live** databases:
- JSONL/JSON parse with no loss; `len==sum(by_kind)`; every `content` is a string or `null` (never `""`); kinds are all known.
- `--no-tools` removes exactly the `tool_call`/`tool_output` kinds and preserves every other row.
- `--role`/`--model` filters are real selections (keep matches, drop the rest).
- `--search TERM` (term derived from the session's own first user message) returns that session.
- Hermes: the `compacted`/`active` flags are surfaced per row, and the peek/fidelity report shows the live / compacted-away / retained split. A long session is typically ~10% live, ~65% compacted-away, ~25% retained — so a transcript presented without this split overstates what the model actually had in context.
- Codex: no `world_state`/`turn_context` leak by default; `--include-lifecycle` surfaces them; tool envelope present; list timestamps are dates, not raw keys.
| Agy: `fidelity.complete:true` via `transcript_full.jsonl`; model recovered from `gen_metadata` (field 1→19 `model_id`) when `settings.json` omits it; `session.usage` token fields decode to sane per-generation values (`output << input`, e.g. 31.6M uncached-input / 271M cache-read for a 4444-step session); `--search` returns the session from the plaintext transcript; `counts()` buckets sum exactly to `rows` (no double-counting of `reasoning`/`tool_output` into `a_ok`; developer rows get a `d:` bucket).
| Omp/Pi: the session jsonl is event-sourced — every line is an event with `id`/`parentId`. `message` events carry `role=user|assistant|toolResult`; content parts are `text`/`thinking`/`toolCall`/`image`. A tool result is a **separate `role=toolResult` message** carrying the same `toolCallId` as the call, so calls and results pair exactly (`tool_call` count == `tool_output` count, verified 188/188 on the live session). `custom`/`custom_message` events (tool_execution_start, async-result, …) become lifecycle/developer rows. `model_change` → model; `model_usage` → session-level usage (input/output/cacheRead/cacheWrite/cost), never summed into rows. The `session` header carries the authoritative start time — the `title` event's `updatedAt` is the *rename* time, so the title is stamped with the session start. A tool call with no result is reported in `fidelity.unrecovered`.
- Bounded reads: the tail window equals the last rows of a full load; the streamed peek
  tally equals `counts()`/`fidelity_report()`; chunk plans are consecutive, non-empty, and
  read back to the whole session with no gap and no overlap (both DB harnesses).
- Chunk CLI: map, `I/N`, out-of-range exits 2, a row filter is refused (boundaries must not
  move), `--chunk I --chunk-size BYTES` derives the count, `--tail` says it read a window.
- The size gate refuses a full load (exit 3) but **allows** `--peek`/`--tail`/`--chunks` on
  the same session, and `STM_MAX_SESSION_MB=0` lifts it; the locked-DB copy honors
  `STM_MAX_SNAPSHOT_MB` and still works when the cap is lifted.
- Ordering (epoch non-decreasing), `--clip` marker, `--export` jsonl==json message count, `all --list`/`all --search` exit 0.

Run: `python3 scripts/test_sessions.py` (live data) or `bash tests/run_fixtures.sh`
(sanitized fixture corpus — portable, and what CI runs).

## Fixture corpus
`tests/fixtures/` holds one synthetic session per harness, built to the real schema
(hermes/opencode/cline DBs, a codex rollout with the real `custom_tool_call` shape, an
agy brain transcript + `gen_metadata` protobuf, and the shared omp/pi event jsonl). The
fixture suite (318 checks) needs no harness installed and no personal data. The live
suite (321 checks) asserts the same invariants against real sessions, and skips the
fixture-id-specific bounded-read checks when those ids are not present. CI runs the
fixture suite, the installer self-test, the bash-3.2 check, and a secret scan.

`tests/captures/` holds SANITIZED REAL captures -- actual sessions, secrets
redacted, home paths and IPs masked, content trimmed, and the harness version
recorded in `VERSIONS.json`. Synthetic fixtures only pin the author's *reading*
of each format; the captures pin the format itself. CI scans them for leaks on
every push (verified against a planted one).
