---
name: captions
description: Membuat caption/subtitle video: transkripsi kata-per-kata, SRT/VTT/ASS, caption gaya TikTok/Shorts terbakar (burn-in), timing dan styling. Use for subtitle/caption tasks on any video.
---
# Captions
> BUATAN.
## Workflow
1. Ekstrak audio: `ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 audio.wav`
2. Transkripsi word-level: Whisper (`whisper audio.wav --word_timestamps True --output_format json`) atau faster-whisper; bahasa eksplisit (`--language id`) jangan auto kalau tahu.
3. Kelompokkan kata jadi baris: maks 2 baris, 32-42 char/baris (9:16: 20-28), 0.8-3.5 dtk per caption, putus di frasa alami bukan tengah kata.
4. Koreksi nama/istilah manual — ASR salah di nama produk; jangan percaya 100%.
5. Ekspor SRT (universal), VTT (web), ASS (styling penuh/burn-in).
## Burn-in gaya Shorts (ASS)
Font tebal sans, ukuran ~5-6% tinggi frame, outline hitam 3-4px, posisi bawah-tengah di atas safe-area UI (hindari 15% terbawah 9:16), highlight kata aktif warna aksen (karaoke `\k`).
```bash
ffmpeg -i in.mp4 -vf "ass=captions.ass" -c:a copy out.mp4
# soft-sub (tidak terbakar)
ffmpeg -i in.mp4 -i captions.srt -c copy -c:s mov_text out.mp4
```
## Aturan
Caption = apa yang diucapkan (verbatim), bukan ringkasan. Sinkron cek di 3 titik (awal/tengah/akhir). Satu bahasa per track. Jangan tutupi wajah/produk.
