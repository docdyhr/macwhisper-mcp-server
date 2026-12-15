# Live Test Log

Chronological record of end-to-end tests against the running MCP server. Append new entries at the top. Each entry pins down: what was exercised, what environment, what happened, what it proves, and anything surprising worth following up.

Format: `### YYYY-MM-DD — title`.

---

### 2026-12-15 — fastmcp 4.2.8 (Dependabot PR #58, on main) stdio handshake (no transcription)

**Exercised:** The invariant #5 and #7 gate for the `fastmcp` pin `4.2.6` → `4.2.8`, which Dependabot #58 merged without a live run. The tree was `origin/main` @ 7d7a839 (tree `a5c2fe2`), which also carries ruff 0.17.7 (#57). `initialize` + `tools/list` ran over real stdio with an MCP SDK v2 `ClientSession`, against both entry points (`macwhisper-mcp` console script and `python -m macwhisper_mcp.server`). Handshake only: no `tools/call`, no audio, no `mw` invocation. Each server got an empty private `FASTMCP_HOME`, and its env carried only `PATH`, `HOME`, `FASTMCP_HOME` and `MACWHISPER_ALLOWED_PATHS=~/Desktop`.

**Environment:** Python 3.13.13. A fresh throwaway venv built with `uv pip install -r requirements.txt -r requirements-dev.txt -e .` from that tree, not the repo `.venv/`. It held `fastmcp 4.2.8`, `fastmcp-slim 4.2.8`, `mcp 2.3.0` and `ruff 0.17.7`; `uv pip check` was clean. Default `MACWHISPER_LOG_PATH` under `~/Library/Logs/`.

**Result:** ✅

| Check | 4.2.8 (main @ 7d7a839) |
|---|---|
| `pytest -q` | 101 passed |
| `ruff check .` / `ruff format --check .` | clean / 23 files already formatted |
| Console script: `protocolVersion` / `serverInfo` / tools | `2025-11-25` / `macwhisper 4.2.8` / 7 |
| `python -m`: same | `2025-11-25` / `macwhisper 4.2.8` / 7 |
| Update notice on stderr / files written under `FASTMCP_HOME` | none / none |

Both runs listed the same 7 tools: `cancel_transcription`, `get_watch_results`, `list_allowed_paths`, `list_models`, `start_watch`, `stop_watch`, `transcribe_audio`. Stderr held only the FastMCP banner and the `Starting MCP server 'macwhisper' with transport 'stdio'` log line.

**What it proves:** 4.2.8 keeps the MCP surface and the no-network startup (`test_server_startup_opens_no_network_connection` is in the suite above). 4.2.8 now serves requests without a handshake on stateless stdio; both clients here completed `initialize` first, so that path did not run. The 4.2.7 resource-URI and OAuthProxy changes and the 4.2.8 proxy-token and `enabled=False` metadata changes touch features this server does not use (it registers tools only, with no auth).

**Not covered:** No `tools/call` and no live transcription.

### 2026-12-02 — fastmcp 4.2.6 (Dependabot PR #52) stdio handshake, combined with #51 and #53 (no transcription)

**Exercised:** The invariant #5 and #7 gate for the `fastmcp` pin `4.2.3` → `4.2.6`. The tree was `origin/main` @ a829df1 with three PR heads merged in: #51 (`github/codeql-action` 4.39.5), #52 (fastmcp 4.2.6, head 548a75b) and #53 (ruff 0.17.6 plus its pre-commit `rev:` companion, tree 61cc826). That gives the tree the three merges produce, tree `6f11042`. `initialize` + `tools/list` ran over real stdio with an MCP SDK v2 `ClientSession`, against both entry points (`macwhisper-mcp` console script and `python -m macwhisper_mcp.server`). Handshake only: no `tools/call`, no audio, no `mw` invocation. Each server got an empty private `FASTMCP_HOME`, and its env carried only `PATH`, `HOME`, `FASTMCP_HOME` and `MACWHISPER_ALLOWED_PATHS=~/Desktop`.

**Environment:** Python 3.13.13. A fresh throwaway venv built with `uv pip install -r requirements.txt -r requirements-dev.txt -e .` from the combined tree, not the repo `.venv/`. It held `fastmcp 4.2.6`, `fastmcp-slim 4.2.6`, `mcp 2.3.0` and `ruff 0.17.6`; `uv pip check` was clean. Default `MACWHISPER_LOG_PATH` under `~/Library/Logs/`.

**Result:** ✅

| Check | 4.2.6 (combined tree) |
|---|---|
| `pytest -q` | 101 passed |
| `ruff check .` / `ruff format --check .` | clean / 23 files already formatted |
| Console script: `protocolVersion` / `serverInfo` / tools | `2025-11-25` / `macwhisper 4.2.6` / 7 |
| `python -m`: same | `2025-11-25` / `macwhisper 4.2.6` / 7 |
| Update notice on stderr / files written under `FASTMCP_HOME` | none / none |

Both runs listed the same 7 tools: `cancel_transcription`, `get_watch_results`, `list_allowed_paths`, `list_models`, `start_watch`, `stop_watch`, `transcribe_audio`.

**What it proves:** 4.2.6 keeps the MCP surface and the no-network startup (`test_server_startup_opens_no_network_connection` is in the suite above). 4.2.5 serves `subscriptions/listen` by default, but only on `2026-07-28` connections, and both handshakes negotiated `2025-11-25`. 4.2.6 removes Authlib from fastmcp's dependencies; this server never imported it. The rest of 4.2.4 to 4.2.6 changes OAuth, OpenAPI, proxy, client and events code that a stdio-only server without auth does not reach.

**Not covered:** No `tools/call` and no live transcription. A client that negotiates `2026-07-28` would get listen streams; no such client was tried.

### 2026-11-24 — fastmcp 4.1.8 (main) and 4.2.3 (Dependabot PR #47) stdio handshake (no transcription)

**Exercised:** The invariant #5 and #7 gate for two pins. One was `4.1.8`, already on `main` @ fb7e0d4 since Dependabot #45 merged without a live run. The other was `4.2.3`, a minor bump on PR #47's head (c95ff4c). For each, `initialize` + `tools/list` ran over real stdio with an MCP SDK v2 `ClientSession`, against both entry points (`macwhisper-mcp` console script and `python -m macwhisper_mcp.server`). Handshake only: no `tools/call`, no audio, no `mw` invocation. Each server got an empty private `FASTMCP_HOME`, and its env carried only `PATH`, `HOME`, `FASTMCP_HOME` and `MACWHISPER_ALLOWED_PATHS=~/Desktop`. No control run with the update check enabled this time: the 2026-11-10 entry established that the probe sees one, and `test_server_startup_opens_no_network_connection` (sockets refused, real `main()`) is in the suite below.

**Environment:** Python 3.13.13. Two fresh throwaway venvs, built with `uv pip install -r requirements.txt -r requirements-dev.txt -e .` from detached checkouts of each commit, not the repo `.venv/` (which still holds `fastmcp 4.1.6`). The 4.1.8 set had `fastmcp 4.1.8` and `mcp 2.3.0`; the 4.2.3 set had `fastmcp 4.2.3` and `mcp 2.3.0`. `uv pip check` was clean on both. Default `MACWHISPER_LOG_PATH` under `~/Library/Logs/`.

**Result:** ✅ on both pins.

| Check | 4.1.8 (`main`) | 4.2.3 (PR #47) |
|---|---|---|
| `pytest -q` | 101 passed | 101 passed |
| `ruff check .` / `ruff format --check .` | — | clean / 23 files already formatted |
| Console script: `protocolVersion` / `serverInfo` / tools | `2025-11-25` / `macwhisper 4.1.8` / 7 | `2025-11-25` / `macwhisper 4.2.3` / 7 |
| `python -m`: same | `2025-11-25` / `macwhisper 4.1.8` / 7 | `2025-11-25` / `macwhisper 4.2.3` / 7 |
| Update notice on stderr / files written under `FASTMCP_HOME` | none / none | none / none |

All four runs listed the same 7 tools: `cancel_transcription`, `get_watch_results`, `list_allowed_paths`, `list_models`, `start_watch`, `stop_watch`, `transcribe_audio`.

**What it proves:** Both pins keep the MCP surface and the no-network startup. FastMCP 4.2's breaking changes do not touch this server: it imports only `FastMCP` and `fastmcp.settings`, and uses neither the reworked Skill API nor `Depends`. The 4.2 Python floor (3.11) sits below this project's `>=3.13,<3.14`. 4.2.0 to 4.2.3 otherwise change OAuth, OpenAPI, proxy, skills and task code that a stdio-only server without auth does not reach.

**Not covered:** No `tools/call` and no live transcription on either pin. `list_models` and `transcribe_audio` go through mocked `Popen` in the suite only.

---

### 2026-11-10 — FastMCP startup update check found and switched off (stdio handshake, no transcription)

**Exercised:** `initialize` + `tools/list` over real stdio with a current-SDK `ClientSession`. Handshake only: no `tools/call`, so no audio and no `mw` invocation. Two runs:
1. Before the fix, on `main` @ 180a0f0, against `.venv/bin/macwhisper-mcp`. The client env carried only `MACWHISPER_ALLOWED_PATHS`, with no `FASTMCP_CHECK_FOR_UPDATES`, like a client config without the README snippet's env line.
2. After the fix, on branch `fix/no-fastmcp-update-check`, against both entry points: `.venv/bin/macwhisper-mcp` and `python -m macwhisper_mcp.server`. Each server got an empty private `FASTMCP_HOME`, so FastMCP's machine-wide version cache could not stand in for a fetch. The control was FastMCP's own banner (`log_server_banner` on a bare `FastMCP("ctl")`, default settings), with another empty `FASTMCP_HOME`.
3. The harness behind `test_server_startup_opens_no_network_connection`: the real `main()` → `run()` with stdin at EOF, `HOME` set to an empty directory, and `socket.getaddrinfo` / `gethostbyname` / `connect` / `connect_ex` replaced by recorders that refuse. It was run once on the fixed code and once with the fix undone right after `build_server()` (the control).

**Environment:** Python 3.13.13. The repo venv at `.venv/` was re-synced with `pip install -r requirements-dev.txt -e .`; it still held `fastmcp 4.1.0` from the v1.2.1 validation and now has `fastmcp 4.1.6`, `fastmcp-slim 4.1.6`, `mcp 2.3.0` (`pip check` clean). Default `MACWHISPER_LOG_PATH` under `~/Library/Logs/`.

**Result:** ❌ before the fix, ✅ after.

| Check | Result |
|---|---|
| Run 1: `protocolVersion` / `serverInfo` / `tools/list` | `2025-11-25` / `macwhisper 4.1.6` / 7 tools |
| Run 1: stderr banner | `🎉 Update available: 4.1.7`. This run was served from FastMCP's machine-wide cache (`~/Library/Application Support/fastmcp/version_cache.json`, written 14:37 that day, 12 h TTL). With a stale cache the same path fetches `https://pypi.org/pypi/fastmcp/json` |
| Control: FastMCP defaults, empty home | wrote `version_cache.json` and printed the update notice: one real GET to pypi.org, so the probe does see an enabled check |
| Run 2, console script: handshake / banner / update notice / cache file | `macwhisper 4.1.6`, 7 tools / printed / none / none |
| Run 2, `python -m`: same checks | `macwhisper 4.1.6`, 7 tools / printed / none / none |
| Run 3: fixed / control | exit 0, banner printed, empty stdout, 0 attempts / exit 0, banner printed, `getaddrinfo` attempt recorded |
| `pytest -q` after the fix | 98 passed (96 + 2 regression tests) |

**What it proves:** FastMCP's default `check_for_updates="stable"` made the server's startup banner query PyPI whenever the shared cache was older than 12 h. That is a network call from the server process, against PRD §7. The 1.1.1 fix (4dbd9fc) put `FASTMCP_CHECK_FOR_UPDATES=off` only in the README's Claude Desktop snippet and `.env.example`. No commit ever set it in code, although the 1.1.1 changelog entry says the server does. `build_server()` now sets `fastmcp.settings.check_for_updates = "off"`.

**Surprise / fixed:** The first post-fix harness run died before `initialize` with `Connection closed`. The harness had passed a `MACWHISPER_LOG_PATH` under `/tmp`, which `Config.from_env` rejects by design (log path must be inside `$HOME`). It was a harness bug, not a server bug, and the re-run used the default log path. The harness also read `InitializeResult.serverInfo`, which MCP SDK v2 spells `server_info`, the same snake_case rename the 2026-10-14 entry hit.

---

### 2026-10-14 — fastmcp 4.1.0 validation for the v1.2.1 release (handshake, list_models, live transcription)

**Exercised:** The invariant #5 gate for the `fastmcp` pin `3.4.7` → `4.0.10` → `4.1.0` (FastMCP 4, on MCP Python SDK v2), run on branch `release/v1.2.1` cut from `main` @ 910df82. It covered three things:
1. A raw stdio JSON-RPC client speaking `2025-06-18` (`initialize`, `notifications/initialized`, `tools/list`) against `python -m macwhisper_mcp.server`, with stdout captured separately from stderr.
2. A current-SDK `ClientSession` doing `initialize` + `tools/list` + `tools/call list_models`.
3. `scripts/smoke_test.py tests/fixtures/tears_in_rain.wav`, a full `transcribe_audio` through the real `mw` binary.

**Environment:** Python 3.13.13, repo venv at `.venv/` reinstalled with `pip install -e ".[dev]"` (`fastmcp 4.1.0`, `pip check` clean). MacWhisper CLI at `/usr/local/bin/mw` (→ app bundle). Allow-list `tests/fixtures/` via `MACWHISPER_ALLOWED_PATHS`.

**Result:** ✅ Success.

| Check | Result |
|---|---|
| `pytest -q` | 96 passed |
| `ruff check` / `format --check` | All checks passed / 16 files already formatted |
| 2025-06-18 client: `protocolVersion` | `2025-06-18` (old-protocol clients such as Claude Desktop still negotiate) |
| current SDK client: `protocolVersion` | `2025-11-25` |
| `serverInfo` | `macwhisper 4.1.0` (fastmcp's version, known cosmetic quirk) |
| `tools/list` | 7 tools, same names as 1.2.0 |
| stdout purity (invariant #4) | 2/2 stdout lines valid JSON-RPC; fastmcp's banner and logs go to stderr only |
| `tools/call list_models` | `is_error: False`, real model list from `mw` |
| `smoke_test.py` live transcription | 7.91 s, 232 chars, *"… All those moments will be lost in time, like tears in rain. Time to die."* |

**Surprise / fixed:** The first `smoke_test.py` run crashed *after* a successful `transcribe_audio` with `AttributeError: 'CallToolResult' object has no attribute 'isError'`. MCP SDK v2 renamed model fields to snake_case (`is_error`), as the FastMCP 4 release notes announce. The server was fine; the harness was fixed in the same release (`isError` → `is_error`).

---

### 2026-08-17 — fastmcp 3.4.7 upgrade validation (stdio handshake, no transcription)

**Exercised:** MCP `initialize` + `notifications/initialized` + `tools/list` over real stdio against `python -m macwhisper_mcp.server` run as a subprocess. Handshake only — no `tools/call`, so no audio and no `mw` invocation. Gate for the `fastmcp` pin bump `3.4.6` → `3.4.7` under invariant #5.

**Environment:** Python 3.13.13, repo venv at `.venv/`, `main` @ a58a13c. `MACWHISPER_LOG_PATH` under `~/Library/Logs/`.

**Result:** ✅ Success on both versions — behaviour identical.

| | fastmcp 3.4.6 | fastmcp 3.4.7 |
|---|---|---|
| `pytest -q` | 96 passed | 96 passed |
| `protocolVersion` | `2025-06-18` | `2025-06-18` |
| `serverInfo` | `macwhisper 3.4.6` | `macwhisper 3.4.7` |
| `tools/list` | 7 tools | 7 tools (same names) |
| stdout purity (invariant #4) | clean JSON-RPC only | clean JSON-RPC only |
| `ruff check` / `format --check` | — | All checks passed / 16 files formatted |

Tools declared on both: `cancel_transcription`, `get_watch_results`, `list_allowed_paths`, `list_models`, `start_watch`, `stop_watch`, `transcribe_audio`.

---

### 2026-08-11 — First live transcription via the whisper-cpp engine (synthetic MCP client)

**Exercised:** Full pipeline through the new independent backend — `build_server()` → synthetic FastMCP `Client` → `tools/call transcribe_audio` (`engine="whisper-cpp"`) → `transcribe.py` validation → `engines.py::run_whispercpp` → real `whisper-cli` subprocess → transcript returned.

**Environment:**
- `whisper-cpp` 1.9.2 installed via `brew install whisper-cpp` for this session (binary: `whisper-cli`)
- Model: `ggml-tiny.en.bin`, downloaded to a temp dir for this test (not committed, not auto-downloaded by the server — user is expected to provide their own model per `MACWHISPER_WHISPERCPP_MODEL_DIR`)
- Audio: `jfk.wav`, whisper.cpp's own bundled sample (`/opt/homebrew/Cellar/whisper-cpp/1.9.2/share/whisper-cpp/jfk.wav`), copied into a temp allow-listed dir
- `Config(allowed_paths=(<temp audio dir>,), whispercpp_binary="whisper-cli", whispercpp_model_dir=<temp model dir>)`
- All temp files (model, audio copy, log) deleted after the test — nothing committed

**Result:** ✅ Success.

- `is_error: False`
- Wall time: **0.32s** (tiny model, ~11s clip, Apple M3 Max with Metal acceleration — not representative of larger models/clips)
- Transcript: *"And so my fellow Americans ask not what your country can do for you, ask what you can do for your country."* — byte-identical to the raw `whisper-cli -np -nt` invocation used to verify the CLI contract before writing `engines.py` (see PRD §11)

**What this proves:**

| Layer | Status |
|---|---|
| `engine="whisper-cpp"` dispatch in `transcribe.py`/`engines.py` | ✅ real subprocess, not mocked |
| `Config.resolve_whispercpp_model` (symlink-safe model resolution) | ✅ resolved `ggml-tiny.en.bin` correctly from the configured dir |
| `-np -nt` flags produce clean plain-text stdout | ✅ matches the raw CLI verification exactly |
| Path allow-list applies identically to both engines | ✅ same `transcribe.py` validation path as MacWhisper |
| End-to-end via the synthetic MCP client (not just unit-mocked tests) | ✅ first real proof the whisper-cpp engine works through the actual server, not just `pytest` mocks |

**Follow-ups:** None new. Larger models and longer clips will be slower than this 0.32s tiny-model result — not yet measured. ffmpeg transcoding for non-wav/mp3/flac input remains unimplemented (TODO.md backlog).

---

### 2026-04-24 — smoke_test.py against tears_in_rain.wav (English, Blade Runner)

**Exercised:** `scripts/smoke_test.py` — first run of the reusable harness against a real English fixture.

**Environment:**
- `python scripts/smoke_test.py tests/fixtures/tears_in_rain.wav`
- Python 3.13.13, `fastmcp==3.2.4`, CLI auto-detected, allow-list set to fixture parent dir

**Result:** ✅ Success.

- Tools listed: `transcribe_audio`, `list_allowed_paths`
- Time: **1.79s** (warm)
- Chars: **232**
- Transcript:
  > I've seen things you people wouldn't believe.
  > Attack ships on fire off the shoulder of Orion.
  > I watched sea beams glitter in the dark near the Tannhosser Gate.
  > All those moments will be lost in time, like tears in rain.
  > Time to die.

**Known engine quirks (PRD §12):** "C-beams" → "sea beams"; "Tannhäuser" → "Tannhosser". Both are Whisper mishearings, not wrapper bugs.

**What this proves:** `scripts/smoke_test.py` is a working replacement for the `/tmp/` one-off pattern. English transcription clean, timing consistent with prior warm runs.

---

### 2026-04-24 — First live transcription from inside Claude Desktop

**Exercised:** Full user-facing path — Claude Desktop → MCP tool call → `transcribe_audio` → transcript returned inline in Claude Desktop UI.

**Environment:**
- Claude Desktop (macwhisper MCP server wired via `claude_desktop_config.json`)
- Python 3.13.13, `fastmcp==3.2.4`, CLI auto-detected
- Allow-list: `~/Desktop:~/Downloads`
- Audio: `~/Downloads/Test.m4a` — same short Danish voice memo as entries #1/#2

**Result:** ✅ Success.

- Two `CallToolRequest`s logged at 21:26 (first likely `list_allowed_paths`, second `transcribe_audio`).
- Transcription completed in **~1.9s** (warm; consistent with entry #2).
- Transcript (corrected): *"Dette er en test. Blåbærgrød. Blåbærgrød smager godt. Det indeholder også de danske karakterer Æ, Ø og Å. Tak."*
- Note: MacWhisper rendered the Danish letter names as `E, Y og U` (phonetic approximations); corrected to `Æ, Ø og Å` by the user. Consistent with engine-level limitation documented in PRD §12.
- `macwhisper-mcp.log` confirms: `Transcribing /Users/thomas/Downloads/Test.m4a` → `Transcribed 110 chars`.

**What this proves:**

| Layer | Status |
|---|---|
| Claude Desktop MCP tool invocation | ✅ real tool call, not synthetic client |
| `claude_desktop_config.json` env var injection | ✅ allow-list picked up correctly |
| Warm-run latency via Claude Desktop | ✅ ~1.9s, matches synthetic-client warm run |
| File logging from Claude Desktop subprocess | ✅ server log written correctly |

**Phase 1 verdict:** MVP complete. All TODO Phase 1 items checked off.

---

### 2026-04-24 — Warm-run repeat via synthetic MCP client

**Exercised:** Same pipeline as entry #1, rerun shortly after the cold run to measure warm-start latency. Server spawned fresh; MacWhisper app already resident.

**Environment:** Identical to entry #1 (Python 3.13.13, `fastmcp==3.2.4`, CLI auto-detected, allow-list `~/Desktop:~/Downloads`, same audio file).

**Result:** ✅ Success.

- `tools/call transcribe_audio` returned in **1.90s wall time** (vs. 13.6s cold).
- Transcript byte-identical to entry #1 — deterministic as expected for the same input.
- No warnings, clean shutdown.

**What this proves:**

- Cold-start latency on entry #1 was dominated by MacWhisper model load, not by our wrapper or FastMCP. The MCP stack itself adds **negligible** overhead (sub-100ms for initialize + tools/call round-trip on a 10s clip).
- Once MacWhisper is warm, end-to-end latency is gated by model inference speed and audio duration only. For short clips this is effectively interactive.

**Follow-ups:** None new. Same two open items from entry #1 (Danish letter-name quirk, `serverInfo.version` cosmetic) still stand.

---

### 2026-04-24 — First end-to-end Danish transcription via MCP

**Exercised:** Full pipeline — spawn `macwhisper_mcp.server` over stdio → MCP `initialize` → `notifications/initialized` → `tools/call transcribe_audio` → receive transcript → clean shutdown.

**Environment:**
- Python 3.13.13 (`.venv/bin/python`)
- `fastmcp==3.2.4`
- MacWhisper CLI auto-detected at `/Applications/MacWhisper.app/Contents/MacOS/mw`
- Allow-list: `~/Desktop:~/Downloads` (set via `MACWHISPER_ALLOWED_PATHS`)
- Audio: `~/Downloads/Test.m4a` — short Danish voice memo, ~10s

**Result:** ✅ Success.

- `initialize` response: returned in < 1s with correct `protocolVersion` and both tools declared (`transcribe_audio`, `list_allowed_paths`).
- `tools/call transcribe_audio`: returned a populated `content[].text` block with the full transcript in **13.6s wall time** (cold; model load time included).
- Transcript: *"Dette er en test. Blåbærgrød. Blåbærgrød smager godt. Det indeholder også de danske karakterer E, Y og U. Tak."*
- UTF-8 end-to-end: clean. `Blåbærgrød` round-tripped with both `å` and `æ` intact through stdio JSON-RPC.
- No crashes, no warnings, clean terminate.

**What this proves:**

| Layer | Status |
|---|---|
| FastMCP 3.2.4 stdio transport | ✅ multi-turn JSON-RPC works |
| Path allow-list (expanded via env var) | ✅ `~/Downloads` accepted when added; would still block anything outside |
| `subprocess.run` argv-list invocation | ✅ no shell, mw binary resolved correctly |
| Auto-detected CLI path (`config.py` fallback) | ✅ no `MACWHISPER_CLI` env var needed |
| UTF-8 through full pipeline | ✅ Danish diacritics intact |
| Python 3.13.13 + `fastmcp==3.2.4` | ✅ no runtime warnings |

**Observations / follow-ups:**

- **Danish letter-name quirk.** Speaker said the letter *names* `æ, ø, å`; Whisper transliterated them to `E, Y, U`. Inside words the letters transcribe correctly (see `Blåbærgrød`). Documented in PRD §12 as an engine-level limitation. Not a bug in this wrapper.
- **Server `serverInfo.version`** reports `3.2.4` (fastmcp's version) because `FastMCP("macwhisper")` is called without a `version=` argument. Harmless but cosmetically wrong. Low-priority fix: pass `version=macwhisper_mcp.__version__`.
- **Cold-start latency.** ~13s for a 10s clip is dominated by MacWhisper model load/inference, not by our wrapper. Warm runs will likely be faster — worth a second data point.

**How to reproduce:**

```bash
# From repo root, with MacWhisper.app installed and venv ready:
MACWHISPER_ALLOWED_PATHS="$HOME/Desktop:$HOME/Downloads" \
  .venv/bin/python -m macwhisper_mcp.server
# In a second process, drive it with a JSON-RPC client over stdio.
# See tests/ for patterns, or use the one-off script kept at /tmp/mcp_live_transcribe.py.
```

A reusable CLI smoke-test harness would be a good Phase 2 addition — something like `scripts/smoke_test.py <audio-file>` that does the handshake + tool call + prints the transcript. Put it in TODO.md Phase 2 if not already there.
