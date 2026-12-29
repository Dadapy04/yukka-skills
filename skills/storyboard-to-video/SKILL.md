---
name: storyboard-to-video
description: Storyboard menjadi video: panel → shot list → generasi/animasi per panel → rakit + audio + QC. Use when user provides storyboard panels or a shot-by-shot plan.
---
# Storyboard To Video
> BUATAN.
## Intake
Baca tiap panel: subjek, aksi, ukuran shot, arah gerak, dialog/catatan. Panel ambigu ditandai, bukan ditebak diam-diam. Catat rasio & gaya dari panel.
## Shot list
Tabel: panel | durasi | aksi | kamera | audio | metode (I2V dari panel / animasi kode / footage). Durasi per panel 2-6 dtk; total = target.
## Produksi per panel
- Panel sebagai start-frame image-to-video: prompt hanya gerakan (skill image-to-video).
- Panel diagram/teks: bangun ulang sebagai motion graphics agar tajam.
- Jaga konsistensi: deskripsi karakter & palet verbatim antar panel, reference sama.
## Rakit
Normalisasi semua klip (resolusi/fps sama) → concat sesuai urutan panel → transisi hanya bila storyboard menandai → VO/musik/SFX → caption → loudnorm -14 LUFS.
```bash
ffmpeg -f concat -safe 0 -i list.txt -c:v libx264 -crf 18 -c:a aac final.mp4
```
## QC
Bandingkan frame tengah tiap klip vs panel asalnya (komposisi sama?), urutan benar, tidak ada panel terlewat/dobel.
