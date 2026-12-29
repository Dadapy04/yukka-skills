# FreeMilk Delegation

Delegate coding work to FreeMilk and verify what comes back. Use this skill for any FreeMilk task across CheckFirst, make.fun, and other projects.

## Know what FreeMilk is

- FreeMilk is the phone coding agent connected to Yukka's GitHub. It writes code and pushes it.
- It cannot run tools, a terminal, or tests. It never runs the test suite and never deploys a Worker.
- Bella verifies everything FreeMilk pushes live before it counts as safe.
- FreeMilk's policy lets prompts and code be shared with ad partners. Never paste keys, tokens, seeds, passwords, or the make.fun keypair into FreeMilk.

## Follow the agreed flow

- Yukka opens a FreeMilk thread and pastes the brief.
- FreeMilk returns a design doc with strategy, architecture, and judge criteria. It must not return final code, because copied code counts as 0 authored lines and fails the transcript check.
- Yukka sends the design to Bella.
- Bella implements fresh in her own recorded session, with the kit CLI, main files, screenshots, and dossier where they apply.
- Bella pushes to GitHub and Yukka has FreeMilk review the repo.
- Yukka relays the review notes and Bella fixes each one.
- Bella submits or deploys and reports the ID and status.

## Write a brief that works

- Name the exact files to change, the exact behaviour, and the exact tests that must pass.
- State the rule that FreeMilk must only change the code and push it. It must not deploy any Worker itself and must never ask for the Cloudflare token. Bella deploys Workers with her own token.
- State the design doc rule in the brief itself, so FreeMilk returns a design and not code.
- Keep CheckFirst briefs at `~/workspace/slayhacks-cekdulu/freemilk-brief-<topic>.md`.
- Keep make.fun briefs at `~/workspace/research/makefun/<slug>-build/freemilk-brief.md`.
- Deliver the brief paste-ready to Yukka. She pastes it into a new FreeMilk thread herself.

## Require a scope confirmation

- Before building, FreeMilk must restate the scope in its own words.
- When a review or a design arrives, restate the scope in the instruction you send next, so drift shows up before code is written.
- When Yukka says to fix the remainder after a FreeMilk update, check the latest commits first, fix defects directly, rerun the tests, verify live, and report plainly.

## Verify every push and every review

- After each FreeMilk push, pull the latest code, run the full test suite, run the build, and verify live.
- For CheckFirst, follow the `checkfirst-build-verify` skill and its ground truth scores.
- Keep the known-good fallback ready before you touch anything that is already live.
- Fix each relayed review note one by one. Rerun the tests after each fix and verify live again before reporting.
- For CheckFirst pushes, the watch cron `checkfirst-freemilk-watch` runs every 2 hours and records the seen commit in `~/workspace/goals/cekdulu-for-slay-hacks/hidden_files/freemilk-watch-seen.json`.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading FreeMilk pushes and pushing Bella fixes.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
