---
name: web-recon-nuclei
description: End-to-end Web2 reconnaissance and vulnerability scanning for bug bounty hunting using the installed NucleiFuzzer toolchain (subdomain enumeration, live-host probing, URL collection, nuclei template sweep, finding triage). Use when starting a Web2 hunt on a named in-scope target to map the attack surface and turn scanner output into testable leads.
---

# Web Recon with NucleiFuzzer

## Gap this fills (no-dupe)

- `agentic-bug-hunter` lists recon tools in a single bullet (subfinder, httpx, katana, nuclei sweep, JS secrets) with no runnable sequence, no scope handling, and no triage method for scanner output.
- `security-audit-hunt` covers recon for cloned repos and source-led audits, not live Web2 asset discovery.
- NucleiFuzzer is already installed as a tool (wrapper `~/workspace/tools/bin/nf`, nuclei v3.11.1, katana, httpx, waybackurls, gauplus, hakrawler, uro, ParamSpider, 14,341 nuclei templates) but no skill tells an agent how to run it end to end. This skill is that playbook: scope in, assets out, findings triaged into leads.
- It does NOT replace `agentic-bug-hunter`: scanner output is never a finding. Every lead from this skill still goes through manual validation and the 7-Question Gate there.

## Hard rules (Yukka's — non-negotiable)

- Only scan targets Yukka named, and only assets inside the program scope. Read the FULL scope page first and write the exact in-scope domains into the run notes before any command runs. Out-of-scope hosts are never probed, even if the scanner discovers them.
- Never run a scan without his say-so for that target. A scan is active probing; it is not passive reading.
- Submit rule (Yukka 19 Nov ~02:14 WIB): FREE submissions auto-submit when perfect (fee $0 verified live, gate passed, PoC/check fully passed, draft complete) — fix what is lacking first. Scanner output is a lead list, not a report.
- Never pay a fee without reporting it to him first. Recon tools here are free; the submit fee is checked by `bounty_gate_fee_check` before any submission.
- Web2 PoCs use his own test accounts only (attacker + victim, both his). Never use real credentials or production data, never test availability against a live service beyond the scoped scan itself.

## Tool status (verified 2026-11-19)

- Wrapper: `~/workspace/tools/bin/nf` runs `~/workspace/research/NucleiFuzzer/nucleifuzzer.py`. It sets its own PATH (`~/go/bin`, `~/.local/bin`, `~/workspace/tools/go/bin`).
- Present and verified: `nuclei` v3.11.1, `katana` v1.8.0, `httpx` v1.12.0, `waybackurls`, `gauplus`, `hakrawler` in `~/go/bin`; `uro` via pip `--user`; ParamSpider and nuclei-templates (14,341 templates) in `~/workspace/research/`.
- Missing: `subfinder`, `dnsx`, `ffuf`, `dalfox`, `arjun`, `sqlmap`, `trufflehog`, `gitleaks`. NucleiFuzzer's `--update` installs missing tools; run it only when a hunt actually needs one of them, and report what it installed.
- Go toolchain lives at `~/workspace/tools/go` (Go 1.27.4). Large Go builds need `GOTMPDIR` in home (`/tmp` tmpfs is only 512 MB). The repo `install.sh`/`setup.sh` were NOT run (they need sudo and `/opt`); do not run them.
- Check with `which <tool>` (with the NucleiFuzzer PATH exported) before relying on any tool. If a tool is missing, report the exact install command instead of silently skipping that step.

## Method: one run, four stages

- Work in `~/workspace/research/<program>/recon/` and keep every stage's raw output there. Never scan from a directory that mixes programs.
- Stage 0, scope file: write `scope.txt` with the exact in-scope domains from the program page, plus the program URL and the date checked. Every later stage reads its target list from this file. If the scope page lists exclusions (rate limits, forbidden paths, no automated scanning of a host), copy them into `scope.txt` too.
- Stage 1, asset discovery: enumerate subdomains for each in-scope root domain, then probe which hosts are live. NucleiFuzzer does this internally; for a manual pass use `httpx` on the subdomain list and keep only live hosts with their status code, title, and tech fingerprint. Drop dead hosts from the target list and record the count.
- Stage 2, URL collection: run `katana` (crawl), `waybackurls`, and `gauplus` against the live hosts, merge the URLs, dedupe with `uro`, and filter to in-scope hosts only. This is the crawl corpus. Keep the raw and deduped lists; the deduped list is what later stages consume.
- Stage 3, nuclei sweep: run NucleiFuzzer against the live hosts. Default run: `~/workspace/tools/bin/nf -d <domain>` for one domain, or `-f targets.txt` for a batch. Use `--fast` only when the scope page allows aggressive scanning; default to the standard rate. Add `--deep` when the target is small and the scope allows a thorough pass. Never use `--ai` (it needs a Gemini API key that is not set up).
- Stage 4, triage: every nuclei hit becomes a lead with status `untested`, never a finding. Deduplicate identical template hits on identical endpoints, group by host and template severity, and rank critical and high first. For each lead record the template ID, the exact URL, the observed evidence, and the manual check that would confirm or kill it.

## Method: turning leads into validated bugs

- Work the lead board top down, one lead at a time. A lead dies fast if the manual check shows it is a false positive, out of scope, or already-known behavior.
- Confirm each surviving lead by hand with the exact request the scanner made, reproduced manually, plus the impact step the scanner cannot show (read another user's data, reach internal metadata, execute code). A scanner 200 response is not impact.
- Validation flags: `--validate` runs active validation with SQLMap and Dalfox. Use it only on leads that already look real, and only inside scope, because it sends exploit payloads. Most leads should be validated by hand first; `--validate` is a second opinion, not a first pass.
- Every lead that survives manual validation goes to `agentic-bug-hunter` Phase 4 (7-Question Gate) before any report is drafted. Leads that fail go on the dead list with the reason, so they are never re-tested.
- Keep the session note discipline from `agentic-bug-hunter`: interesting leads with timestamps, dead ends (never revisit), anomalies (unexpected 200s, timing differences), rabbit holes time-boxed to 15 minutes each.

## Rate limits, WAFs, and etiquette

- Respect the program's stated rate limits. If the scope page forbids automated scanning, do not run NucleiFuzzer at all; fall back to manual recon only.
- If the target starts returning 429 or 403 across the board, stop the scan, wait, and lower the rate. Hammering a WAF burns the IP, triggers rate limits, and finds the same bugs everyone else finds.
- Scan during the target's quiet hours when the program allows it, and keep the run window bounded: one full sweep per target per day is enough. Re-sweeps only after a scope change or a new template pack.
- Update templates weekly at most (`nf --update` or a nuclei template pull), not before every run. Template churn without a scope change produces noise, not findings.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading a target's public repos and prior issues when a lead points at a known component.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [HackerOne Hacktivity](https://hackerone.com/hacktivity) for disclosed reports on the program; read at least 3 before hunting it so known scanner hits are not re-reported.
- [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates) for what each template checks and its severity, when triaging a hit.
- [HackTricks](https://book.hacktricks.xyz) for attack technique reference during manual validation of a lead.

## Alternatives for better results

- When nuclei finds nothing above low severity, the value is in the URL corpus, not the sweep. Hunt the corpus manually for business-logic and auth gaps (IDOR, BOLA, workflow skips) using `agentic-bug-hunter` checklists.
- When a new feature launched in the last 30 days, crawl it first and deepest: newest features have the lowest security maturity.
- When the same template fires on many hosts, check whether it is a shared component (CDN, framework, SaaS) before reporting it per host; one root cause, one report.
