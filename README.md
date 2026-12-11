# DompetKu

Aplikasi pencatatan keuangan pribadi yang responsif untuk mencatat pemasukan,
pengeluaran, saldo dompet, dan laporan bulanan.

## Fitur

- Ringkasan saldo dan arus kas mingguan atau bulanan.
- Pencatatan pemasukan dan pengeluaran berdasarkan kategori dan dompet.
- Kalender transaksi serta pengelolaan beberapa dompet.
- Transfer saldo antar-dompet.
- Ekspor laporan bulanan ke Excel (`.xlsx`) dan PDF.
- Data disimpan otomatis di `localStorage` browser pada perangkat ini.

## Menggunakan aplikasi

Buka [`index.html`](index.html) di browser modern atau kunjungi halaman GitHub
Pages: https://cyberdevilz90.github.io/Dompetku/

Aplikasi ini tidak memiliki backend. Data tidak disinkronkan antarperangkat;
gunakan fitur ekspor laporan untuk menyimpan salinan data. Tampilan dan fitur
memuat pustaka pihak ketiga dari CDN, sehingga koneksi internet diperlukan
untuk memuat pustaka tersebut.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau jalankan server statis dari root
repository, misalnya:

```sh
python3 -m http.server 8000
```

Kemudian kunjungi http://localhost:8000.

## GitHub Pages

Situs dipublikasikan dari branch `main`, folder root (`/`). Setelah perubahan
di-push ke branch tersebut, GitHub Pages akan memperbarui situs secara otomatis.
