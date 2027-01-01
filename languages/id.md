# Telegram Bot pelaporan · Panduan penggunaan

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · **Bahasa Indonesia** · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Mengurus batas laporan, staf dan pesanan oleh kelompok. Pra-lihat dan terbitkan laporan, mendapatkan konfirmasi pelanggan dan melacak penyelesaian atau pembatalan oleh kedua belah pihak. Batas hanyalah catatan akuntansi. Tidak ada dana yang dipegang atau dipindahkan.

[Halaman produk](https://krgbot.com/intl/id/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_id) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Semua bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/id.md)

## Fitur

- Tetapkan nomor kelompok, mata uang, metode penyelesaian, batas dan status aktivasi. Periksa jumlah yang digunakan dan tersedia.
- Kelola anggota grup, administrator Telegram, dan izin pelaporan untuk tiap grup.
- Masukkan UID pelanggan, jumlah, batas waktu berlaku, perwakilan kelompok, proyek dan aturan tambahan. Pralihat sebelum menerbitkan.
- Ikuti konfirmasi pelanggan, penyelesaian atau pembatalan oleh kedua belah pihak, penolakan untuk membatalkan dan tinjauan bersama sesuai dengan status pesanan.
- Lihat rincian, filter berdasarkan status, cek statistik dan ekspor rekaman. Arsip melestarikan sejarah. Periksa pratinjau sebelum menghapus.
- Jangan pernah menurunkan batas di bawah jumlah yang digunakan. Periksa laporan terbuka dan selaraskan penggunaan sebelum reset.

## Panduan penggunaan

### 1. Operasi harian

Buat instans pelaporan melalui bot induk dan masuk dengan kunci instans itu. Operasi, Token dan kunci dikelola di pusat pribadi bot induk; sesi masuk terpisah. Tambahkan bot sebagai admin grup, kirim “公群报备”, pilih grup, periksa izin dan simpan; masukkan ID bila grup belum ditemukan. Periksa nomor, mata uang, penyelesaian, status aktif dan kapasitas. Beri staf serta admin Telegram izin per grup. Akun baca saja tidak dapat menerbitkan atau mengatur; semua bekerja dalam lingkup izin.

### 2. Pesan dan pengaturan

UID pelanggan wajib, nama pengguna opsional. Isi jumlah, kedaluwarsa atau durasi, pihak grup, proyek dan aturan tambahan seperti penyerahan serta penerimaan desain. Pratinjau grup, pelanggan, mata uang, jumlah dan masa berlaku sebelum menerbitkan. Publikasi bukan konfirmasi pelanggan. Pantau konfirmasi pelanggan dan penyelesaian atau pembatalan kedua pihak di rincian. Penyelesaian, pembatalan, penolakan dan ulasan timbal balik tergantung status serta identitas; satu pihak tidak mengakhiri proses.

### 3. Pemeriksaan dan izin

Kapasitas mencatat pemakaian, tanpa penitipan dana, jaminan atau transfer. Tidak boleh di bawah pemakaian; riwayat tetap. Saring grup dan status, lihat rincian, statistik dan ekspor. Arsip menyimpan pesanan dan statistik jumlah. Reset aman: daftar dan tangani tiap laporan belum selesai, periksa pemakaian nol serta perhitungan konsisten, lalu pratinjau dan konfirmasi. Tidak membatalkan massal atau menghapus pemakaian berjalan. Penghapusan mengeluarkan laporan dari kueri biasa, statistik dan ekspor; laporan belum selesai dibatalkan dan kapasitas dilepas. Audit dan cadangan tetap, aksi pesan lama tidak berlaku. Periksa pratinjau; menghapus konfigurasi grup kosong berbeda dari arsip pesanan.

## Pertanyaan umum

### Bisakah aku masuk dengan kunci untuk bot yang semuanya dalam satu?

Gunakan kunci manajemen bot pelaporan sendiri pada halaman login pelaporan yang didedikasikan.

### Bagaimana cara menghubungkan sebuah kelompok?

Tambahkan bot ini sebagai administrator kelompok dan buka laporan kelompok publik di dalam kelompok. Pilih kelompok di pengaturan, periksa izin dan simpan. Masukkan grup ID jika grup hilang.

### Bisakah nama pengguna pelanggan menggantikan UID?

Tidak. UID pelanggan diperlukan dan nama pengguna adalah opsi. Periksa identitas, jumlah, mata uang dan tanggal kadaluarsa sebelum menerbitkan.

### Bagaimana caraku menyelesaikan atau membatalkan laporan?

Permintaan penyelesaian atau pembatalan dalam rincian pesanan. Periksa konfirmasi dari kedua belah pihak sesuai dengan status pesanan dan izin. Memulai proses tidak mengkonfirmasi kesepakatan.
