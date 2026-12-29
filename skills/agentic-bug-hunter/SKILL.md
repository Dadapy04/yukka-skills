---
name: agentic-bug-hunter
description: Bug bounty hunting playbook distilled from AwareXone Agentic-Bug-Hunter (recon to report, Web2 and Web3/smart-contract classes, Foundry PoC, 7-Question Gate validation, bounty report writing). Use for any bug bounty task: picking a target, doing recon, auditing smart contracts or web apps, validating a finding, writing a PoC, or drafting a submission for HackerOne, Bugcrowd, Intigriti, or Immunefi. Source repo cloned at ~/workspace/research/agentic-bug-hunter.
---

# Agentic Bug Hunter

Distilled from [AwareXone/Agentic-Bug-Hunter](https://github.com/awarexone/Agentic-Bug-Hunter) (MIT, Python 3.10+, CLI `bughunter`, Claude Code plugin). Full source, all 19 skill domains, and the Web3 knowledge base live in `~/workspace/research/agentic-bug-hunter` — read the relevant file there before a deep hunt instead of re-deriving it here.

## The only question that matters

> "Can an attacker do this RIGHT NOW against a real user who has taken NO unusual actions, and does it cause real harm (stolen money, leaked PII, account takeover, code execution)?"

- If the answer is NO, stop. Do not write it up. Do not explore further. Move on.

- "Could theoretically allow..." is not a bug. "Could be used in a chain if..." means build the chain first, then report. Dead code, unreachable code, and wrong-but-harmless code are not bugs.

- Prove actual harm or drop it. A working PoC is the proof; a theory is not.

## Critical rules

- Read the FULL scope first and verify every asset belongs to the target org before touching it. Only hunt in-scope targets on authorized programs (HackerOne, Bugcrowd, Intigriti, Immunefi, Cantina, or a program's own bounty page).

- Never hunt a target the user has not named. Never submit anything to a bounty program without the user's explicit approval for that specific submission.

- Never run an exploit against mainnet or a live production system. Smart contract PoCs run on a local Foundry fork only. Web2 PoCs use the hunter's own test accounts only (attacker account + victim account, both owned by the user).

- Kill weak findings fast. Run the 7-Question Gate before writing any report. An N/A (invalid) submission hurts the user's validity ratio; an Informative is neutral; only submit what passes the gate.

- 5-minute rule: nothing after 5 minutes of probing (all 401/403/404, no clear attack path) means move on. 1-hour rule: stuck on one target for an hour with no progress means switch context.

- One bug class at a time, go deep, do not spray. Do not over-rely on automation: scanners hit WAFs, trigger rate limits, and find the same bugs everyone else finds.

- Hunt less-saturated classes. XSS/SSRF/XXE have the most competition. Expand into cache poisoning, business logic, race conditions, OAuth/OIDC chains, CI/CD attacks, mobile, and Web3 accounting bugs.

- Depth over breadth for Web3: pick ONE protocol, spend 3 to 5 days becoming the expert. Protocol-specific knowledge compounds; the 10-protocol tourist finds nothing.

- Never lose a lead. Keep a lead board: after recon, list every lead with status (untested, testing, dead, confirmed). Focus on one lead at a time and surface stale high-priority leads instead of forgetting them.

## Workflow: recon, learn, hunt, validate, report

### Phase 1: Recon

- Map the attack surface before testing anything. For Web2: subdomain enumeration (`subfinder`, `assetfinder`), live host probing (`httpx`, `dnsx`), URL collection (`katana`, `waybackurls`, `gau`), nuclei sweep for critical/high templates, JS secret extraction (SecretFinder), and scope retrieval from the program page.

- For Web3: clone the target repo, read `SECURITY.md` and the changelog for security fixes, list every in-scope contract, and note the protocol's crown jewels (where the money sits: vaults, bridges, staking, oracles, admin roles).

- Fingerprint the stack from headers and cookies (Laravel, WordPress, Express, Next.js, GraphQL) and check the framework quick wins: `/.env`, `/actuator/env`, `/wp-json/wp/v2/users`, GraphQL introspection, exposed `.git/config`.

- Quick wins checklist: subdomain takeover fingerprints, exposed `.git` and `.env`, default credentials, JS secrets, open redirects, CORS reflection with credentials, S3/cloud buckets, GraphQL introspection, Spring actuators, open Firebase (`/.json`).

### Phase 2: Learn (pre-hunt intelligence)

- Read at least 3 disclosed reports for the program (HackerOne Hacktivity, Immunefi, Solodit for Web3). Get the fix commit for a similar bug, read the diff, identify the anti-pattern, then grep the target for that same anti-pattern.

- Build a threat model: crown jewels, unauthenticated surface (login, register, password reset, public APIs), authenticated surface, cross-tenant parameters, admin endpoints. Rank by crown jewel times easiest entry.

- Use the app as a real user for 15+ minutes first. Know the business model, the tech stack, and the auth system before hunting. Prepare 2 test accounts (attacker + victim).

- Think like the developer: what was the simplest implementation, what shortcut would a tired dev take, where is auth checked (controller, middleware, DB layer), and what happens when endpoint B is called without going through endpoint A.

### Phase 3: Hunt

- Hunt the feature, not the endpoint. Find all endpoints serving one feature, then test the interaction between them. Authorization inconsistency is the strongest signal: if auth is checked in 9 places but not the 10th, that is the bug.

- New features (launched in the last 30 days) have the lowest security maturity. Follow the money: payments, billing, credits, and refunds are where developers take the most shortcuts.

- When bug A is found, hunt for B and C nearby (A-to-B cluster hunting). One report per chain, not per bug; chains pay 3 to 10x more. Known chains: IDOR read to PUT/DELETE on the same endpoint; SSRF to cloud metadata to IAM exfil; stored XSS to session hijack; open redirect to OAuth code theft; S3 listing to JS bundle secrets to OAuth chain; rate limit bypass to OTP brute force to ATO.

- Keep a session note file: interesting leads with timestamps, dead ends (never revisit), anomalies (unexpected 200s, timing differences), rabbit holes time-boxed to 15 minutes each, and confirmed bugs.

- Two-eye approach: combine systematic testing (checklist per bug class) with anomaly detection (watch for unexpected behavior).

## Web3: the 10 smart contract bug classes

Read `web3/02-bug-classes.md` in the source repo for full patterns, grep commands, kill signals, and paid examples. The classes, in frequency order:

1. **Accounting state desynchronization.** Balance or supply variables updated in the normal path but not in an early return, revert, or alternate path. Grep every write to each balance/supply variable and compare all paths through claim, redeem, deposit, and withdraw.

2. **Access control.** Missing modifier on a sibling function is the classic: if `vote()` has `onlyRole(VOTER)`, check `poke()`, `reset()`, and `harvest()`. Also check existence vs ownership (does the code check `msg.sender == owner`, or only that an owner exists), silent modifiers using `if` without revert, and unprotected `initialize()` on proxies.

3. **Incomplete code path.** Function families that handle only part of the job: create vs update pairs, refunds that handle ETH but not ERC20, ERC4626 `deposit()` vs `mint()` and `withdraw()` vs `redeem()` behaving differently, `safeApprove` without zero-reset.

4. **Off-by-one and boundary conditions.** Every `>` should be questioned (should it be `>=`); every loop break should be questioned (should it also break when equal). Check epoch boundaries, first-depositor edge cases, and rounding at zero.

5. **Oracle and price manipulation.** Chainlink: stale price (no `updatedAt` freshness check), deprecated `latestAnswer()`. Pyth: missing confidence-interval and staleness checks. AMM spot price as an oracle is flash-loan manipulable. Any pricing logic reading a spot price is suspect.

6. **ERC4626 vault bugs.** First-depositor inflation (donation attack), share-price manipulation via direct token donation, `preview` vs actual mismatch, and fee-on-transfer token incompatibility where amount received differs from amount sent.

7. **Reentrancy, all variants.** Classic ETH reentrancy, ERC721/ERC1155 `onReceived` hooks, ERC777 hooks, cross-function reentrancy (state shared across functions), and read-only reentrancy (view functions returning stale state mid-call).

8. **Flash loan attacks.** Flash-loan-funded governance votes, oracle manipulation, and LP share minting inside a single transaction. Ask: does zero-cost capital change the math?

9. **Signature replay.** Missing nonce, missing chain ID or domain separator, signatures valid across chains or contracts, `permit` frontrunning DoS, and malleable signatures.

10. **Proxy and upgrade bugs.** Uninitialized implementation (Wormhole, $10M), storage slot collisions between proxy and implementation, missing upgrade authorization, and initializer callable more than once.

### The attacker validation template (apply to every Web3 finding)

- Setup: what does the attacker need (wallet, capital, any whitelisted permission)?
- Call: exact transactions, exact order, exact function names.
- Result: what does the attacker end up with that they did not start with?
- Cost: gas plus capital plus flash loan fee.
- Detect: can anyone stop or reverse it?
- Net ROI: gain X at cost Y. Is Y much smaller than X?

- If steps 2 and 3 cannot be filled with specific function calls, it is not a real bug. Stop and move on.

### The 10 attacker questions (ask for every external function)

- What if `amount = 0`? What if the function is called twice in the same block? What if it is called before `initialize()`? What if it is front-run? What if the external call fails and state is half-updated? What if the token has fee-on-transfer? What if `address(0)` or a malicious contract is passed? What if `type(uint256).max` is passed? Can it combine with a flash loan? Does a sibling function lack the same modifier this one has?

### Try to kill your own finding first (6 triager counter-questions)

- Is there an upstream check that actually prevents this? Is it documented intended behavior? Does exploitation require admin or privileged access? Is the economic cost greater than the gain? Was it flagged in a prior audit as acknowledged or risk accepted? Is the sensitive data already publicly visible?

- One YES means kill it and move on.

### Web3 grep arsenal

- Read `web3/03-grep-arsenal.md` for the full pattern list. Core greps: `tx.origin`, `delegatecall`, `selfdestruct`, `block.timestamp` as randomness or deadline, `.call{value:}` before state updates, `balanceOf` used for pricing, missing `nonReentrant`, `ecrecover` without nonce or chain ID, and every comparison operator near a boundary.

- Static analysis before manual review: run Slither and Aderyn over the in-scope contracts, then manually verify every high finding (both tools produce false positives). Use Semgrep security packs for JS/TS/Python/Go backends.

## Web2: top bug classes (checklists)

Full checklists with bypass tables live in the repo's `SKILL.md` and `skills/web2-vuln-classes/`. The highest-value classes:

- **IDOR/BOLA.** Test 10 variants: direct path ID, body param, GraphQL node ID, batch/bulk IDs, nested parent ID, file path, predictable IDs, method swap (GET 403 but PUT works), version rollback (`/api/v1/` vs `/api/v2/`), header injection (`X-User-ID`). Always test with two accounts and try PUT/DELETE/PATCH, not just GET.

- **SSRF.** Cloud metadata `169.254.169.254`, internal services (Redis 6379, Elasticsearch 9200, MongoDB 27017), protocol bypass (`file://`, `dict://`, `gopher://`), and the 11 IP bypass techniques (decimal, hex, octal, short IP, IPv6, redirect chain, DNS rebinding, URL encoding, unicode numerals, protocol smuggling). DNS-only callback is Informational, not a bug; internal access or metadata read is the bug.

- **OAuth/OIDC.** Missing `state`, wildcard `redirect_uri`, missing PKCE, implicit flow, open redirect chained into OAuth code theft. Use the 11 open-redirect bypass techniques (double encoding, backslash, `@`-trick, protocol-relative, tab injection, parameter pollution).

- **File upload.** Double extension, case variation, alternative extensions (`.phtml`, `.phar`), Content-Type spoof, magic bytes, `.htaccess` upload, SVG XSS, race condition before cleanup, polyglot JPEG/PHP, Zip Slip.

- **Race conditions.** Coupon codes, gift card redemption, fund transfer, voting limits, OTP verification. Fire parallel requests (20x with `xargs -P 20` or Burp Turbo Intruder single-packet attack).

- **Business logic.** Negative quantities, price parameter tampering, workflow skip (pay without checkout), role escalation via registration fields, privilege persistence after downgrade.

- **XSS.** Grep sinks (`innerHTML`, `outerHTML`, `document.write`, `eval`, `new Function`). Escalate: XSS plus sensitive page, CSRF token theft, service worker persistence, fake login form for ATO, chatbot response stored XSS.

- **SQLi.** Error-based detection, union-based, comment/case/encoding WAF bypasses. Confirm with data exfiltration, not just an error message.

- **GraphQL.** Introspection alone is Informational. Hunt missing field-level auth (especially `node()` bypassing per-object auth) and batching attacks that bypass rate limits (100 login attempts in one request).

- **LLM and agentic AI (OWASP ASI01 to ASI10).** Prompt injection, tool misuse (AI calling tools with attacker-controlled params), data exfil via crafted prompts, privilege escalation through broader agent permissions, indirect injection via poisoned documents, excessive agency (destructive actions without confirmation), model DoS, insecure output, supply chain (compromised MCP servers or plugins), sensitive disclosure. ASI alone is Informational; chain it to IDOR, exfil, RCE, or ATO for a paid bounty.

- **Cache poisoning and web cache deception.** Unkeyed headers (`X-Forwarded-Host`, `X-Original-URL`), parameter cloaking, fat GET, tricking the cache into storing a private response under a static extension.

- **HTTP request smuggling.** CL.TE, TE.CL, H2.CL, TE obfuscation. Use Burp HTTP Request Smuggler for detection.

- **Subdomain takeover.** Dangling CNAMEs to GitHub Pages, Heroku, Azure, Netlify, S3. Escalate with cookies (`.target.com` scope), OAuth redirect URIs, or CSP bypass.

- **Account takeover paths.** Password reset poisoning (Host header), reset token in Referer leak, predictable or brute-forceable reset tokens, token reuse or non-expiry, email change without re-authentication, OAuth linking abuse, session fixation.

- **SSTI.** Detection payloads per engine (`{{7*7}}` Jinja2/Twig, `${7*7}` Freemarker, `<%= 7*7 %>` ERB). Test name, bio, email template, PDF generator, and search fields.

## PoC: Foundry for Web3

- Read `web3/04-poc-and-foundry.md` for the full cheatcode reference and 18 exploit pattern templates (oracle manipulation, reentrancy, ERC4626 inflation, flash swap callback, signature replay, donation attack, and more).

- Standard setup: clone the Immunefi PoC template or start a blank Foundry project, pin a fork block with `vm.createFork(rpcUrl, blockNumber)`, write the exploit as a Foundry test, and run `forge test -vvv`. The PoC must print the attacker's profit (start balance vs end balance) so the triager sees the gain in one glance.

- Essential cheatcodes: `vm.prank` and `vm.startPrank` for caller control, `vm.deal` and `vm.store` for state manipulation, `vm.createFork` and `vm.selectFork` for fork control, `vm.warp` and `vm.roll` for time and block control, `vm.mockCall` for mocking, `vm.sign` for signature helpers, and `vm.expectRevert` for assertions.

- A passing PoC shows the exploit transaction succeeding and the attacker ending with more than they started. If the PoC needs mainnet state that cannot be forked, say so plainly instead of faking it.

## Phase 4: Validate (the 7-Question Gate)

All 7 must be YES. Any NO means stop.

1. Can I exploit this RIGHT NOW with a real PoC? Write the exact request or transaction. No working PoC means kill it.
2. Does it affect a REAL user who took NO unusual actions? No chain of 5 preconditions.
3. Is the impact concrete (money, PII, ATO, RCE)? "Technically possible" is not impact.
4. Is this in scope per the program policy? Check the exact domain or contract against the scope page.
5. Did I check Hacktivity, the changelog, and prior audits for duplicates? Search disclosed reports and the 5 most recent reports for the program.
6. Is this NOT on the always-rejected list? Missing security headers, missing SPF/DKIM/DMARC, introspection alone, banner disclosure without a working CVE, clickjacking on non-sensitive pages, self-XSS, open redirect alone, logout CSRF, no rate limit on non-critical forms, and similar are rejected unless chained to real impact.
7. Would a tired triager at 5pm on Friday say "yes, that is a real bug"?

- Then run the 4 pre-submission gates: reality check (real requests, in scope, reproducible from scratch, evidence captured), impact validation (answer what the attacker can DO that they could not before), deduplication check, and report quality check.

- Severity: use CVSS 3.1 and the program's own severity definitions. Typical anchors: IDOR read PII 6.5 Medium, IDOR write 7.5 High, auth bypass to admin 9.8 Critical, SSRF to cloud metadata 9.1 Critical, stored XSS 5.4 to 8.8, SQLi data exfil 8.6 High, race condition double spend 7.5 High, JWT none algorithm 9.1 Critical.

## Phase 5: Report

- Title formula: `[Bug Class] in [Exact Endpoint/Feature] allows [attacker role] to [impact] [victim scope]`. Good: "IDOR in /api/v2/invoices/{id} allows authenticated user to read any customer's invoice data". Bad: "IDOR vulnerability found".

- First paragraph formula: an attacker with X access level can do exact action by method, resulting in business harm. State prerequisites and reversibility in one sentence.

- Immunefi report structure: title, summary (2 to 3 sentences), vulnerability details (root cause plus exact location), impact (quantified: N users, $ amount, data type), PoC (copy-pasteable Foundry test or HTTP requests), recommended fix (1 to 2 sentences, concrete), references.

- HackerOne and Bugcrowd structure: title, summary, steps to reproduce (exact requests), supporting material (screenshot or video showing actual impact, not just a 200 response), impact, severity with CVSS, remediation.

- Human tone rules: start sentences with the impact, not the vulnerability name. Write like explaining to a smart developer. Use "I" and active voice. One concrete example beats three abstract sentences. Keep the report under 600 words. No em dashes, no "comprehensive", "leverage", "seamless", or "ensure".

- 60-second pre-submit checklist: title follows the formula, first sentence states exact impact, steps are copy-paste ready, evidence shows the bug (not just a 200), two test accounts were used, CVSS is calculated, fix is one sentence, no typos in paths, under 600 words, claimed severity matches described impact.

- Severity escalation language: if the program downgrades, counter with specifics ("attacker needs only a free account", "affects N users", "show me the report number, I searched and found none", "show me the documentation that states this is intended").

## Tools

- Web2 recon and fuzzing: `subfinder`, `httpx`, `dnsx`, `nuclei`, `katana`, `ffuf`, `waybackurls`, `gau`, `dalfox`, `anew`, `gf`, `interactsh-client`, `arjun`, `paramspider`, `kiterunner`, `sqlmap`, `trufflehog`, `gitleaks`, `subzy`. Install with `./install_tools.sh` from the source repo (needs Go and Homebrew on macOS; on Linux use the package manager or `go install` per tool).

- Static analysis: `semgrep --config=p/security-audit`, `semgrep --config=p/owasp-top-ten`, plus language packs. Slither and Aderyn for Solidity.

- Web3: Foundry (`forge`, `cast`, `anvil`) for PoCs and fork testing. The repo's `web3/04-poc-and-foundry.md` holds the cheatcode reference and 18 exploit templates.

- The repo also ships a standalone CLI (`bughunter hunt target.com`, `bughunter recon target.com`, `bughunter validate "finding"`, `bughunter report`) and an MCP server, but Muse works from this skill directly and does not need the CLI installed. Do not install the CLI or its provider keys without the user asking.

- Check installed tools with `which <tool>` before relying on one. If a tool is missing, report the exact install command instead of silently skipping that step.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning target repos, reading audit history, and checking prior issues before hunting.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [HackerOne Hacktivity](https://hackerone.com/hacktivity) for disclosed reports by program. Read at least 3 before hunting a program.
- [Immunefi](https://immunefi.com/) for Web3 bounty programs, scope, and accepted impact lists. Check the program's scope and impact list before writing any Web3 report.
- [Solodit](https://solodit.cyfrin.io) for 50K+ searchable audit findings. Use it to pattern-match a finding against known paid reports.
- [PortSwigger Web Academy](https://portswigger.net/web-security) for free vulnerability labs when practicing a class before hunting it live.
- [HackTricks](https://book.hacktricks.xyz) for attack technique reference during a hunt.

## Alternatives for better results

- When a program's scope is unclear, ask the user to confirm the exact in-scope assets before testing anything rather than guessing.

- When a finding is weak alone, spend the time chaining it (A-to-B method) instead of submitting a low that will be marked N/A.

- When the target is a smart contract with prior audits, read the audit reports first and hunt the acknowledged or fixed-then-regressed issues; regressions in fixed code pay well.

- When stuck on one bug class, switch to a less-saturated class on the same target instead of switching targets; depth on one target compounds.
