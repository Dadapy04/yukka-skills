---
name: video-prompt-director
description: Menyutradarai prompt video AI: shot list, prompt per shot (subjek, aksi, kamera, cahaya, gaya), konsistensi karakter, negative prompt, iterasi. Use before generating AI video clips.
---
# Video Prompt Director
> BUATAN.
## Formula prompt per shot
`[subjek + ciri tetap] + [aksi satu kata kerja utama] + [lingkungan] + [gerakan kamera] + [cahaya/mood] + [gaya visual] + [rasio/durasi]`
Satu shot = satu aksi = satu gerakan kamera. Dua aksi dalam satu prompt = hasil kacau.
## Shot list dulu
Tabel: # | durasi | ukuran shot (wide/medium/close) | aksi | kamera | audio/dialog | transisi. Total durasi = target; hook visual di 2 detik pertama untuk Shorts/Reels.
## Konsistensi
- Kunci deskripsi karakter verbatim di semua prompt (rambut, pakaian, warna) + reference image/elements bila model mendukung.
- Palet & gaya ditulis sama persis tiap shot; jangan sinonim berganti-ganti.
- Seed sama bila tersedia; catat seed+prompt tiap generasi yang berhasil.
## Kamera (kosakata aman)
static tripod, slow push-in, dolly out, pan left/right, tilt up, tracking shot, orbit, handheld, aerial drone descend, whip pan (transisi).
## Negative prompt
`blurry, deformed hands, extra fingers, morphing face, flicker, watermark, text, logo, low-res, jitter`
## Iterasi
Ubah SATU variabel per regenerasi. Nilai hasil: identitas stabil? aksi terbaca? kamera sesuai? Kalau 2x gagal di aksi sama, sederhanakan aksi, jangan tambah kata sifat.
