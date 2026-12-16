# KontenKu Releases

Repositori ini digunakan khusus untuk distribusi file instalasi (`.apk`) dan pembaruan versi aplikasi Android **KontenKu**.

## Tentang KontenKu

KontenKu adalah aplikasi manajemen dan indeks video pribadi untuk Android yang terhubung langsung ke Google Drive. Aplikasi ini dirancang agar ringan, hemat penyimpanan HP, dan mudah digunakan untuk mengelola arsip video harian.

### Fitur Utama

- **Multi-Akun Google Drive**: Mendukung beberapa akun Google Drive sekaligus lengkap dengan informasi sisa ruang penyimpanan tiap akun.
- **Folder Produk & Batch Upload**: Mengelompokkan beberapa video dalam satu folder produk dan mengupload banyak video sekaligus di latar belakang.
- **Pencarian & Filter Lengkap**: Pencarian instan berdasarkan nama, folder, catatan, filter tipe (Semua / Folder / Video), filter tanggal, serta filter multi-tag.
- **Tag Kustom**: Pengaturan tag dengan pilihan warna bawaan maupun warna kustom.
- **Riwayat Upload & Hapus Aman**: Daftar riwayat berdasarkan tanggal serta opsi menghapus salinan video dari memori HP setelah terverifikasi tersimpan di Google Drive.
- **Re-upload & Preview Video**: Bagikan video langsung ke aplikasi lain (TikTok, Shopee, dll.), simpan kembali ke galeri, serta preview video di dalam aplikasi yang dapat dimatikan untuk menghemat kuota.
- **Database Lokal & Backup**: Seluruh indeks tersimpan secara lokal di perangkat dengan opsi export dan import cadangan data (`.json`).
- **Tema & Bahasa**: Mendukung mode Terang/Gelap mengikuti pengaturan perangkat serta pilihan Bahasa Indonesia dan Bahasa Inggris.

## Persyaratan Minimum

- Sistem operasi Android 8.0 (API 26) atau lebih baru.
- Akun Google yang telah terdaftar untuk penggunaan aplikasi ini.

## Cara Instalasi Awal

1. Buka halaman **Releases** pada repositori ini melalui browser di HP Android.
2. Unduh file `.apk` pada rilis terbaru.
3. Ketuk file `.apk` yang sudah diunduh untuk memulai instalasi.
4. Jika diminta, izinkan opsi **Install unknown apps** untuk browser yang digunakan.
5. Jika muncul peringatan Google Play Protect, pilih **Detail lainnya** lalu **Tetap install**.

## Cara Pembaruan (Update)

Pembaruan dapat dilakukan langsung dari dalam aplikasi:
1. Buka aplikasi **KontenKu** (atau masuk ke menu **Pengaturan -> Cek Update Sekarang**).
2. Jika versi baru tersedia, ketuk **Update Sekarang**.
3. Tunggu proses unduhan selesai, lalu ketuk **Update** pada layar konfirmasi Android.

Seluruh data lokal (daftar video, folder, tag, riwayat, dan pengaturan) tetap tersimpan dan tidak terhapus saat melakukan update.

## Catatan Akses & Privasi

- Aplikasi ini bersifat pribadi dan hanya dapat digunakan oleh akun Google yang terdaftar.
- Seluruh file video diunggah langsung dari perangkat ke Google Drive pribadi pengguna menggunakan izin terbatas (`drive.file`), sehingga aplikasi hanya mengakses file dan folder yang dibuat oleh KontenKu sendiri.
- File cadangan (`.json`) hanya menyimpan metadata katalog dan tidak pernah menyimpan kata sandi atau token login akun Google.
