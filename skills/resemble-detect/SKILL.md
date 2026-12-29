---
name: resemble-detect
description: Detect AI-generated / deepfake audio, image, video, and text with Resemble AI Detect, plus media intelligence, audio source tracing, Detect Agents investigations, and person-vs-AI-agent website traffic (Agent Detection). Use when asked whether media or text is AI-generated, which AI platform made fake audio, what a piece of media contains, or whether a website's visitors are people or AI agents. Requires a Resemble API key (RESEMBLE_API_KEY) — without it the skill is installed but cannot run any detection. Scores are signals, never proof; high-stakes decisions always need human judgment.
---

# Resemble Detect — Deepfake Detection & Media Safety

Detect AI-generated audio, image, video, and text, analyze completed detection results, and tell people from AI agents on a website — powered by [Resemble AI](https://resemble.ai). Source skill: https://github.com/resemble-ai/detect-skill (upstream `SKILL.md` kept at `~/workspace/research/resemble-detect/SKILL.md`, 780 lines — read it for the full copy-pasteable workflows; this file is the condensed operational version).

## ⚠️ Score = signal, not proof

**A detection score is a signal, never evidence on its own.** Never call media "fake" or "real", text "AI-written" or "human-written", or traffic "bots" vs "people" from style, tone, user agents, volume, or intuition. A verdict requires a **completed** Resemble job with its `label`/`score` (media), `prediction`/`confidence` (text), or `settled` visit / analytics totals (Agent Detection). If a job is still `processing`, wait. If it `failed`, say so — do not substitute your own judgment.

For **high-stakes decisions** (accusing a person of faking media, publishing a claim, moderation/ban, legal or employment consequences): always present the score **with its confidence band and caveats**, corroborate with independent evidence (original source, metadata, reverse search, a second check), and leave the final call to a human. A high score does not prove intent, origin, or who made it; a low score does not prove authenticity.

## Prerequisite — API key (REQUIRED, not installed)

- **Status: BUTUH KEY.** No Resemble API key is stored or configured. Do NOT ask for / paste a key in chat; the user adds it via Muse's secure connection flow, or sets it as an env var for one session.
- Create a key at https://app.resemble.ai (account → API keys). Then:
  ```bash
  export RESEMBLE_API_KEY="<key>"   # never print it, never commit it, never put it in a skill file
  BASE_URL="https://app.resemble.ai/api/v2"
  AUTH_HEADER="Authorization: Bearer ${RESEMBLE_API_KEY}"
  ```
- Only `curl` (+ `jq` for parsing) is needed. No MCP server, no SDK install.
- **Cost/entitlement:** some features (Text Detection, Detect Agents) can return `402 Out of entitlement` — report the paywall to the user; do not retry or work around it.

## Setup status — 2026-11-19 (verified, key still missing)

**Status: INSTALLED, BLOCKED ON KEY — jalan sebagian.** Everything that can be done without a key is done; no detection call can run until Yukka supplies a key. No account was created, no password/OTP was requested, no key is stored anywhere.

**What was verified 2026-11-19:**
- Upstream source is `~/workspace/research/resemble-detect/` (repo `resemble-ai/detect-skill`, `SKILL.md` 780 lines, `README.md`, `LICENSE`). Note: the task brief said `~/workspace/research/detect-skill/` — that path does not exist; the correct path is `resemble-detect`.
- **No venv / npm / SDK install needed by design.** Upstream README requirements: a Resemble API key + `curl` only. There is no `setup.sh` in the upstream repo (nothing to run blindly), no Python package, no npm package required for the skill's workflows.
- Tools present and verified: `curl 8.5.0`, `jq 1.7`, `python3 3.12.3`, `node v24.22.1`.
- API is live and auth-gated (from this VM): `GET https://app.resemble.ai/api/v2/detect` → **HTTP 401 in ~1.3s** without a key; `GET /api/v2/agents` → **HTTP 401 in ~1.0s**; `https://app.resemble.ai/` root → **HTTP 200**. An unauthenticated `POST /detect` timed out after 30s with 0 bytes — not a blocker (auth is required anyway; the GET 401s prove the endpoint answers).
- **Verifikasi ulang 2026-11-19 ~09:37 WIB (tanpa key, hasil sama persis):** root `https://app.resemble.ai/` → HTTP 200 (~2,2 dtk); `GET /api/v2/detect` → HTTP 401 (~3,0 dtk); `GET /api/v2/agents` → HTTP 401 (~1,1 dtk). Pricing page https://resemble.ai/pricing reachable (HTTP 301). Kesimpulan tidak berubah: API hidup, mentok di key + kredit Flex.
- **Perintah verifikasi 1 baris (begitu key ada):** `export RESEMBLE_API_KEY='<key>'; curl -sS -o /dev/null -w '%{http_code}\n' https://app.resemble.ai/api/v2/agents -H "Authorization: Bearer ${RESEMBLE_API_KEY}"` — expect `200` (key valid); `401` = key salah; `402` = butuh kredit/entitlement.
- Official docs confirm the contract used by this skill: base `https://app.resemble.ai/api/v2`, `Authorization: Bearer <key>`, `POST /detect`, direct upload ≤ 150 MB, secure-upload token for larger files (https://docs.resemble.ai/detect.md, https://docs.resemble.ai/detect/create).
- **Free tier confirmed from the official pricing page** (https://resemble.ai/pricing, read 2026-11-19): **Flex $0/mo**, no subscription fee, pay-as-you-go credits, platform + API access included, 1 seat. Rates on Flex: audio $0.035/second, image $0.035/image, video $0.07/second, Intelligence $0.025/second; credits never expire, no minimum commitment. Flex excludes files ≥ 150 MB and batch uploads. **Caveat: $0 subscription ≠ free calls — detection is billed per use from bought credits, and no free-credit allowance was stated on the pricing page.** Even with a key, a call needs credits in the account.
- Env-var naming: this skill uses `RESEMBLE_API_KEY`. Some official docs examples use `RESEMBLE_API_TOKEN` for the same value — use `RESEMBLE_API_KEY` for the commands in this skill.

**What Yukka must do himself (manual steps, in order):**
1. Buka https://app.resemble.ai (atau klik "Start free" di https://resemble.ai/pricing) dan buat akun — pakai email sendiri, jangan minta Bella buatkan akun.
2. Di dashboard, buka **account → API keys** dan buat satu key baru (beri nama mis. `muse-detect`). **Salin key saat itu juga — key hanya ditampilkan sekali.**
3. Isi kredit (Flex pay-as-you-go) secukupnya sebelum deteksi pertama — tanpa kredit, call akan gagal walau key valid.
4. Berikan key via **Muse secure connection flow** (jangan paste key di chat, jangan kirim lewat WhatsApp). Bella TIDAK akan menyimpan key mentah di file mana pun.
5. Setelah key dimasukkan, verifikasi dengan:
   ```bash
   export RESEMBLE_API_KEY="<key>"   # dari secure flow / env, jangan print
   curl -sS -o /dev/null -w '%{http_code}\n' https://app.resemble.ai/api/v2/agents \
     -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
   # expect 200 → key valid; 401 → key salah; 402 → butuh kredit/entitlement
   ```
   Lalu deteksi pertama boleh dicoba (pakai `zero_retention_mode: true` untuk media orang lain).

## Capability decision tree

| Need | Capability | Endpoint |
|---|---|---|
| Is media AI-generated / deepfake? | Deepfake Detection | `POST /detect`, then `GET /detect/{uuid}` |
| Private/local file, no public URL | Direct Upload | `POST /detect` multipart `file=@...` (≤ 150 MB) |
| File > 150 MB, no public URL | Secure Upload | `POST /secure_uploads`, then `POST /detect` with `media_token` |
| Which AI platform made fake audio? | Audio Source Tracing | `POST /detect` with `audio_source_tracing: true` |
| Speaker info, emotion, transcription, misinformation signals | Intelligence | `POST /intelligence` |
| Ask questions about a completed detection | Detect Intelligence | `POST /detects/{uuid}/intelligence`, then poll the answer |
| Multi-step investigation with a verdict | Detect Agents | `GET /agents`, then `POST /agents/{preset_id}/run` (SSE stream) |
| Was text written by an AI model? | Text Detection | `POST /text_detect`, then `GET /text_detect/{uuid}` |
| Are a website's visitors people or AI agents? | Agent Detection | `POST /agent_detection/sites` + install snippet; read `GET /agent_detection/analytics` |

Combine flags in a single `POST /detect` when several apply: `intelligence: true`, `audio_source_tracing: true`, `visualize: true`, `use_reverse_search: true`, `zero_retention_mode: true`. Text detection is a separate endpoint and cannot be combined with media detection.

## Phase 1 — Deepfake detection (media)

Submit from a public URL (synchronous with `Prefer: wait`; omit it for async, then poll):

```bash
curl -sS -X POST "${BASE_URL}/detect" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" \
  -H "Prefer: wait" -H "Content-Type: application/json" \
  --data '{
    "url": "https://example.com/media.mp4",
    "intelligence": true, "visualize": true,
    "audio_source_tracing": true, "zero_retention_mode": true
  }'
```

Submit a local file (multipart, ≤ 150 MB):

```bash
curl -sS -X POST "${BASE_URL}/detect" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Prefer: wait" \
  -F "file=@/path/to/media.mp4" \
  -F "intelligence=true" -F "zero_retention_mode=true"
```

Poll an async job (backoff 2s → 5s → 10s; do not report until `status: "completed"`):

```bash
curl -sS "${BASE_URL}/detect/${DETECT_UUID}" -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
```

### Reading results

- **Audio:** `label` `"fake"`/`"real"`, per-chunk `score`, `aggregated_score` (0.0–1.0, higher = more likely synthetic).
- **Image:** `label` `"Fake"`/`"Real"`, `score`, plus `ifl` (manipulation-localization score + heatmap URL) and reverse-search hits (`verdict: "known_fake"`, `similarity`).
- **Video:** `label`, `score` (per-frame/per-segment), `aggregated_score`.
- **Score bands (media):** 0.7–1.0 high confidence synthetic; 0.5–0.7 moderate (flag, not proof); < 0.5 leans real. Always present scores with context, e.g. "The detection returned a score of 0.87, indicating high confidence that this media is AI-generated" — never just "it's fake."
- **Privacy:** `zero_retention_mode: true` auto-deletes submitted media after analysis and redacts media URLs from responses. Use it by default for other people's media.

## Phase 2 — Intelligence (media analysis)

```bash
# Standalone (synchronous by default; with callback_url it becomes async, poll GET /intelligences/{uuid})
curl -sS -X POST "${BASE_URL}/intelligence" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data '{"url": "https://example.com/media.mp4"}'

# Ask a question about a COMPLETED detection
curl -sS -X POST "${BASE_URL}/detects/${DETECT_UUID}/intelligence" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data '{"question": "What is the confidence level and what does it mean?"}'
curl -sS "${BASE_URL}/detects/${DETECT_UUID}/intelligence/${QUESTION_UUID}" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
```

## Phase 3 — Audio source tracing

Enable in the `POST /detect` call (`audio_source_tracing: true`). Known source labels include `resemble_ai`, `elevenlabs`, `real`, and others as the model expands. Most useful when audio is labeled `fake`; if audio is `real`, a tracing result may be absent.

## Phase 4 — Detect Agents (managed investigation)

```bash
curl -sS "${BASE_URL}/agents" -H "Authorization: Bearer ${RESEMBLE_API_KEY}"   # list presets
curl -sS -N -X POST "${BASE_URL}/agents/${PRESET_ID}/run" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data '{"document": "...", "claim": "...", "identity": "...", "evidence": "..."}'  # streams SSE frames
```

Frames include `detect` (the authenticity verdict — `label` + `score`; this is the verdict under the Iron Law), `intelligence`, and `final_verdict` (written assessment — reasoning, not a detection result). Never report media as real/fake on the narration alone; cite `label` + `score` from the `detect` frame. If no `detect` frame arrived, say the detection did not complete.

## Phase 5 — Text detection

- **Pre-checks:** text must be **≥ 25 words** and **≤ 100,000 characters**; shorter text is rejected with `400` (no guess is returned). The model reads roughly the first **350–400 words** (512 tokens) — for long documents split into ~300-word chunks, submit each, and report per-chunk results.
- Several short messages from the same author may be concatenated into one ≥ 25-word request; say clearly the verdict covers the combined text.

```bash
TEXT="$(cat /path/to/text.txt)"
curl -sS -X POST "${BASE_URL}/text_detect" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data "$(python3 -c 'import json,sys; print(json.dumps({"text": sys.stdin.read(), "zero_retention_mode": True}))' < /path/to/text.txt)"
# poll (first cycle can take several minutes on a cold start — extend the loop, do not give up early):
curl -sS "${BASE_URL}/text_detect/${TEXT_UUID}" -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
```

Response fields: `status` (`processing`/`completed`/`failed` — only `completed` carries a verdict), `prediction` (`ai`/`human`/`uncertain` — `uncertain` means the model declined; report as "not enough to judge", never as human or AI), `confidence` (0.0–1.0 — **how sure the model is of `prediction`, NOT an AI probability**; `confidence: 0.97` + `prediction: "human"` = 97% confident it is human). Do NOT apply the media score table to `confidence`:

| prediction | confidence | How to present it |
|---|---|---|
| `ai` | ≥ 0.90 | "Resemble Detect classified this text as AI-generated with high confidence (0.97)." |
| `ai` | 0.50–0.90 | "Resemble Detect leans AI-generated but with moderate confidence (0.68); treat as a flag, not proof." |
| `human` | ≥ 0.90 | "Resemble Detect classified this text as human-written with high confidence (0.95)." |
| `human` | 0.50–0.90 | "Resemble Detect leans human-written with moderate confidence (0.61)." |

## Phase 6 — Agent Detection (people vs AI agents on a website)

Two keys, never mix them: the **Resemble API key** (`RESEMBLE_API_KEY`, server/env only — create sites, read analytics) and the **publishable key** (`pk_live_...`, in the public snippet).

```bash
# 1. Create a site (returns snippet + pk_live_... key)
curl -sS -X POST "${BASE_URL}/agent_detection/sites" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data '{"name": "My Site", "domains": ["example.com"]}'
# 2. Install the returned one-line snippet on the site:
#    <script async src="..." data-resemble-key="pk_live_..." data-resemble-endpoint="https://app.resemble.ai/api/v2/agent_detection/telemetry"></script>
# 3. Add a domain later:
curl -sS -X PATCH "${BASE_URL}/agent_detection/sites/${SITE_ID}" \
  -H "Authorization: Bearer ${RESEMBLE_API_KEY}" -H "Content-Type: application/json" \
  --data '{"domains": ["example.com", "www.example.com"]}'
# 4. Read traffic:
curl -sS "${BASE_URL}/agent_detection/analytics" -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
curl -sS "${BASE_URL}/agent_detection/sessions" -H "Authorization: Bearer ${RESEMBLE_API_KEY}"
```

A visitor verdict comes from `settled` on a visit or the analytics totals — never from user agents or request volume.

## Input / output

- **Input:** a media file/URL (audio/image/video), a text (≥ 25 words), or a website to instrument; plus `RESEMBLE_API_KEY`.
- **Output:** the completed job's `label`/`score` (media), `prediction`/`confidence` (text), or analytics totals — always quoted with the confidence band, the job UUID, and the caveat that it is a detector signal, not proof. Include `visualize` heatmap / reverse-search links when returned.

## Errors (do not retry blindly)

| Code | Meaning | Action |
|---|---|---|
| 400 | Media: exactly one of `file`/`url`/`media_token` required; text: < 25 words, > 100k chars, or feature not enabled | Fix payload / add text / contact Resemble |
| 401 | Invalid/missing API key (or wrong key type for Agent Detection telemetry) | Verify `RESEMBLE_API_KEY`; telemetry uses the `pk_live_...` key, never the API key |
| 402 | Out of entitlement (Text Detection / Detect Agents) | Report paywall; do not retry |
| 403 | Agent Detection key not valid on this origin | `PATCH /agent_detection/sites/{id}` to add the host |
| 404 | Detection/question/intelligence UUID not found | Verify UUID + path |
| 422 | Detection not completed / validation failed | Wait or fix request |
| 429 | Rate limited | Back off, exponential delay |
| 500 | Server error | Retry once, then report failure |

## Privacy & compliance

- Default to `zero_retention_mode: true` on media/text detection for other people's content. On text detection the same flag stops the text being stored and omits `text_content` from responses.
- Agent Detection records keystrokes as categories only (letter/digit/backspace), never the key or typed text; no page content is captured; visitor IPs are hashed; raw event streams expire.
- If using `callback_url`, it must be HTTPS and authenticated on your side.
- Keep API keys in env vars / secret managers only — never in skill files, prompts, logs, or chat.
- Do not use detection results to accuse, ban, or publish claims about a named person without human review and corroboration.
