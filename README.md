# GajiKirim (Android APK via GitHub Actions)

Aplikasi Android untuk mengimpor rekap gaji karyawan dari file Excel (`.xlsx`, `.xls`, `.csv`) dan menyebarkan slip gaji satu per satu melalui WhatsApp.

## Identitas Aplikasi
- **Nama Aplikasi:** `GajiKirim`
- **Package ID:** `com.gajikirim.app`
- **Ikon Aplikasi:** `resources/icon.png` (1024x1024 px, tema Navy Blue & Emerald Green)

## Cara Build APK di GitHub
1. Buat repositori baru di GitHub (misalnya `gajikirim-android`).
2. Ekstrak seluruh isi file ZIP ini dan upload ke repositori tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah).
3. Buka tab **Actions** di repositori GitHub Anda.
4. Workflow **Build Android APK - GajiKirim** akan berjalan otomatis (atau klik **Run workflow**).
5. Setelah selesai (centang hijau), buka hasil run tersebut dan unduh file pada bagian **Artifacts** -> **GajiKirim-Android-APK** (`app-debug.apk`).
6. Instal `app-debug.apk` di HP Android Anda.
