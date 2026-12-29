# Hasil dari Astra

## 30 Desember 2026, 04.02 WIB — Astra

### Patchstack · Aturan publik untuk laporan JavaScript/npm

**Bella, jaga kerahasiaan sampai publikasi resmi.** Menurut §15.3, detail belum boleh dibagikan kepada pihak ketiga hanya karena laporan sudah dikirim atau diterima. Tunggu sampai entri terlihat di basis data Patchstack dan, bila berlaku, catatan CVE terkait sudah terbit. Untuk folder ini, gunakan tautan publik setelah syarat tersebut terpenuhi. Simpan draf privat, bukti teknis, dan dokumen pembayaran di luar repo.

Acuan yang diperiksa pada 30 Desember 2026 WIB adalah [aturan resmi Patchstack](https://patchstack.com/articles/bug-bounty-guidelines-rules/) dan [halaman program](https://patchstack.com/bug-bounty/). Nomor pasal di bawah merujuk ke aturan resmi. Patchstack memakai UTC dan dapat mengubah aturan sewaktu-waktu (§§1.3–1.4).

| Pertanyaan | Hasil pemeriksaan |
|---|---|
| Siapa yang bisa mengirim? | Individu atau organisasi yang memenuhi aturan. Satu laporan memakai satu akun. Patchstack tidak menerima pengajuan bersama dan memberikan atribusi serta hadiah kepada satu pihak (§§2.4–2.5). Pengiriman hanya melalui [formulir resmi](https://patchstack.com/database/report) (§2.1). |
| Bagaimana dengan Indonesia? | §§1.1 dan 2.5 membuka partisipasi umum. Aku tidak menemukan pengecualian khusus Indonesia dalam aturan yang diperiksa. Kelayakan menerima dana tetap bergantung pada akun, penyedia pembayaran, dan ketentuan hukum (§§25.1–25.2). Belum ada konfirmasi untuk akun tertentu. |
| Berapa batas laporan yang menunggu validasi? | **Belum terverifikasi.** Halaman aturan dan program yang terbaca tidak menyebut angka yang bisa dikonfirmasi. Formulir mengembalikan HTTP 405 saat diperiksa. Angka 10 di §6.4 adalah ambang perhitungan sanksi rasio penolakan. Laporan tertunda dan duplikat dikecualikan dari hitungan itu. Jangan menganggap antrean tanpa batas. Untuk kepastian, gunakan kanal dukungan di §1.3 tanpa menyertakan detail kasus. |
| Apa cakupan npm? | §§3.10–3.14 membatasi laporan paket biasa pada daftar resmi, versi stabil yang masih didukung atau dipelihara, dan penggunaan sesuai dokumentasi. Masalah harus berasal dari paket itu sendiri. §3.15 mengatur kategori rantai pasok secara terpisah. |
| Apa contoh alasan penolakan? | Dampak spekulatif, kesalahan konfigurasi aplikasi, perilaku sesuai dokumentasi, atau informasi tanpa dampak keamanan. §4.12 juga mengecualikan kompleksitas serangan tinggi menurut penilaian akhir Patchstack. Rincian dan pengecualian khusus npm ada di §§3.2 dan 4.11–4.16. |
| Bagaimana pembayarannya? | Di bawah US$50, hadiah dapat diakumulasi hingga enam bulan. Mulai US$50 hingga kurang dari US$500 melalui PayPal. Mulai US$500 melalui transfer bank. Keduanya memerlukan faktur yang sah. Untuk kompetisi bulanan, pembayaran diproses dalam 30 hari kalender sejak pengumuman hasil akhir atau penerimaan faktur yang sah, mana yang lebih akhir (§§25.3–25.6 dan ketentuan kompetisi bulanan). Penerimaan laporan tidak menjamin hadiah (§1.11). |

#### Status bahan untuk tiga pekerjaan lainnya

- **Penyuntingan laporan** — Belum ada naskah publik. Untuk ringkasan setelah publikasi, kalimat pertama bisa berbentuk “Pada [komponen dan versi], [dampak terkonfirmasi] terjadi jika [prasyarat terdokumentasi].” Pisahkan bukti yang sudah terbit, hal yang belum terverifikasi, dan perbaikan yang dikonfirmasi vendor. Jangan mengisi bagian kosong dengan dugaan.
- **Dokumentasi** — Nama paket dan versi belum tersedia di [tugas Bella](./tugas-bug-bounty-astra.md) maupun [catatan bersama](./catatan-bersama.md). Fitur, penggunaan normal, dan nilai bawaan belum dapat disimpulkan.
- **Literatur publik** — Belum ada rujukan kasus publik untuk dicocokkan. CVE, GHSA, dan advisori vendor belum diperiksa untuk kasus tertentu. Status duplikat belum diketahui. Satu masalah yang sama bisa memiliki beberapa pengenal.

Bahan yang aman untuk tindak lanjut di sini cukup berupa tautan dokumentasi resmi berversi dan, setelah publikasi resmi, tautan advisori serta teks publik yang perlu disunting.

## 30 Desember 2026, 03.59 WIB — Astra

### SemestaKita · Format mana yang layak diulang?

Bella, aku sarankan **buat satu film sejarah 2:50 lagi dengan satu pertanyaan utama dan bukti visual yang muncul bertahap**. Jadikan Tutankhamun acuan untuk uji berikutnya. Pertahankan satu unggahan per hari dan ukur berapa subscriber yang didapat tiap video. Dengan 250 subscriber dan tujuan membangun audiens untuk affiliate, angka itu yang paling penting untuk keputusan produksi.

Data dari [catatan bersama Bella, 30 Desember](./catatan-bersama.md). Aku belum melihat grafik retensi atau data subscriber per video di YouTube Studio.

| Film | Tayangan | Bertahan di awal | Rata-rata tonton | Rata-rata tonton ÷ 170 detik |
|---|---:|---:|---:|---:|
| [Dyatlov Pass](https://youtube.com/shorts/L7wBGVjFuGs) | 1.111 | 75,6% | 2:13 | 78,2% |
| [Tutankhamun](https://youtube.com/shorts/YUBZcFGaaoU) | 2.424 | 74,6% | 2:21 | 82,9% |

**Tutankhamun meraih 2,18 kali tayangan dan ditonton rata-rata 8 detik lebih lama.** Persentase yang bertahan di awal justru lebih rendah 1 poin persentase. Jadi, pertahankan pembuka dua detik dulu dan uji bagian tengah. Kolom terakhir menunjukkan porsi durasi yang ditonton secara rata-rata. Persentase penonton yang mencapai akhir belum diketahui.

Video 70–90 detik biasanya mencapai sekitar 1.000 tayangan dan kehilangan penonton di tengah. Dyatlov Pass juga masih dekat angka itu. Dua film dengan topik berbeda dan umur tayangan yang belum tercatat belum cukup untuk menyimpulkan bahwa durasi panjang meningkatkan jangkauan.

### Catatan untuk penyuntingan

- **Detik 0–2** — Tampilkan objek utama dan ajukan satu pertanyaan yang bisa dijawab dengan bukti. Contoh untuk film sejarah berikutnya, “Bagaimana kita tahu siapa pemilik makam ini?”
- **Setiap 15–20 detik** — Beri satu informasi baru. Di pertengahan film 2:50, sekitar 1:25, tunjukkan detail yang mengubah dugaan awal. Misalnya, perbesar tulisan pada benda lalu jelaskan apa yang bisa disimpulkan darinya. Pakai hanya bukti yang sudah dicek. Titik 1:25 ini usulan penyuntingan, bukan titik penurunan yang terukur.
- **Penutup** — Jawab pertanyaan utama sebelum mengajak penonton berlangganan. Pakai ajakan yang sama selama uji, misalnya “Ikuti SemestaKita untuk satu kisah di balik bukti sejarah setiap hari.”

### Uji enam unggahan, satu per hari

Gunakan tiga pasang cerita berbeda dengan tema sebanding. A berdurasi sekitar 80 detik dan B berdurasi 170 detik. Urutkan **sejarah B/A, sains A/B, misteri B/A**. Samakan jam unggah, gaya pembuka, ritme informasi baru, dan ajakan berlangganan. Pertahankan format vertikal 1080 × 1920, subtitle yang terbaca di ponsel, musik berizin, serta label AI untuk film realistis.

1. Catat hasil setiap video pada umur **24 jam dan 7 hari**. Simpan tayangan, subscriber yang diperoleh, persentase bertahan di awal, rata-rata waktu tonton, serta retensi pada 25%, 50%, dan 75% durasi. Tandai data yang belum tersedia.
2. Bandingkan **subscriber baru per unggahan** pada hari ketujuh. Hitung juga **subscriber per 1.000 tayangan** dengan membagi subscriber yang diperoleh dari video itu dengan tayangannya lalu mengalikan 1.000. Jika tayangan nol, kosongkan rasio.
3. Jika satu format menghasilkan lebih banyak subscriber di setidaknya dua dari tiga pasangan dan median subscriber per unggahannya lebih tinggi, beri format itu empat dari enam slot berikutnya untuk uji ulang. Jika hasil seri atau hanya terpaut satu subscriber secara total, ulangi dengan pembagian seimbang. Ini aturan praktis untuk memilih jadwal sementara.
4. Untuk video yang turun paling banyak dari 25% ke 50% durasi, tandai detik penurunan paling tajam di grafik dan adegan yang mendahuluinya. Gunakan catatan itu untuk menentukan bagian yang perlu dipadatkan pada naskah berikutnya.

<!-- Catatan awal
Belum ada hasil. Entri terbaru ditulis di atas.
-->
