# Pertemuan 11 – Integrasi PHP-MySQL dengan MySQLi dan Operasi READ

| Keterangan | Isi |
| --- | --- |
| Nama | Ringo Zareka Ramadan |
| NIM | 2611500062 |
| Mata Kuliah | Pemrograman Web Dasar (IS205) |
| Tahun Akademik | 2026/2027 Gasal |

Pertemuan 11 melanjutkan artefak Pertemuan 10. Aplikasi PHP dihubungkan ke MySQL menggunakan MySQLi melalui berkas `koneksi.php`, lalu data kontak diambil dari tabel `tbl_kontak_2611500062` dengan kueri `SELECT` dan ditampilkan pada halaman web.

---

## B. Persiapan Pengembangan P11

### B.1. Kondisi Awal dan Verifikasi Artefak Baseline P11

Seluruh berkas aplikasi `pertemuan-10/` disalin ke `pertemuan-11/` sebagai baseline: `index.php`, `fungsi.php`, `script.js`, `style.css`, `db_pwd_2611500062.sql`, dan `img/foto-profil.png`. README P11 ditulis baru untuk dokumentasi P11. Kode dan fitur P10 dipertahankan.

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Berkas P10 tersedia di `pertemuan-11/` dan identik dengan sumbernya (`cmp`) | Berhasil, 6 berkas sama persis |
| 2 | `php -l index.php` | Berhasil, *No syntax errors detected* |
| 3 | Halaman `pertemuan-11/index.php` dibuka di `localhost` | Berhasil, judul *Profil Mahasiswa* tampil dan foto profil termuat |
| 4 | Navigasi | Berhasil, menu *Beranda, Tentang, Kontak* tampil |
| 5 | Validasi formulir saat dikirim kosong | Berhasil, muncul *"Nama lengkap harus diisi 3 sampai 50 karakter."* |
| 6 | Mengirim formulir dengan data contoh | Berhasil, dialihkan ke `#contact` dan *Data Formulir yang Dikirim* menampilkan data |
| 7 | Artefak `pertemuan-10/` tidak diubah | Berhasil |

### B.2. Struktur Direktori `pertemuan-11/` dan Persiapan Lingkungan MySQL

| Keterangan | Isi |
| --- | --- |
| Lokasi direktori proyek | `C:\laragon\www\2611500062-PWD-TI1A-2627-1\pertemuan-11\` |
| Alamat aplikasi P11 | `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/` |
| Lingkungan | Laragon (Apache 2.4.69, PHP 8.3.36, MySQL 8.4.3) |

Struktur direktori yang direncanakan:

```
pertemuan-11/
├── index.php              * dimodifikasi pada P11
├── fungsi.php
├── koneksi.php            * baru dibuat di P11
├── script.js
├── style.css
├── README.md              * dokumentasi P11
├── db_pwd_2611500062.sql  * ditimpa dengan hasil P11
└── img/
    └── foto-profil.png
```

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Layanan Apache (`httpd`) dan MySQL (`mysqld`) berjalan melalui Laragon | Berhasil, kedua proses aktif |
| 2 | Aplikasi P11 diakses melalui `localhost` | Berhasil, status HTTP 200 |
| 3 | Kelengkapan berkas baseline (`index.php`, `fungsi.php`, `script.js`, `style.css`, `README.md`, `db_pwd_2611500062.sql`, `img/foto-profil.png`) | Berhasil, lengkap. `koneksi.php` dibuat pada Bagian D |

### B.3. Memeriksa Ketersediaan Basis Data dan Tabel Hasil P10

Pemeriksaan dilakukan melalui phpMyAdmin (`http://localhost/phpmyadmin/`, login `root` tanpa password).

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | phpMyAdmin terhubung dengan MySQL | Berhasil |
| 2 | Basis data `db_pwd_2611500062` ada pada panel navigasi | Berhasil |
| 3 | Tabel `tbl_kontak_2611500062` tersedia | Berhasil |
| 4 | Tab **Structure** menampilkan 9 atribut: `id int`, `nama varchar(50)`, `email varchar(255)`, `semester tinyint`, `tanggal date`, `jenis_pesan varchar(20)`, `minat varchar(50)`, `prodi varchar(2)`, `pesan varchar(300)` | Sesuai |
| 5 | Tab **Browse** menampilkan data kontak | Berhasil, 3 data: `1` Budi Santoso, `2` Citra Lestari, `3` Andi Pratama |

Karena basis data dan tabel sudah tersedia dari P10, impor ulang `db_pwd_2611500062.sql` tidak diperlukan.
