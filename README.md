# Markas Endog

Aplikasi web manajemen operasional peternakan ayam petelur untuk memantau produksi telur harian, inventaris pakan, dan laporan keuangan secara terpadu.

## Fitur Utama

- **Beranda (`/beranda`)**
  - Ringkasan produksi telur hari ini, sisa stok pakan & estimasi hari habis, serta ringkasan arus kas.
  - Peringatan otomatis saat stok pakan menipis atau kritis.
  - Grafik produksi telur mingguan dan grafik arus kas bulanan.

- **Produksi Telur (`/produksi`)**
  - Pencatatan panen harian (jumlah tray, telur eceran, telur rusak/pecah, dan total berat dalam kg).
  - Perhitungan otomatis total butir telur dan riwayat produksi.

- **Inventaris & Manajemen Pakan (`/inventaris`)**
  - Pencatatan pembelian stok pakan dengan pilihan jenis pakan (`L83-1`, `L83`, `Par-L`, dan `Lainnya` untuk input manual).
  - Pencatatan konsumsi pakan harian dengan pengurangan stok otomatis setiap hari mengikuti input pemakaian terakhir pengguna (atau target manual).
  - Grafik tren pemakaian pakan harian dan ekspor data ke Excel.

- **Laporan Keuangan (`/laporan`)**
  - Pencatatan transaksi pemasukan dan pengeluaran melalui pop-up modal.
  - Pencatatan acuan harga pasar telur (per kg dan per tray) melalui pop-up modal.
  - Filter transaksi berdasarkan jenis dan bulan, grafik keuangan bulanan, cetak laporan, dan ekspor Excel.

- **Profil Peternakan (`/profil`)**
  - Pengelolaan informasi peternakan, admin, dan jumlah populasi ayam.

## Teknologi

- **Framework**: Next.js (App Router) & React
- **Bahasa**: TypeScript
- **Styling**: Tailwind CSS
- **Grafik**: Recharts
- **Ikon**: Lucide React

## Menjalankan Secara Lokal

```bash
cd app
npm install
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.
