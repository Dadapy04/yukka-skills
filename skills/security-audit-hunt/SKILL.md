---
name: security-audit-hunt
description: Full structured audit-run playbook for bug bounty hunting, adapted from Cloudflare security-audit-skill (6 phases: recon, coverage-led hunting, adversarial candidate validation, findings.json, independent record verification, target-neutral reporting), fused with Yukka's gate/fee/submit rules. Use when Yukka asks for a full audit of a cloned target repo or program, or when a hunt needs coverage-led discipline instead of a single-class dive. Source repo cloned at ~/workspace/research/security-audit-skill.
---

# Security Audit Hunt

Adapted from [Cloudflare security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT, Copyright 2025-2026 Cloudflare, Inc.), cloned at `~/workspace/research/security-audit-skill`. The Cloudflare original is a defensive, source-first audit workflow: coverage ledger, isolated hunters, a fresh verifier that tries to refute every candidate, and structured `findings.json` with three verdicts (`confirmed` / `needs_validation` / `rejected`). This adaptation keeps that discipline and fuses it with Yukka's bounty rules — gate/fee verification first, fee-free submit focus, PoC on local fork/testnet only, and no submission without his explicit approval for that specific action.

## Which skill when

- **`bounty_gate_fee_check`** — always runs first (Phase 0 below). Verifies the program is live and checks gate, fee, and payout on the live program page before any hunting.
- **`security-audit-hunt` (this skill)** — a full structured audit run on a cloned target repo: coverage-led, multi-wave, findings recorded in `findings.json`. Use when Yukka asks to audit a program/repo end-to-end, or when a hunt needs coverage discipline (e.g. a fresh program with unknown surface, a high-max-payout program worth days of work).
- **`agentic-bug-hunter`** — targeted hunting: single bug class deep dive, recon shortcuts, the 10 Web3 bug classes with grep arsenal, Foundry PoC patterns, and bounty report writing. Use for a quick targeted hunt, or inside Phase 2/3 of this skill for the class details and PoC templates. The two skills share the same kill rules; they do not contradict each other.

## The only question that matters

> "Can an attacker do this RIGHT NOW against a real user who has taken NO unusual actions, and does it cause real harm (stolen money, leaked PII, account takeover, code execution)?"

- If the answer is NO, stop. Do not write it up. Do not explore further. Move on.
- "Could theoretically allow..." is not a bug. "Could be used in a chain if..." means build the chain first, then report. Dead code, unreachable code, and wrong-but-harmless code are not bugs.
- Prove actual harm or drop it. A working PoC is the proof; a theory is not.

## Hard rules (Yukka's — non-negotiable, override everything else in this skill)

- **Gate/fee/payout first.** Before any hunting, verify the program live with `bounty_gate_fee_check`: program still live (end date not passed, still in the platform directory), submission gate vs his reputation, submit fee, payout currency/vesting/KYC/timing. Focus on programs submittable WITHOUT a fee. A fee program is not excluded, but any fee must be reported to Yukka FIRST, and hunting it further needs his go-ahead. Never pay a fee without his explicit approval for that exact fee.
- **Never submit without his explicit approval for that specific submission.** This skill produces drafts only (`findings.json`, `REPORT.md`, `submission-draft.md`). The submit click, the form, the email — all his, after he says "ya" to that specific preview.
- **PoC only on local fork/testnet, never mainnet/production.** Smart-contract PoCs run on a local Foundry fork (pinned block) only. Web2 PoCs use his own test accounts only (attacker + victim, both his). Never probe a live deployment, never test availability against a live service, never use real credentials or production data.
- **Only hunt in-scope targets Yukka named.** Read the FULL scope first; verify every asset belongs to the target org. Never hunt a target he has not named.
- **Severity needs impact.** A defense-in-depth gap with no reachable boundary violation is not a vulnerability. A missing best practice with no affected principal or resource is hardening, not a finding.
- **Adversarial validation.** The verifier's job is to REFUTE the candidate, not to confirm it. A candidate that survives a genuine refutation attempt is worth writing up; anything else is `needs_validation` or `rejected`.
- **Never modify target source.** The cloned target repo is read-only. Fixes are described in the report, never applied to the target.
- **Real bounty payout to date is $0** (verified 2026-11-13). Never present a template, estimate, or hypothetical as a real payout.

## Operating modes

- **Guidance mode (default):** security questions, focused reviews, methodology, triage of a specific finding. Use only the relevant part of this skill. Do not run all six phases or create run files.
- **Full audit mode:** use the complete workflow below when Yukka explicitly asks to audit a codebase/program, asks for a full/comprehensive/end-to-end review, or requests report artifacts. Run all phases and write the files defined below. If the request could mean either mode, ask one focused question before creating files.

## Workflow

### Phase 0: Verify the program (gate / fee / payout) — always first

Follow `bounty_gate_fee_check` in full. Record in `run-metadata.json`: program, platform, gate, his reputation vs the gate, fee (amount, currency, when charged, refund rule), payout currency, vesting/lockup, KYC requirement, payout timing, check date. If the gate blocks submission now, bank the program for later and hunt an ungated one first. If a fee exists, report it to Yukka and get his go-ahead before hunting further. If the payout is a project token, vested, or unstated, stop and ask.

### Phase 1: Reconnaissance + coverage ledger

- Clone the target repo to `~/workspace/research/<program>/` (target source stays read-only; audit outputs live in the same program dir, never inside the target repo). Record the reviewed commit (`source_ref`) and whether the worktree is dirty.
- Read `SECURITY.md`, the changelog, and prior audit reports. Note the crown jewels (where the money sits: vaults, bridges, staking, oracles, admin roles) and every in-scope contract/endpoint.
- Read at least 3 disclosed reports for the program (HackerOne Hacktivity, Immunefi, Solodit for Web3) before hunting. Get the fix commit for a similar bug, read the diff, identify the anti-pattern, then grep the target for that same anti-pattern.
- Build a deterministic coverage ledger (`coverage-ledger.json`): one unit per surface x trust boundary x attack class. A unit is `planned` until assigned. Priority order: (1) unauthenticated / lowest-trust entry surfaces first; (2) boundaries protecting the most valuable resources; (3) prior-run gaps and changed source before same-source re-passes; (4) classes that historically yield confirmed findings for this target type.
- If prior runs exist for this program (e.g. banked Nado F-1/F-2, Metric Low), read their `coverage-ledger.json` and `findings.json` first. A prior `confirmed` record carries forward only when its relevant source and conditions are unchanged — it goes through current final verification, and hunters exclude only that unchanged root cause. A prior `rejected` record suppresses only the unchanged failed claim, not coverage of its unit. Prior `needs_validation` / `deferred` / `blocked` units are current work.
- Write `run-metadata.json`: `run_id`, program, target repo path, `source_ref`, profile, `scope_paths`, gate/fee/payout record, `run_status: "in_progress"`.

Profiles (record in `run-metadata.json`; they change breadth and redundancy, never the evidence bar):

- **`quick`** — bounded first look at a new program or a re-run. One hunter wave + one final coverage-critic pass. Accepted critic discoveries become `deferred`, not a second wave. A `quick` run must present itself as partial coverage.
- **`standard`** (default) — the workflow as written.
- **`deep`** — high-stakes or large targets (e.g. max payout $500k). Split ledger units per subsystem, run critic waves to a clean pass, keep candidate validation and final record verification as separate fresh verifiers.

### Phase 2: Coverage-led hunting waves

- Assign `planned` ledger units to isolated hunters (subagents). One hunter may own closely related units in one subsystem; no unit is silently unassigned — a unit the budget cannot reach is explicitly `deferred` with a reason.
- Each hunter gets: the role (find source-grounded invariant failures in its assigned units, return one structured JSON result), `architecture.md`, its coverage IDs + starting paths, the exact attack-class blocks (copied verbatim, never names alone), excluded blocks with reasons, the core hunting method below, the candidate gate, carried prior confirmed exclusions (fingerprint + title + root cause only), and its unique scratch directory.
- Write isolation (adapted): the parent (main agent) is the only writer of shared run files (`run-metadata.json`, `architecture.md`, `coverage-ledger.json`, `findings.json`, `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`). Each hunter/verifier subagent writes only to its own `~/workspace/research/<program>/agents/<agent-id>/` scratch dir and returns structured JSON; it never edits shared files, target source, or another agent's files. The parent promotes verified evidence into the shared files.

#### Core hunting method (include in every hunter brief)

```
Find source-grounded security invariant failures and the smallest fix.
Stay within source review and bounded local execution (Foundry local fork
for contracts; own test accounts for Web2). Do not contact deployed
endpoints, provider APIs, registries, identity systems, message brokers,
shared services, or other users. Use dummy/local data only.

READ THE CODE AT DEPTH. Follow each assigned input through parsing,
identity, authorization, normalization, state, derived copies, and the
final sink. Read sibling, legacy, batch, retry, cancellation, migration,
and error paths that produce the same effect. Compare sibling controls
for equivalence, not only presence, and compare what one component
guarantees with what the next component assumes.

WORK FROM A CONCRETE INVARIANT:
1. Name the lower-trust principal and starting capability.
2. Name the accepted value, action, state transition, or resource selector.
3. Locate the control that should reject, bind, isolate, limit, or revoke it.
4. Trace the exact source path after that decision.
5. Stop at the smallest affected dummy record, wrong return value, or
   locally observable effect (Foundry test asserting attacker profit).
6. State a source-level change and regression case that enforce the invariant.

TEST SAD PATHS AND DISAGREEMENTS. Absent, empty, zero, negative, maximum,
over-limit, duplicate, mixed encoding, stale, revoked, reordered,
concurrent, partially migrated, failed dependency, and rollback state —
only where the interface accepts them. For multi-step issues, treat each
output as a prerequisite; if any prerequisite is not established, record
a blocker.

When a proposed high/critical candidate reveals a reusable root cause,
search assigned paths for lexical, structural, and logical variants.
Consolidate the same root cause, but establish each variant's conditions
and impact independently. Do not investigate peer-owned units.

USE THE NARROWEST LOCAL CHECK THAT SETTLES THE CLAIM. Prefer an
existing unit test, minimal function harness, Foundry fork test with a
pinned block, dummy-tenant call, small malformed fixture, or deterministic
race schedule. Record the exact input, command, limits, and minimum
result. Never capture credentials, authentication state, or unrelated host
paths. Stop at the minimum observed effect — never continue past it to
expand impact, persistence, or concealment.
```

#### Attack classes — pick per target type

- **Smart contracts (primary focus):** use the 10 Web3 classes from `agentic-bug-hunter` — accounting state desynchronization; access control; incomplete code path; off-by-one/boundary; oracle/price manipulation; ERC4626 vault bugs; reentrancy (all variants); flash loan attacks; signature replay; proxy/upgrade bugs. Read `web3/02-bug-classes.md` and `web3/03-grep-arsenal.md` in `~/workspace/research/agentic-bug-hunter` for patterns, greps, and kill signals. Run Slither and Aderyn first, then manually verify every high finding (both produce false positives).
- **Web2 / API / cloud (only when the program scope allows):** use the Cloudflare classes in `~/workspace/research/security-audit-skill/skills/security-audit/ATTACK-CLASSES.md` — injection; access control; resource/file handling (incl. SSRF, deserialization, TOCTOU); cryptography/secrets; business logic (state machine, races, numeric manipulation, time logic); feature abuse/data leakage (export/import/search oracles, enumeration); chained vulnerabilities/trust boundaries; wildcard; obvious things (secrets, debug endpoints, open redirects, CORS, cookies). Companion references in the same directory cover web/auth, client-side, cloud/deployment, protocols/RPC, resource exhaustion, data isolation, supply chain, AI/LLM, and memory safety — read the companion file for the target's domain before hunting it.
- One bug class at a time, go deep, do not spray. Hunt less-saturated classes: business logic, race conditions, and Web3 accounting bugs beat XSS/SSRF on competition.

#### Candidate gate (a candidate must pass all of these)

1. Complete repository-relative source trace and evidence for the claimed root cause, including the strongest source-visible control.
2. A proposed `confirmed` record needs a bounded local observed result, meaningful impact across a stated boundary, complete conditions, and no visible preventing layer.
3. Do not strengthen a crash into code execution, ordinary work into shared availability, or a same-principal action into privilege gain.
4. If a required fact is not source-visible or locally observable, use `needs_validation`. Name exact blockers; do not give it severity or speculative completion.
5. A missing best practice with no affected principal/resource is excluded or hardening, not a finding. A candidate disproved by source is not `needs_validation`.
6. Same source-derived fingerprint for the same root cause in every state: `^[A-Za-z0-9][A-Za-z0-9._:/@+-]*$`, no line, wave, agent, severity, or verdict in it.
7. Return an empty candidate array when nothing survives these gates.

#### Coverage-critic waves

Immediately after each hunter wave, run one fresh coverage critic (a subagent that reads source, writes nothing, runs no target). It receives `architecture.md`, the full ledger, current candidate fingerprints/states, and the prior-ledger gap summary, and returns missing units, reassign IDs, resolved prior leads, and a stop assessment. The parent accepts legitimate missing units (inside scope and the source/local boundary), derives canonical IDs, deduplicates, and queues them for the next wave. Complete coverage only when a final-clean critic also returns no accepted work. In `quick`, the critic's accepted discoveries become `deferred` — no second wave. If time/resources force an early stop, mark every untouched unit `deferred` and disclose the gap in the report. Never use a silent wave or agent cap as evidence of complete coverage.

### Phase 3: Candidate validation — the verifier tries to refute

- Consolidate candidates by fingerprint, then root cause. Give every unique proposed `confirmed` and `needs_validation` candidate to a FRESH verifier that did not hunt it. A carried prior confirmation follows the same current verification path.
- Verifier brief (include verbatim in the brief): "You did not write this candidate. Try to refute it from repository source and bounded local evidence. Do not contact deployed endpoints or external/shared services. Run target-controlled code only on a local Foundry fork or with dummy local fixtures. Re-read every cited source location and independently reproduce the minimum observed result when possible. Verify every trace and evidence line, the entrypoint/sink, the strongest source-visible controls on the path, likelihood/impact/confidence, and the proposed fix. For a proposed `confirmed` candidate, reproduce the minimum result or demote it. For `needs_validation`, decide whether the blocker is genuinely outside source/local observation; if source refutes the trace, reject it. Preserve the fingerprint. Return exactly one JSON object: `{"decision": "confirmed|needs_validation|rejected", "record": {...}}` matching that verdict's branch of `report-schema.json`."
- A verifier may promote `needs_validation` to `confirmed` only after independently establishing the complete path and bounded observed result. Demote to `needs_validation` when a specific deployment/runtime fact remains unknown. Use `rejected` when source, local behavior, a visible control, missing meaningful impact, or an impossible prerequisite refutes the claim. `needs_validation` is never a parking place for a speculative idea.
- Apply Yukka's kill filters here too: the 7-Question Gate (`agentic-bug-hunter`) — all 7 must be YES — and the 6 triager counter-questions (one YES kills it). For Web3, use the attacker validation template (setup / call / result / cost / detect / net ROI); if steps 2–3 cannot be filled with specific function calls, it is not a real bug.
- The parent checks the fingerprint is unchanged (unless a genuinely different root cause was identified), merges corrections, and keeps one final record per fingerprint. A malformed verifier result is discarded, not repaired; re-run with a fresh verifier when possible, otherwise the candidate stays an unvalidated ledger entry under the incomplete-run rule. An unvalidated candidate never enters `findings.json`.

### Phase 4: Structured output — `findings.json`

- The parent writes all independently decided records to `~/workspace/research/<program>/findings.json`, sorted by fingerprint. Read `references/report-schema.json` in this skill immediately before writing — it uses `additionalProperties: false`, so do not carry hunter wrapper fields into a record.
- Verdict contracts (distinct, do not mix fields):
  - `confirmed`: `root_cause`, `intended_behavior`, `conditions`, `execution` (target-neutral, native interface: Foundry test / HTTP input / CLI call / fixture), `remediation`, `severity`, `confidence`. Must NOT use `claimed_root_cause`, `blockers`, `validation_plan`, or `reason`. `observed_result` is nonempty and factual. Overall severity cannot exceed demonstrated impact.
  - `needs_validation`: `claimed_root_cause`, `trace`, `evidence`, nonempty `blockers`, `validation_plan` with at least one applicable `local` or `deployment` step. Must NOT use severity, execution, remediation, reason, or confirmed root cause.
  - `rejected`: `claimed_root_cause`, `trace`, `evidence`, `reason`. Must NOT use severity, execution, remediation, blockers, or validation plan.
- Every record has a stable fingerprint, title, description, and repository-relative source paths. A multi-step trace begins at `entrypoint`, ends at `sink`, `propagation` only between them.
- Validate with the Cloudflare validators when node is available:
  ```sh
  node ~/workspace/research/security-audit-skill/skills/security-audit/validate-findings.cjs ~/workspace/research/<program>/findings.json
  node ~/workspace/research/security-audit-skill/skills/security-audit/validate-coverage-ledger.cjs ~/workspace/research/<program>/coverage-ledger.json
  ```
  Fix every structural and semantic error before continuing. Validator success proves format and ledger consistency only.

### Phase 5: Independent record verification

- Launch one fresh verifier per final `confirmed` and `needs_validation` record (in parallel). It checks the structured record, not the hunter write-up: every trace/evidence path, line, scope, and operation; real entry interface and exact local input shape; every condition and preventing layer; affected principal/resource and demonstrated impact; severity separation (overall no greater than impact); remediation strategy. For `needs_validation`: every blocker decisive and not locally answerable, at least one exact validation-plan field, fingerprint matches.
- In `quick`, Phase 3 and Phase 5 merge (one fresh reviewer per candidate instead of two). Every other profile keeps the two passes separate. Never skip independent review of a `confirmed` record in any profile.
- Each verifier returns `{"decision":"verified","fingerprint":"..."}` or `{"decision":"replace","reason":"...","record":{...}}`. Do NOT apply a Phase 5 replacement as final when it promotes a record to a stronger verdict (including any promotion to `confirmed`), or materially changes root cause, trace, execution input/observed result, impact, or severity. Give that complete replacement to a NEW independent verifier; apply it only after fresh verification. If budget or independence is unavailable, remove the disputed record from `findings.json`, keep its ledger unit as an unresolved candidate, and set `run_status: "incomplete"` with the exact reason.
- Set `run_status: "complete"` only when every ledger candidate has an independent final disposition and every retained record passes Phase 5. Otherwise the run is `incomplete` with an exact `incomplete_reason`, and the report discloses the gap.

### Phase 6: Target-neutral report + bounty draft (separate)

- Only after Phase 5 passes for every record in `findings.json`, derive prose from the final records, the ledger, and hardening notes:
  - `REPORT.md` — profile, scope, gate/fee/payout record, source ref, sandboxed source-and-local-only execution statement, prior-run use, deferred/out-of-scope coverage, security posture summary, confirmed-findings table + detail per finding (source location, lower-trust principal, bounded reproduction, conditions, result, impact, priority rationale, smallest source fix), separate NEEDS VALIDATION table (no severity), hardening notes, coverage summary. A `quick`, scoped, or incomplete run states plainly that it is a partial pass.
  - `FINDINGS-DETAIL.md` — full trace + reproduction for each confirmed `medium`/`high`/`critical`.
  - `NEEDS-VALIDATION.md` — source trace, blocker, and exact resolution plan per unresolved record, as prioritized leads without severity.
- Then, and only then, draft the bounty submission separately as `submission-draft.md` following `agentic-bug-hunter` Phase 5 (title formula, first-paragraph formula, Immunefi/HackerOne structure, human tone, under 600 words, CVSS 3.1). The draft is NOT a submission. Never submit it, never pay a fee for it, without Yukka's explicit approval for that specific submission. Re-check the live program configuration, live contract state, fee, and gate at submit time; drop a finding the live configuration no longer supports.

## Severity

Only `confirmed` records receive severity. Calibrate with the program's own severity definitions AND CVSS 3.1; when they disagree, state both and use the program's definition for the submission. Overall severity cannot exceed demonstrated impact.

- **critical** — unauthenticated actor gains code execution, full data-store access, or takeover of arbitrary accounts.
- **high** — actor fully defeats an explicit security control with real consequences: auth bypass, cross-tenant read/write, stored script execution affecting other users, authenticated code execution, unauthenticated remote stop of a shared service.
- **medium** — real boundary violation with limited blast radius, uncommon preconditions, or consequences confined to a narrow resource set.
- **low** — disclosure of non-secret internals, or an effect requiring sustained effort for minimal gain.
- **informational** — confirmed but minimal-impact observation, useful mainly as a prerequisite inside a larger finding.

The high/medium discriminator: does the demonstrated result fully defeat an explicit control for an action with real consequences, or only weaken it? If you cannot state the concrete damage, the severity is lower than it feels. `needs_validation` has no severity — never assign one.

## Output layout

```
~/workspace/research/<program>/
  run-metadata.json        # program, gate/fee/payout, source_ref, profile, status
  architecture.md          # trust boundaries, crown jewels, in-scope surfaces
  coverage-ledger.json     # deterministic coverage units + dispositions
  findings.json            # confirmed / needs_validation / rejected (schema-validated)
  REPORT.md                # target-neutral report (Phase 6)
  FINDINGS-DETAIL.md       # full reproduction for medium+
  NEEDS-VALIDATION.md      # unresolved leads with exact blockers + plans
  submission-draft.md      # bounty draft — NOT a submission, needs Yukka's "ya"
  agents/<agent-id>/       # per-hunter/verifier scratch (never shared files)
  <poc-dir>/               # Foundry PoC per confirmed Web3 finding (forge test)
```

Do not end a run before one of exactly two terminal states: (a) all Phase 6 artifacts written and both validators pass, or (b) `run_status: "incomplete"` recorded with its exact reason and the gap disclosed in the report. Never stop mid-phase.

## Anti-patterns

1. Checklist deviations presented as vulnerabilities.
2. Defense-in-depth advice with no reachable boundary violation.
3. Live or shared-environment testing where bounded local evidence is insufficient.
4. Guessing provider, proxy, browser, identity, or deployment behavior not present in source.
5. Treating intended same-principal authority or self-impact as a cross-boundary result.
6. Reporting a parser or runtime effect stronger than the observed effect.
7. Emitting prose-only hunter results that cannot be deduplicated or verified.
8. Re-reporting carried same-source prior confirmed records, or using them as exemplars that anchor the hunt.
9. Assigning severity to `needs_validation` records.
10. Writing the report before independent verification, or letting prose and JSON disagree.
11. Hunting before the Phase 0 gate/fee/payout check, or hunting a program whose fee was never reported to Yukka.
12. Submitting, or paying any fee, without his explicit approval for that specific action.
13. A mainnet/production PoC, or a PoC that needs mainnet state that cannot be forked (say so plainly instead of faking it).
14. Treating a fee program's hunt as free-submit — the fee is due at submit time, not hunt time; re-check it live before submitting.

## Tools

- Web3: Foundry (`forge`, `cast`, `anvil`) for local-fork PoCs; Slither and Aderyn for static analysis (manually verify every high). PoC templates and cheatcodes: `agentic-bug-hunter` + `~/workspace/research/agentic-bug-hunter/web3/04-poc-and-foundry.md`. Foundry at `~/.foundry/bin/`.
- Web2: `subfinder`, `httpx`, `dnsx`, `nuclei`, `katana`, `ffuf`, `waybackurls`, `gau`, `dalfox`, `arjun`, `paramspider`, `sqlmap`, `trufflehog`, `gitleaks`. Static analysis: `semgrep --config=p/security-audit`, `semgrep --config=p/owasp-top-ten`.
- Validators: `validate-findings.cjs` and `validate-coverage-ledger.cjs` in `~/workspace/research/security-audit-skill/skills/security-audit/` (need node).
- Check installed tools with `which <tool>` before relying on one. If a tool is missing, report the exact install command instead of silently skipping that step.
- Source references: Cloudflare originals live in `~/workspace/research/security-audit-skill/skills/security-audit/` — read `RECONNAISSANCE.md` for coverage-unit definitions, `HUNTING.md` for the full hunter/critic contracts, `VALIDATION-AND-REPORTING.md` for verifier prompts, and `ATTACK-CLASSES.md` + companions for class details. This skill distills them; it does not replace them.

## Websites

- [HackenProof](https://hackenproof.com/) and [Immunefi](https://immunefi.com/) for program pages — verify gate, fee, and payout live there (see `bounty_gate_fee_check`).
- [HackerOne Hacktivity](https://hackerone.com/hacktivity) for disclosed reports by program. Read at least 3 before hunting.
- [Solodit](https://solodit.cyfrin.io) for 50K+ searchable audit findings. Pattern-match a finding against known paid reports.
- [PortSwigger Web Academy](https://portswigger.net/web-security) for free labs when practicing a class before hunting it live.
- [HackTricks](https://book.hacktricks.xyz) for attack technique reference during a hunt.
