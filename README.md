# Ruang Ukhuwah

Ruang Ukhuwah adalah aplikasi mobile untuk membangun komunitas Islami dan berbagi kegiatan positif. Pengguna dapat membuat komunitas sendiri, membagikan kegiatan atau postingan, serta menemukan dan mengikuti komunitas yang sesuai dengan minatnya.

> **Status proyek:** tahap pengembangan awal. Beberapa fitur dan alur masih berupa prototipe.

## Tujuan

Ruang Ukhuwah bertujuan untuk:

- Memudahkan pengguna menemukan komunitas Islami.
- Memberi ruang bagi siapa pun untuk membuat dan mengelola komunitas.
- Mendukung berbagi kegiatan, informasi, dan postingan positif.
- Mendorong kolaborasi dan hubungan baik antaranggota komunitas.

## Fitur utama

- **Jelajahi komunitas** — menemukan komunitas berdasarkan topik atau minat.
- **Buat komunitas** — membuat komunitas dan mengatur informasi dasarnya.
- **Ikuti komunitas** — bergabung dan melihat kabar terbaru dari komunitas.
- **Bagikan postingan** — membagikan informasi, pengalaman, atau konten bermanfaat.
- **Bagikan kegiatan** — mengumumkan kegiatan komunitas dan mengajak pengguna lain berpartisipasi.
- **Profil pengguna** — menampilkan informasi dasar dan aktivitas komunitas.

## Prinsip komunitas

Setiap pengguna dapat membuat komunitas dan berbagi konten. Agar ruang tetap aman dan bermanfaat, aplikasi perlu menyediakan aturan komunitas, fitur pelaporan konten atau pengguna, serta mekanisme tindak lanjut atas laporan.

## Teknologi

- Flutter dan Dart
- Material Design 3
- Dukungan target Android, iOS, web, Windows, macOS, dan Linux mengikuti konfigurasi proyek

## Struktur proyek

```text
lib/
├── data/       # Data contoh
├── models/     # Model data aplikasi
├── pages/      # Layar dan navigasi fitur
├── services/   # Logika layanan aplikasi
└── main.dart   # Entry point dan navigasi utama

assets/         # Logo dan aset aplikasi
docs/           # Dokumen rancangan
test/           # Pengujian aplikasi
