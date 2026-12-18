# BEI Stock Radar — MVP Android PWA

## Isi
- `index.html`: aplikasi screener responsif
- `manifest.webmanifest`: metadata instalasi PWA
- `sw.js`: cache dasar agar aplikasi dapat dibuka kembali

## Menjalankan
1. Ekstrak ZIP.
2. Unggah tiga file ke hosting static HTTPS seperti GitHub Pages atau Netlify.
3. Buka URL hosting dari Chrome Android.
4. Pilih menu Chrome > Tambahkan ke layar utama / Install app.

## Data
Versi ini belum mengambil data pasar otomatis. Gunakan tombol Impor CSV dengan header:
`ticker,price,changePct,volumeGrowth,lot5m,freq5m,hakaVol,hakiVol,hakaFreq,hakiFreq`

Sumber data gratis BEI yang tersedia secara resmi untuk publik tidak sama dengan feed real-time orderbook/running trade. Endpoint Yahoo Finance `.JK` atau sumber komunitas dapat berubah, dibatasi, atau tidak memiliki data intraday/orderbook. Jangan menyebut hasilnya live sebelum feed diverifikasi.

## Tahap berikutnya
Tambahkan backend/API adapter setelah sumber data gratis yang legal dan stabil dipilih. Perlu menguji cakupan seluruh ticker BEI, interval pembaruan, batas request, dan lisensi redistribusi sebelum mengaktifkan scanner otomatis.
