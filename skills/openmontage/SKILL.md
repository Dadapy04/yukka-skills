# OpenMontage — Agentic Video Production System

> Source: [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) (AGPLv3), cloned shallow to `~/workspace/research/OpenMontage`. Full agent onboarding: `AGENT_GUIDE.md` in the repo root. Layer-2 skill files are copied into this skill directory (`INDEX.md`, `core/`, `creative/`, `meta/`, `pipelines/`).

Turn an AI coding assistant into a full video production studio. Describe what you want in plain language — the agent handles research, scripting, asset generation, editing, and final composition. It can make image-based videos AND real video: it builds a corpus from free stock footage and open archives, retrieves actual motion clips, edits them into a timeline, and renders a finished piece.

## When to use

- User asks to make a video from a brief: explainer, documentary montage, product film, short-form/TikTok, cinematic trailer, 3D showcase, talking-head, data visualization, animated short.
- User pastes a reference video (YouTube, Short, Reel, TikTok, local clip) and wants something like it on a different topic — analyze transcript, pacing, scenes, keyframes, style, then produce 2–3 differentiated concepts with honest tool path and cost estimates, plus a sample before full production.
- Any video task where the agent should own the whole pipeline instead of generating one clip at a time.

## Setup (prerequisites — status: needs setup, see verification below)

Working directory for all commands: `~/workspace/research/OpenMontage` (the cloned repo). Do NOT run setup blindly — the steps below are the documented install from the repo README.

1. **System prerequisites (verified present on this machine):** Python 3.10+ (installed: 3.12.3), FFmpeg (installed: 8.1.2), Node.js 22.x (22.23.4+) / 24.x (24.22.1+) / 26.x (installed: 24.22.1), an AI coding assistant.
2. **Install (documented):**
   ```bash
   cd ~/workspace/research/OpenMontage
   make setup
   ```
   Equivalent without `make`: `python3 -m venv .venv && source .venv/bin/activate && python -m pip install 'pip>=26.2.2' && python -m pip install -r requirements.txt && cd remotion-composer && npm install && cd .. && python -m pip install piper-tts && cp .env.example .env`
   Python deps (`requirements.txt`, 20 lines): pyyaml, pydantic, jsonschema, python-dotenv, Pillow, numpy, requests, google-auth, google-genai, openai, fastapi, uvicorn, watchfiles, websockets, pythainlp. No torch/GPU packages in the core requirements.
3. **API keys (`.env`, copied from `.env.example` — never print keys):** none required for the free path. Paid/cloud providers, only as needed:
   - `FAL_KEY` (or `FAL_AI_API_KEY`) — fal.ai: FLUX images, Veo/Kling/MiniMax video, Recraft images. Get at https://fal.ai/dashboard/keys
   - `MINIMAX_API_KEY`, `REPLICATE_API_TOKEN`, `HIGGSFIELD_API_KEY` + `HIGGSFIELD_API_SECRET` — other video/image providers
   - Google (Gemini/Veo/Lyria/Imagen via `google-genai` or Vertex), OpenAI (Sora 2 video) — see `.env.example` in the repo for the full list.
   - **Free path, no paid keys:** real stock footage + open archives, Piper offline TTS narration, Remotion composition, FFmpeg render.
4. **Backlot (living storyboard, optional):** `python -m backlot open` (library) or `python -m backlot open <project-id>` (one production). Stages, script, scene cards, provider decisions and dollars spent appear live; asset generation pauses on a scene-by-scene contact sheet as an approval gate before render. `python scripts/backlot_simulate_run.py` for a demo without a production.

## How to run a production

1. Open the project in the coding assistant (working dir `~/workspace/research/OpenMontage`) and state the brief, e.g. `"Make a 60-second animated explainer about how neural networks learn"` or `"Make a 75-second documentary montage about city life in the rain. Use real footage only, no narration, elegiac tone, with music."`
2. Read `AGENT_GUIDE.md` first, then the Layer-2 skill files in this directory for the relevant pieces: `INDEX.md` (skill index + 3-layer architecture), `core/` (ffmpeg, remotion, hyperframes, subtitle-sync, whisperx, color-grading), `creative/` (cinematic, short-form, long-form, storytelling, broll-planning, stock-sourcing-usage, image-gen-usage, music-gen-usage, sound-design, talking-head-gen-usage, lip-sync-usage, typography, prompting/* per video model), `pipelines/` (pipeline definitions), `meta/`.
3. Tool discovery is registry-driven — do not hardcode a tool list. Query the registry at runtime:
   ```bash
   python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.capability_catalog(), indent=2))"
   ```
   Capability families: `tts` (selector `tts_selector`), `video_generation` (`video_selector`), `image_generation` (`image_selector`), `audio_processing` (FFmpeg), `enhancement`, `analysis`. Selectors route to the best available provider by requirements, key availability, and cost — default to selectors unless the user names a provider.
4. Render runtime is chosen at proposal time and locked as `render_runtime`: **Remotion** (default for data-driven explainers and the existing React scene stack — spring-animated image scenes, text/stat cards, charts, TikTok-style word-level captions, TalkingHead) vs **HyperFrames** (default for motion-graphics-heavy briefs expressible as HTML + GSAP). See `core/hyperframes.md` for the decision matrix.
5. Quality gates are mandatory, not optional: delivery-promise enforcement blocks slideshow-looking renders, pre-compose validation catches broken plans before GPU time, and post-render self-review (ffprobe + frame extraction + audio analysis) runs before presenting anything. Every provider choice, style decision, and fallback is logged in an auditable decision trail.
6. Creative gates hold until the user answers (script gate, storyboard/contact-sheet approval). Never auto-approve a gate.

## Input / output

- **Input:** plain-language brief (topic, duration, tone, format — vertical/horizontal, narration or music-only, real-footage-only or generated), optionally a reference video URL/file.
- **Output:** finished video file (MP4 via Remotion/HyperFrames + FFmpeg) plus the production's project files (script, scene plan, asset list, decision log, costs). Example costs from the repo: 60s Pixar-style short ~$1.33, 50s vertical transformation film ~$4, multi-world showcase ~$5 (all with paid cloud generation; free path is $0 + compute).

## Limits

- AGPLv3-licensed repo; check the license before reusing code outside personal use.
- Video generation quality/cost depends on configured providers; without paid keys, output is limited to stock footage, stills animated by Remotion, and Piper TTS — still real video, but no AI motion clips.
- Renders are compute-heavy (Remotion/FFmpeg/Blender paths); long-form and 3D pipelines need more time and disk.
- The repo's Layer-3 generic API skills (`.agents/skills/`, 54M) are NOT copied here — they live in the cloned repo at `~/workspace/research/OpenMontage/.agents/skills/` and are loaded on demand by the tool registry.
- Contract tests run without API keys: see README "Run contract tests" section in the repo.
