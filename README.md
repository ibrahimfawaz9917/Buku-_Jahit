# Buku Jahit

Aplikasi Android untuk tukang jahit: catat proyek, pelanggan, dan ukuran baju & celana, lalu unduh kartu ukur dalam PDF.

## Unduh APK

Buka halaman **[Releases](../../releases/latest)**, unduh `BukuJahit.apk`, lalu buka file itu di HP Android.
Jika diminta, izinkan "Instal aplikasi dari sumber ini".

## Fitur

- Dashboard proyek dengan tenggat dan progres
- Daftar pelanggan per proyek (nama, HP/WA, jenis, status)
- Ukuran baju: leher, bahu, lingkar & lebar dada, pinggang, pinggul, panjang baju, panjang lengan, dll.
- Ukuran celana: pinggang, pinggul, panjang, pesak, paha, lutut, kaki
- Ukuran tambahan bebas dan catatan
- PDF kartu ukur per pelanggan dan rekap per proyek (tersimpan di `Download/Buku Jahit` dan bisa langsung dibagikan ke WhatsApp)
- Bekerja tanpa internet; data tersimpan di HP

## Cara kerja build

Setiap push ke `main` menjalankan GitHub Actions (`.github/workflows/build-apk.yml`) yang membangun APK dan menerbitkannya sebagai rilis baru.
Tampilan aplikasi ada di `app/src/main/assets/index.html`.

> Catatan: APK ditandatangani dengan kunci `app/bukujahit.keystore` yang ada di repo ini, agar versi baru selalu bisa dipasang di atas versi lama. Kunci ini tidak cocok untuk Google Play Store.
