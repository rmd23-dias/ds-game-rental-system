# DS GAME TOURNAMENT (Offline)

Aplikasi turnamen untuk **satu HP Android**. Setelah APK terpasang, fitur inti berjalan tanpa internet dan menyimpan data secara lokal.

## Mode operasi
- Admin dan Panitia bergantian menggunakan satu HP.
- Setiap aplikasi dibuka, peran awal menjadi **Panitia**. Pilih **Ganti Peran** dan masukkan PIN Admin untuk membuka menu Admin.
- PIN awal Admin: `1234`; PIN awal Panitia: `2222`. Segera ubah kedua PIN melalui menu Pengaturan PIN.
- Admin mengatur turnamen, membuat bagan, menghapus peserta, dan mengubah PIN.
- Panitia dapat menambah peserta sebelum bagan dibuat dan menginput skor.
- Layar TV melalui screen mirroring atau HDMI dari HP.
- Backup JSON dan ekspor hasil CSV.

## Fitur MVP
- Pengaturan nama turnamen, game, tanggal, hadiah, Best of 3 / Best of 5.
- Daftar peserta dan validasi nama ganda.
- Bagan Single Elimination otomatis dengan BYE.
- Input skor set dan kelanjutan pemenang.
- Tampilan TV untuk bagan dan skor.
- Backup / restore data JSON; PIN tidak disertakan dalam file backup.
- Penyimpanan lokal browser/WebView; tidak memakai layanan cloud.

## Struktur
- `web/index.html` — aplikasi turnamen versi web.
- `web/manifest.webmanifest`, `web/sw.js`, dan `web/icons/` — dukungan instalasi PWA dan cache offline setelah kunjungan pertama.
- `android/` — proyek Android Studio berbasis WebView.
- `.github/workflows/ds-game-tournament-apk.yml` — workflow untuk membangun debug APK di GitHub Actions.

## Build APK
1. Buka tab **Actions** di GitHub.
2. Pilih workflow **Build DS GAME TOURNAMENT APK**.
3. Jalankan **Run workflow** atau tunggu workflow berjalan setelah perubahan pada folder proyek.
4. Setelah selesai, buka hasil run dan unduh artifact `DS-GAME-TOURNAMENT-debug-apk`.

Build workflow belum dianggap sukses sebelum run GitHub Actions selesai. APK debug perlu diuji pada HP Android sebelum digunakan untuk turnamen sungguhan.

## Data & privasi
Data tersimpan pada HP yang menjalankan aplikasi. Jika data aplikasi/browser dihapus, data turnamen dapat hilang. Buat backup JSON secara berkala dan simpan di tempat aman. PIN lokal adalah pembatas penggunaan sederhana, bukan enkripsi atau keamanan tingkat tinggi.
