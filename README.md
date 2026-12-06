# ASASLaundryApp

Aplikasi manajemen operasional laundry berbasis **Laravel 13**, **Tailwind CSS (Vite)**, dan **Alpine.js** yang dirancang untuk mempercepat pencatatan order harian kasir sekaligus mempermudah admin dalam mengelola master paket layanan dan memantau ringkasan operasional.

## Ringkasan Fitur & Peran Pengguna

Sistem menggunakan autentikasi berbasis peran (`admin` dan `kasir`) tanpa pendaftaran publik:

* **Admin:**

  * Mengelola data master paket layanan (`pakets`: nama paket, satuan, dan tarif harga) melalui fitur CRUD penuh.

  * Memantau ringkasan operasional dan keuangan pada dashboard admin (total order/transaksi, pendapatan lunas, piutang belum lunas, serta jumlah pelanggan unik).

* **Kasir:**

  * Mencatat dan mengelola order cucian pelanggan (`transaksis`) dengan input langsung `nama_pelanggan` (string) agar proses di kasir lebih ringkas tanpa perlu membuat data master pelanggan terpisah terlebih dahulu.

  * Memilih paket layanan, mengisi berat atau jumlah cucian, menghitung total harga, dan menghasilkan kode invoice unik.

  * Memperbarui status pembayaran (`lunas` / `belum lunas`), status cucian (`proses` / `selesai` / `diambil`), serta tanggal selesai.

  * Melihat rekap order dan ringkasan metrik harian pada dashboard serta daftar transaksi.

## Tech Stack

* **Backend:** Laravel 13 (PHP 8.4)

* **Frontend:** Blade Templates, Tailwind CSS (Vite), Alpine.js

* **Database:** MySQL / MariaDB (Eloquent ORM)

* **Version Control:** Git & GitHub

## Struktur Database Utama

* **`users`:** Menyimpan akun pengguna (`name`, `email`, `password`, `role` dengan nilai `admin` atau `kasir`).

* **`pakets`:** Master data layanan laundry (`nama_paket`, `satuan`, `harga`).

* **`transaksis`:** Catatan order/transaksi laundry (`kode_invoice`, `nama_pelanggan`, `paket_id`, `berat_atau_jumlah`, `total_harga`, `status_bayar`, `status_cucian`, `tanggal_masuk`, `tanggal_selesai`).

*(Catatan skema: Tabel master `pelanggans` direncanakan pada rancangan awal, namun pada skema aktif disederhanakan menjadi kolom string `nama_pelanggan` langsung di tabel `transaksis`.)*

## Panduan Instalasi Lokal

1. **Clone repository**

   ```
   git clone https://github.com/OtnielR/ASASLaundryApp.git
   cd ASASLaundryApp
   
   ```

2. **Install dependensi PHP & frontend**

   ```
   composer install
   npm install
   
   ```

3. **Konfigurasi environment**
   Salin file `.env.example` menjadi `.env`, lalu sesuaikan pengaturan koneksi database (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).

   ```
   cp .env.example .env
   php artisan key:generate
   
   ```

4. **Jalankan migrasi & seeder**

   ```
   php artisan migrate --seed
   
   ```

   *(Jika skema berubah saat pengembangan lokal, gunakan `php artisan migrate:fresh --seed` sesuai kebutuhan.)*

5. **Jalankan server aplikasi & Vite**

   ```
   php artisan serve
   
   ```

   Di terminal terpisah, jalankan asset bundler:

   ```
   npm run dev
   
   ```

Akses aplikasi melalui `http://127.0.0.1:8000`.

## Struktur Folder Penting

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Admin/
│   │   └── Kasir/
│   └── Middleware/
└── Models/
    ├── Paket.php
    ├── Transaksi.php
    └── User.php
database/
├── migrations/
└── seeders/
resources/
└── views/
routes/
└── web.php

```
