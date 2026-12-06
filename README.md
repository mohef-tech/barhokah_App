# Barhokah.app — Jadwal Sholat Masjid untuk Android TV

Aplikasi Android TV untuk menampilkan jadwal sholat masjid secara **offline penuh**, dikonfigurasi lewat HP dalam satu jaringan WiFi lokal — tanpa server, tanpa internet, dan tanpa aplikasi tambahan di HP pengurus.

## Untuk Siapa

Pengurus masjid dan teknisi pemasang (installer) yang butuh tampilan jadwal sholat yang selalu menyala, akurat, dan mudah diubah tanpa harus menyentuh TV-nya.

## Yang Tampil di TV

- Jam digital real-time, tanggal Masehi + Hijriah
- Jadwal waktu sholat hari ini (termasuk Imsak), dengan highlight waktu yang sedang aktif/berikutnya
- Countdown menuju waktu sholat berikutnya dan countdown iqomah (muncul otomatis setelah adzan)
- Running text pengumuman/hadist yang bergantian otomatis
- Nama dan alamat masjid
- Layout responsif untuk TV 23" sampai 100"+, dengan tampilan premium (background foto, kartu glassmorphism)

## Cara Mengaturnya (Lewat HP, Tanpa Install Aplikasi)

1. Tekan tombol Menu/Settings di remote → QR code muncul di layar TV.
2. Scan QR code dengan kamera HP → browser membuka form konfigurasi.
3. Isi nama masjid, koordinat (otomatis lewat GPS atau input manual), metode hisab (default MUI/Kemenag), durasi iqomah per waktu, dan running text → Submit.
4. Tampilan TV langsung berubah — tanpa restart aplikasi.

TV dan HP harus terhubung ke WiFi yang sama. Konfigurasi tersimpan lokal di TV; tidak ada server eksternal. Jika IP TV berubah, QR code dibuat ulang otomatis.

## Batasan yang Perlu Diketahui

- Satu TV = satu masjid.
- Tidak ada login: siapa saja yang terhubung ke WiFi yang sama dapat membuka form konfigurasi.
- Aplikasi autostart saat TV dinyalakan.

## Stack

Flutter (APK Android TV), adhan-dart (perhitungan waktu sholat offline), shelf (HTTP server lokal), qr_flutter, geolocator, hijri. Semua dependency berjalan offline penuh setelah APK terinstall.

## Status Pengembangan

Layout dan tampilan selesai dan sudah diuji langsung: scan QR dari HP, submit form, dan tampilan berubah real-time; mode iqomah live sudah diuji. Selanjutnya: pengujian state azan/jamaah, konfigurasi AndroidManifest untuk Android TV, build APK, dan uji autostart. Detail lengkap: `progress.md`. Spesifikasi acuan: `barhokah_spec.md`.

## Menjalankan (Development)

```bash
flutter pub get
flutter run
```

## Butuh Display Jadwal Sholat untuk Masjid Anda?

Mohef Tech membangun dan memasangkan display jadwal sholat Android TV untuk masjid. Konsultasikan kebutuhan masjid Anda lewat WhatsApp: [Hubungi Mohef Tech](https://wa.me/6282336744354).
