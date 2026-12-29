---
name: video-use
description: Edit video percakapan (conversational editing): dari folder footage mentah + instruksi bahasa natural menjadi final.mp4 — transkrip, pilih take, potong filler, subtitle, overlay. Use when user drops raw footage and describes the edit.
---
# Video Use
> BUATAN.
## Prinsip
Audio/transkrip memimpin, visual mengikuti. Semua output di `<folder>/edit/`, sumber tidak disentuh. Usulkan strategi edit dulu, tunggu OK, baru potong.
## Workflow
1. Inventaris: probe tiap file (durasi, resolusi, ada audio?).
2. Transkrip word-level tiap take (Whisper), buat transkrip padat per frasa dengan timestamp — ini peta editnya.
3. Tandai: filler (ehm, anu), jeda >0.6 dtk, retake (frasa sama diulang — ambil yang terakhir/terbaik), bagian off-topic.
4. Susun EDL: segmen terpilih urut beat cerita, bukan urut file.
5. Render segmen seragam + fade audio 30ms tiap sambungan, concat.
6. Overlay/animasi (Remotion/HyperFrames/PIL) sebagai slot terpisah, composite.
7. Subtitle dibakar TERAKHIR. Loudnorm -14 LUFS. Simpan keputusan di `edit/project.md` untuk sesi berikutnya.
## QC
Cek frame tepat sebelum/sesudah tiap potongan (lompatan visual?), dengarkan sambungan (klik/kata terpotong?), durasi final vs target.
## Jangan
Jangan hapus footage, jangan render final sebelum strategi disetujui, jangan percaya transkrip untuk nama — verifikasi.
