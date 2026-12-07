<div align="center">
  <img src="./app/public/logo-markas-endog.png" alt="Markas Endog Logo" width="140" />
  <h1>Markas Endog</h1>
  <p><strong>Sistem Manajemen Operasional Peternakan Ayam Petelur Terpadu</strong></p>
  <p>
    Pantau produksi telur harian, kelola stok & konsumsi pakan otomatis, dan catat arus kas peternakan dalam satu dashboard modern.
  </p>

  <p>
    <a href="https://markas-endog.vercel.app">
      <img src="https://img.shields.io/badge/Live%20Demo-markas--endog.vercel.app-ea580c?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Next.js-App%20Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  </p>
</div>

---

## ✨ Fitur Utama

| Menu | Deskripsi Fitur |
| :--- | :--- |
| 🏠 **Beranda** (`/beranda`) | Ringkasan panen telur hari ini, sisa stok pakan & estimasi hari habis, peringatan stok menipis/kritis, grafik produksi mingguan, dan grafik arus kas bulanan. |
| 🥚 **Produksi Telur** (`/produksi`) | Pencatatan panen harian (tray, telur eceran, telur pecah/rusak, berat kg), kalkulasi otomatis total butir telur, riwayat produksi, serta ekspor data. |
| 🌾 **Inventaris Pakan** (`/inventaris`) | Pencatatan pembelian stok pakan (`L83-1`, `L83`, `Par-L`, atau `Lainnya` dengan input manual), pengurangan stok otomatis setiap hari mengikuti input pemakaian terakhir pengguna, grafik tren pemakaian, dan ekspor Excel. |
| 💰 **Laporan Keuangan** (`/laporan`) | Pencatatan transaksi pemasukan & pengeluaran serta acuan harga pasar telur melalui **pop-up modal**, filter per bulan/jenis, grafik arus kas, cetak laporan, dan ekspor Excel. |
| 👤 **Profil Peternakan** (`/profil`) | Pengelolaan informasi peternakan, data admin, dan jumlah populasi ayam. |

---

## 🛠️ Teknologi yang Digunakan

- **Framework**: Next.js (App Router) & React
- **Bahasa**: TypeScript
- **Styling**: Tailwind CSS (mendukung Light & Dark Mode)
- **Visualisasi Data**: Recharts
- **Ikon**: Lucide React

---

## 🚀 Menjalankan Secara Lokal

```bash
# 1. Masuk ke direktori aplikasi
cd app

# 2. Install dependencies
npm install

# 3. Jalankan development server
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser Anda.
