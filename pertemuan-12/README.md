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
