---
name: nucleifuzzer-safe
description: NucleiFuzzer Safe — authorized-scope URL discovery + Nuclei fuzzing-template scanning (ParamSpider, waybackurls, gauplus, hakrawler, katana, uro, httpx, nuclei) with strict scope, rate-limit, and validation gates. Use only on targets with explicit authorization (bug bounty in-scope assets or own systems). Source https://github.com/0xKayala/NucleiFuzzer installed 21 Dec 2026 at Yukka request; upstream README in references/README-upstream.md. Tools are NOT installed by this skill; never run install.sh/setup.sh blindly.
---

# NucleiFuzzer Safe

Pipeline: URL discovery (ParamSpider + waybackurls + gauplus + hakrawler + katana) → dedupe (uro) → live filter (httpx) → Nuclei fuzzing templates → JSON/HTML report grouped by severity.

## Hard gates (Yukka rules on top)
1. **Scope first**: only assets explicitly in scope of an authorized program or owned by Yukka. Write scope list before any request; drop out-of-scope hosts from discovered URLs before scanning.
2. **Rate limit**: conservative default (nuclei -rl 10 or lower, -c low); respect program rate limits; stop on 429/WAF block, never rotate to evade.
3. **No destructive templates**: exclude dos, brute-force, default-login credential stuffing, and intrusive fuzzing on production unless program explicitly allows. Prefer detection-only templates.
4. **Findings are leads**: every nuclei hit needs manual validation with a minimal PoC before it is a KEEP; scanner output alone is never a finding.
5. **Own accounts only**, no real-user data; mask secrets/PII in reports.
6. Tools (nuclei, paramspider, waybackurls, gauplus, hakrawler, katana, httpx, uro) must be installed deliberately and verified (`tool -version`) before use; do not run upstream install.sh/setup.sh without Yukka approval. As of install date none are verified present on this machine — check first, claim nothing ran that did not.

## Workflow
1. Confirm scope + authorization + rate limit in writing.
2. Discover URLs per in-scope domain; merge + uro dedupe.
3. httpx live-filter (status, title, tech) — keep only in-scope live URLs with parameters for fuzzing templates.
4. Nuclei with fuzzing templates, severity filter medium+, JSONL output, rate-capped.
5. Triage hits: reproduce manually, dedupe by root cause, check program policy + known issues, then draft report (see report-writing / finding-triage skills).
