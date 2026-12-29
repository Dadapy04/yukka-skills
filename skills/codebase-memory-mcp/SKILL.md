# Codebase Memory MCP — Local Code Knowledge Graph

Wrapper skill for [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)
(MIT, v0.12.1 at install time). Source cloned at
`~/workspace/research/codebase-memory-mcp/` (**partial clone**: blobless sparse
checkout — the full repo is ~372 MB, mostly vendored tree-sitter grammars in
`internal/`; root files, `src/`, `scripts/`, `vendored/`, `internal/`, and
`tools/` are checked out, `docs/` is read on demand via
`git show HEAD:docs/<file>`).

## What it is

An **MCP server that indexes a repository into a persistent local knowledge
graph** (code + docs + config + infra: Docker, Kubernetes, Helm, Terraform,
Ansible, Make, CI). Pure C backend, no language runtime, no Docker, no hosted
service, **no API key**. 17 MCP tools, 164 languages, Hybrid LSP type
resolution, plus an optional visual companion (**CBM Lens**, open beta) and
experimental Smart CI / change-aware test selection.

**Local processing:** indexing and graph storage run on your machine; code
never leaves it. (CBM Lens can optionally download a model for on-device
browser AI after you enable it.)

## When to use it

- Understand an unfamiliar repo/feature: find the right code with context
  (symbol + text + semantic search, callers, dependencies, snippets, outlines).
- Follow a call across services; trace a deployment back to its source.
- Assess a change before running it: blast radius, affected symbols, related tests.
- Connect docs to implementation (indexed doc sections, PDFs, ADRs).
- Graph-first exploration instead of repeated blind file reads (targeted
  queries can reduce token use).

## The 17 MCP tools

### Indexing

| Tool | What it does |
|---|---|
| `index_repository` | Index a repo into the graph. Waits by default; pass `async: true` to start in the daemon and return at once, then poll with `status: true`. A successful call from an active MCP session registers the target for auto-sync while the session stays connected (under `daemon start`, also after disconnect). |
| `list_projects` | List indexed projects (paging; `detail: "stats"` for node/edge counts and DB sizes). |
| `delete_project` | Remove a project and all its graph data, incl. its ADR sidecar (`<db>.adr.db`). |
| `index_status` | Check indexing status of a project. |
| `check_index_coverage` | Check whether exact paths or a scope are indexed and fresh. A clean result means "no recorded gap", never proof of completeness. |

### Querying

| Tool | What it does |
|---|---|
| `search_graph` | Structural, BM25, and semantic search (page structural rows with `offset`/`limit`, ranked semantic rows with `semantic_offset`/`semantic_limit`). |
| `trace_path` | Trace callers, callees, data flow, or cross-service paths (alias `trace_call_path`). Depth 1–15; tests excluded by default. Modes: `calls` (default), `data_flow`, `cross_service`, `topology`, `deploy`, `run`. |
| `detect_changes` | Map a git diff to affected symbols + blast radius with risk classification. |
| `query_graph` | Execute Cypher-like graph queries (read-only). |
| `get_graph_schema` | Node/edge counts, relationship patterns, property definitions per label. **Run this first.** |
| `compare_graphs` | Compare two indexed snapshots (node/edge additions and removals). |
| `get_code_snippet` | Read source for a function by qualified name. |
| `get_file_outline` | Declaration outline of one repo-relative file, in source order. |
| `get_architecture` | Codebase overview: languages, packages, routes, hotspots, clusters, ADR. |
| `search_code` | Grep-like text search within indexed project files. |
| `manage_adr` | CRUD for Architecture Decision Records (`get`, `update`, `set_sections`, `sections`). |
| `ingest_traces` | Store observed call paths / caller-callee pairs under a run label. |

## Install — pick ONE path (do NOT run the installers blindly)

### Path A — release binary (recommended for use)

1. Download the archive for your platform from
   https://github.com/DeusData/codebase-memory-mcp/releases/latest
   (`codebase-memory-mcp-linux-amd64.tar.gz` on this machine; `-portable`
   archives are fully static). Verify against the release `checksums.txt`
   (SHA-256).
2. Extract and run the bundled installer, **or** the one-line installer
   (read it first — it is `install.sh` in the repo root):

   ```bash
   curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash
   # options: --skip-config (binary only, no agent setup), --dir=<path>
   ```

   Windows (PowerShell): download `install.ps1`, inspect it, `Unblock-File`,
   then run it.
3. Restart the coding agent and say "Index this project".

Alternatives: `nix run github:DeusData/codebase-memory-mcp` (or
`#codebase-memory-mcp-ui` for the Lens build), AUR `codebase-memory-mcp-bin`,
or the npm/PyPI/Go wrappers (they verify and cache the native binary).

### Path B — build from source (verified here, no UI)

Prerequisites: C compiler (gcc/clang), C++ compiler, zlib, Git; Node.js 22+
only for `--with-ui`.

```bash
cd ~/workspace/research/codebase-memory-mcp
scripts/build.sh --with-ui   # shipped composition (CBM Lens embedded, needs Node.js)
scripts/build.sh             # without the UI
# Binary at: build/c/codebase-memory-mcp   (codebase-memory-mcp.exe on Windows)
```

Notes: `scripts/build.sh` is the single source of truth for release builds
(also used by CI). It does a clean build of `build/c/`; `CBM_NO_CCACHE=1`
disables the compiler cache. The full build compiles ~164 vendored grammars
and takes a long time (tens of minutes on this VM) — prefer the release
binary for actual use; build from source only to verify or develop.
Tests: `scripts/test.sh` (full suite), `build/c/test-runner --list-suites`.

### Path C — Claude Code plugin (Claude Code only, server registration only)

```bash
claude plugin marketplace add DeusData/codebase-memory-mcp
claude plugin install codebase-memory@codebase-memory
```

Starts the server with `npx -y codebase-memory-mcp@<version>` (pinned; first
start downloads the release binary and verifies it against release checksums).
**Do NOT combine with Path A/B `install`**: that registers the same server
twice under two tool namespaces. Plugin = server only; `install` = server +
skill + 3 agent profiles + hooks.

## Wiring the MCP server (do NOT edit any global MCP config without the user)

**This skill install deliberately changed NO global MCP config.** When the
user asks to wire it up, use ONE of these (their choice):

### 1. `install` command (full setup, recommended for Claude Code)

```bash
codebase-memory-mcp install            # detects clients, writes MCP config + skill + profiles + hooks
codebase-memory-mcp install --no-hooks # keep MCP registration, drop CBM-managed hooks (persists)
codebase-memory-mcp install --hooks    # re-enable hooks
codebase-memory-mcp config get install_hooks   # inspect current preference
```

`install` configures 46 client surfaces (40 auto-detected, 6 conditional),
adds the MCP configuration, a skill, **Scout / Verify / Auditor** agent
profiles (Tier 1 fast provisional lookup / Tier 2 task-directed verification
(default) / Tier 3 bounded full verification), and session/compaction hooks
(context-only, fail-open: they never replace or block a tool call).

### 2. Manual MCP configuration (any MCP client, no installer)

Add to the client's MCP config (Claude Code: `~/.claude.json` user scope or
project `.mcp.json`; other clients: their `mcpServers` block):

```json
{
  "mcpServers": {
    "codebase-memory-mcp": {
      "command": "/path/to/codebase-memory-mcp",
      "args": []
    }
  }
}
```

Or via the published registry entry (`server.json` in the repo):

```json
{
  "mcpServers": {
    "codebase-memory-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "codebase-memory-mcp@0.12.1"]
    }
  }
}
```

Restart the agent. Verify: the server should list **17 tools**
(`codebase-memory-mcp` in `/mcp` for Claude Code).

### 3. Daemon + CBM Lens (optional)

```bash
codebase-memory-mcp daemon start --open --port=9749   # Lens UI on http://127.0.0.1:9749
codebase-memory-mcp daemon start   # long-lived daemon: watchers + shared indexing jobs survive disconnects
```

A daemon started by an MCP session stops when the last session leaves; a
daemon started with `daemon start` runs until stopped. All active CBM
processes must be the exact same version/build; conflicts are logged to
`${CBM_CACHE_DIR:-~/.cache/codebase-memory-mcp}/logs/daemon-conflicts.ndjson`.

## CLI mode (no MCP client needed)

Every MCP tool is also a one-shot CLI command (stdout = result, logs/progress
on stderr):

```bash
codebase-memory-mcp cli index_repository --repo-path /path/to/repo
codebase-memory-mcp cli list_projects
codebase-memory-mcp cli search_graph --project my-project --name-pattern '.*Handler.*' --label Function
codebase-memory-mcp cli trace_path --project my-project --function-name Search --direction both
codebase-memory-mcp cli query_graph --project my-project --query 'MATCH (f:Function) RETURN f.name LIMIT 5'
codebase-memory-mcp cli --progress index_repository --repo-path /path/to/repo   # force progress on stderr
codebase-memory-mcp cli --quiet list_projects --format json
codebase-memory-mcp cli list_projects --format json --detail stats | jq '.projects[].name'
codebase-memory-mcp cli <tool> --help    # flags generated from the tool's input schema
```

Use the `name` returned by `list_projects` as the `project` value. For large
repos use async indexing (`index_repository --async`, then poll `--status`);
a synchronous call cut short by a client deadline never finishes on retry —
async is the fix. One-shot CLI `--async` is refused unless a daemon is already
running (`daemon start` first).

## Config files (reference)

| Purpose | Path |
|---|---|
| Global extension mapping | `$XDG_CONFIG_HOME/codebase-memory-mcp/config.json` (fallback `~/.config/codebase-memory-mcp/config.json`) |
| Per-project extension mapping | `{repo_root}/.codebase-memory.json` (`extra_extensions`: `{".blade.php": "php", ...}`) |
| Runtime settings (SQLite) | `${CBM_CACHE_DIR:-~/.cache/codebase-memory-mcp}/_config.db` — via `codebase-memory-mcp config list/get/set` (`auto_index`, `auto_index_limit`, `watcher_enabled`, …) |
| UI settings | `${CBM_CACHE_DIR:-~/.cache/codebase-memory-mcp}/config.json` (`ui_enabled`, `ui_port`) |
| Logs | `${CBM_CACHE_DIR:-~/.cache/codebase-memory-mcp}/logs/cbm-daemon.log` |

Full reference: `docs/CONFIGURATION.md` in the clone (via
`git show HEAD:docs/CONFIGURATION.md`), `docs/cbmignore.md` (index exclusions),
`docs/SMART_CI.md` (change-aware test selection).

## Input / output

- **Input:** an absolute repo path to index; then a question / symbol / file /
  diff to investigate. For CLI: `--project <name from list_projects>`.
- **Output:** graph-grounded answers: ranked symbols with callers/callees,
  call paths, file outlines, snippets, blast-radius + risk class, ADR text.
  Read tools return a compact tree by default; `--format json` for machine
  payloads. Responses are paged (`offset`/`limit`, cursors); a clean coverage
  result means "no recorded gap", never proof of completeness.

## Limitations

- **Wired into Codex since 2026-11-19 ~02:45 WIB** (registered + enabled,
  skill + 3 agent profiles installed; see "Setup status"). Live in-Codex
  queries still need a Codex login (401 on first try). Muse itself still
  has no native MCP loader here — its working path remains CLI mode
  (verified). Grok Build / Hermes not wired (no runnable binary on VM).
- **Heavy repo/build.** Full clone ~372 MB (vendored grammars); source build
  compiles ~164 grammars and takes tens of minutes. Prefer the release binary.
- **One version rule:** all concurrent CBM processes must be the exact same
  build, or they fail with an admission conflict (logged, explicit).
- **CBM Lens is beta (v0.0.1)**; browser-AI model download is opt-in.
- **Smart CI / test impact is experimental** (C/C++ harnesses; falls back to
  broader runs when evidence is insufficient).
- Known upstream caveat: Microsoft Defender may flag the release binary as
  `Trojan:Script/Wacatac.B!ml` (reported false positive; verify via
  `checksums.txt`, see `SECURITY.md`).
- Update: the clone is blobless-sparse; `git pull` works, then re-add any new
  top-level dirs to the sparse checkout if the build needs them
  (`git sparse-checkout list` shows the current set).

## Verification (2026-11-19)

- Clone: full `git clone --depth 1` stalled at ~69 MB of ~372 MB on the slow
  shared network; redone as `git clone --filter=blob:none --depth 1 --sparse`
  (same HEAD, 1.2 MB initial) + `git sparse-checkout add src scripts vendored
  internal tools`. `git ls-tree` confirms all top-level paths present.
- Toolchain present: gcc 13.3, make, cmake, Node v24.22.1.
- Build: `CBM_NO_CCACHE=1 scripts/build.sh` (no UI) — **SUCCEEDED**
  (exit 0, ~15 min on this VM). Binary `build/c/codebase-memory-mcp` (317 MB,
  ASan dev build). First attempt failed fast on missing `internal/cbm/cbm.c`
  before `internal/` was checked out — fixed by adding it to the sparse
  checkout.
- Binary smoke test: `--help` / `--version` OK (`codebase-memory-mcp dev`).
  `cli list_projects` → valid JSON, 0 projects. `cli index_repository`
  on `~/workspace/research/minions` → **indexed: 87 files, 1,323 nodes,
  4,439 edges, status "indexed"** (~5 s). `cli search_graph` for Hermes
  functions → 4 results with file:line. `cli delete_project` → deleted,
  project list empty again. End-to-end verified.
- Status: **installed, fully verified, needs wiring** — pick Path 1 or 2 above
  to expose the 17 tools to an agent; release binary is the fast route,
  source build is the verify/develop route.

## Setup status (2026-11-19)

**WIRING DONE 2026-11-19 ~02:45 WIB — Codex CLI (verified registered; live model
query BLOCKED by Codex auth, see below).**

- **Client chosen: Codex CLI 0.164.0-alpha.9** (`/opt/hatch-image/bin/codex`,
  config `~/.codex/config.toml`). It is the ONLY real client on this VM:
  Hermes has no binary and no `~/.hermes` dir (the 19 Nov ~02:00 dry-run
  claim that Hermes was detected did NOT reproduce — this run's dry-run
  detected only Codex + Grok Build); Grok Build has no binary either, only
  `~/.grok/skills/` (installer detection is config-dir based, not proof a
  client runs). No Claude Code.
- **Install run:** `install -y --clients=codex --no-hooks --dir=$HOME/.local/cbm-bin`
  (run from a copy of the binary — see the two installer failures below).
  Wrote: skill `~/.agents/skills/codebase-memory/SKILL.md`, agent profiles
  `~/.codex/agents/codebase-memory{,-scout,-auditor}.toml`, instructions pointer
  `~/.codex/AGENTS.md`. Hooks deliberately OFF (`--no-hooks`, persisted
  `install_hooks=false`); re-enable with `install --hooks` if wanted.
- **Installer failure 1 (binary staging):** `install` to default
  `~/.local/bin` failed — `install_dir_group_or_world_writable (mode 2770)`
  on `/home/hatch/.local/bin` (and on the source `build/c/` dir). Workaround:
  copied the binary to `~/.local/cbm-bin/` (mode 755) and ran the installer
  from that copy with `--dir=/home/hatch/.local/cbm-bin`. Installed binary:
  `~/.local/cbm-bin/codebase-memory-mcp` (317 MB, same `dev` build;
  a duplicate of `build/c/codebase-memory-mcp` — delete one only after
  re-pointing the MCP entry).
- **Installer failure 2 (MCP entry):** the installer's `mcp_install` step
  failed on `~/.codex/config.toml` with no detail
  (`error: agent_config agent=Codex CLI op=mcp_install`, file left
  byte-identical). Workaround — Codex's own command, which SUCCEEDED:
  `codex mcp add codebase-memory-mcp -- /home/hatch/.local/cbm-bin/codebase-memory-mcp`.
  `codex mcp list` now shows it **enabled, stdio**; `config.toml` gained
  `[mcp_servers.codebase-memory-mcp] command = "/home/hatch/.local/cbm-bin/codebase-memory-mcp"`.
- **Backups (before any change):**
  `~/workspace/research/codebase-memory-mcp/wiring-backup-2026-11-19/`
  (`codex-config.toml.bak`, `profile.bak`). `~/.profile` was NOT modified
  (diff empty — the PATH line was not added; the binary is found via its
  absolute path in the MCP entry, so no PATH change is needed).
  **Revert:** `codex mcp remove codebase-memory-mcp`, restore
  `codex-config.toml.bak` over `~/.codex/config.toml`, delete
  `~/.codex/agents/codebase-memory*.toml`, `~/.codex/AGENTS.md`,
  `~/.agents/skills/codebase-memory/`, `~/.local/cbm-bin/`.
- **Verified from the installed binary (2026-11-19 ~02:47 WIB):** raw stdio
  handshake → `serverInfo {name: codebase-memory-mcp, version: dev}`,
  `tools/list` → **17 tools**; `cli list_projects` → 1 project
  (`home-hatch-workspace-research-minions`); `cli trace_path --function-name
  completeTaskRun --direction inbound` → **1 caller:
  `server.routes.chat`, hop 1** (exact reproduction of the 19 Nov ~02:00
  result).
- **Verified inside a Codex session (partial):** `codex exec` session
  `01a1f1b0-349c-76b1-a24f-f81cd5d04615` (rollout
  `~/.codex/sessions/2026/11/19/rollout-2026-11-19T02-43-39-*.jsonl`)
  loaded the codebase-memory skill, all 3 agent profiles, and the AGENTS.md
  pointer — but the model call itself failed **401 Unauthorized**
  (`api.openai.com/v1/responses`, "Missing bearer token"), so Codex never
  made a tool call and the 17 MCP tools were never enumerated to the model.
  **This is an auth problem, not a wiring problem:** Codex has no valid
  OpenAI login in this environment (`codex login` needed). No MCP error
  appears anywhere (Codex logs sqlite is empty; no MCP failure in the
  rollout). A live in-Codex graph query still needs Yukka to log Codex in
  first, then re-run: `codex exec "Use the codebase-memory-mcp MCP tools:
  trace_path for function completeTaskRun, direction inbound, project
  home-hatch-workspace-research-minions"`.
- **CLI mode (works TODAY, no client/auth needed)** — the official fallback
  and the one-line verification:
  `~/.local/cbm-bin/codebase-memory-mcp cli trace_path --project home-hatch-workspace-research-minions --function-name completeTaskRun --direction inbound`
  → 1 caller, `server.routes.chat`. Full CLI usage is in "CLI mode" above;
  project name comes from `cli list_projects`.

**How Muse loads MCP servers in this environment — investigated 2026-11-19:**

- There is **no local `mcpServers` config that Muse reads**: no
  `~/.claude.json`, no `~/.claude/settings.json`, no MCP entry in
  `~/.codex/config.toml` (only project trust levels), and `~/docs/muse.md`
  / `~/docs/connectors.md` state there is no settings pane for MCP servers.
  Per `~/docs/connectors.md` and
  `/opt/muse/skills/custom-connector-setup/references/mcp-cli.md`, Muse
  reaches an MCP server through a command-line client run with `muse.exec` —
  "Adding a server creates no new model tool and no daemon plugin."
- The shipped `mcp_client.py` template speaks **Streamable HTTP** (remote
  servers); for a local stdio server it says to "use a maintained client
  that manages the child process and its JSON-RPC exchange."
- **No global MCP config was changed** in this session (per this skill's own
  rule: do not edit global MCP config without the user).

**What was verified working today (2026-11-19, ~02:00 WIB):**

- Binary: `~/workspace/research/codebase-memory-mcp/build/c/codebase-memory-mcp`
  (317 MB, source build, `codebase-memory-mcp dev`). `--version` OK.
- Example repo re-indexed via CLI (minions, the smaller/faster choice vs
  squeek's 208 files): `cli index_repository --repo-path
  ~/workspace/research/minions` → **87 files, 1,323 nodes, 4,439 edges,
  status "indexed"** (exact reproduction of 2026-11-18). Project name
  `home-hatch-workspace-research-minions`; DB kept at
  `~/.cache/codebase-memory-mcp/home-hatch-workspace-research-minions.db`
  (left indexed on purpose as the working example).
- Graph queries (all exit 0):
  - `cli query_graph --project <name> --query 'MATCH (f:Function) RETURN
    f.name LIMIT 5'` → `edit, runs, run, scheduledTaskStatusClass,
    scheduledTaskStatusLabel`.
  - `cli search_graph --project <name> --name-pattern '.*Task.*' --label
    Function` → 50 results (e.g. `TaskCard.TaskCard`,
    `ScheduledTasksPage`, `completeTaskRun` in `server/routes/chat.ts`).
  - `cli trace_path --project <name> --function-name completeTaskRun
    --direction inbound` → **"where is completeTaskRun used?": 1 caller,
    `server.routes.chat`, hop 1.** (Note: direction must be
    `inbound`/`outbound`/`both` — `callers` is rejected.)
  - `cli index_status` → nodes 1323, edges 4439, status `ready`.
- MCP stdio handshake verified directly (raw JSON-RPC frames piped to the
  bare binary, no args): `initialize` → `serverInfo:
  {name: codebase-memory-mcp, version: dev}`, protocol `2025-03-26`;
  `tools/list` → **17 tools** (the exact 17 listed above). So any MCP
  client that can spawn a stdio server can load it; only Muse itself has
  no such loader here.

**Wiring options (recommended order):**

1. **`install` into a detected CLI client — DONE for Codex 2026-11-19
   ~02:45 WIB** (see "Setup status" at the top of that section for the
   two installer failures and workarounds). Dry-run
   (`codebase-memory-mcp install --dry-run`, no files modified) detected
   **Codex, Grok Build** on this VM (no Claude Code, no Hermes — the
   earlier Hermes detection did not reproduce). Real run would write:
   binary → `~/.local/bin/codebase-memory-mcp`; Codex →
   `~/.codex/config.toml` + `~/.codex/AGENTS.md` + skill
   `~/.agents/skills/codebase-memory/SKILL.md` + 3 agent profiles +
   SessionStart/SubagentStart/PreToolUse hooks; Hermes →
   `~/.hermes/config.yaml` + skill + `pre_llm_call` hook; Grok Build →
   `~/.grok/config.toml` + rules + skill + agents. Needs Yukka's choice
   first (which client(s); `--no-hooks` drops the hooks). Command:
   `codebase-memory-mcp install` (or `install --clients=codex` for one
   client only), then restart that client session.
2. **Manual `mcpServers` in a client that supports it** (no installer):
   Codex `~/.codex/config.toml` → `[mcp_servers.codebase-memory-mcp]
   command = "/home/hatch/workspace/research/codebase-memory-mcp/build/c/codebase-memory-mcp"`;
   Claude Code `~/.claude.json` / project `.mcp.json` → same command in
   an `mcpServers` block. Restart the client; verify 17 tools listed.
3. **Muse via custom connector / CLI mode (works TODAY, no native tools).**
   CLI mode needs no client at all: `codebase-memory-mcp cli <tool>
   --project <name> …` via `muse.exec` (all 17 tools, verified above).
   A native-tool route would need a custom connector wrapping the stdio
   server (template `mcp_client.py` is HTTP-only, so a maintained stdio
   client or a small wrapper is still needed) — not built yet.

**Still missing / manual steps for Yukka (updated 2026-11-19 ~02:47 WIB):**

- **Codex login is the one remaining blocker for a live in-Codex query.**
  Wiring is done and the server is registered + enabled; run `codex login`
  (needs his OpenAI account), then re-run the `codex exec` trace command
  above. Until then, use CLI mode — it needs no login.
- Grok Build / Hermes were NOT wired (no runnable binary on this VM);
  wire only if he installs one of them, then `install --clients=grok|hermes`.
- Optional: release binary instead of the 317 MB ASan dev build
  (faster startup, same tools) — Path A in this skill; after swapping,
  re-point the MCP entry (`codex mcp remove` + `codex mcp add`) and re-index.
- The minions example index stays live; re-index after any CBM upgrade
  (`install` itself warns about this).
