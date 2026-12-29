---
name: ai-video-generation
description: Generasi video AI end-to-end: pilih model (Kling/Veo/Runway/Pika/Luma), text-to-video vs image-to-video, biaya, antrean, QC dan finishing FFmpeg. Use for any AI-generated video task.
---
# AI Video Generation
> BUATAN.
## Pilih jalur
- Punya gambar produk/karakter persis → image-to-video (identitas terkunci).
- Scene bebas/establishing → text-to-video.
- Dialog + audio sinkron → model dengan native audio; selain itu VO terpisah lebih terkendali.
- Cek harga per detik & resolusi SEBELUM generate; draft tier dulu, upscale/4K hanya untuk pemenang.
## Workflow
1. Brief: tujuan, rasio (9:16/16:9), durasi total, gaya, ada dialog?
2. Shot list 3-8 dtk/shot (lihat skill video-prompt-director).
3. Generate draft semua shot, nilai: identitas, aksi, artefak tangan/wajah, flicker.
4. Regenerasi yang gagal (satu variabel berubah), simpan prompt+seed pemenang.
5. Finishing: trim kepala/ekor goyang, samakan fps/resolusi, concat, VO/musik, caption, loudnorm -14 LUFS, ekspor H.264 yuv420p faststart.
```bash
ffmpeg -i clip.mp4 -vf "scale=1080:1920,fps=30" -c:v libx264 -crf 18 -c:a aac norm.mp4
```
## Aturan biaya & etika
Konfirmasi total biaya sebelum batch besar. Jangan generate wajah orang nyata tanpa izin. Tandai konten AI sesuai aturan platform. Hasil AI = bahan mentah, bukan final — selalu QC frame.
