# Tugas Rutin 1: Setup Environment & Aplikasi Hello World Flutter

Mata Kuliah Pemrograman Mobile, Program Studi Ilmu Komputer, Universitas Negeri Medan.

(a) Identitas

## Identitas

- Nama : Muhammad Rois Lukman Damanik
- NIM : 4243550002
- Kelas : PSIK 24 C
- GitHub : roislukman08-ship-it

## Versi Flutter

Keluaran `flutter --version`: Flutter 3.50.1 (channel stable), Dart 3.14.0, DevTools 2.61.0.

![Hasil flutter --version](screenshot/flutter-version.png)

## Hasil flutter doctor

Flutter, Android toolchain, Chrome, dan Connected device bertanda [√]. Visual Studio bertanda [X] karena hanya diperlukan untuk aplikasi desktop Windows, sehingga tidak memengaruhi praktikum.

![Hasil flutter doctor](screenshot/flutter-doctor.png)

## Aplikasi Berjalan

Aplikasi Hello World ditampilkan dengan nama, NIM, kelas, logo Flutter, dan tombol "Sapa" sebagai widget tambahan (ElevatedButton dengan Icon). Aplikasi dijalankan di Chrome dengan `flutter run -d chrome`.

![Aplikasi di Chrome](screenshot/aplikasi-chrome.png)

## Hasil flutter test

![Hasil flutter test](screenshot/flutter-test.png)

## Kendala dan Solusi

1. **Ruang drive C: hampir penuh.** Drive C: hanya tersisa sekitar 8,6 GB, padahal kebutuhan Flutter dan Android SDK cukup besar. Solusinya, semua dipasang di drive D: (Flutter SDK di `D:\dev\flutter`, Android SDK di `D:\Android\Sdk`, JDK di `D:\Java`), dan cache dipindahkan dengan variabel lingkungan `PUB_CACHE` dan `GRADLE_USER_HOME`.
2. **Perintah `flutter` tidak dikenali di terminal.** Penyebabnya folder `D:\dev\flutter\bin` belum ada di variabel Path. Solusinya, menambahkan folder itu ke Path pengguna, lalu menutup dan membuka kembali VS Code.
3. **Android toolchain tidak terdeteksi tanpa Android Studio.** Karena Android Studio terlalu besar, Android SDK dipasang lewat command-line tools dan `sdkmanager`, dengan JDK 17 terpisah. Flutter diarahkan dengan `flutter config --jdk-dir` dan `flutter config --android-sdk`, lalu lisensi disetujui dengan `flutter doctor --android-licenses`.
4. **Terminal tidak bisa diketik atau ditempel saat aplikasi berjalan.** Selama `flutter run` aktif, tombol keyboard dibaca sebagai perintah Flutter. Solusinya, menghentikan aplikasi dengan menekan `q` atau membuka terminal baru.

## Penggunaan AI

Saya menggunakan Claude (Anthropic) untuk membantu memahami langkah instalasi, mengatasi kendala di atas, dan menyusun draf kode serta README. Setiap perintah saya jalankan dan periksa sendiri. Dari proses ini saya mempelajari fungsi variabel Path, perbedaan Flutter SDK dengan Android SDK, serta cara membaca hasil `flutter doctor`.

## Esai: Native, Hybrid, dan Cross-platform

Pengembangan aplikasi mobile dapat dilakukan dengan tiga pendekatan. Pendekatan native menulis aplikasi khusus untuk satu platform memakai bahasa resmi, seperti Kotlin untuk Android dan Swift untuk iOS. Hasilnya paling cepat dan akses ke fitur perangkat penuh, tetapi biaya dan waktunya paling besar karena ada dua basis kode. Contoh yang tepat adalah aplikasi mobile banking sebuah bank daerah yang memerlukan biometrik dan keamanan tinggi.

Pendekatan hybrid membangun aplikasi dengan teknologi web (HTML, CSS, JavaScript) yang dibungkus dalam WebView. Biayanya paling kecil dan mudah bagi pengembang web, tetapi performanya paling rendah dan tampilannya sering terasa seperti situs web. Contohnya aplikasi informasi kegiatan kampus yang isinya sebagian besar teks dan perlu dibuat cepat sebagai prototipe.

Pendekatan cross-platform, seperti Flutter, memakai satu basis kode untuk Android dan iOS dengan performa mendekati native. Flutter menggambar sendiri seluruh tampilannya, sehingga konsisten di semua perangkat. Pendekatan ini cocok untuk aplikasi UMKM di Medan yang perlu tersedia di Android dan iOS dengan anggaran terbatas, misalnya aplikasi pemesanan makanan.

Tidak ada pendekatan yang selalu terbaik. Pilihannya bergantung pada kebutuhan, anggaran, dan kemampuan tim.
