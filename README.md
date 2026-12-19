# Kamera Kaca (APK)

Aplikasi Android berbasis WebView. Antarmuka ada di `app/src/main/assets/index.html`.

## Cara build

**Android Studio:** File > Open > pilih folder ini > Build > Build APK(s).
APK ada di `app/build/outputs/apk/debug/app-debug.apk`.

**GitHub Actions (tanpa Android Studio):**
1. Buat repo baru di GitHub dan unggah semua isi folder ini (termasuk `.github`).
2. Buka tab Actions > Build APK > Run workflow.
3. Setelah hijau, unduh artifact `kamera-kaca-apk`, ekstrak, lalu pasang `app-debug.apk`.

Saat memasang, izinkan "Instal dari sumber tidak dikenal".
