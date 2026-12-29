---
name: mirroring-reference-video
description: Meniru gaya/pacing video referensi (mirroring) secara orisinal: analisis frame, style bible, bangun ulang dengan konten sendiri. Use when user gives a reference video to match its look/editing.
---
# Mirroring Reference Video
> BUATAN. Tiru GAYA & struktur, bukan aset/teks/musik berhak cipta referensi.
## Analisis referensi
```bash
ffprobe -v error -show_streams -show_format ref.mp4
ffmpeg -i ref.mp4 -vf "fps=1,scale=320:-1,tile=6x4" sheet.jpg   # contact sheet
ffmpeg -i ref.mp4 -vf "select='gt(scene,0.4)',showinfo" -f null - 2>&1 | grep showinfo  # titik potong
```
Catat: rasio/fps/durasi, jumlah & panjang shot (pacing), ukuran shot dominan, gerakan kamera, palet & grade, tipografi/caption (posisi, ukuran, highlight), transisi, struktur hook→isi→CTA, level & peran audio.
## Style bible (1 halaman)
Tulis terukur: warna hex dominan, font setara, margin/safe-area, durasi shot rata-rata, pola caption, aturan transisi. Ini kontrak bangun ulangnya.
## Bangun versi orisinal
Konten/skrip/aset sendiri mengikuti bible: beat sama panjang, layout sama pola, pacing sama. Stack bebas (Remotion/HyperFrames/FFmpeg) sesuai visual.
## QC berdampingan
Contact sheet hasil vs referensi sejajar: pacing, komposisi, caption terbaca sama cepat? Perbaiki selisih terbesar dulu, satu per iterasi.
