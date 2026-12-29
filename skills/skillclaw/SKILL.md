---
name: skillclaw
description: SkillClaw — agent skills that evolve from every real interaction. Client proxy records sessions and manages the local skill library; optional evolve server digests, dedupes, and improves skills across sessions, agents, devices, and users. Use when the skill library is messy/duplicated/stale, when several agents or machines should share one evolving library, or when setting up Hermes with auto-evolving skills. Source in ~/workspace/research/SkillClaw.
tags: [skillclaw, skills, evolution, hermes, openclaw, agents, proxy]
---

# SkillClaw

Adapted from [AMAP-ML/SkillClaw](https://github.com/AMAP-ML/SkillClaw) v0.4.0 (MIT; paper arXiv:2604.08377). Full source, server, and dashboard live in `~/workspace/research/SkillClaw` — read the relevant code/README section there before changing config or server behaviour.

## Status

- **Installed as a wrapper skill: ready to use as a playbook.** The concepts, commands, and config map below are documented here.
- **Live use needs setup (prerequisite, not a failure):** Python 3.10+, the `skillclaw` package installed from the repo, an OpenAI-compatible LLM API key (upstream provider), and the interactive `skillclaw setup` wizard. The wizard asks for provider/model, local skills directory, PRM settings, CLI-agent integration, and optional shared storage. Never paste an API key in chat; enter it only in the wizard/config file. No install script was run blindly during this install.

## Setup status (2026-11-19, updated ~09:45 WIB)

- **Status: FULLY WORKING — proxy → Hcnsec live, no raw key in any file.** `run_with_hcnsec.sh` (new, in this dir) fetches an `hsurr:` surrogate from the Secure Vault at runtime, builds a runtime-only config, and starts the daemon against it. One real chat completion round-tripped through the proxy to Hcnsec (`sensenova-6.8-flash` answered "OK", HTTP 200, 168 tokens, session recorded). Daemon stopped afterwards; runtime config deleted; persistent config key still empty.
- **Venv:** `~/workspace/custom-skills/skillclaw/.venv/` (Python 3.12.3, ~167 MB). Install log: `install.log` in the same dir. Installed with `pip install -e "<repo>[evolve,sharing,server]"` from `~/workspace/research/SkillClaw` (editable, skillclaw 0.4.0; `TMPDIR=~/tmp`, no sudo, no blind setup.sh). Extras bring `openai`, `boto3`, `oss2`, `fastapi`/`uvicorn`, `tiktoken`.
- **Config:** `~/.skillclaw/config.yaml` (created by the wizard): `claw_type: none`, `llm.provider: custom`, `llm.api_base: https://api.hcnsec.cn/v1`, `llm.model_id: sensenova-6.8-flash`, `llm.api_key: ""` (EMPTY — permanently, by design), `proxy.port: 30000`, `proxy.served_model_name: skillclaw-model`, `skills.dir: ~/.skillclaw/skills` (empty except a `{}` `skill_stats.json` the daemon wrote), PRM disabled, sharing disabled.
- **Hcnsec wiring — how it works now:** the proxy reads its upstream key ONLY from `llm.api_key` in a config file (`skillclaw/chat_upstream.py`, `api_server.py` — no env fallback for the proxy), so the vibe-trading env-only pattern (`OPENAI_API_KEY=<surrogate>`) cannot work for the proxy. The working pattern uses SkillClaw's own `SKILLCLAW_CONFIG_FILE` env override (`skillclaw/config_store.py:_resolve_config_file`): `run_with_hcnsec.sh` fetches the surrogate at runtime (same `dynamic_credentials` call as `vibe-trading/run_with_hcnsec.sh`), writes a runtime-only copy `~/.skillclaw/config.runtime.yaml` (mode 0600) with the surrogate as `llm.api_key`, exports `SKILLCLAW_CONFIG_FILE` to it, and starts the daemon. The surrogate is NOT the raw key — Sentinel/authd swaps it for the real key only on approved requests to `api.hcnsec.cn`. The daemon inherits the env (CLI spawns it with `os.environ.copy()`), so it reads the runtime config. `stop.sh` stops the daemon AND deletes the runtime config, then asserts the persistent config key is still empty. The persistent `config.yaml` is never modified by either script. Verified 2026-11-19 ~09:45 WIB: daemon log contains 0 surrogate occurrences; no raw key in the skill dir.
- **Verified commands (2026-11-19 ~09:45 WIB, all pass):**
  - `python3 ~/workspace/custom-connectors/custom.hcnsec/bin/hcnsec.py models` → model list OK (Hcnsec alive); `... chat --model sensenova-6.8-flash --prompt "Reply with just the word OK"` → `"OK"`, 180 tokens — direct gateway check before the proxy test.
  - `./run_with_hcnsec.sh` → `SkillClaw started in background (PID=2393)`; `curl http://127.0.0.1:30000/healthz` → `{"ok":true}`.
  - `curl POST /v1/chat/completions {"model":"skillclaw-model", ... "Reply with just the word OK"}` → `200`, content `"OK"`, 168 tokens (101 reasoning — sensenova spends reasoning tokens first, keep limits generous), `session_id` present (session recording works).
  - `./stop.sh` → SIGTERM to PID 2393, runtime config removed, persistent `llm.api_key` still empty, proxy port closed.
- **Environment quirk (must keep):** this VM's default `NO_PROXY` contains bracketed IPv6 entries; SkillClaw's httpx client crashes parsing them (`httpx.InvalidURL: Invalid port: ':1]'`) and every chat call returns 500 even though `/healthz` is fine. Fix: start the daemon with those entries stripped — `NO_PROXY="localhost,127.0.0.1,::1,198.19.0.1,198.19.0.2"`. Both `./start.sh` and `./run_with_hcnsec.sh` set this. Never start the daemon with the raw environment. Note: plain `./start.sh` uses the persistent config (empty key), so its chat calls will fail — for live LLM use, always start via `./run_with_hcnsec.sh` and stop via `./stop.sh`.
- **Correction to the commands below:** v0.4.0 has NO local `skillclaw skills list` — `skills` only offers `list-remote / publish / pull / push / sync`. No local skill-listing command exists in this version.
- **Still missing / needs Yukka:**
  1. **Nothing blocks the LLM path anymore.** No manual key step is needed on this VM: the surrogate is fetched fresh from the Secure Vault on every `./run_with_hcnsec.sh` start. (On the Hermes machine the same wrapper works if the Hcnsec credential is in that machine's Secure Vault; otherwise that machine's setup is the manual step — run `skillclaw setup` there and paste a real key at the prompt, or copy this wrapper + connector.)
  2. **Evolve server + sharing not configured:** no storage backend chosen (local root vs S3/OSS) and no group; `skillclaw-evolve-server --help` works, but don't run it until storage is decided. Local-only dry option: `--mock --once`. Note: the evolve server DOES accept the env-only surrogate pattern (`OPENAI_API_KEY` env fallback in `skillclaw/utils.py:run_llm` and `EVOLVE_MODEL`/`OPENAI_API_KEY` env), so it can be wired the vibe-trading way without a config file when the time comes.
  3. **Daemon restarts need the wrapper:** the surrogate lives only in the runtime config, which `stop.sh` deletes — a plain restart without `run_with_hcnsec.sh` starts a keyless daemon. Also untested: whether a long-running daemon keeps working if the surrogate expires mid-run (fetch is per-start; if a call ever 401s, stop + re-run the wrapper for a fresh surrogate).
  4. **Nothing else was touched:** no skill under `~/workspace/custom-skills/` was modified; the wizard only created `~/.skillclaw/` (config + empty skills dir). SkillClaw here stays a manual curation playbook unless/until it runs on the Hermes machine.

## What this is

SkillClaw makes agent skills compound instead of piling up. Two components, meeting only through shared storage (`local`, Alibaba OSS, or S3):

1. **Client proxy (start here).** A local API proxy (`/v1/chat/completions`, `/v1/messages`) that sits between the agent and its LLM, records session artifacts, and manages the local skill library. This alone already gives dedupe + per-session skill tracking.
2. **Evolve server (optional, add later).** Reads session data from shared storage, evolves/creates skills, writes them back. Two engines: `workflow` (fixed 3-stage LLM pipeline: Summarize → Aggregate → Execute) or `agent` (OpenClaw-driven agent workspace with direct skill editing).

The loop: real work happens → sessions are digested → duplicate/outdated skills are merged or rewritten → the improved library is distributed back to all agents. One user benefits; multiple agents, devices, or team members sharing storage benefit more (everyone's experience feeds the same loop).

## When to use

- The skill library is messy: duplicates, outdated skills, half-finished ones.
- Several agents (e.g. a Hermes frontend agent + backend agent) should share one library instead of building isolated silos.
- Same user on several machines: skills should follow the user, not the machine.
- A team wants collective evolution: one shared group, one evolve server, everyone's sessions improve shared skills.
- Setting up Hermes (or OpenClaw/Codex/Claude Code/QwenPaw/IronClaw/PicoClaw/ZeroClaw/NanoClaw/NemoClaw) and wanting its skills to auto-improve.

## When NOT to use

- A one-off task with no reusable skill involved — just do the task.
- No LLM API key / upstream provider available — the proxy and evolve server both need one.
- The user has not approved a proxy sitting between the agent and its model — this changes the agent's request path, so say so first.

## Important Muse caveat

SkillClaw is built for Hermes / OpenClaw / Codex / Claude Code, where the agent's LLM calls can be routed through the local proxy. **Muse in this environment does not route through that proxy**, so installing SkillClaw here does not auto-evolve `~/workspace/custom-skills/` by itself. In this environment use it two ways:

1. **As a maintenance playbook:** apply its digest/dedupe/compound rules manually when curating `~/workspace/custom-skills/` (see Workflow below).
2. **For Hermes Agent:** run the real install + setup on the machine where Hermes runs (Yukka's Hermes Agent plan), where the proxy integration applies.

## Setup (prerequisite for live use)

Prerequisites: macOS/Linux/Windows, Python >= 3.10, a provider account exposing an OpenAI-compatible API (or AWS Bedrock). `openclaw` only if you choose the `openclaw` CLI integration or the server `agent` engine.

Working dir: the cloned repo `~/workspace/research/SkillClaw` for install; afterwards the `skillclaw` CLI on PATH.

```bash
cd ~/workspace/research/SkillClaw
python -m pip install -U pip
python -m pip install -e ".[evolve,sharing,server]"   # full install; core only: pip install -e .
skillclaw setup                                        # interactive wizard (provider, model, skills dir, PRM, agent, storage)
skillclaw start --daemon
skillclaw status
curl "http://127.0.0.1:$(skillclaw config proxy.port | awk '{print $2}')/healthz"   # default port 30000
skillclaw config show                                  # inspect model, port, sharing target
```

Wizard choices for a minimal first run: CLI agent `none` (unless integrating an agent now); local skills `~/.skillclaw/skills` (generic) or the agent default (`~/.hermes/skills`, `~/.codex/skills`, `~/.claude/skills`); shared storage disabled for local-only use, or a dedicated local root such as `~/.skillclaw/local-share` if the evolve server will run on the same machine later; PRM disabled for the cheapest first pass. Atlas Cloud upstream: choose `atlascloud`, base `https://api.atlascloud.ai/v1`, key at prompt.

## Hermes integration

1. Install Hermes first.
2. `skillclaw setup`, choose `hermes` for "CLI agent to configure".
3. Keep "Proxy model name exposed to agents" as `skillclaw-model` unless there is a specific reason to change it.
4. Start SkillClaw — on startup it rewrites `~/.hermes/config.yaml` to point Hermes at the local proxy.
5. Hermes uses `~/.hermes/skills` as its default library; SkillClaw prepares it and copies in missing legacy skills from `~/.skillclaw/skills`.
6. Inspect/undo with `skillclaw doctor hermes` and `skillclaw restore hermes`.

Minimal verification after setup: run a normal Hermes task, then check that a session trace/skill record appears; `skillclaw status` must report the proxy healthy.

## Useful commands

```bash
skillclaw setup | start --daemon | status | stop
skillclaw config show | config proxy.port
skillclaw doctor hermes | skillclaw restore hermes
skillclaw skills list | skillclaw skills show <name>     # manage the local library
skillclaw dashboard sync | skillclaw dashboard serve     # bilingual dashboard: skills, validation, versions, traces
skillclaw-evolve-server                                    # run the evolve server (needs shared storage + LLM key)
```

## Manual workflow (Muse environment — no proxy)

When curating `~/workspace/custom-skills/` by hand, apply the SkillClaw loop after real work:

1. **Digest:** after a session, write down what actually worked (exact command, exact file, exact gotcha) — not what should work in theory.
2. **Dedupe:** before creating a skill, `ls ~/workspace/custom-skills/`; if a skill overlaps, merge into it instead of creating a near-duplicate. Never overwrite an existing skill silently.
3. **Compound:** fold the new lesson into the existing skill file (one place, kept current) rather than a new note file.
4. **Verify:** every evolved skill keeps its commands runnable and its paths real; drop claims that no longer verify.

## Limitations / safety

- **Proxy = request-path change.** All agent LLM traffic passes through the local proxy; only run it on a machine the user controls, and never point it at an untrusted upstream.
- **Evolve server rewrites skills automatically.** In shared/team mode, anyone's sessions can change shared skills — agree the group and storage first; keep version history (`skillclaw dashboard`) so a bad evolution can be reverted.
- **Keys stay in config, never in chat/logs.** Upstream API key, OSS/S3 credentials, and group IDs live in `~/.skillclaw/config.yaml` / env, not in messages.
- **Cost:** the proxy adds LLM calls for digestion/evolution (PRM scoring, summarize/aggregate); disable PRM and run the server only when wanted.
- **No silent auto-submit of anything.** Skill evolution changes local files only; it never submits, mints, trades, or messages anyone.
