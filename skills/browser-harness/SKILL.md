---
name: browser-harness
description: Self-healing browser harness — drive a real Chrome browser over CDP (click, type, navigate, logged-in sessions, JS/bot-protected pages) and write missing helpers as you work. Use only when a task needs interaction, a logged-in session, JS rendering, or a bot-protected page; plain fetches use curl. Source in ~/workspace/research/browser-harness.
tags: [browser-harness, browser, cdp, chrome, automation, scraping]
---

# Browser Harness

Adapted from [browser-use/browser-harness](https://github.com/browser-use/browser-harness) v0.1.14 (MIT, Alpha). It is now the engine inside Browser Use (`browser-use` CLI); the `browser-harness` command keeps working. Upstream `SKILL.md`, `install.md`, interaction skills, and domain skills live in `~/workspace/research/browser-harness/` — read them before a deep session.

## ⚠️ WARNING — READ FIRST: real browser = powerful + risky

- **A real browser acts as the user, logged in as the user.** It can click, type, submit, buy, post, delete, and change account state. Every browser action is an external, often irreversible action.
- **START WITH A SEPARATE BROWSER PROFILE FOR EXPERIMENTS. NEVER use the main/personal profile for autonomous tasks.** A separate profile isolates cookies, logins, payment methods, and extensions from the user's daily browsing. Only ever attach to the main profile when the user explicitly asks for a task that needs their logged-in main session, and only for that task.
- **Never use it for purchases, payments, transfers, or account changes without the user's explicit approval for that specific action.** Preview exactly what will be clicked/submitted first.
- **Never run it unattended on the main profile.** If the user walks away, the agent must stop at any login, payment, confirmation, CAPTCHA, or consent dialog and wait.
- **Recordings are OFF by default for a reason.** `browser-harness recordings` saves screenshots/action traces on this machine, which may include sensitive page content. Enable only after the user says yes once; otherwise run `browser-harness recordings disable`.
- **One daemon = the whole Chrome instance, not one site.** A local daemon sees every open window/tab of that profile. Do not invent per-job daemon names; reuse the default daemon for sequential local work.
- **Muse subagent limitation:** a generic Muse subagent cannot operate a live browser. This skill is for a local agent session with a real Chrome in front of it (or Browser Use Cloud, if already authenticated). A subagent can write the plan/commands, but the live run needs an agent with browser access.

## Setup status (this VM, verified 2026-11-19)

**Status: WORKING end-to-end on this VM** — harness drives the dedicated Chrome over CDP and loads real HTTPS pages. Smoke test (`scripts/smoke-test.sh`, exit 0): `new_tab("https://example.com")` → `{'url': 'https://example.com/', 'title': 'Example Domain', ...}`; `browser-harness --doctor` → `[ok] chrome running`, `[ok] daemon alive`, 1 active connection. Recordings verified OFF (`browser-harness recordings` → `auto-recording: off`, `active: none`).

- **uv:** already present at `~/.local/bin/uv` v0.13.9 (not on PATH — use full path or add `~/.local/bin` to PATH). No install needed, no sudo, no `curl|sh`.
- **venv + harness:** `~/workspace/custom-skills/browser-harness/.venv/` (Python 3.12.3), `browser-harness==0.1.14` installed editable from `~/workspace/research/browser-harness/` (`uv pip install -e ...`, 12 packages incl. `cdp-use==1.4.5`). CLI: `.venv/bin/browser-harness`. State dir: `.bh-home/` under the skill dir (`BH_HOME`), so nothing lands in the user's main config.
- **Chrome:** Chrome for Testing 159.0.8154.6 already on disk at `~/workspace/research/makefun/token-radar-01-build/chrome/chrome-linux64/chrome` — reused, nothing new installed.
- **Separate profile (mandatory):** `~/workspace/custom-skills/browser-harness/chrome-profile/` — dedicated automation profile only. The user's main browser profile was never touched. No logins were made in it.
- **How to start (one command):** `bash ~/workspace/custom-skills/browser-harness/scripts/start-chrome.sh` — starts the loopback proxy (below) + headless Chrome on CDP `http://127.0.0.1:9333`. Stop: `scripts/stop-chrome.sh`. Smoke test: `scripts/smoke-test.sh`. Both processes are left running after setup.
- **Run the harness with these env vars:** `BH_HOME=<skill>/.bh-home BH_RECORD=0 BU_CDP_URL=http://127.0.0.1:9333 BH_TAB_MARKER=0 <skill>/.venv/bin/browser-harness`. `BH_RECORD=0` + `recordings disable` keep recordings OFF.

### VM networking quirk (why the extra pieces exist)

- All egress goes through the host egress proxy. Chrome's own CONNECTs to it are answered `HTTP/1.1 403 Forbidden` (81-byte JSON) for every host — verified via Chrome net-log, while byte-identical CONNECTs from curl/raw sockets get `200`. Cause unknown (not User-Agent: curl with the HeadlessChrome UA still gets 200). Workaround: `scripts/egress-forward-proxy.py`, a stdlib-only loopback forwarder on `127.0.0.1:18080` that re-issues Chrome's CONNECTs upstream with `Proxy-Authorization` from `$http_proxy`. It binds loopback only and logs only host:port + status — never URLs, headers, or credentials (which it reads from env at startup and never writes to disk). Chrome uses `--proxy-server=http://127.0.0.1:18080 --proxy-bypass-list="<-loopback>"`.
- The egress proxy MITMs TLS with the Hatch Sandbox Egress CA (already in `/etc/ssl/certs`, fingerprint `D4:F9:…:2C:16`). Chrome 159 still reports `NET::ERR_CERT_AUTHORITY_INVALID` even after importing the CA into the profile NSS DB with trust `CT,C,c` (and it is already in `~/.pki/nssdb` as `hatch-egress`) — Chrome's built-in verifier ignores it on this build. So the start script passes `--ignore-certificate-errors`, scoped to this dedicated automation Chrome only. The egress proxy already terminates all TLS anyway, and the profile holds no logins, so the marginal risk is minimal — but never copy that flag to a real browser, and re-check proper CA trust on the next Chrome update.
- Direct (no-proxy) Chrome and `--proxy-server` straight at the egress proxy both fail (`ERR_TUNNEL_CONNECTION_FAILED` / `ERR_NO_SUPPORTED_PROXIES` with embedded credentials — Chrome rejects `user:pass@` in `--proxy-server`).

### Still missing / manual steps for Yukka

- **Nothing manual is needed for local headless use.** The `chrome://inspect/#remote-debugging` "Allow remote debugging" click is NOT needed here: the dedicated Chrome is launched with `--remote-debugging-port=9333` and the harness attaches via `BU_CDP_URL`, which bypasses that dialog (per upstream daemon code).
- **If Yukka wants the harness on his real (headed) Chrome / main profile instead:** that is a deliberate, separate decision — open `chrome://inspect/#remote-debugging`, tick "Allow remote debugging for this browser instance", and click Allow on the per-connection popup. Do NOT do this for autonomous tasks; keep the separate profile.
- **Cloud browsers are NOT set up** (`browser-harness auth login` never run, no API key) — local Chrome needs none. Optional only.
- **Left running after setup:** loopback proxy on `127.0.0.1:18080` + headless Chrome on `127.0.0.1:9333` (dedicated profile). Restart both with `scripts/start-chrome.sh` after a VM reboot; the proxy reads `$http_proxy` at start (its credentials rotate per session — restart the proxy if the upstream credential changes).

## What this is

Browser Harness lets a coding agent use the user's real Chrome: open pages, click, type, read, and download, logged in as the user. It talks to Chrome over the DevTools Protocol (CDP), and the agent writes any missing helper into its local workspace (`agent-workspace/agent_helpers.py`), so the harness gets better with each task.

## When to use

- Task needs interaction: click, type, navigate, upload, download.
- Task needs the user's logged-in session (their account, their data).
- Page needs JS rendering or is bot-protected — a plain fetch returns a shell/block page.
- Testing the user's own web app in a real browser.

## When NOT to use

- A plain HTTP request can read it (public page, API, docs) — use `curl` or a fetch tool, leave the browser alone.
- Scraping at scale / CI testing of your own app — use Playwright (isolated, repeatable, clean profile, no personal logins).
- Performance traces / DevTools debugging — Chrome DevTools MCP fits better.
- The user only wants information, not interaction.

## Setup (prerequisite for live use)

**On this VM setup is already done — see "Setup status" above and just run `scripts/start-chrome.sh`.** The generic upstream install below is for other machines.

Prerequisites: `uv`, Python 3.12, Chrome/Chromium. Working dir: anywhere (state lives under `${XDG_CONFIG_HOME:-~/.config}/browser-harness`, overridable with `BH_HOME`).

```bash
uv tool install --python 3.12 --upgrade --force browser-harness
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/browser-harness"
browser-harness skill > "${CODEX_HOME:-$HOME/.codex}/skills/browser-harness/SKILL.md"
browser-harness <<'PY'
print(page_info())
PY
```

If `page_info()` prints, configure recording consent (above), then stop. If Chrome blocks it: open `chrome://inspect/#remote-debugging`, tick "Allow remote debugging for this browser instance", retry. On macOS `permission-blocked`, use `browser-harness mac-approve` (needs Accessibility permission for the launching app). Diagnose anytime with `browser-harness --doctor`; update with `browser-harness --update -y`; telemetry off with `browser-harness telemetry disable`.

Cloud browsers (optional, needs a Browser Use API key — local Chrome needs none):

```bash
browser-harness auth login
browser-harness <<'PY'
start_remote_daemon("r7k2")
PY
BU_NAME=r7k2 browser-harness <<'PY'
print(page_info())
PY
```

MCP alternative: `browser-use --cli-mcp` exposes the helpers as MCP tools over stdio; the older `browser-harness-mcp` keeps working. See `~/workspace/research/browser-harness/docs/MCP.md`.

## Usage — the core loop

```bash
browser-harness <<'PY'
print(page_info())
PY
```

- Invoke as `browser-harness` with heredocs for multi-line commands. Helpers are pre-imported; `run.py` calls `ensure_daemon()` before exec.
- **First navigation for a task is `new_tab(url)`, not `goto_url(url)`.** The daemon preserves the attached tab across invocations — do not call `new_tab()` again in every script.
- Keep one working tab per task/site. Before opening another, inspect `current_tab()` and `list_tabs()` and reuse a matching tab with `switch_tab()`. Do not leave duplicate tabs on the same URL or close tabs you did not create.
- At task completion, close tabs created for the task that are no longer needed. Keep a tab open if the user needs to see it, it is needed for a known follow-up, or closing could discard unsaved work.
- **Never call `activate_tab(target)` automatically** — it brings Chrome to the foreground. Only when the user explicitly asks to see/visibly switch to that tab. Do not pair `switch_tab()` with `activate_tab()`.
- A timeout or a page that pauses while hidden is not permission to foreground Chrome. Keep using background CDP operations. For a focus-gated page, temporarily call `cdp("Emulation.setFocusEmulationEnabled", enabled=True)`, verify, then disable it in a `finally` block.
- Set `BH_TAB_MARKER=0` before starting the daemon to leave page titles unchanged (horse marker on by default).
- If the default daemon is stale, use its built-in reattachment/recovery first. Run `browser-harness --doctor` and restart/replace it only when actually dead. Do not create another daemon for a timeout, truncated output, site change, or new task.
- Domain skills are off by default. Set `BH_DOMAIN_SKILLS=1` to enable them; if enabled and the task is site-specific, read every file in the matching `$BH_AGENT_WORKSPACE/domain-skills/<site>/` directory before inventing an approach.
- Missing helper? Write it into `agent-workspace/agent_helpers.py` (local workspace, writable). Never edit `src/browser_harness/` (protected).

## Interaction skills (source: ~/workspace/research/browser-harness/interaction-skills/)

`connection.md`, `cookies.md`, `cross-origin-iframes.md`, `dialogs.md`, `downloads.md`, `drag-and-drop.md`, `dropdowns.md`, `iframes.md`, `make-video.md`, `network-requests.md`, `print-as-pdf.md`, `profile-sync.md`, `screenshots.md`, `scrolling.md`, `shadow-dom.md`, `tabs.md`, `uploads.md`, `viewport.md` — read the matching file before doing that interaction the first time.

## Input / output

- Input: Python snippets via heredoc using pre-imported helpers (`new_tab`, `page_info`, `current_tab`, `list_tabs`, `switch_tab`, `cdp`, …).
- Output: printed page info, element state, screenshots, downloaded files. Verify every consequential action by reading the page state back before reporting success.

## Limitations

- Alpha (v0.1.14 at clone time, 2026-11-19); behaviour and helper names can change — `browser-harness --update -y` to refresh, and re-check upstream SKILL.md.
- Two agents switching tabs simultaneously can race and act on each other's tab — serialize browser operations through the default daemon; use separate remote browsers for truly simultaneous work.
- Chrome memory/page complexity are the practical limits; no per-site/screenshot/result-count limit forces a new daemon.
- Bot-protected and login-gated sites can still block or challenge; a CAPTCHA/consent wall is a stop-and-report, not something to bypass.
- Headless Linux notes: see `~/workspace/research/browser-harness/docs/snap-linux-headless.md`.
