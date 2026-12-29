---
name: image-to-video
description: Menghidupkan gambar diam jadi video (image-to-video): persiapan gambar, prompt gerakan, start/end frame, loop, finishing. Use when animating a still image/photo/product shot.
---
# Image To Video
> BUATAN.
## Persiapan gambar
- Resolusi minimal = target output; rasio gambar = rasio video (crop dulu, jangan biarkan model menebak).
- Gambar tajam, subjek utuh tidak terpotong tepi, latar bersih untuk produk.
- Upscale gambar buram dulu; I2V memperbesar cacat, bukan memperbaikinya.
## Prompt gerakan (bukan deskripsi ulang gambar)
Tulis HANYA yang bergerak: `camera slowly pushes in, hair sways in breeze, steam rises from cup, background lights flicker softly`. Jangan deskripsikan ulang subjek — itu memicu morphing.
- Gerakan kecil = stabil. Gerakan besar (berlari, berputar) = distorsi.
- Satu gerakan kamera + 1-2 gerakan subjek maksimal.
- Negative: `morphing, warping, extra limbs, face change, flicker, zoom burst`.
## Start/end frame & loop
Model yang mendukung end-frame: gambar akhir = komposisi yang sama, pose/posisi berubah sedikit. Loop mulus: end frame = start frame + prompt gerakan sirkular (ombak, asap, lampu).
## Finishing
```bash
# ping-pong loop dari klip pendek
ffmpeg -i clip.mp4 -filter_complex "[0]reverse[r];[0][r]concat=n=2" loop.mp4
ffmpeg -i clip.mp4 -vf "scale=1080:1920,fps=30" -c:v libx264 -crf 18 -an norm.mp4
```
Trim 0.3-0.5 dtk pertama bila ada lompatan dari gambar diam. Tambah audio terpisah; jangan andalkan audio bawaan untuk produk.
