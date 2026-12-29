---
name: composio-skills
description: Build with Composio — Tool Router (sessions, auth, user IDs), 1000+ app toolkits via CLI or SDK, and Triggers/webhooks for real-time events. Use when the user wants to act on an external app (Gmail, Slack, GitHub, Notion, etc.), automate a task through an external service, or build an agent/app that integrates external tools. Source rules live in ~/workspace/research/skills-composio.
tags: [composio, tool-router, agents, mcp, tools, api, automation, cli]
---

# Composio Skills

Adapted from [composio-community/skills](https://github.com/composio-community/skills) (`@composiohq/skills` v1.0.6, MIT). Full rule files live in `~/workspace/research/skills-composio/skills/composio/` — read the relevant rule file there before building, instead of re-deriving it here.

## Status

- **Installed as a knowledge/reference skill: ready to use.** The 31 rule files are on disk and readable now.
- **Live execution needs setup (prerequisite, not a failure):** a Composio account + login/API key. No live tool call, link, or trigger may run until that is in place. Never ask for, paste, or print an API key in chat; the key is set up through Composio's own login/init flow (see Setup).

## Setup status (2026-11-19)

- **CLI installed and verified:** Composio CLI `@composio/cli@0.6.2` (linux-x64), installed from the official installer at `https://composio.dev/install`. The script was downloaded, read first (975 lines: downloads the official GitHub release `ComposioHQ/composio`, verifies SHA-256 checksum, installs user-level only — no sudo/apt), then run with `COMPOSIO_INSTALL_SHELL=none` (no shell-rc edits). Binary: `~/.composio/composio`; entry point: `~/.local/bin/composio` (symlink). Add `~/.local/bin` to PATH to use it in new terminals.
- **Verification (2026-11-19):**
  - `composio --version` → `0.6.2` ✅
  - `composio --help` → full command list (search/link/execute/listen/manage/…) ✅
  - `composio whoami` → `You are not logged in yet. Please run 'composio login'.` (exit 1) — expected, no account yet.
  - `composio search "send an email"` → same not-logged-in message — **no toolkit/tool listing is possible without login**, so there is nothing further to verify offline.
- **Verifikasi ulang 2026-11-19 ~09:37 WIB — hasil sama persis:** `--version` → `0.6.2`; `--help` lengkap (subcommand: version/upgrade/whoami/login/signup/setup/agent/logout/run/proxy/artifacts/install/tools/triggers/search/link/execute/connections/generate/orgs/config/dev/help); `whoami` → `You are not logged in yet. Please run 'composio login'.` (exit 1, stderr); `search "send an email"` → pesan not-logged-in yang sama. Binary `~/.composio/composio` + symlink `~/.local/bin/composio` masih ada. Signup page https://platform.composio.dev reachable (HTTP 307 redirect ke login/signup). Kesimpulan tidak berubah: CLI jalan, mentok di akun + login.
- **Perintah verifikasi 1 baris (begitu login selesai):** `export PATH="$HOME/.local/bin:$PATH"; composio whoami && composio search "send an email"` — expect `whoami` menampilkan org_id/project_id/user_id, dan `search` mengembalikan daftar tool (bukan pesan not-logged-in).
- **Source rules on disk:** `~/workspace/research/skills-composio/` (clone of `composio-community/skills`, `@composiohq/skills` v1.0.6, MIT; 31 rule files under `skills/composio/rules/`). Note: the path `~/workspace/research/skills/` does NOT exist — the real source dir is `skills-composio`.
- **Still missing — account + login (Yukka must do this himself; the agent stops here):**
  1. **Sign up (free):** open https://platform.composio.dev in your browser and create an account (free Hobby plan, 100,000 tool calls/month, no credit card; dashboard also at app.composio.dev). Do NOT let the agent create the account for you.
  2. **Log the CLI in:** in a terminal with `~/.local/bin` on PATH, run `composio login` (opens browser OAuth + org/project picker; use `composio login -y` to skip the picker). If no browser is handy, run `composio login --no-wait`, open the printed URL yourself, then complete with `composio login --key "<cli_key>" --no-wait`.
  3. **Verify:** run `composio whoami` — it must show your org_id, project_id, and user_id. Then `composio search "send an email"` must return tool results (not the login error).
  4. **SDK projects (only if building an app):** get a project API key from the dashboard at Settings → Project Settings → API Keys, store it as `COMPOSIO_API_KEY` in the project's `.env` (never paste it in chat), or run `composio init` inside the project dir.
  5. After login, tell Bella so the skill can be re-verified (whoami + a search) and marked fully live.

## What this is

Composio is a Tool Router: one integration layer that exposes 1000+ external apps as tools an agent can call, with per-user auth (each user connects their own Gmail/Slack/GitHub account), managed sessions, and Triggers (real-time webhook events such as "new email" or "new issue").

Two ways to use it:

1. **CLI — no code.** The agent searches for a tool, links the user's account if needed, then executes the tool directly.
2. **SDK — building an agent/app.** Code calls the Composio SDK; Tool Router handles sessions, auth, and tool routing. Framework integrations exist for Vercel AI SDK, OpenAI Agents, LangChain, Claude, CrewAI, and Mastra.

## When to use

- User wants to act on an external app directly (send email, create an issue, post a message) — CLI path.
- User wants to automate a recurring task through an external service — CLI path, or Triggers.
- Building an agent, app, or backend that integrates external tools — SDK path.
- Multi-user app where each user needs their own connection to an external service — SDK path with per-user IDs.

## When NOT to use

- The task needs no external app — do not route local work through Composio.
- No Composio account/key yet — read the rules and plan, but do not attempt live calls.
- A connector already exists in Muse for that service (e.g. Gmail, GitHub) — prefer the native connector unless the user explicitly asks for Composio.

## Setup (prerequisite for live use)

Working dir: any project dir for SDK work; home dir for CLI use. The CLI is installed and authenticated through Composio's own flow (`composio login`, then `composio whoami` to verify org/project/user). For agents without direct browser access there is a `--no-wait` login variant that returns a URL/key for the user to complete in their own browser. For SDK projects, run `composio init` inside the project directory to set up the API key.

Do NOT run any install script blindly and never paste credentials into chat. If the CLI is not installed, install it only via Composio's documented installer after reading it, and verify with `composio whoami` before any tool call.

## CLI workflow: search → link → execute

```bash
composio search "<query>"                              # find tools by use case
composio link [toolkit]                                # connect a user account (agents: always --no-wait)
composio execute "<TOOL_SLUG>" -d '{...input params}'  # execute a tool
composio listen                                          # listen for real-time trigger events
```

Input: a natural-language query (search), a toolkit name (link), a tool slug + JSON params (execute).
Output: tool results as JSON; link returns an auth URL/flow for the user to complete.

## SDK workflow: build with the Tool Router

1. `composio init` in the project dir (API key setup).
2. Create a session per user; keep the user ID stable and per-user (never share one user ID across users, never use an email as the raw ID — see `rules/tr-userid-best-practices.md`).
3. Fetch tools for the needed toolkits, execute through the router, handle auth states (auto auth in chat vs manual authorization flow).
4. For real-time behaviour, create triggers, subscribe in development, verify webhooks in production (see `rules/triggers-*.md`).

## Rule index (source: ~/workspace/research/skills-composio/skills/composio/rules/)

| Area | Rule files |
|---|---|
| Tool Router sessions | `tr-session-basic.md`, `tr-session-config.md`, `tr-session-lifecycle.md` |
| Auth | `tr-auth-auto.md`, `tr-auth-manual.md`, `tr-auth-connections.md`, `setup-api-keys.md` |
| User IDs / security | `tr-userid-best-practices.md` |
| Frameworks | `tr-framework-integration.md`, `tr-framework-ai-sdk.md`, `tr-framework-mastra.md` |
| MCP vs native tools | `tr-mcp-vs-native.md` |
| Toolkit query / status | `tr-toolkit-query.md`, `tr-building-chat-ui.md` |
| App tools (SDK) | `app-fetch-tools.md`, `app-execute-tools.md`, `app-toolkits.md`, `app-custom-tools.md`, `app-tool-versions.md`, `app-modifiers.md`, `app-auth-configs.md`, `app-auth-popup-ui.md`, `app-connected-accounts.md`, `app-user-context.md` |
| CLI | `composio-cli.md` |
| Building | `building-with-composio.md` |
| Triggers | `triggers-create.md`, `triggers-subscribe.md`, `triggers-manage.md`, `triggers-webhook.md` |

The consolidated single-file version is `~/workspace/research/skills-composio/skills/composio/AGENTS.md` (auto-generated from the rules; rebuild with `npm run build:agents` in the repo dir if rules change).

## Critical rules

- **User ID is a security boundary.** One stable ID per real user; never reuse IDs across users and never leak one user's tools/connections to another.
- **Auth state first.** Before executing, check connection status; if a connection is missing/expired, run the link/auth flow and let the user complete it — never work around auth.
- **Triggers: subscribe in dev, verify webhooks in prod.** Never trust an unverified webhook payload.
- **Preview before executing.** Show the tool slug + exact JSON params and get the user's go-ahead for any irreversible/external action (send, post, delete, pay), per standing rules.
- **Never print credentials.** API keys, CLI keys, and tokens stay out of chat, files, and logs.

## Limitations

- Needs a Composio account; free/paid limits depend on the user's plan — check live before promising volume.
- Tool availability varies per toolkit/app; `composio search` is the source of truth, not memory.
- Triggers depend on the app's webhook support; some apps only poll.
- This skill is the upstream rule set (v1.0.6 at clone time, 2026-11-19); re-clone/pull the repo to refresh rules.
