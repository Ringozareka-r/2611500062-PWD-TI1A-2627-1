# Latihan Pertemuan 15

Pada pertemuan 15, saya melakukan:

1. Mempelajari ruang lingkup: hapus data (DELETE) lewat POST dan persiapan UAS.
2. Memeriksa aplikasi P14: tampil, tambah, dan ubah data berjalan.
3. Menyalin proyek P14 ke folder `pertemuan-15` (tanpa README dan SQL).
4. Memeriksa basis data dan tabel `tbl_kontak_2611500062`.
5. Mempelajari alur DELETE: konfirmasi, POST, validasi `id`, hapus, redirect.
6. Menambahkan `hapus` ke daftar aksi formulir.
7. Memvalidasi `id` untuk aksi `hapus` sebagai bilangan bulat minimal 1.
8. Menghapus satu data dengan prepared statement dan memeriksa `mysqli_stmt_affected_rows()`.
9. Menguji DELETE pada salinan database: ID valid terhapus, ID `999` dan `abc` ditolak dengan pesan.
10. Menambahkan formulir Delete dengan `confirm()` dan CSS tombol. Uji Cancel (data tetap), OK (terhapus), dan muat ulang berhasil.
11. Persiapan UAS (CRUD satu tabel, 100 menit): Laragon, localhost, Git, dan repositori GitHub sudah diperiksa.
12. Mengekspor database setelah pengujian.

## Riwayat Commit

| Commit | Yang di-commit |
| --- | --- |
| `mendokumentasikan ruang lingkup pengembangan P15` | README: ruang lingkup. |
| `memeriksa artefak P14 untuk pengembangan P15` | README: hasil pemeriksaan P14. |
| `menyiapkan direktori dan lingkungan pengembangan P15` | Salinan kode P14 ke `pertemuan-15`. |
| `memeriksa kesiapan basis data dan tabel kontak P15` | README: hasil pemeriksaan basis data. |
| `mendokumentasikan alur operasi DELETE P15` | README: alur DELETE. |
| `menambahkan aksi DELETE pada pemrosesan POST` | `index.php`: aksi `hapus` diizinkan. |
| `menambahkan validasi primary key DELETE` | `index.php`: validasi `$idHapus`. |
| `menambahkan eksekusi DELETE dengan prepared statement` | `index.php`: kueri `DELETE`. |
| `memeriksa penerapan PRG dan flash message DELETE` | README: PRG pada DELETE. |
| `menambahkan formulir DELETE pada halaman READ` | `index.php` dan `style.css`: tombol Edit dan Delete. |
| `mendokumentasikan persiapan UAS PWD` | README: persiapan UAS. |
| `mengekspor basis data akhir P15` | `db_pwd_2611500062.sql` terbaru. |
