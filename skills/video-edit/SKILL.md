---
name: video-edit
description: Edit video nyata dengan FFmpeg: potong, gabung, crop/reframe 9:16, speed, overlay, audio mix, loudness, ekspor platform. Use for cutting/assembling existing footage.
---
# Video Edit
> BUATAN.
## Workflow
1. Probe semua sumber (`ffprobe`), catat resolusi/fps/durasi/audio.
2. Buat edit decision list (file, in, out, urutan) sebelum render apa pun.
3. Render per-segmen seragam (resolusi/fps/codec sama) lalu concat — hindari filtergraph raksasa sekali jalan.
4. Audio: fade 30ms di tiap potongan anti-klik, musik -18 s.d. -24 dB di bawah VO, loudnorm -14 LUFS.
5. QC: tonton/cek frame di tiap sambungan, cek durasi akhir, ukuran file.
## Resep
```bash
ffmpeg -ss 5 -to 20 -i in.mp4 -c:v libx264 -crf 18 -preset medium -c:a aac seg1.mp4
# reframe 16:9 -> 9:16 crop tengah / blur-pad
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy vert.mp4
ffmpeg -i in.mp4 -filter_complex "[0:v]scale=1080:1920,boxblur=20[bg];[0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy vert.mp4
# speed 1.25x
ffmpeg -i in.mp4 -filter:v "setpts=0.8*PTS" -filter:a "atempo=1.25" fast.mp4
# overlay logo
ffmpeg -i in.mp4 -i logo.png -filter_complex "overlay=W-w-40:40" -c:a copy out.mp4
# ekspor final web
ffmpeg -i master.mp4 -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 20 -movflags +faststart -c:a aac -b:a 160k final.mp4
```
## Aturan
Jangan timpa sumber. Nama output berversi. Potong di napas/jeda, bukan tengah kata. Subtitle dibakar TERAKHIR setelah overlay.
