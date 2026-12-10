# sistem-peminjaman-buku-di-perpustakaan
link figma: https://www.figma.com/design/qzmKDnj3laQ7HUAOryVqdG/UI-UX-Sistem-Informasi-Perpustakaan-UNINDRA?node-id=0-1&m=dev&t=3yTxEhzns8p0gQKt-1

 📚 Sistem Peminjaman Buku di Perpustakaan
Tertib. Akurat. Mudah dipakai.

![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)


Aplikasi web untuk mengelola perpustakaan **Universitas Indraprasta PGRI**: mencatat koleksi buku, data anggota, peminjaman, pengembalian, sampai perhitungan denda keterlambatan otomatis. Semuanya dalam satu aplikasi ringan yang mudah dipasang di XAMPP.

Dibangun dengan PHP native (tanpa framework), MySQL, dan tampilan Bootstrap 5.

![Halaman login](docs/screenshots/login.png)

---

 🌟 Tentang Aplikasi

Pencatatan peminjaman buku secara manual sering menimbulkan masalah: stok tidak cocok, tanggal kembali terlupa, dan denda dihitung keliru. Aplikasi ini menjawabnya dengan tiga hal sederhana:

1. Setiap peminjaman dan pengembalian tercatat lengkap dengan tanggal pinjam, jatuh tempo, dan tanggal kembali.
2. Stok buku berubah otomatis: berkurang saat dipinjam, bertambah saat dikembalikan.
3. Denda dihitung otomatissebesar Rp1.000 per hari keterlambatan saat buku dikembalikan.

| Prinsip | Wujud di aplikasi |
|---|---|
| **Tertib** | Kode buku dan NIM anggota unik, stok tidak bisa minus, buku stok 0 tidak bisa dipinjam |
| **Akurat** | Status *Dipinjam*, *Terlambat*, atau *Kembali* dan nilai denda dihitung dari tanggal sebenarnya |
| **Aman** | Halaman admin hanya terbuka setelah login, data yang punya riwayat tidak bisa dihapus |

 ✨ Fitur Lengkap

🔐 Login Admin
- Halaman login dengan username dan password
- Kata sandi disimpan terenkripsi (`password_hash`)
- Pesan kesalahan jika username atau password salah
- Semua halaman lain otomatis mengalihkan ke login jika belum masuk
- Tombol **Logout** di pojok kanan atas

🏠 Home (Dashboard)
![Dashboard](docs/screenshots/dashboard.png)

- Sapaan untuk admin yang sedang masuk, dengan tombol pintas **Catat peminjaman** dan **Kelola buku**
- Lima kartu ringkasan: **Judul buku**, **Stok tersedia**, **Anggota**, **Sedang dipinjam**, dan **Terlambat**
- Panel **Perlu segera dikembalikan**: 5 peminjaman aktif dengan jatuh tempo terdekat, lengkap dengan lencana merah *telat N hari*
- Panel **Buku terbaru**: 5 buku terakhir ditambahkan, lencana hijau jika stok ada dan merah jika stok habis

### 📖 Buku
![Halaman Buku](docs/screenshots/buku.png)

- Tambah buku: kode, judul, pengarang, penerbit, tahun, dan stok
- Ubah buku lewat tombol **Ubah** (form berganti menjadi *Ubah buku* dan terisi data lama)
- Hapus buku dengan konfirmasi
- Pencarian berdasarkan **judul, pengarang, atau kode**
- Kode buku tidak boleh kembar, stok negatif otomatis menjadi 0
- Buku yang sudah punya riwayat peminjaman **tidak bisa dihapus** agar laporan tetap utuh

 👥 Anggota
![Halaman Anggota](docs/screenshots/anggota.png)

- Tambah anggota: NIM/NPM, nama lengkap, dan program studi
- NIM/NPM tidak boleh kembar
- Hapus anggota dengan konfirmasi
- Anggota yang sudah punya riwayat peminjaman **tidak bisa dihapus**

🤝 Peminjaman dan Pengembalian
![Halaman Peminjaman](docs/screenshots/peminjaman.png)

- Pilih anggota, pilih buku (hanya buku yang stoknya tersedia), dan isi lama pinjam (bawaan 7 hari)
- Stok buku berkurang otomatis, jatuh tempo dihitung dari tanggal hari ini
- Tabel riwayat dengan status berwarna:

| Status | Arti |
|---|---|
| 🟡 **Dipinjam** | Masih dipinjam dan belum lewat jatuh tempo |
| 🔴 **Terlambat N hari** | Sudah melewati jatuh tempo, denda berjalan |
| 🟢 **Kembali (tanggal)** | Buku sudah dikembalikan |

- Tombol **Kembalikan**: stok bertambah, tanggal kembali dicatat, denda dihitung
- Denda keterlambatan **Rp1.000 per hari**

 📄 Laporan
![Halaman Laporan](docs/screenshots/laporan.png)

- **Stok buku**: kode, judul, stok tersedia, dan jumlah yang sedang dipinjam
- **Riwayat peminjaman**: anggota, buku, tanggal pinjam, tanggal kembali, dan denda
- Tombol **Cetak**; saat dicetak, menu dan footer otomatis disembunyikan

 🔄 Alur Peminjaman

```
 Admin                                   Sistem
 ─────                                   ──────
 Pilih anggota + buku + lama pinjam
 klik "Pinjamkan"             ───►       Cek stok buku
                                         ├─ stok = 0 ──► "Stok buku habis." (ditolak)
                                         └─ stok > 0 ──► catat peminjaman
                                                         stok berkurang 1
                                                         jatuh tempo = hari ini + lama

 Anggota mengembalikan buku
 klik "Kembalikan"            ───►       Hitung hari terlambat
                                         ├─ tepat waktu ──► denda Rp0
                                         └─ terlambat   ──► denda = hari × Rp1.000
                                         catat tanggal kembali
                                         stok bertambah 1
```

🛠️ Tech Stack

| Teknologi | Fungsi |
|---|---|
| **PHP 7.4+** | Bahasa utama backend (native, tanpa framework) |
| **MySQLi + Prepared Statements** | Akses database yang aman dari SQL injection |
| **MySQL 5.7+ / MariaDB** | Database relasional |
| **PHP Session** | Autentikasi admin |
| **Bootstrap 5.3** | Tata letak dan komponen responsif (via CDN) |
| **Font Awesome 6** | Ikon (via CDN) |
| **Google Fonts** | Fraunces dan Plus Jakarta Sans |

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│  Browser        │  HTTP   │  Apache + PHP   │  SQL    │  MySQL          │
│  (HTML/CSS/JS)  │ ◄─────► │  index.php      │ ◄─────► │  db_perpus      │
│                 │  HTML   │  config.php     │         │                 │
└─────────────────┘         └─────────────────┘         └─────────────────┘
```

> Bootstrap, Font Awesome, dan font dimuat dari internet (CDN), jadi komputer perlu terhubung ke internet agar tampilan muncul sempurna.

 🚀 Cara Menggunakan

 Untuk Admin Perpustakaan

1. Masuk
1. Buka `http://localhost/perpus/`
2. Isi username `admin` dan password `admin123`, lalu klik **Masuk**



2. Menambah buku**
1. Klik menu **Buku**
2. Isi kode, judul, pengarang, penerbit, tahun, dan stok, lalu klik **Tambah buku**
3. Untuk mengubah data, klik **Ubah** pada baris buku, edit, lalu **Simpan perubahan**
4. Untuk mencari, ketik judul, pengarang, atau kode di kolom pencarian lalu klik **Cari**

3. Mendaftarkan anggota
1. Klik menu **Anggota**
2. Isi NIM/NPM, nama lengkap, dan program studi, lalu klik **Tambah**

**4. Mencatat peminjaman**
1. Klik menu **Peminjaman** (atau tombol **Catat peminjaman** di Home)
2. Pilih anggota dan buku, atur lama pinjam (hari), lalu klik **Pinjamkan**
3. Peminjaman muncul di tabel dengan status **Dipinjam**

5. Mencatat pengembalian
1. Buka menu **Peminjaman**
2. Klik **Kembalikan** pada baris yang dimaksud
3. Sistem menampilkan pesan, misalnya *"Buku dikembalikan. Terlambat 3 hari, denda Rp3.000."*

6. Melihat dan mencetak laporan
1. Klik menu **Laporan**
2. Klik **Cetak** untuk mencetak atau menyimpan sebagai PDF lewat dialog cetak browser

7. Keluar
- Klik **Administrator · Logout** di pojok kanan atas

📋 Persyaratan Sistem

- PHP 7.4+ dengan ekstensi `mysqli` (aktif secara bawaan di XAMPP)
- MySQL 5.7+ atau MariaDB 10.4+
- Apache (XAMPP / Laragon / WAMP) atau server bawaan PHP untuk pengembangan
- Browser modern (Chrome, Firefox, Safari, Edge) dan koneksi internet untuk CDN
- Diuji dengan PHP 8.3 dan MariaDB 10.11

⚙️ Instalasi Cepat

 Opsi A: XAMPP (disarankan untuk pemula)

```
1. Salin folder proyek (index.php, config.php, logo.png) ke  C:\xampp\htdocs\perpus\
2. Buka XAMPP Control Panel, lalu Start "Apache" dan "MySQL"
3. Buka http://localhost/perpus/
```

Tidak perlu import database. Saat pertama dibuka, `config.php` **otomatis membuat** database `db_perpus`, semua tabel, akun admin, dan data contoh.

 Opsi B: Terminal

```bash
cd perpus
php -S localhost:8000
```

Buka `http://localhost:8000` di browser (MySQL harus sudah berjalan).

Akun Contoh

| Peran | Username | Kata sandi |
|---|---|---|
| Administrator | `admin` | `admin123` |

> ⚠️ **Segera ganti kata sandi sebelum dipakai sungguhan.** Akun contoh hanya untuk mencoba.

Konfigurasi

Pengaturan koneksi database ada di baris ke-4 `config.php`:

```php
$db = @new mysqli("localhost", "root", "");   // ubah password di sini jika MySQL Anda memakai password
```

Ubah argumen ketiga jika MySQL Anda memakai password.

Mengganti Kata Sandi Admin

Buat hash baru:

```bash
php -r "echo password_hash('sandibaru', PASSWORD_DEFAULT);"
```

Salin hasilnya ke kolom `password` pada tabel `users` lewat phpMyAdmin.

Data Contoh

| Data | Isi |
|---|---|
| Akun | `admin` / `admin123` (nama: Administrator) |
| Buku | BK-001 Pemrograman Web dengan PHP (stok 5), BK-002 Basis Data (stok 3), BK-003 Laskar Pelangi (stok 4) |
| Anggota | 2024001 Budi Santoso, Teknik Informatika |

📁 Struktur Proyek

```
perpus/
├── index.php        # Semua halaman: login, home, buku, anggota, peminjaman, laporan
├── config.php       # Koneksi database, pembuatan tabel otomatis, fungsi q(), e(), rp()
├── logo.png         # Logo Universitas Indraprasta PGRI
├── README.md
└── docs/
    └── screenshots/ # Gambar untuk README
```

Fungsi Bantu di `config.php`

| Fungsi | Kegunaan |
|---|---|
| `q($sql, $tipe, ...$param)` | Menjalankan query *prepared statement* dan mengembalikan hasil sebagai array |
| `e($teks)` | Escape HTML pada semua keluaran, mencegah XSS |
| `rp($angka)` | Memformat angka menjadi rupiah, misalnya `Rp15.000` |

🔌 Ringkasan Halaman

Semua halaman diakses lewat `index.php?page=...`

| Halaman | Alamat | Akses |
|---|---|---|
| Login | `index.php?page=login` | Semua orang |
| Home | `index.php` atau `index.php?page=home` | Admin login |
| Buku | `index.php?page=buku` | Admin login |
| Anggota | `index.php?page=anggota` | Admin login |
| Peminjaman | `index.php?page=pinjam` | Admin login |
| Laporan | `index.php?page=laporan` | Admin login |
| Logout | `index.php?page=logout` | Admin login |

 Parameter Tambahan (halaman Buku)

| Parameter | Contoh | Keterangan |
|---|---|---|
| `q` | `q=laskar` | Cari judul, pengarang, atau kode |
| `edit` | `edit=2` | Membuka form ubah untuk buku dengan ID tertentu |

Contoh: `index.php?page=buku&q=basis`

🗄️ Skema Database

Database: `db_perpus`

| Tabel | Isi |
|---|---|
| `users` | Akun admin (username unik, hash kata sandi, nama) |
| `buku` | Koleksi buku (kode unik, judul, pengarang, penerbit, tahun, stok) |
| `anggota` | Data anggota (NIM unik, nama, prodi) |
| `peminjaman` | Transaksi (buku, anggota, tgl pinjam, tgl jatuh tempo, tgl kembali, denda) |

```
 anggota ──< peminjaman >── buku
```

- Peminjaman yang belum dikembalikan memiliki `tgl_kembali = NULL`
- Denda = jumlah hari terlambat × Rp1.000
- Stok tersedia = kolom `stok` pada tabel `buku` (berkurang saat pinjam, bertambah saat kembali)

 🔒 Keamanan

- ✅ Kata sandi disimpan dengan `password_hash()` dan diperiksa dengan `password_verify()`
- ✅ Prepared statements untuk semua query, mencegah SQL injection
- ✅ Escape HTML pada semua keluaran, mencegah XSS (sudah diuji dengan judul berisi tag `<script>`)
- ✅ Setiap halaman memeriksa sesi login sebelum ditampilkan
- ✅ Logout menghapus sesi
- ✅ Buku dan anggota yang punya riwayat tidak bisa dihapus

 Catatan sebelum dipasang di internet

- Ganti kata sandi akun contoh.
- Pasang HTTPS di server produksi.
- Gunakan akun MySQL khusus (bukan `root`) dengan kata sandi.
- Pertimbangkan menambah token CSRF pada formulir dan pembatasan percobaan login.

 ✅ Pengujian

Aplikasi sudah diuji dengan dua metode:

| Metode | Kasus uji | Diterima | Ditolak |
|---|---|---|---|
| White Box Testing | 32 | 32 | 0 |
| Black Box Testing | 30 | 29 | 1 |

Satu temuan: kolom “Tahun” pada form buku bisa dikosongkan dan tersimpan sebagai `0`. Perbaikannya dengan menambah `required`, `min`, dan `max` pada input tahun serta validasi di server. Rincian lengkap ada di laporan pengujian.




🎨 Tema dan Tampilan

- Palet biru tua dan emas dengan latar putih kebiruan
- Tipografi Fraunces (judul) dan Plus Jakarta Sans (isi)
- Kartu ringkasan, tabel bersih, dan lencana status berwarna (hijau, kuning, merah)
- Responsif: menu berubah menjadi menu lipat di layar kecil
- Gaya cetak khusus untuk halaman Laporan

🗺️ Rencana Pengembangan

Ide yang belum ada di versi ini dan bisa ditambahkan:

- [ ] Validasi kolom tahun pada form buku
- [ ] Ubah data anggota (saat ini hanya tambah dan hapus)
- [ ] Perpanjangan masa pinjam
- [ ] Batas maksimal buku yang boleh dipinjam per anggota
- [ ] Ekspor laporan ke PDF atau Excel
- [ ] Kelola akun admin dari dalam aplikasi (ganti kata sandi, tambah admin)
- [ ] Token CSRF pada semua formulir
- [ ] Mode gelap

🤝 Kontribusi

Kontribusi selalu diterima, baik perbaikan bug, fitur baru, maupun dokumentasi.

1. Fork repository
2. Buat branch fitur: `git checkout -b fitur-baru`
3. Commit perubahan: `git commit -m 'Tambah fitur baru'`
4. Push: `git push origin fitur-baru`
5. Buat Pull Request

Panduan:ikuti gaya kode yang sudah ada, gunakan prepared statements untuk semua query dan `e()` untuk setiap keluaran, serta uji di browser sebelum membuat PR.

 🙏 Kredit

- [PHP](https://www.php.net/) — bahasa backend
- [MySQL](https://www.mysql.com/) / [MariaDB](https://mariadb.org/) — database
- [XAMPP](https://www.apachefriends.org/) — lingkungan pengembangan
- [Bootstrap](https://getbootstrap.com/) — kerangka tampilan
- [Font Awesome](https://fontawesome.com/) — ikon
- [Google Fonts](https://fonts.google.com/) — tipografi

 📞 Kontak

Author: (Afnanda Wahfiuzaldi – 202343501600; Muhammad Anggaraksa Pratama – 202343501589; Muhammad Nirwan Triansyah - 202343501591)

---

<div align="center">

📚 Sistem Peminjaman Buku di Perpustakaan
Satu perpustakaan, satu catatan yang rapi.

Dibuat dengan ❤️ menggunakan PH dan MySQL

