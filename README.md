# Kata Kata – paket pembuat APK

Isi paket ini:
- `www/index.html` : aplikasinya (semua kosa kata ada di dalam file ini)
- `.github/workflows/build-apk.yml` : skrip otomatis yang membuat file .apk di GitHub
- `package.json`, `capacitor.config.json` : konfigurasi pembungkus Android

## Cara membuat .apk

1. Buat akun gratis di https://github.com lalu klik **New repository**. Beri nama `kata-kata`, pilih Private atau Public, lalu **Create repository**.
2. Ekstrak file zip ini. Di halaman repositori, klik **uploading an existing file**, lalu seret SEMUA isi folder (termasuk folder `.github`) dan klik **Commit changes**.
   - Kalau folder `.github` tidak ikut terunggah (folder berawalan titik kadang tersembunyi), pilih **Add file > Create new file**, ketik nama `.github/workflows/build-apk.yml`, lalu tempel isi file `build-apk.yml` dari zip ini dan commit.
3. Buka tab **Actions**. Kalau diminta, klik tombol hijau untuk mengaktifkan workflow. Pilih **Build APK** di kiri, klik **Run workflow**, lalu tunggu sekitar 5–10 menit sampai ada tanda centang hijau.
4. Klik proses yang sudah selesai, turun ke bagian **Artifacts**, lalu unduh **kata-kata-apk**. Ekstrak zip-nya untuk mendapatkan `app-debug.apk`.
5. Kirim `app-debug.apk` ke HP (kabel, Drive, atau WhatsApp), lalu buka. Izinkan **pasang dari sumber tidak dikenal** jika Android memintanya.

## Kalau build gagal (tanda silang merah)

Klik proses yang gagal, buka langkah yang bertanda merah, salin sekitar 30 baris terakhir lognya, dan kirim ke Claude untuk diperbaiki.

## Menambah kosa kata

- Paling mudah: pakai menu **Impor kosa kata** di dalam aplikasi (format `inggris;indonesia;jenis`).
- Atau edit daftar `RAW` di `www/index.html`, commit, lalu jalankan **Build APK** lagi.
