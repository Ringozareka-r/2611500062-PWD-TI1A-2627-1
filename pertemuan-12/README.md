# Pertemuan 12 – Operasi CREATE dengan MySQLi Prepared Statement

| Keterangan | Isi |
| --- | --- |
| Nama | Ringo Zareka Ramadan |
| NIM | 2611500062 |
| Mata Kuliah | Pemrograman Web Dasar (IS205) |
| Tahun Akademik | 2026/2027 Gasal |

Pertemuan 12 melanjutkan artefak Pertemuan 11. Formulir Kontak dikembangkan agar data yang dikirim divalidasi oleh PHP lalu disimpan ke tabel `tbl_kontak_2611500062` menggunakan MySQLi Prepared Statement. Fitur ini dilengkapi pola Post-Redirect-Get (PRG), flash message, dan old input berbasis session.

---

## B. Persiapan Pengembangan P12

### B.1. Kondisi Awal dan Verifikasi Artefak Baseline P12

Seluruh berkas aplikasi `pertemuan-11/` disalin ke `pertemuan-12/`: `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, `db_pwd_2611500062.sql`, dan `img/foto-profil.png`. README P12 ditulis baru. Direktori `pertemuan-11/` tidak diubah.

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Berkas P11 tersalin dan identik dengan sumbernya (`cmp`) | Berhasil, 7 berkas sama persis |
| 2 | `php -l` untuk `index.php`, `fungsi.php`, `koneksi.php` | Berhasil, *No syntax errors detected* |
| 3 | Aplikasi P11 di `/pertemuan-11/` masih berjalan | Berhasil, HTTP 200 |
| 4 | Halaman `pertemuan-12/index.php`: judul, navigasi, formulir Kontak | Berhasil: *Profil Mahasiswa*, menu *Beranda, Tentang, Kontak*, dan `#contactForm` tampil |
| 5 | Penyajian data kontak dari `tbl_kontak_2611500062` | Berhasil, 3 data tampil di *Data Kontak dari Basis Data*, tanpa pesan galat |

### B.2. Menyalin dan Memeriksa Struktur Direktori `pertemuan-12/`

| Keterangan | Isi |
| --- | --- |
| Lokasi direktori proyek | `C:\laragon\www\2611500062-PWD-TI1A-2627-1\pertemuan-12\` |
| Alamat aplikasi P12 | `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-12/` |
| Lingkungan | Laragon (Apache 2.4.69, PHP 8.3.36, MySQL 8.4.3) |

```
pertemuan-12/
├── index.php              * dimodifikasi pada P12
├── fungsi.php
├── koneksi.php            * dimodifikasi pada P12
├── script.js
├── style.css              * dimodifikasi pada P12
├── README.md              * dokumentasi P12
├── db_pwd_2611500062.sql  * diperbarui dengan hasil P12
└── img/
    └── foto-profil.png
```

Sama seperti temuan P11, direktori `pertemuan-12/` awalnya berisi placeholder `index.html` berukuran 0 byte. Placeholder ini membuat alamat folder tampil kosong karena Apache (`DirectoryIndex index.html index.php`) mendahulukannya. Placeholder tersebut dihapus agar struktur sesuai modul.

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Apache (`httpd`) dan MySQL (`mysqld`) berjalan | Berhasil, kedua proses aktif |
| 2 | Alamat folder sebelum placeholder dihapus | HTTP 200, 0 byte (halaman kosong) |
| 3 | Alamat folder setelah placeholder dihapus | HTTP 200, `<title>Profil Mahasiswa</title>` tampil |
| 4 | Kelengkapan berkas sesuai struktur di atas | Lengkap |
