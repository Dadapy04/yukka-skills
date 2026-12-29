# Oh My Hermes (OMH) — Multi-Agent Planning + Verified Execution

> Source: [witt3rd/oh-my-hermes](https://github.com/witt3rd/oh-my-hermes) (MIT), cloned shallow to `~/workspace/research/oh-my-hermes`. Full docs there: `docs/concepts.md`, `docs/plugin.md`, `docs/omh-delegate.md`, `docs/hermes-constraints.md`, `docs/gaps.md`, `ROADMAP.md`.

Multi-agent orchestration skills built for [Hermes Agent](https://github.com/NousResearch/hermes-agent) (v0.7.0+), inspired by oh-my-claudecode and rebuilt natively for Hermes primitives. Skills work standalone with zero dependencies; the optional plugin adds hook-based role injection, atomic state management (`.omh/` directory in the project), and evidence gathering (requires Python 3.10+ and `pyyaml`).

## How to use this skill (parent index)

This is ONE parent skill. Do not treat each sub-skill as a separate install. Read this index, pick the sub-skill that matches the request, then read that sub-skill's `SKILL.md` under `sub-skills/<name>/` and follow it exactly. Load a `-driver` skill alongside its base skill only when you are the dispatcher driving the run yourself; workers/executors load the base skill (or `omh-ralph-task`).

### Recommended pipeline (unfamiliar domain)

```
omh-deep-research → omh-deep-interview → omh-ralplan → omh-ralph
```

Or start at the interview when the domain is familiar. `omh-autopilot` runs the whole pipeline end-to-end and skips phases that already have a confirmed spec/plan.

## Sub-skill index

| Sub-skill | When to use | File |
|---|---|---|
| **omh-deep-research** | Multi-phase web research: decompose → parallel search → synthesize → verify citations. User asks for deep research, comprehensive investigation, or background on an unfamiliar domain. | `sub-skills/omh-deep-research/SKILL.md` |
| **omh-deep-interview** | Socratic requirements interview with coverage tracking. Goal is vague/ambiguous; run before planning non-trivial work. | `sub-skills/omh-deep-interview/SKILL.md` |
| **omh-ralplan** | Consensus planning: Planner → Architect → Critic debate until agreement (max 3 rounds), writes plan to `.omh/plans/`. | `sub-skills/omh-ralplan/SKILL.md` |
| **omh-ralplan-driver** | Dispatcher's playbook for driving an `omh-ralplan` run: context-package authoring, round dispatch, distillation, final review. Load alongside `omh-ralplan`. | `sub-skills/omh-ralplan-driver/SKILL.md` |
| **omh-ralph** | Verified execution: implement → verify → iterate until done. One task per invocation, evidence-checked, iron-law discipline. | `sub-skills/omh-ralph/SKILL.md` |
| **omh-ralph-driver** | Dispatcher's playbook for driving an `omh-ralph` run: plan-shape, parallel batching, evidence gathering, verifier discipline, strike categorization, final architect review, commit hygiene. Load alongside `omh-ralph`. | `sub-skills/omh-ralph-driver/SKILL.md` |
| **omh-ralph-task** | Executor's discipline for ONE `omh-ralph` task: task-envelope contract, file-scope rigidity, stash-verify-against-HEAD for sibling-task isolation, commit-author override, structured report-back. Loaded by the worker, not the dispatcher. | `sub-skills/omh-ralph-task/SKILL.md` |
| **omh-autopilot** | Full pipeline composing interview → plan → execute → QA → verify, idea to reviewed code. User says "autopilot", "build me", "handle it all", "e2e this". | `sub-skills/omh-autopilot/SKILL.md` |
| **omh-triage** (v0.1) | Multi-role consensus triage of an issue backlog — Maintainer (code-anchored) + Skeptic (pruning). | `sub-skills/omh-triage/SKILL.md` |
| **omh-triage-driver** (v0.1) | Dispatcher's playbook for driving an `omh-triage` run: pre-flight backlog audit, role-pass dispatch, distillation, user sign-off gate. | `sub-skills/omh-triage-driver/SKILL.md` |
| **hermes-executor-verification** | Ad-hoc verification tempfile pattern for executor turns that trigger "Verification status: unverified" in Hermes. | `sub-skills/hermes-executor-verification/SKILL.md` |
| **omh-v18-loop-taxonomy** | Loop-kind taxonomy: six typed loop kinds, per-kind specs, turn results, terminal states; OMH v18 skill→kind mapping. Reference for choosing the right loop shape. | `sub-skills/omh-v18-loop-taxonomy/SKILL.md` |

## Invocation (how to call a sub-skill)

- **In Muse:** say which sub-skill applies, e.g. "pakai omh-ralplan untuk rencana ini", "jalankan omh-deep-research tentang X", "autopilot: buatkan fitur Y". The agent reads this index, then loads `sub-skills/<name>/SKILL.md` (plus its `references/` / `templates/` / `scripts/` as that file directs) and follows it.
- **In Hermes Agent (native):** `hermes skills tap add witt3rd/oh-my-hermes`, then `hermes skills install omh-deep-research omh-ralplan omh-ralplan-driver omh-deep-interview omh-ralph omh-ralph-driver omh-ralph-task omh-autopilot` — or copy `skills/<name>/` to `~/.hermes/skills/omh/` manually. Optional plugin: copy `plugins/omh/` (in the cloned repo) to `~/.hermes/plugins/omh/`.

## State and outputs

- OMH self-seeds a `.omh/` directory in the project on first use (with the plugin installed): specs in `.omh/specs/`, plans in `.omh/plans/`, research reports in `.omh/research/{slug}-report.md` with `status: confirmed` as the durable interface. A `.gitignore` is pre-configured for selective sharing. Without the plugin, keep the same layout manually.
- Typical `omh-deep-research` cost envelope: ~5–8 `delegate_task` calls happy-path, up to ~14–16 worst-case before BLOCKED is surfaced (3-strike retry cap).

## Limits / adaptation notes for Muse

- These skills are written for Hermes primitives (`delegate_task`, role-tagged subagents, `omh_state` tools, hook-based role injection). Hermes Agent is NOT installed in this environment, and the optional plugin is NOT installed — so in Muse, translate the primitives: `delegate_task` → spawn a subagent / run a scoped task; role tags (executor / verifier / architect / critic / planner) → separate agent turns with an explicit role prompt; `.omh/` state → plain files in the project; `omh_state(action="init")` → create the `.omh/` folders manually.
- The discipline still applies verbatim: consensus rounds (max 3), one task per execution call, verify with evidence before claiming done, strike handling, commit hygiene, user sign-off gates where the sub-skill requires them.
- Known gaps (upstream, v1): research artifacts are not yet persisted to wiki/fact_store/memory — the confirmed report file is the durable interface. Per-call subagent tool scoping for the research verifier may be unavailable; the READ-ONLY contract is enforced by prose.
- Never run a sub-skill's execution loop against production or another user's account. Verified execution means builds/tests/evidence in the user's own project only.
