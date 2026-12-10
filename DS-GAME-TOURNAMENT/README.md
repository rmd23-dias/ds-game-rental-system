# DS GAME TOURNAMENT (Offline)

Project folder: `DS-GAME-TOURNAMENT/`

Aplikasi turnamen untuk satu HP Android, dapat digunakan tanpa internet setelah file aplikasi terpasang. Data disimpan lokal pada perangkat melalui browser/WebView storage.

## Mode operasi
- Satu HP dipakai bergantian oleh Admin dan Panitia.
- PIN lokal untuk berpindah peran (bukan sistem keamanan tingkat server).
- Admin mengatur turnamen dan PIN; Panitia mengelola peserta dan input skor.
- Layar TV melalui screen mirroring / HDMI dari HP.
- Ekspor dan impor cadangan JSON.

## Status
MVP offline web sudah disertakan di `web/index.html`. Ini belum APK siap pasang dan belum melalui pengujian perangkat. Android Studio project akan ditambahkan/dirapikan pada tahap build berikutnya.

## Menjalankan
Buka `web/index.html` di browser Android. Untuk penggunaan rutin, bungkus sebagai Android WebView dan uji penyimpanan lokal pada perangkat target.

## Data & privasi
Data turnamen tersimpan di perangkat yang digunakan. Hapus data aplikasi/browser dapat menghapus data turnamen; lakukan ekspor JSON secara berkala.
