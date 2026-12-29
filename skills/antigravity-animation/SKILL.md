---
name: antigravity-animation
description: Router for the Antigravity Animation Skills suite (enraidev/antigravity-animation-skills, MIT) — local 3D animation studio for vertical shorts (YouTube Shorts/TikTok/Reels) rendered with Remotion + three.js, no AI video generator. Use when the user asks for a 3D cartoon short, Minecraft short/story animation, word-synced captions for a short, or invokes antigravity-animation. Routes to the verbatim upstream sub-skills bundled in skills/ (cartoon-3d-short, minecraft-shorts, minecraft-story, captions).
---

# Antigravity Animation (router)

> Catatan provenance: tidak ada skill tunggal bernama `antigravity-animation` di GitHub;
> yang ada adalah suite **enraidev/antigravity-animation-skills** (MIT). Folder ini
> membundel isi suite itu verbatim (file `.md/.txt/.json/.yaml` saja, script tidak
> disalin dan tidak dijalankan). File router ini satu-satunya bagian buatan lokal;
> semua aturan kerja ada di sub-skill upstream di bawah — baca file-nya sebelum bekerja,
> jangan bekerja dari ringkasan router ini.

## Routing — pilih sub-skill, lalu baca SKILL.md-nya utuh

| Kebutuhan | Baca dulu |
|---|---|
| Short kartun 3D ~55–70 detik, karakter 2D di dunia 3D (Remotion + three.js), look painted-toon/ink, PBR, diorama, atau voxel | `skills/cartoon-3d-short/SKILL.md` (+ `bible/`, `references/`, `presets/` di folder yang sama) |
| Script short Minecraft ~30–60 detik (narasi EN+ID, formula "What happens if…?" / "How you built X"), user yang merekam & mengisi suara | `skills/minecraft-shorts/SKILL.md` |
| Video storytelling animasi Minecraft "In this world / In this town" (2:15), render penuh Remotion+three.js atau jalur rekam in-game | `skills/minecraft-story/SKILL.md` |
| Caption word-synced sebagai klip green-screen terpisah (atau ProRes 4444 alpha) untuk After Effects/CapCut | `skills/captions/SKILL.md` |

Dokumentasi suite: `README.md` / `README.id.md` di folder ini.

## Format target (ringkas — detail di sub-skill)

- Vertikal 9:16: draft 1080×1920, final 1440×2560 (2K), 30 fps (minecraft-story final 2K 60 fps).
- Render lokal deterministik (Remotion + three.js), bukan generator video AI:
  timing mengikuti VO lock, shotlist satu dunia, review visual per wave sebelum final.
- Caption: teks putih uppercase, outline hitam, 2–3 kata sekali tampil, posisi rendah-tengah
  bebas dari UI Shorts, sinkron ke kata narasi.

## Aturan pakai

1. Satu request = satu sub-skill utama; captions boleh digabung di akhir pipeline mana pun.
2. Ikuti formula, rubric review, dan ambang kualitas di sub-skill terpilih persis —
   jangan ganti dengan improvisasi generik.
3. Script upstream tidak dibundel di sini; kalau sub-skill menyebut script
   (scaffolder, caption timing, render QA), ambil dari repo upstream
   `enraidev/antigravity-animation-skills` dan minta persetujuan user sebelum menjalankannya.
4. Kebutuhan runtime upstream: Node 20+ (24+ untuk engine Minecraft), Python 3.10+
   (pillow, numpy), FFmpeg/ffprobe di PATH. Verifikasi dulu, jangan asumsikan terpasang.
5. Untuk motion UI/web (bukan video), jangan pakai skill ini — pakai `animate`,
   `gsap-core`, `motion-design`, atau `bang-motion` (motion graphic HTML/GSAP).
