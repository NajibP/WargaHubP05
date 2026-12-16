# WargaHub P05

Praktikum 05 Pemrograman Mobile: SharedPreferences, SQLite, Room, Repository, dan ViewModel.

- Nama: Najib Rabbani Syarif
- NIM: 240104040058
- Kelas: TI24B
- Dosen pengampu: Muhayat, M.IT

## Alat
Android Studio, Gradle JDK 21, Gradle Wrapper 8.13, AGP 8.13.1, Kotlin 2.2.21, KSP 2.3.12, Room 3.0.3 (androidx.room3), compileSdk/targetSdk 36, minSdk 26. Diuji pada emulator Medium Phone API 37.0.

## Cara membuka dan menjalankan
1. Buka folder `WargaHubP05` di Android Studio dan tunggu Gradle Sync.
2. Pilih emulator atau perangkat, lalu tekan Run.

## Ringkasan fitur
Daftar laporan lokal dengan tambah, ubah (ID tetap), dan hapus (dengan konfirmasi). Validasi: judul minimal 5 karakter, kategori valid, deskripsi minimal 20 karakter. Pilihan urutan daftar disimpan di SharedPreferences. Data awal kosong, data uji fiktif (penanda UJI-P05), dan tidak ada pengiriman ke server.

## Alur data
Activity -> ViewModel -> Repository -> DAO -> Room/SQLite. SharedPreferences dipakai terpisah untuk pilihan urutan.

## Isi folder
- `WargaHubP05/`: proyek Android (termasuk `gradlew`, `gradle/wrapper`, dan `app/schemas`).
- `screenshots/`: bukti pengujian.
- `docs/`: laporan lengkap (hasil uji T01-T21, temuan-perbaikan, keterbatasan, dan refleksi).
