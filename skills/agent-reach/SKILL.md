---
name: agent-reach
description: >
  Read-only internet eyes: search and read X/Twitter, Reddit, YouTube (subtitles/transcription),
  GitHub, V2EX, Bilibili, Xiaohongshu, Xueqiu stock quotes, LinkedIn/Boss jobs, Instagram,
  Facebook, and Xiaoyuzhou podcasts through the agent-reach CLI — no paid API needed for the
  default channels. Use when the user mentions or pastes a link from one of those platforms, or
  asks to search/read something the built-in web search cannot reach. Read-only: never posts,
  comments, likes, or DMs; never logs in for the user and never asks for passwords.
---

# Agent Reach

One command reads every platform: `agent-reach`. Read-only, output is one JSON object per call.
Source repo (MIT, Python 3.10+, v1.6.1) cloned at `~/workspace/research/Agent-Reach`.
Full upstream skill + reference docs live there (`agent_reach/skill/`); the detail docs
`references/capabilities.md`, `references/maintenance.md`, `references/sessions.md` are copied
into this skill's `references/` folder — read them when the matching situation comes up.

## Installed state (verified 2026-11-19)

- CLI installed via `uv tool install` from the official GitHub release zip
  (`https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip`).
  `agent-reach version` prints `{"ok": true, "version": "1.6.1", "install_method": "uv"}`.
- Binary lives at `~/.local/bin/agent-reach`. That directory is NOT on the default `PATH` in
  this shell — either run with the full path or prefix commands with
  `export PATH="$HOME/.local/bin:$PATH"`.
- `agent-reach setup` was NOT run (it would link the upstream skill into other AIs and enable
  defaults). Not needed here: this skill dir is the Muse copy, and the default channels already
  answer. Run it only if the user asks to set up Agent Reach for another AI.
- Live test passed: `agent-reach v2ex hot --limit 2` returned real items (`ok: true`).
- `agent-reach doctor --text` status: github / youtube / v2ex / web = default, unverified
  (work, not live-checked yet); bilibili = `needs_setup` (bili-cli not installed — run
  `agent-reach add bilibili`); twitter / reddit / facebook / instagram / linkedin / boss /
  xueqiu / xiaoyuzhou / xiaohongshu = `not_added` (add on demand, see Management below).

## Routing: public first

- Public content first: use the agent's built-in search/read tools (add `site:<domain>` when
  useful). Check separately whether the body text, comments, and subtitles were actually
  retrieved; a summary, page shell, comment count, or subtitle-track list is NOT the content.
- Only use Reach when the built-in tools fail, return only part of what the user asked for, or
  the user asked for a channel-specific action (e.g. a site's own search, a thread with replies).
- If unsure which actions/params a channel has, run `agent-reach channels` first.
- A channel already added (default, or added via `add`) is used directly for search/read. For a
  channel not yet added, search/read first tries the public web and marks results
  `backend: public-web`. `--backend public-web` forces public-web only; `--backend <name>`
  forces a specific site tool.
- A platform name or link only identifies the source — it never auto-triggers install or login.

## Commands

```bash
export PATH="$HOME/.local/bin:$PATH"   # needed once per shell; binary is in ~/.local/bin
agent-reach channels                              # list channels, actions, params
agent-reach <channel> <action> [args]             # e.g. agent-reach github search "flap" --limit 5
agent-reach read <url>                            # picks the channel from the URL
agent-reach doctor --text                         # status of every channel (no network)
agent-reach check <channel> --text                # live-test a channel
```

Examples (default channels, no login):

```bash
agent-reach github search "agent skills" --limit 5
agent-reach github read Dadapy04/squeek
agent-reach youtube search "machine learning" --limit 5
agent-reach youtube subtitle <video-url-or-id> [--lang en]
agent-reach v2ex hot --limit 10
agent-reach v2ex read https://www.v2ex.com/t/123
agent-reach web search "query" --limit 5
agent-reach web read <url>
```

## Channels

| Channel | Level | What it does | Needs |
|---|---|---|---|
| bilibili | default | search, video info, hot, subtitles | none; subtitles may need login (scan QR) |
| v2ex | default | hot, node, topic + replies, user | none |
| github | default | search repos, read repo/README, read issue/PR incl. comments | none |
| youtube | default | video info, search, subtitles, speech-to-text | none; transcription needs a Groq or OpenAI key |
| web | default | web search, page read (fallback) | none |
| xiaohongshu | optional | search notes, read body, comments | login |
| xueqiu | optional | real-time quotes, stock search, hot posts/stocks | quotes need no login; hot posts/stocks need login |
| boss | optional | search jobs + JD | login |
| xiaoyuzhou | optional | podcast transcription | Groq key |
| linkedin | optional | search jobs, read job detail | public jobs need no login; site search needs login |
| reddit | optional | search posts, read body, comments, subreddit | login |
| twitter | experimental | search tweets, profile, user tweets, thread | login |
| facebook | experimental | search, page profile | login |
| instagram | experimental | search users, profile, user posts | login |

- `default`: works after install; can be removed, and updates will not re-add it.
- `optional`: enable with `agent-reach add <channel>` — its dependencies install automatically.
- `experimental`: works, but the platform's anti-scraping is stricter and it can break at any time.

## Results and errors

- `ok: true` → content is in `items`, each with `title / url / author / published_at / text`;
  raw data is in `raw`.
- `ok: false` → read `error.code` and follow `error.hint`:

| error.code | What to do |
|---|---|
| `NEED_SETUP` | Missing dependency or key. Run `agent-reach add <channel>`; if a key is needed, ask the user to provide it, then `agent-reach configure <key>` |
| `NEED_LOGIN` | Keep whatever results were already retrieved, tell the user login is needed; `agent-reach login <channel>` opens a browser window for the user to log in — never log in for them, never ask for a password |
| `UPSTREAM_BROKEN` | That platform is temporarily broken; `message` is the original error. Name the platform and the rough cause; only run `agent-reach update` once if the user agrees — do not retry in a loop |
| `TIMEOUT` | Check the failing stage and channel status (`agent-reach doctor --text`); do not retry repeatedly or reopen windows |
| `RATE_LIMITED` | The platform is rate-limiting; Reach already paused that channel — wait `retry_after_seconds`, do not switch backends |
| `PLATFORM_BLOCKED` | Platform wants verification (captcha/risk control). Stop; the user handles it on the official page. Do not switch accounts, backends, or browsers |
| `BUSY` | Browser busy for 2 minutes or a login window is open. Wait a while or until the user says they finished logging in; do not close the window or switch config |
| `NOT_FOUND` | Content does not exist; double-check the link or ID |
| `BAD_INPUT` | Wrong params; run `agent-reach channels` for the usage |

On `PLATFORM_BLOCKED`, `RATE_LIMITED`, `NEED_LOGIN`, or `BUSY`, stop that attempt — do not
swap accounts, backends, or browsers to force it through. A network failure or a failure on
this machine must not be reported as "the platform requires login".

## Login and the dedicated browser

- All browser channels share one dedicated browser (CloakBrowser preferred, falls back to the
  local Chrome), headless by default, auto-closes after 10 minutes idle, reopens on next call.
- Parallel calls are allowed (including from subagents): max 2 concurrent per platform, 4 total
  across platforms; extras queue automatically. Leave at least 10 seconds between two searches
  on the same platform.
- On first use of a site, if the user's Chrome is connected to the OpenCLI extension, the
  program copies that site's login once into the dedicated browser; the original browser is
  untouched. Only that one site is copied. The copied login is usually the main account —
  recommend a throwaway account. See `references/sessions.md` for login/refresh/logout details.
- Keys are never pasted in chat: the user runs `agent-reach configure groq-key` (or
  `openai-key`, `github-token`, `proxy`) in their own terminal.

## Platform notes

- Xiaohongshu `read` returns text description only — never claim to have understood images/video.
- Boss Zhipin search results with `salary_encoded=true`: never guess a salary number; read the
  job link for the readable salary in the detail.
- What each platform can/can't return and how complete results are: see
  `references/capabilities.md` when the user asks "what can it check / how complete is it".

## Management (user asks in plain language)

| User says | Run |
|---|---|
| Add a platform | `agent-reach add <channel>` — dependencies install automatically; only tell the user what they must do themselves (login or provide a key) |
| Remove a platform | `agent-reach remove <channel>` |
| Login / login expired | `agent-reach login <channel>` — user logs in personally in the opened window |
| Log out | `agent-reach logout <channel>` |
| Check status / what works | `agent-reach doctor --text`; live-test with `agent-reach check <channel> --text` |
| Upgrade / update | `agent-reach update` (only after the user agrees; if a result carries `meta.update`, mention the new version once per conversation with 1–3 notes from `meta.update.notes`) |
| Uninstall | First `agent-reach uninstall --dry-run` to show what will be removed; only run `agent-reach uninstall` after the user confirms |
| Let another AI use it | `agent-reach skill link <that AI's skill dir>`; `agent-reach skill` shows current locations |

Troubleshooting, browser maintenance, and uninstall details: `references/maintenance.md`.

## Limits

- READ-ONLY. Never post, comment, like, or DM. Never log in on the user's behalf, never ask
  for a password. Do NOT install the PyPI package named `agent-reach` — it is a different
  project; only the GitHub release zip above is this project.
- The dedicated browser reuses the user's existing login for a site when available; prefer a
  throwaway account for scraping-prone platforms (X/Reddit/Instagram) because the platform may
  restrict the account.
- Transcription (YouTube, Xiaoyuzhou) consumes a Groq/OpenAI Whisper quota — needs the user's
  key, configured by them, never pasted in chat.
- Respect each platform's rate limits; do not hammer searches (≥10s between same-platform
  searches, Reach enforces its own queues).
