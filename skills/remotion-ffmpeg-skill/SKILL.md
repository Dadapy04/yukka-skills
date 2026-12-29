---
name: remotion-ffmpeg-skill
description: Remotion FFmpeg operations: trim, silence detection, audio extraction, loudness, format conversion around a Remotion project. Use when a Remotion task needs FFmpeg preprocessing/postprocessing.
---
# Remotion FFmpeg Skill
> BUATAN (wrapper lokal). Referensi resmi verbatim: `references/ffmpeg.md` dari remotion-dev/skills — baca itu dulu.
## Prinsip
- FFmpeg untuk pre/post-process; animasi tetap di Remotion (`useCurrentFrame`), jangan render efek via filter kalau bisa di composition.
- Selalu probe dulu: `ffprobe -v error -show_streams -show_format in.mp4`
- Output ke `public/` agar bisa diakses `staticFile()`, nama tanpa spasi.
## Resep
```bash
# trim presisi (re-encode)
ffmpeg -ss 00:00:05 -to 00:00:20 -i in.mp4 -c:v libx264 -crf 18 -c:a aac public/clip.mp4
# ekstrak audio wav 16k mono (transkripsi)
ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 public/audio.wav
# deteksi diam
ffmpeg -i in.mp4 -af silencedetect=noise=-40dB:d=0.5 -f null - 2>&1 | grep silence
# loudness -14 LUFS (Shorts/Reels)
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1:LRA=11 -c:v copy out.mp4
# thumbnail frame
ffmpeg -ss 3 -i in.mp4 -frames:v 1 thumb.jpg
# GIF preview
ffmpeg -i in.mp4 -vf "fps=12,scale=480:-1:flags=lanczos" preview.gif
# concat sejenis tanpa re-encode
printf "file 'a.mp4'
file 'b.mp4'
" > list.txt && ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4
```
## QC
Durasi/resolusi/fps hasil = target composition; cek `ffprobe` sesudah render; jangan pakai `-c copy` untuk trim presisi (keyframe meleset).
