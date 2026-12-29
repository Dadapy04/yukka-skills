# Matt Pocock Skills — Small Composable Engineering Skills

Parent skill (index + router) for [mattpocock/skills](https://github.com/mattpocock/skills)
(MIT, v1.3.2 at install time). Full source cloned shallow at
`~/workspace/research/mattpocock-skills/`.

## What it is

A collection of **39 small, composable skills** for real engineering work, by Matt
Pocock (Total TypeScript / AI Hero). Philosophy: small skills you can adapt and
combine, instead of one big process framework that owns the workflow (unlike GSD,
BMAD, Spec-Kit). No API key, no server, no install script needed: every sub-skill
is plain Markdown guidance. Works with any model/agent.

## When to use it

- Any software-engineering task where one of the sub-skills below fits: turning
  talk into a spec/tickets, implementing, TDD, code review, diagnosing a bug,
  triage, architecture, PR writing, prototyping, research, retrospectives.
- Productivity: grilling a plan, teaching, handoff between agents/sessions.
- Unsure which sub-skill fits: start with `ask-matt` (the built-in router).

## How to invoke a sub-skill (the rule)

1. Find the sub-skill in the index below.
2. **Read its full file first**: `~/workspace/research/mattpocock-skills/skills/<bucket>/<name>/SKILL.md`
   (plus any `references/` next to it) and follow it exactly. Do NOT summarise
   from memory; the SKILL.md is the procedure.
3. Some sub-skills dispatch a subagent: start it with a **fresh context window**
   (the skill says so explicitly; a forked/inherited context defeats the point).

## Setup (once, optional but recommended)

- `setup-matt-pocock-skills` configures the current repo for the engineering
  skills: issue tracker, triage label vocabulary, domain-doc layout
  (`GLOSSARY.md`, ADRs). Run it once before first use of the tracker-based
  skills (`to-spec`, `to-tickets`, `triage`, `wayfinder`).
- No dependencies to install. The repo's own `package.json` only holds
  changesets tooling for the repo maintainers; do NOT `npm install` it for
  skill use. `scripts/link-skills.sh` is for Claude Code harness linking only
  and is NOT needed here (Muse reads the clone directly).

## Index — engineering (promoted, daily use)

| Sub-skill | File | Use when |
|---|---|---|
| `ask-matt` | `skills/engineering/ask-matt/SKILL.md` | Router: unsure which skill/flow fits the situation |
| `code-review` | `skills/engineering/code-review/SKILL.md` | Review changes since a commit/branch/tag/merge-base on two axes: repo Standards + originating Spec; runs both reviews in parallel subagents |
| `codebase-design` | `skills/engineering/codebase-design/SKILL.md` | Design/improve a module's interface; deep-module vocabulary, seams, testability |
| `diagnosing-bugs` | `skills/engineering/diagnosing-bugs/SKILL.md` | Diagnose/debug something broken, throwing, failing, or slow (incl. perf regressions) |
| `domain-modeling` | `skills/engineering/domain-modeling/SKILL.md` | Sharpen project domain model, terminology, `GLOSSARY.md`, ADRs |
| `grill-with-docs` | `skills/engineering/grill-with-docs/SKILL.md` | Relentless interview to sharpen a plan/design, producing ADRs + glossary as it goes |
| `implement` | `skills/engineering/implement/SKILL.md` | Implement a piece of work from a spec or ticket set |
| `implement-spec` | `skills/engineering/implement-spec/SKILL.md` | Implement the result of `to-spec` / `to-tickets` in code |
| `improve-codebase-architecture` | `skills/engineering/improve-codebase-architecture/SKILL.md` | Scan codebase for deepening opportunities, visual HTML report, then grill the pick |
| `pr` | `skills/engineering/pr/SKILL.md` | Write a PR body |
| `prototype` | `skills/engineering/prototype/SKILL.md` | Throwaway prototype to answer a design question / sanity-check a state model or UI |
| `research` | `skills/engineering/research/SKILL.md` | Investigate a question against high-trust primary sources; capture findings as Markdown in the repo |
| `retro` | `skills/engineering/retro/SKILL.md` | Retrospective on a coding session |
| `setup-matt-pocock-skills` | `skills/engineering/setup-matt-pocock-skills/SKILL.md` | One-time repo setup for these skills (tracker, triage labels, domain docs) |
| `tdd` | `skills/engineering/tdd/SKILL.md` | Test-first feature work or bug fixes; red-green-refactor, incl. integration tests |
| `to-spec` | `skills/engineering/to-spec/SKILL.md` | Turn the current conversation into a spec and publish it to the project issue tracker (no interview, pure synthesis) |
| `to-tickets` | `skills/engineering/to-tickets/SKILL.md` | Break a plan/spec/conversation into tracer-bullet tickets with blocking edges, published to the tracker |
| `triage` | `skills/engineering/triage/SKILL.md` | Move issues / external PRs through triage roles, categorise, verify, grill if needed, write agent-ready briefs |
| `wayfinder` | `skills/engineering/wayfinder/SKILL.md` | Plan a huge chunk of work (bigger than one session) as a shared map of decision tickets; resolve one at a time |
| `wizard` | `skills/engineering/wizard/SKILL.md` | Generate an interactive bash wizard for steps only a human can do (provisioning, credentials/CI secrets, unfamiliar dashboards, migrations). Never for steps the agent can do itself |

## Index — productivity (promoted, daily use)

| Sub-skill | File | Use when |
|---|---|---|
| `grill-me` | `skills/productivity/grill-me/SKILL.md` | Relentless interview to sharpen a plan or design |
| `grilling` | `skills/productivity/grilling/SKILL.md` | Stress-test thinking; trigger phrases with "grill" |
| `handoff` | `skills/productivity/handoff/SKILL.md` | Compact the current conversation into a handoff doc for another agent |
| `teach` | `skills/productivity/teach/SKILL.md` | Teach the user a new skill/concept |
| `to-questionnaire` | `skills/productivity/to-questionnaire/SKILL.md` | Turn an undecidable decision into a questionnaire for someone else |
| `wait-what` | `skills/productivity/wait-what/SKILL.md` | "Stop, that last message did not land: re-pitch it" |
| `writing-for-agents` | `skills/productivity/writing-for-agents/SKILL.md` | Writing docs for agents; creating/editing skills, `AGENTS.md`, `CLAUDE.md` |

## Index — in-progress (beta, public on purpose, feedback wanted)

`chief-of-staff` (coordinate subagents toward a long-running goal),
`claude-handoff` (hand conversation to a fresh background agent),
`loop-me` (grill about specs for workflows to build),
`setup-ts-deep-modules` (wire dependency-cruiser so each TS package is a deep module),
`software-factory` (shared language for designing a software factory),
`writing-beats` / `writing-fragments` / `writing-shape` (writing workflow:
mine fragments, assemble beats, shape into an article).
All under `skills/in-progress/<name>/SKILL.md`.

## Index — misc (frozen, unmaintained, rarely used)

`git-guardrails-claude-code` (Claude Code hooks blocking dangerous git commands),
`migrate-to-shoehorn` (migrate test `as` assertions to @total-typescript/shoehorn),
`scaffold-exercises` (exercise directory structures for courses),
`setup-pre-commit` (Husky + lint-staged + Prettier/typecheck/tests).
All under `skills/misc/<name>/SKILL.md`. Prefer the promoted buckets first.

## Common flows (compose, don't improvise)

- **Idea → shipped code:** `to-spec` → `to-tickets` → `implement-spec` (or
  `implement`) → `tdd` during implementation → `code-review` → `pr`.
- **Something broken:** `diagnosing-bugs` first; fix with `tdd`.
- **Big/uncertain work:** `wayfinder` (multi-session map) or `grill-with-docs`
  (sharpen + ADR/glossary) before `to-spec`.
- **Huge codebase, don't know where to start:** `improve-codebase-architecture`.
- **Stuck mid-task / changing agent:** `handoff`, then the next agent reads it.

## Input / output

- **Input:** the user's task + the target repo/working directory. Tracker-based
  skills (`to-spec`, `to-tickets`, `triage`, `wayfinder`) additionally need the
  issue tracker configured by `setup-matt-pocock-skills`.
- **Output:** whatever the invoked sub-skill specifies (spec doc, tickets,
  code + tests, review report, PR body, handoff doc, wizard script, etc.).

## Limitations

- Written for Claude Code / generic agents; references to `/slash-commands`
  map to the skill names here, not to Muse commands. Invoke by reading the
  SKILL.md, not by typing a slash command.
- Tracker-based skills assume a mainstream issue tracker (GitHub Issues etc.);
  with no tracker configured they fall back to local files (one file per ticket).
- Some sub-skills are TypeScript-centric (deep modules, shoehorn); still usable
  as patterns elsewhere, but the commands/examples are TS-flavoured.
- `in-progress` skills are beta; `misc` skills are frozen/unmaintained.
- House style note from upstream: no em-dashes in repo prose. Irrelevant to
  Muse use, noted only so edits to the clone stay consistent.
- Update: `cd ~/workspace/research/mattpocock-skills && git pull --depth 1`
  (shallow clone; re-clone if history is needed).

## Verification (2026-11-19)

- Clone: `git clone --depth 1 https://github.com/mattpocock/skills` → OK.
- 39 `SKILL.md` files present (20 engineering + 8 in-progress + 4 misc +
  7 productivity). No `npm install`, no key, no setup script run; none needed.
- Status: **installed, ready to use**. No further setup required.
