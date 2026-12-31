<div align="center">

# UR-Plastic

**Website e-commerce kemasan plastik kosmetik dan medis untuk klien AKE Sejahtera**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-F05340?style=for-the-badge)

[**Buka demo live**](https://demo.metrobox.site) · [Desain sistem (UML)](https://github.com/Steven-Nathaniel/ur-plastic-ecommerce-design)

</div>

![Beranda UR-Plastic](docs/beranda.png)

## Ringkasan

| | |
|---|---|
| **Jenis proyek** | Proyek kelompok (5 orang), Sistem Informasi, Universitas Multimedia Nusantara |
| **Mata kuliah** | IS Project Management (pengembangan untuk klien), E-Business (perancangan sistem) |
| **Tahun** | 2026 |
| **Klien** | AKE Sejahtera, penjual kemasan plastik untuk kosmetik dan medis |
| **Teknologi** | Laravel, PHP, Blade, MySQL |
| **Demo** | [demo.metrobox.site](https://demo.metrobox.site) (pembayaran hanya simulasi) |

Pembeli bisa melihat katalog dan varian produk, mengisi keranjang dengan minimal order, checkout dengan kode promo, lalu membayar lewat simulasi QRIS atau Virtual Account. Admin mengelola produk, kategori, promo, pengguna, status pesanan, dan notifikasi.

## Peran saya

1. **Perancangan sistem**: use case, activity, dan class diagram, serta rancangan tabel untuk katalog, checkout, dan pesanan.
2. **Frontend**: halaman Blade untuk pembeli (beranda, katalog, keranjang, checkout) dan admin.
3. **Backend dan database**: fitur Laravel, migration, dan relasi tabel MySQL.
4. **Pengujian**: menguji alur pembelian dari katalog sampai pembayaran dan perubahan status pesanan.

## Tampilan

| Tentang Kami | FAQ | Masuk |
|---|---|---|
| ![Tentang Kami](docs/tentang-kami.png) | ![FAQ](docs/faq.png) | ![Masuk](docs/masuk.png) |

## Fitur utama

**Untuk pembeli**
- Katalog dengan filter kategori, produk terlaris, diskon, dan pencarian
- Detail produk dengan varian, stok, dan minimal order
- Keranjang, checkout dengan data pengiriman, catatan, dan kode promo
- Simulasi pembayaran QRIS dan VA (BCA, BRI, CIMB, Mandiri) dengan batas waktu 10 menit
- Riwayat dan status pesanan, ulasan produk setelah pesanan diterima
- Formulir request produk untuk pesanan di atas 2.000 unit
- Notifikasi yang bisa ditandai, diarsipkan, atau dihapus

**Untuk admin**
- Dashboard ringkasan penjualan
- Kelola produk, kategori, promo, dan pengguna
- Ubah status pesanan dan kirim broadcast notifikasi

## Alur belanja

```mermaid
flowchart LR
    A[Katalog] --> B[Detail produk]
    B --> C[Keranjang]
    C --> D[Pengiriman dan promo]
    D --> E{Bayar dalam 10 menit?}
    E -- Ya --> F[Pesanan dikonfirmasi]
    E -- Tidak / batal --> G[Pesanan dibatalkan<br/>stok dan promo kembali]
    F --> H[Diproses, dikirim, diterima]
    H --> I[Ulasan produk]
```

Hal yang dijaga di sisi server:
- Stok dan kuota promo dipesan saat pesanan dibuat dan dikembalikan satu kali saja jika pesanan batal atau kedaluwarsa.
- Batas waktu pembayaran disimpan di database, jadi tidak ter-reset saat halaman dimuat ulang. Scheduler menutup pesanan yang lewat batas setiap menit.
- Ulasan hanya bisa diberikan untuk pesanan yang sudah dibayar dan diterima.

## Struktur folder

```
app/Http/Controllers/User/    katalog, keranjang, checkout, pesanan, ulasan
app/Http/Controllers/Admin/   dashboard, produk, kategori, promo, pengguna, pesanan
app/Services/OrderPayment.php konfirmasi, pembatalan, dan kedaluwarsa pembayaran
database/migrations/          struktur tabel
database/seeders/             data contoh: 17 produk, akun admin, dan pembeli
resources/views/              tampilan Blade (user, admin, auth, layouts)
tests/Feature/                tes alur checkout dan pembayaran
```

## Menjalankan di komputer sendiri

Kebutuhan: PHP 8.3, Composer 2, MySQL atau MariaDB.

```bash
git clone https://github.com/Steven-Nathaniel/ur-plastic-ecommerce.git
cd ur-plastic-ecommerce
composer install
cp .env.example .env
php artisan key:generate
```

Buat database kosong, isi `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env`, lalu:

```bash
php artisan migrate --seed
php artisan serve        # buka http://127.0.0.1:8000
php artisan test         # jalankan tes
```

Akun dari seeder hanya untuk percobaan lokal. Ganti password-nya sebelum dipasang di server.

## Catatan

- Pembayaran hanya simulasi, tidak terhubung ke payment gateway.
- Tombol masuk dengan Google dan lupa password baru berupa tampilan.
- Foto produk di demo memakai gambar contoh yang sama.
