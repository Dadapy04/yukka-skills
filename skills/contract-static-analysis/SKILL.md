---
name: contract-static-analysis
description: Deep static analysis triage for smart-contract bug bounty hunting with Slither, Aderyn, and Semgrep — detector-by-detector interpretation, false-positive patterns, and turning static hits into verified Foundry PoCs. Use at the start of a Web3 audit run, before manual review, to map the contract's weak spots.
---

# Contract Static Analysis

## Gap this fills (no-dupe)

- `agentic-bug-hunter` says "run Slither and Aderyn over the in-scope contracts, then manually verify every high finding" in one line, with no detector guide, no false-positive patterns, and no workflow for turning a static hit into a PoC.
- `security-audit-hunt` also names Slither and Aderyn as a first step and stops there.
- This skill is that missing depth: which detectors matter, which ones lie, how to read an Aderyn report, how to scope Semgrep to the target's stack, and how a static hit becomes a confirmed finding instead of a wasted afternoon.
- It does NOT replace `agentic-bug-hunter`: static output is never a finding. Every hit still needs a Foundry PoC and the 7-Question Gate there, and every confirmed record still goes through `security-audit-hunt` validation.

## Hard rules (Yukka's — non-negotiable)

- Static analysis runs on a local clone of the target repo only. Never modify target source; fixes are described in the report, never applied.
- Only hunt in-scope targets Yukka named. Read the full scope first and analyze only in-scope contracts.
- Submit rule (Yukka 19 Nov ~02:14 WIB): FREE submissions auto-submit when perfect (fee $0 verified live, gate passed, PoC/check fully passed, draft complete) — fix what is lacking first. A static hit is a lead, not a report.
- Never pay a fee without reporting it to him first. These tools are free; the submit fee is checked by `bounty_gate_fee_check` before any submission.
- PoC only on a local Foundry fork (pinned block) or local Anvil chain, never mainnet.

## Tool status (verified 2026-11-19)

- Slither, Aderyn, and Semgrep are NOT installed on this machine. Do not claim a scan ran until the tool is installed and `which <tool>` succeeds.
- Install Slither: `pip install slither-analyzer` (needs Python 3 and a Solidity compiler; Slither downloads the right solc automatically when it can). Verify with `slither --version`.
- Install Aderyn: download the release binary from the Cyfrin Aderyn releases page, or `cargo install aderyn` (needs Rust). Verify with `aderyn --version`.
- Install Semgrep: `pip install semgrep`. Verify with `semgrep --version`.
- Foundry IS installed (`forge`, `cast`, `anvil` at `~/.foundry/bin`) and is what turns a static hit into a PoC. See `invariant-fuzzing` for the PoC method.
- If a tool fails to install, report the exact error and fall back to the tools that did install instead of silently skipping the step.

## Method: run order

- Run Slither first, then Aderyn, then Semgrep. Slither finds the most true positives per minute; Aderyn adds the detectors Slither misses (especially centralization and accounting patterns); Semgrep covers the non-Solidity parts (JS/TS/Python/Go backends) and custom patterns.
- Run from the cloned target repo in `~/workspace/research/<program>/` with the exact commit recorded in `run-metadata.json`. One run per tool, output saved to files (`slither.json`, `aderyn-report.md`, `semgrep.json`) in the program dir, never inside the target repo.
- Slither: `slither <contracts-dir> --json slither.json`. If the project uses Hardhat or Foundry, run Slither from the project root so it picks up the build config; if compilation fails, fall back to `slither <single-file>.sol`.
- Aderyn: `aderyn <contracts-dir> -o aderyn-report.md`. Aderyn needs no compilation; use it when Slither cannot build the project.
- Semgrep: `semgrep --config=p/security-audit --config=p/owasp-top-ten --json -o semgrep.json <repo>` for the backend, plus `semgrep --config=p/solidity` if the target ships Solidity Semgrep rules. Keep Semgrep off the Solidity contracts themselves; Slither and Aderyn are better there.

## Method: triage by detector, not by severity label

- Sort hits into three buckets before reading any of them in detail: likely real, likely false positive, needs a PoC to decide. Never work down the list in tool order.
- Likely real, read first: reentrancy (state change after external call), arbitrary `delegatecall` or `call` with user-controlled target, unprotected `initialize` on a proxy, missing access control on a state-changing function, unchecked oracle staleness (`latestAnswer` without `updatedAt`), and accounting writes that skip a path (the static hint for bug class 1).
- Likely false positive, skim and move on: `solc-version` and `pragma` warnings, naming-convention findings, unused-state warnings on intentional storage gaps, reentrancy flags on functions that only read state or only touch `msg.sender`'s own balance, and low-severity informational findings with no reachable state change.
- Needs a PoC to decide: everything else. The deciding question is always "can an attacker reach this with real inputs and end with more than they started?" If the answer needs a transaction sequence, write the Foundry test; if the test fails, the hit is dead.
- Cross-check the two Solidity tools against each other. A hit both Slither and Aderyn flag independently is worth an hour; a hit only one flags is worth fifteen minutes first.
- Check every surviving hit against prior audits and Solodit before writing it up. A detector hit on an acknowledged or risk-accepted issue is a dead lead; record it as rejected with the audit reference so it is never re-triaged.

## Method: from static hit to confirmed finding

- Take the single highest-ranked surviving hit and write the smallest Foundry test that exercises it: deploy the contracts locally or fork at a pinned block, call the flagged function with attacker-controlled inputs, and assert the attacker's gain.
- If the test passes with attacker profit, minimize the inputs to the shortest sequence and quantify the gain in token and USD terms, then run the 7-Question Gate and the 6 triager counter-questions from `agentic-bug-hunter`.
- If the test fails, record the hit as rejected with the exact reason (unreachable path, upstream check, intended behavior, uneconomic). Do not leave it unmarked; an unmarked hit gets re-triaged on the next run.
- A hit that needs a live condition the fork cannot reproduce (oracle price move, admin action, cross-chain message) becomes `needs_validation` in `security-audit-hunt` with the exact blocker named, never a speculative `confirmed`.
- Feed the triaged hits into the coverage ledger in `security-audit-hunt`: each detector family maps to ledger units, and each rejected hit closes its unit with a reason. Static analysis is coverage input, not a separate hunt.

## Custom patterns worth writing

- When the target has a known anti-pattern from a disclosed report (read at least 3 before hunting, per `agentic-bug-hunter`), write a Semgrep rule for that exact pattern and run it over the target before the generic packs. A regression of a fixed bug pays well and the custom rule finds it in minutes.
- Write Slither custom detectors only when the same pattern repeats across three or more functions; a one-off pattern is faster to grep by hand.
- Keep custom rules in `~/workspace/research/<program>/semgrep-rules/` with the report they came from noted in a comment, so a later run can reuse them.

## Common traps

- Detector count is not progress. A report with 200 low findings and zero verified hits is a failed run; stop triaging lows after the first hour and go back to manual review.
- Compilation drift: Slither results on a different solc version than the target used can invent or hide findings. Match the target's solc version (read it from `foundry.toml`, `hardhat.config`, or the pragma) before trusting output.
- Aderyn findings on test files, mocks, and deploy scripts are noise. Scope both tools to the in-scope `src/` or `contracts/` directory only.
- Never paste contract source or findings into an external AI analysis service without checking what the program scope allows. Local tools only unless Yukka says otherwise.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning target repos and reading audit history before running static analysis.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Slither detectors](https://github.com/crytic/slither/wiki/Detector-Documentation) for what each detector checks and its false-positive rate.
- [Aderyn](https://github.com/Cyfrin/aderyn) for detector list and report format.
- [Solodit](https://solodit.cyfrin.io) for pattern-matching a static hit against known paid findings.
- [Immunefi](https://immunefi.com/) for the program scope and accepted impact list; check scope before analyzing any contract.

## Alternatives for better results

- When Slither cannot compile the project, use Aderyn first and fix the build in parallel; do not block the whole audit on one tool's build.
- When the target is a fork of a known protocol, run the static tools on the diff against upstream first. Changed lines are where the new bugs live.
- When static output is thin, switch to `invariant-fuzzing`: a fuzzer finds the accounting breaks that static detectors can only hint at.
