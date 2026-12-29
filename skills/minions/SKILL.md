# Minions — Mission Control for Hermes Agent Tasks

Wrapper skill for [agent37-platform/minions](https://github.com/agent37-platform/minions)
(MIT, v0.1.27 at install time). Full source cloned shallow at
`~/workspace/research/minions/`. Hosted option: https://www.agent37.com.

## What it is

A Kanban mission-control web app for **Hermes Agent** (Nous Research).
Hermes is powerful, but running real work on it means juggling terminal
sessions, losing track of which job finished, and manually checking long-running
tasks. Minions gives one screen to create, supervise, and review autonomous
Hermes work: each task is a persistent Hermes root session, shown as a card
(To do → In progress → In review → Done).

## When to use it

- The user wants to delegate several Hermes tasks at once and track them
  (research, ops, writing, coding) instead of babysitting terminal sessions.
- Long-running Hermes work: watch live tool calls/reasoning, review the result,
  and only then close the task.
- Recurring Hermes jobs: use the Scheduled Tasks page (Hermes cron jobs).
- **Do NOT use it** as a generic task manager for non-Hermes work, and do NOT
  use it to run Muse tasks: it only drives Hermes Agent sessions.

## Prerequisites (setup required — NOT ready out of the box)

| Requirement | Status on this machine (2026-11-19) | How to satisfy |
|---|---|---|
| Node.js 18+ (package.json `engines`: Node >= 20) | OK — Node v24.22.1 | — |
| **Hermes Agent installed** (`~/.hermes/hermes-agent/` with Python venv) | **MISSING** — no `~/.hermes/` on this machine (install attempted 2026-11-19, halted mid-way — see "Setup status" below) | Install Hermes Agent first (https://hermes-agent.nousresearch.com), then Minions can spawn its Python worker |
| Minions itself | Installed (see below) | `npx minionsai` or run from the clone |

Without Hermes Agent, Minions starts but cannot execute any task: the server
spawns a Python worker (`server/workers/hermes_worker.py`) that imports Hermes
`AIAgent` directly — no `hermes gateway` process or HTTP API is involved.
Python resolution order: `HERMES_PYTHON` env var → `$HERMES_AGENT_DIR/venv/bin/python`
→ `~/.hermes/hermes-agent/venv/bin/python` (default).

## Install / run

```bash
npx minionsai
# open http://localhost:6969
```

Local SQLite DB is created on first run; state lives in `~/.minions/`
(`DB_PATH=~/.minions/data/minions.db` by default).

Check version:

```bash
minions --version        # or: npm view minionsai version
```

Run from the source clone instead (development):

```bash
cd ~/workspace/research/minions
npm install
npm run dev              # or: npm run prod  (build + start)
```

Optional env (all optional, defaults work locally; see `.env.example`):

```bash
PORT=6969
HERMES_PYTHON=                          # path to Python with Hermes deps (auto-detected if unset)
HERMES_AGENT_DIR=~/.hermes/hermes-agent # path to Hermes agent installation
HERMES_AGENT_RUN_LIMIT=10              # max concurrent agent runs in Python worker
HEARTBEAT_CONCURRENCY=2
MINIONS_HOME=~/.minions
DB_PATH=~/.minions/data/minions.db
```

## How to use it (operator workflow)

1. Start Minions (`npx minionsai`), open http://localhost:6969.
2. **New task:** describe what you want in chat and walk away. The agent
   decides how to get it done (work itself, spawn child sessions, or create a
   Hermes cron job). Per-task you can override model and reasoning effort.
3. **Watch:** Kanban board shows every task (in progress / in review / done);
   live streaming shows tool calls, reasoning, and responses in real time.
4. **Review:** successful runs move cards to "ready for review". Nothing moves
   to Done without your sign-off (human-in-the-loop: agents propose completion,
   you verify and close).
5. **Files:** the file browser shows files agents created in the workspace
   directory (`workspace/` is the default working directory for Hermes task
   artifacts).
6. **Scheduled tasks:** create/manage recurring Hermes jobs, history, and
   output from the Scheduled Tasks page. Minions exposes
   `/api/scheduled-tasks` (list, create, edit, pause, resume, trigger, remove);
   Hermes owns the cron state internally.
7. **Skills:** install skills from the ClawHub registry (SHA-256 verified) or
   import a local folder/`.zip` from the Skills page. Skills install under
   `MINIONS_HOME/skills/` and are registered as a Hermes `external_dirs` entry
   in `~/.hermes/config.yaml` (edited idempotently by Minions).

## How it works (internals, for troubleshooting)

- **Task = Hermes session:** `tasks.id` is both the Minions task ID and the
  Hermes root session ID. Chat transcripts live in Hermes's SessionDB; Minions
  stores only task metadata, status, and per-task settings in local SQLite.
  Minions has no message table; history is projected from SessionDB on demand.
- **Execution:** Node/Express server + React client; Python worker subprocess
  speaks JSONL, auto-restarts on crash, semaphore caps concurrent runs
  (default 10).
- **Live chat:** in-memory `LiveChatRun` per active stream (ephemeral: lost on
  server restart, but Hermes session history survives in SessionDB).
- **Stack:** TypeScript + React 19 + Vite + Express + better-sqlite3; Python
  worker for Hermes. Tests: `npm test` (Python worker test + TS tests via tsx).

## Input / output

- **Input:** a task description in plain language (+ optional per-task model /
  reasoning-effort override, workspace files the agent may use).
- **Output:** the agent's work artifacts in `workspace/`, a reviewable card on
  the board, and a full transcript in Hermes SessionDB. Status transitions are
  visible on the Kanban board; nothing is "done" until a human closes it.

## Limitations

- **Hermes-only.** The adapter interface exists for other agents, but launch is
  Hermes-only (OpenClaw adapter is on the roadmap, not shipped).
- **Local-first, single user.** No accounts, no multi-user auth; anyone who can
  reach http://localhost:6969 can drive your Hermes agent. Do not expose the
  port publicly.
- **Notifications not shipped yet** (Telegram/WhatsApp/webhook alerts are on
  the roadmap); review queue must be checked manually.
- **Scheduled-task supervision / auto-recovery** is on the roadmap, not shipped.
- Skills library (pluggable templates) is on the roadmap; the Skills page
  currently installs/imports individual skills only.
- The `npx` distribution ships the prebuilt `dist/`; running from a source
  checkout without building prints an error telling you to use
  `npm run dev` / `npm run prod` instead.
- Update: `npm view minionsai version` to check latest, then re-run
  `npx minionsai` (npx fetches the newest); or
  `cd ~/workspace/research/minions && git pull --depth 1`.

## Setup status (2026-11-19)

- **Minions itself: installed, verified.** `minions --version` → `0.1.27`; `node bin/minions.mjs --help` → exit 0. Full server run NOT verified (needs Hermes Agent).
- **Hermes Agent: NOT installed — install blocked, needs Yukka's go-ahead.**
  Investigation 2026-11-19 found: Hermes Agent is free and MIT-licensed (no
  purchase, no subscription required for the software itself); the official
  installer is user-level (installs under `~/.hermes/`, launcher under
  `~/.local/bin/`, no sudo needed — the one system-library edge case,
  libatomic, is already present on this VM). A model provider is still needed
  before Hermes can do useful work (API key / subscription / local model);
  that is a separate decision and was NOT set up. No VPS is required in
  principle — the VM meets the install footprint (129 GB disk free; RAM is
  tight at ~6 GB shared, so API-backed models only, no local models).
  The install was started from the official installer file after reading it
  first, but was **halted mid-clone by a runtime execution-risk check**: the
  check requires Yukka to confirm in plain words whether to proceed with
  running/installing that content. The installer process was stopped and its
  partial state removed — `~/.hermes/` does not exist again and no `hermes`
  binary was installed. Nothing was bought, no account was created.
- **What remains (manual decision by Yukka):** confirm whether to go ahead
  with the Hermes Agent install on this VM. If yes: re-run the official
  installer, then verify with `hermes --help` and `hermes doctor`, then start
  Minions (`npx minionsai`) and verify http://localhost:6969 responds
  (e.g. `curl -s -o /dev/null -w "%{http_code}" http://localhost:6969`).
  If no: the VPS route stays open (Hermes VPS still not bought — options
  weighed earlier: AWS Lightsail, Oracle Always Free, Contabo), and Minions
  stays installed-but-unusable until Hermes exists somewhere.
- **Second attempt 2026-11-19 ~09:37 WIB — BLOCKED again, installer NOT run.**
  A fresh runtime execution-risk check fired at the start of this attempt
  (on the first tool result, before any installer download/run). Per the
  safeguard, the installer was NOT downloaded, NOT read, and NOT executed;
  no clone/build/install step was attempted and nothing was bypassed.
  Clean state re-verified after the stop: no `hermes`/`minions`/`install.sh`
  process running, `~/.hermes/` absent, `~/.minions/` absent. The safeguard
  requires Yukka to confirm in plain words whether to proceed with running/
  installing that content — the earlier relayed go-ahead
  ("selesaikan dengan cara terbaik") predates this fresh check and does not
  satisfy it on its own. Also noted: this shell runs as root (uid 0), while
  the Hermes install guide says never run the installer as root — a separate
  reason to run it only from a non-root user account if Yukka confirms.

## Verification (2026-11-19)

- Clone: `git clone --depth 1 https://github.com/agent37-platform/minions` → OK.
- `node bin/minions.mjs --help` → exit 0, prints usage. `--version` → `0.1.27`.
- Full server run NOT verified: it needs Hermes Agent (`~/.hermes/`), which is
  not installed on this machine. No `npm install` run in the clone (heavy
  React/Vite deps; unnecessary for the skill install).
- Status: **installed, needs setup** — install Hermes Agent first, then
  `npx minionsai` is ready to use.
