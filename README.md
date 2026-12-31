# UR-Plastic – Website E-Commerce Kemasan Plastik (Laravel)

Website e-commerce B2B untuk produk kemasan plastik kosmetik dan medis (pot cream, pot urine, sendok obat, botol kosmetik, dan aksesori kemasan) milik klien **AKE Sejahtera**. Pembeli dapat melihat katalog dan varian produk, mengisi keranjang dengan minimal order, checkout dengan kode promo, lalu membayar melalui simulasi QRIS atau Virtual Account. Admin mengelola produk, kategori, promo, pengguna, status pesanan, dan notifikasi.

Proyek kelompok (5 orang), Program Studi Sistem Informasi, Universitas Multimedia Nusantara, 2026. Website ini dibangun dalam proyek untuk klien AKE Sejahtera pada mata kuliah **IS Project Management**, dengan perancangan sistem dari mata kuliah **E-Business** (lihat [ur-plastic-ecommerce-design](https://github.com/Steven-Nathaniel/ur-plastic-ecommerce-design)).

[![Demo live](https://img.shields.io/badge/Demo%20live-demo.metrobox.site-1565C0)](https://demo.metrobox.site/products)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-F05340?logo=laravel&logoColor=white)

**[Demo live](https://demo.metrobox.site/products)**: katalog, detail produk, keranjang, dan simulasi checkout berjalan di server Ubuntu (Nginx, PHP-FPM, MySQL). Tidak ada pembayaran sungguhan.

![Katalog produk](assets/catalog.png)

![Detail produk dengan minimal order, stok, dan tombol request jumlah](assets/product.png)

## Peran saya

- **Perancangan sistem:** menyusun use case, activity, dan class diagram, serta rancangan data model untuk katalog, checkout, dan pengelolaan pesanan.
- **Frontend:** membuat halaman Blade untuk pembeli dan admin.
- **Backend dan database:** mengerjakan fitur Laravel dan struktur basis data MySQL (migration dan relasi tabel).
- **Pengujian:** menguji alur pembelian dan pesanan dari katalog sampai pembayaran.

## Fitur

| Bagian | Fungsi |
|---|---|
| Publik | Beranda, katalog dengan filter kategori, terlaris, dan diskon, pencarian, detail produk, Tentang, FAQ, Kontak |
| Akun | Daftar, masuk, profil |
| Keranjang | Tambah, ubah, hapus; minimal order dan stok produk/varian dicek di tampilan dan server |
| Checkout | Data pengiriman, catatan, kode promo (dicek ulang saat pesanan dibuat) |
| Pembayaran (simulasi) | QRIS, VA BCA, BRI, CIMB, Mandiri, dengan hitung mundur dan tombol batal |
| Pesanan | Riwayat dan pelacakan status |
| Ulasan | Hanya untuk pesanan yang sudah dibayar dan diterima, satu ulasan per item |
| Notifikasi | Tandai dibaca, bintang, arsip, hapus, per penerima |
| Request produk | Formulir untuk pesanan di atas 2.000 unit |
| Admin | Dashboard, CRUD produk, kategori, promo, pengguna, ubah status pesanan, broadcast notifikasi |

## Poin teknis

- **Stok dan promo tidak bocor.** Checkout mengunci baris pengguna, produk, dan varian dalam satu transaksi. Stok dan kuota promo dipesan saat pesanan dibuat, lalu dikembalikan tepat satu kali jika pembayaran dibatalkan atau kedaluwarsa.
- **Batas waktu pembayaran di server.** Setiap pesanan yang belum dibayar punya `payment_expires_at` (10 menit). Muat ulang halaman tidak mengulang timer, dan scheduler menutup pesanan yang lewat batas setiap menit walaupun halaman pembayaran sudah ditutup.
- **Notifikasi per penerima.** Status baca, bintang, arsip, dan hapus disimpan per pengguna.
- **Tes regresi.** 10 feature test di `tests/Feature/StorefrontRegressionTest.php` (SQLite in-memory).

### Alur status pesanan

```mermaid
stateDiagram-v2
    [*] --> pending: checkout<br/>(stok + promo dipesan)
    pending --> confirmed: simulasi pembayaran lunas
    pending --> cancelled: dibatalkan / lewat 10 menit<br/>(stok + promo dikembalikan)
    confirmed --> processing: admin
    processing --> shipped: admin
    shipped --> delivered: admin
    delivered --> [*]: pembeli bisa memberi ulasan
```

## Struktur data

| Tabel | Fungsi |
|---|---|
| `users` | Pembeli dan admin (`role`) |
| `categories`, `products`, `product_variants`, `product_images` | Katalog, stok, minimal order, `sold_count` |
| `carts` | Isi keranjang per pengguna dan varian |
| `orders`, `order_items` | Header pesanan (metode dan status pembayaran, status pesanan, batas waktu, promo) dan rinciannya |
| `promos` | Kode diskon dengan batas pemakaian |
| `reviews` | Ulasan setelah pesanan diterima |
| `notifications_custom`, `notification_recipient_states` | Broadcast dan statusnya per pengguna |
| `product_requests` | Permintaan jumlah di atas batas normal |

## Cara menjalankan

Butuh PHP 8.3, Composer 2, dan MySQL/MariaDB.

```bash
git clone https://github.com/Steven-Nathaniel/ur-plastic-ecommerce.git
cd ur-plastic-ecommerce
composer install
cp .env.example .env            # Windows: copy .env.example .env
php artisan key:generate
```

Buat database, isi `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env`, lalu:

```bash
php artisan migrate --seed
php artisan serve               # http://127.0.0.1:8000
php artisan test                # menjalankan tes regresi
```

Seeder membuat akun admin dan sepuluh pembeli contoh **khusus untuk lokal**; ganti password-nya (lihat `database/seeders/DatabaseSeeder.php`) sebelum dipasang di server.

Agar pesanan yang belum dibayar kedaluwarsa otomatis, jalankan scheduler setiap menit:

```cron
* * * * * cd /path/to/ur-plastic-ecommerce && php artisan schedule:run >> /dev/null 2>&1
```

## Batasan

- Pembayaran hanya simulasi, tanpa payment gateway.
- "Masuk dengan Google" dan "Lupa password" hanya tampilan.
- Foto produk di demo memakai satu gambar placeholder.

## Riwayat

Awalnya dibuat dengan XAMPP dan Laravel 9, lalu diperbaiki (8 bug ditutup dengan tes regresi), di-upgrade ke Laravel 13, dan di-deploy ke server Ubuntu.
