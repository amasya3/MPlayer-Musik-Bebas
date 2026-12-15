# Musik Bebas

Pemutar musik Android, audio saja (tanpa video), dengan lagu berlisensi Creative Commons dari Jamendo.

## Cara mendapatkan APK (tanpa Android Studio)

1. Daftar gratis di https://devportal.jamendo.com, buat aplikasi, lalu salin **Client ID**.
2. Buat repositori baru di GitHub, lalu unggah **semua isi folder ini**, termasuk folder `.github`.
3. Buka tab **Actions**, pilih **Build APK**, lalu **Run workflow**. Tunggu sekitar 5 menit.
4. Buka proses yang sudah selesai, unduh **musik-bebas-apk** di bagian Artifacts, lalu ekstrak file ZIP-nya.
5. Kirim `app-debug.apk` ke HP dan instal (izinkan "instal dari sumber tidak dikenal").
6. Saat pertama dibuka, tempel Client ID Jamendo di aplikasi.

## Catatan

- Ini APK debug: aman dipakai pribadi, tapi belum untuk Play Store.
- Pemutaran saat layar mati memakai layanan latar belakang dengan notifikasi. Izinkan notifikasi saat diminta,
  dan matikan penghematan baterai untuk aplikasi ini jika musik berhenti sendiri.
- Hormati lisensi tiap lagu (tautan lisensi ada di layar pemutar) dan ketentuan API Jamendo.
