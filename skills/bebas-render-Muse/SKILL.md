---
name: bebas-render-Muse
description: Render video bebas dari kode dengan Muse: HTML/Canvas/Remotion/HyperFrames dipilih per kebutuhan, pipeline frame deterministik + FFmpeg. Use when asked to render an animated video from code without a fixed stack.
---
# Bebas Render Muse
> BUATAN. 'Bebas' = stack bebas, hasil wajib deterministik & ter-QC.
## Pilih stack
- Teks/data/UI presisi, komponen React → Remotion.
- HTML/CSS/GSAP, blok siap pakai → HyperFrames.
- Canvas 2D prosedural, partikel, gaya bebas → Canvas + render frame(t) sendiri.
- Footage nyata dominan → FFmpeg murni (skill video-edit).
## Kontrak render deterministik
1. Fungsi frame murni dari waktu: `render(t)` — tanpa `Date.now`, tanpa random tanpa seed, tanpa CSS animation time-based.
2. Semua aset lokal; font di-embed/diunduh dulu, tunggu `document.fonts.ready`.
3. Render still QC di t=0, tengah, akhir SEBELUM render penuh.
4. Pipe frame ke FFmpeg: `ffmpeg -framerate 30 -i frame_%05d.png -c:v libx264 -pix_fmt yuv420p -crf 18 out.mp4` atau stdin rawvideo untuk hemat disk.
5. Audio dirender/dimix terpisah, mux terakhir, loudnorm -14 LUFS.
## QC wajib
ffprobe (durasi/resolusi/fps), contact sheet 8 frame, cek teks tidak overflow, safe-area 9:16, ukuran file < batas platform.
## Jangan
Jangan klaim selesai dari preview browser saja — buktikan file MP4 hasil render. Jangan pakai aset berlisensi tak jelas.
