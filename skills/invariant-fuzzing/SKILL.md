---
name: invariant-fuzzing
description: Stateful invariant fuzzing for smart-contract bug bounty hunting with Foundry (forge invariant tests, handler-based fuzzing, Echidna/Medusa), turning accounting and state-machine bugs into reproducible counterexamples. Use when a target contract holds funds or state that must stay consistent across many calls, or when a single-shot Foundry PoC cannot reach the bug.
---

# Invariant Fuzzing

## Gap this fills (no-dupe)

- `agentic-bug-hunter` covers single-shot Foundry PoCs only: one exploit transaction, one assertion, attacker profit printed once. It has no invariant definitions, no handler contracts, no stateful fuzzing, and no counterexample workflow.
- `security-audit-hunt` mentions Foundry fork tests as a validation check, but gives no method for writing them.
- This skill is the missing method: define the property that must ALWAYS hold, let the fuzzer hammer the contract with random call sequences, and catch the sequence that breaks it. That is exactly how the top Immunefi hunters find accounting desynchronization (bug class 1 in `agentic-bug-hunter`), ERC4626 inflation, and state-machine bugs that no single hand-written transaction reaches.
- It does NOT replace `agentic-bug-hunter`: once the fuzzer finds a breaking sequence, the finding still goes through the 7-Question Gate there, and the report is still written there.

## Hard rules (Yukka's — non-negotiable)

- PoC only on a local Foundry fork (pinned block) or a local Anvil chain, never mainnet. Never run a fuzzer against a live deployment.
- Only hunt in-scope targets Yukka named. Read the full scope first.
- Submit rule (Yukka 19 Nov ~02:14 WIB): FREE submissions auto-submit when perfect (fee $0 verified live, gate passed, PoC/check fully passed, draft complete) — fix what is lacking first. A fuzzer counterexample is a lead, not a submission.
- Never pay a fee without reporting it to him first. Fuzzing itself is free; the submit fee is checked by `bounty_gate_fee_check` before any submission.

## When to use it

- The contract holds user funds across many calls: vaults, staking, lending, bridges, AMMs, reward distributors, vesting, games with balances.
- The suspected bug needs more than one call to trigger: deposit then donate then withdraw, claim twice across an epoch boundary, mint then transfer then burn.
- A manual review found a suspicious state update but no clean single-transaction exploit yet.
- Do NOT use it for access-control or signature bugs: a fuzzer wastes runs on those. Use targeted tests from `agentic-bug-hunter` instead.

## Tool status (verified 2026-11-19)

- Foundry IS installed: `forge`, `cast`, `anvil` at `~/.foundry/bin/`. Add that directory to PATH before running anything: `export PATH="$HOME/.foundry/bin:$PATH"`.
- Echidna and Medusa are NOT installed. Install only if a campaign needs them (see "Echidna and Medusa" below). Foundry's built-in invariant fuzzer covers most hunts; do not install extra tools speculatively.
- Check with `which forge` before relying on it. If a tool is missing, report the exact install command instead of silently skipping the step.

## Method: define the invariant first

- An invariant is a property that must hold after EVERY sequence of calls, not just after one happy-path call. Write it before writing any test.
- Start from the contract's own accounting. The strongest invariants for bounty hunting:
  - Solvency: `sum of all user balances == contract token balance` (or `totalSupply` for a vault share token). Breaks on donation attacks, fee-on-transfer mismatch, and rounding theft.
  - Share-price monotonicity: a vault's `pricePerShare` never drops because of a single user's action unless the underlying lost value.
  - Conservation: `totalSupply` only changes by exactly the minted or burned amount in that call, never silently.
  - No free money: no sequence of calls lets an address end with more than it deposited plus legitimate yield.
  - State-machine legality: a position in state X can only move to the states the docs allow, and a finalized state never reopens.
  - Access invariants: only the recorded owner can move a given position, even after transfers, upgrades, or role changes.
- Derive at least one invariant from the docs or NatSpec, not only from the code. A property the docs promise and the code breaks is a finding with a clear intended-behavior line for the report.
- Record each invariant in the hunt notes with its source (doc line, NatSpec, or accounting identity) before fuzzing. An invariant invented after seeing a failure is a rationalization, not a finding.

## Method: handler-based invariant tests in Foundry

- Put the harness in the audit work dir, never in the target repo: `~/workspace/research/<program>/fuzz/`.
- Scaffold: `forge init --no-git fuzz` (or add `forge-std` to an existing project). Pin the fork block in the test setup with `vm.createFork(rpcUrl, blockNumber)` when the contract needs live state; otherwise deploy fresh contracts locally.
- Write one handler contract per actor role. The handler exposes only the calls a real user can make (deposit, withdraw, claim, transfer, mint, burn), each with bounded fuzzed inputs, and the fuzzer calls them in random order.
- Bound every fuzzed input inside the handler, never in the invariant. Amounts: `bound(amount, 1, 1e24)` or a realistic cap from the protocol's own limits. Addresses: pick from a small fixed set of actors so balances stay trackable. Time: `vm.warp` forward by bounded steps only when the protocol is time-dependent.
- Keep ghost state in the handler: track each actor's deposits, withdrawals, and expected balances in plain variables as the calls happen. The invariant then compares ghost state against contract state. Without ghost state the fuzzer can only check trivial properties.
- Name invariants `invariant_<property>` in a contract inheriting `StdInvariant` and `Test`. Example shape (adapt names to the target):
  - `invariant_solvency`: `token.balanceOf(address(vault)) >= vault.totalAssets()` or the exact accounting identity for the target.
  - `invariant_noFreeMoney`: for each tracked actor, `ending balance <= deposits - withdrawals + documented yield`.
  - `invariant_sharePrice`: `vault.pricePerShare()` never below its value at deployment unless underlying value fell.
- Configure the run in `foundry.toml`: `runs = 1000` and `depth = 100` for a first pass, higher (`runs = 5000`, `depth = 200`) for a final pass on a promising target. Set `fail_on_revert = false` at first so reverts do not mask invariant breaks, then re-run with `true` once the harness is stable.
- Run: `forge test --match-contract Invariant -vvv`. A failure prints the exact call sequence that broke the invariant. That sequence IS the PoC skeleton.

## Method: from counterexample to finding

- Copy the failing call sequence out of the fuzzer output and replay it as a plain deterministic Foundry test with fixed inputs. If it does not reproduce deterministically, the harness is wrong (usually unbounded inputs or a missing warp), not the contract.
- Minimize the sequence by hand: remove calls one at a time and re-run until the shortest sequence that still breaks the invariant remains. A 3-call sequence convinces a triager; a 200-call sequence does not.
- Quantify the gain: attacker start balance vs end balance, in the token and in USD at the pinned block. If the gain is dust (rounding of 1 wei repeated), kill it: the triager will too. If the gain scales with deposit size or repeats per epoch, it is real.
- Run the kill filters from `agentic-bug-hunter` before writing anything up: the 7-Question Gate (all 7 must be YES) and the 6 triager counter-questions (one YES kills it). Check Solodit and disclosed reports for the same root cause, and check prior audits for acknowledged or risk-accepted status.
- A fuzzer break that survives all of that becomes a `confirmed` candidate in `security-audit-hunt` Phase 3/4, with the minimized deterministic test as its PoC. A break that needs a live condition the fork cannot reproduce stays `needs_validation` with the exact blocker named.

## Common fuzzer traps

- Revert storms: if most random calls revert (allowlist, paused, wrong phase), the fuzzer explores nothing. Fix the handler bounds first; do not raise runs to compensate.
- Time dependence: protocols with epochs, vesting, or deadlines need `vm.warp` inside the handler, or the fuzzer never reaches the interesting states.
- Price oracles on a fork: a fork pinned at one block has a frozen price. If the bug needs a price move, mock the oracle in the harness and say so in the notes.
- False solvency breaks from legitimate fees: read the fee logic first and include the fee in the ghost accounting, or every run fails on a non-bug.
- Never fuzz with real funds, real keys, or a mainnet RPC that can submit transactions. Fork mode is read-only by default; keep it that way.

## Echidna and Medusa (only when Foundry is not enough)

- Reach for Echidna when the target needs property-based testing with shrinking and corpus guidance beyond Foundry, or when the program's own repo already ships Echidna properties. Install: `cargo install echidna` (needs Rust) or download the release binary; verify with `echidna --version`.
- Reach for Medusa when the target is a large multi-contract system and you want coverage-guided fuzzing with parallel workers. Install: `go install github.com/crytic/medusa@latest` (needs Go at `~/workspace/tools/go/bin`).
- Both are optional. A hunt that has not yet written a Foundry invariant does not need either. Report the install to Yukka only if it changes cost or time materially; both are free tools.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for cloning target repos and reading audit history before fuzzing.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Foundry Book - Invariant Testing](https://book.getfoundry.sh/forge/invariant-testing) for handler patterns, configuration, and shrinking behavior.
- [Solodit](https://solodit.cyfrin.io) for pattern-matching a fuzzer break against known paid findings before writing it up.
- [Immunefi](https://immunefi.com/) for the program scope and accepted impact list; check scope before fuzzing any contract.

## Alternatives for better results

- When the fuzzer finds nothing after a full run, the invariant set was probably too weak. Add one invariant derived from the docs (not the code) and re-run before declaring the target clean.
- When a break reproduces but the gain is tiny, test whether it compounds: repeat the minimized sequence in a loop and measure total gain per epoch.
- When the target is a fork of a known protocol (Uniswap, Aave, ERC4626 vault), start from the known protocol's published invariants instead of inventing them.
