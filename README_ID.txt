BioBIM+ Smart Green Home — Prototype v0.1

ISI
- Dashboard energi, solar, air, kualitas udara, dan green performance.
- Simulasi kontrol lampu, AC, tirai, irigasi, pompa, dan ventilasi.
- Data dummy / simulasi. Belum terhubung ke sensor, inverter, meter, atau perangkat rumah.

MENJALANKAN DI ANDROID STUDIO
1. Ekstrak folder ZIP.
2. Buka folder biobim_smart_green_home di Android Studio (Open project).
3. Tunggu Gradle sync. Gunakan Android SDK Platform 35 dan JDK 17 atau yang kompatibel dengan Android Gradle Plugin 8.7.3.
4. Hubungkan perangkat Android dengan USB debugging atau pilih emulator.
5. Klik Run.
6. Untuk membuat APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
7. APK debug biasanya berada di app/build/outputs/apk/debug/app-debug.apk.

CATATAN
- Project ini adalah Android WebView wrapper yang memuat antarmuka lokal dari assets.
- Tidak memerlukan login atau koneksi internet untuk simulasi dashboard.
- Untuk implementasi nyata, diperlukan desain keselamatan listrik, pemilihan sensor/aktuator, gateway, protokol komunikasi, autentikasi, dan pengujian lapangan.

BUILD APK OTOMATIS VIA GITHUB ACTIONS (TANPA ANDROID STUDIO)
1. Buat repository GitHub baru dan upload seluruh isi folder project ini.
2. Buka tab Actions pada repository.
3. Jalankan workflow "Build Android APK" (Run workflow), atau push ke branch main.
4. Setelah status workflow berhasil, buka hasil run tersebut.
5. Unduh artifact bernama "BioBIM-Smart-Green-Home-debug-apk".
6. Ekstrak artifact dan instal app-debug.apk pada perangkat Android.

APK ini adalah debug APK untuk demonstrasi, bukan rilis Play Store. Saat instalasi Android mungkin meminta izin "Install unknown apps" untuk aplikasi yang digunakan membuka file APK.
