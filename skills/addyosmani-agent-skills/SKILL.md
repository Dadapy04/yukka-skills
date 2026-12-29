# Addy Osmani Agent Skills — Engineering Lifecycle (spec → plan → build → test → review → ship)

Parent skill (index + router) for [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
(MIT, plugin v0.6.17 at install time). Full source cloned shallow at
`~/workspace/research/addyosmani-agent-skills/`.

## What it is

**26 production-grade skills + 10 lifecycle slash commands + 5 subagent
personas + 7 shared reference checklists**, encoding senior-engineer workflows
so an agent follows them consistently across every phase of development.
No API key, no server, no install script needed: the skills are Markdown
guidance plus a few helper scripts. Works with any agent (upstream ships a
Claude Code plugin; Muse uses the files directly).

## When to use it

- Any software project work, end to end: refine an idea → write a spec → break
  into tasks → build incrementally (TDD) → test/debug → review → ship.
- Quality gates: constraints/quality bar, security, performance, accessibility,
  observability, docs/ADRs, CI/CD, git workflow.
- Unsure which skill applies: start with `using-agent-skills` (the meta-skill).

## How to invoke a sub-skill (the rule)

1. Find the sub-skill in the index below (or the lifecycle command that maps
   to it).
2. **Read its full file first**: `~/workspace/research/addyosmani-agent-skills/skills/<name>/SKILL.md`
   and follow it exactly. Do NOT summarise from memory; the SKILL.md is the
   procedure. Also read the shared checklist it points to in
   `~/workspace/research/addyosmani-agent-skills/references/` when referenced.
3. Lifecycle commands are Claude Code plugin commands; in Muse they are
   **not** typed as slash commands. Perform the mapped skill steps instead
   (see "Lifecycle commands" table).

## Lifecycle

```
DEFINE        PLAN          BUILD         VERIFY        REVIEW        SHIP
Idea/Refine → Spec/PRD   → Tasks      → Code/TDD   → Test/Debug → QA Gate  → Go Live
```

| Phase | Command (upstream) | Skills to invoke |
|---|---|---|
| Define | `/spec` | `idea-refine`, `interview-me`, `spec-driven-development` |
| Plan | `/plan` | `planning-and-task-breakdown`, `constraint-driven-development` |
| Build | `/build` (`/build auto` = whole plan in one approved pass) | `incremental-implementation`, `test-driven-development` |
| Verify | `/test` | `test-driven-development`, `debugging-and-error-recovery`, `browser-testing-with-devtools` |
| Quality bar | `/constraints` | `constraint-driven-development` |
| Review | `/review` | `code-review-and-quality` (+ `security-and-hardening`, `performance-optimization`) |
| Audit | `/webperf`, `/a11y` | `performance-optimization`, `accessibility-engineering` |
| Simplify | `/code-simplify` | `code-simplification` |
| Ship | `/ship` | `shipping-and-launch`, `ci-cd-and-automation` |

`/build auto` removes the human stepping *between* tasks, not verification:
every task is still test-driven and committed individually; it pauses on
failures or risky steps. Autonomous mode needs the user's approval of the plan
first (one approval, then it runs).

## Index — all 26 skills

| Skill | File | Use when |
|---|---|---|
| `using-agent-skills` | `skills/using-agent-skills/SKILL.md` | **Meta-skill.** Starting a session / deciding which skill applies |
| `idea-refine` | `skills/idea-refine/SKILL.md` | Vague idea; divergent/convergent refinement, stress-test assumptions |
| `interview-me` | `skills/interview-me/SKILL.md` | Underspecified ask; one-question-at-a-time interview to ~95% confidence |
| `spec-driven-development` | `skills/spec-driven-development/SKILL.md` | No spec exists; write PRD/spec, capability map, V1/V2 scoping |
| `planning-and-task-breakdown` | `skills/planning-and-task-breakdown/SKILL.md` | Spec exists; slice into ordered, atomic tasks with acceptance criteria |
| `constraint-driven-development` | `skills/constraint-driven-development/SKILL.md` | No written quality bar; interview + `CONSTRAINTS.md`, enforce it on every diff |
| `incremental-implementation` | `skills/incremental-implementation/SKILL.md` | Implement in thin verifiable slices; feature flags; large changes |
| `test-driven-development` | `skills/test-driven-development/SKILL.md` | Any logic/bugfix/behaviour change; red-green-refactor, test first |
| `debugging-and-error-recovery` | `skills/debugging-and-error-recovery/SKILL.md` | Tests/build fail; systematic root-cause debugging, not guessing |
| `browser-testing-with-devtools` | `skills/browser-testing-with-devtools/SKILL.md` | Browser work; DOM/console/network/perf via Chrome DevTools MCP (**needs chrome-devtools MCP configured**) |
| `code-review-and-quality` | `skills/code-review-and-quality/SKILL.md` | Before merge; five-axis review (correctness, readability, architecture, security, performance) |
| `code-simplification` | `skills/code-simplification/SKILL.md` | Working code too complex; simplify without changing behaviour |
| `security-and-hardening` | `skills/security-and-hardening/SKILL.md` | Untrusted input, auth, sessions, deps, PII/GDPR; OWASP Top Ten |
| `performance-optimization` | `skills/performance-optimization/SKILL.md` | Perf reqs, regressions, Core Web Vitals, N+1 queries, profiling |
| `accessibility-engineering` | `skills/accessibility-engineering/SKILL.md` | WCAG 2.2 AA audit/remediation; axe-core/pa11y |
| `frontend-ui-engineering` | `skills/frontend-ui-engineering/SKILL.md` | Production-quality accessible responsive UI/components |
| `api-and-interface-design` | `skills/api-and-interface-design/SKILL.md` | REST/GraphQL endpoints, module boundaries, type contracts |
| `context-engineering` | `skills/context-engineering/SKILL.md` | Session start, output quality degrading, rules/context setup |
| `doubt-driven-development` | `skills/doubt-driven-development/SKILL.md` | High stakes / unfamiliar code; fresh-context adversarial review of every non-trivial decision |
| `source-driven-development` | `skills/source-driven-development/SKILL.md` | Verify approach against official docs before implementing; source-cited code |
| `documentation-and-adrs` | `skills/documentation-and-adrs/SKILL.md` | ADRs, decision docs, detect docs drifted from code |
| `observability-and-instrumentation` | `skills/observability-and-instrumentation/SKILL.md` | Logging/metrics/tracing/alerting for production features |
| `git-workflow-and-versioning` | `skills/git-workflow-and-versioning/SKILL.md` | Any code change; commits, branches, PRs, releases, changelogs |
| `ci-cd-and-automation` | `skills/ci-cd-and-automation/SKILL.md` | Build/deploy pipelines, quality gates in CI |
| `deprecation-and-migration` | `skills/deprecation-and-migration/SKILL.md` | Remove/migrate old systems, APIs, DB schema (expand/contract) |
| `shipping-and-launch` | `skills/shipping-and-launch/SKILL.md` | Pre-launch checklist, monitoring, staged rollout, rollback |

## Subagent personas (upstream `agents/`)

`accessibility-auditor`, `code-reviewer`, `security-auditor`, `test-engineer`,
`web-performance-auditor` — upstream Claude Code exposes each as a subagent
tool. In Muse, emulate by reading the persona file
(`~/workspace/research/addyosmani-agent-skills/agents/<name>.md`) and following
its instructions in a fresh-context subagent/task.

## Shared reference checklists (upstream `references/`)

`accessibility-checklist.md`, `definition-of-done.md`,
`observability-checklist.md`, `orchestration-patterns.md`,
`performance-checklist.md`, `security-checklist.md`, `testing-patterns.md`.
Read the one the invoked skill points to.

**Portability note (upstream issue #361):** installing a single skill alone
loses these shared `references/`. This install keeps the whole repo clone, so
all references stay available; always resolve reference paths against the
clone root, not the skill folder.

## Input / output

- **Input:** the user's task + target repo/working directory. `interview-me`
  / `idea-refine` / `constraint-driven-development` need answers from the user
  (one question at a time).
- **Output:** whatever the invoked skill specifies (spec doc, `tasks/plan.md` +
  `tasks/todo.md`, code + failing-then-passing tests, review report,
  `CONSTRAINTS.md`, launch checklist, etc.). Never silently overwrite an
  existing incomplete `tasks/plan.md` / `tasks/todo.md`; stop and ask first.

## Limitations

- Skills activate automatically by task type in Claude Code; in Muse, invoke
  deliberately via this index (read the SKILL.md first).
- `browser-testing-with-devtools` requires the Chrome DevTools MCP server;
  without it, use the skill's static checks only and say so.
- Some helper scripts (e.g. `skills/accessibility-engineering/scripts/audit-a11y.sh`)
  need a live URL and local tooling (axe-core/pa11y); check the script before
  running it.
- Upstream `npx skills add` installer is NOT used here; the clone is the
  install. Do not run it (it would duplicate skills into agent dirs).
- Update: `cd ~/workspace/research/addyosmani-agent-skills && git pull --depth 1`.

## Verification (2026-11-19)

- Clone: `git clone --depth 1 https://github.com/addyosmani/agent-skills` → OK.
- 26 `SKILL.md` files, 10 command TOMLs, 5 agent personas, 7 reference
  checklists all present. No `npm install`, no key, no setup script run; none
  needed.
- Status: **installed, ready to use**. Only caveat: `browser-testing-with-devtools`
  needs the Chrome DevTools MCP server for its full (live-browser) mode.
