# Latihan Pertemuan 13

Pada pertemuan 13, saya melakukan:

1. Menyalin artefak dari pertemuan 12 ke folder `pertemuan-13`.
2. Menambahkan tautan Edit pada setiap data kontak berdasarkan `id`.
3. Menerima `id` lewat metode GET, lalu memvalidasinya sebagai bilangan bulat positif.
4. Mengambil satu data dari tabel `tbl_kontak_2611500062` memakai prepared statement (`mysqli_prepare()`, `mysqli_stmt_bind_param()`, `mysqli_stmt_execute()`, dan `mysqli_stmt_close()`).
5. Menampilkan pesan kalau ID tidak valid atau data tidak ditemukan.
6. Mengisi formulir edit dengan data lama, termasuk radio, checkbox, dan program studi.
7. Mencegah formulir edit terkirim. Penyimpanan perubahan (UPDATE) dikerjakan di pertemuan 14.
8. Menguji dengan ID 1 sampai 5, ID 999, `abc`, dan `0`. Hasilnya sesuai, dan tambah data tetap berjalan.

## Riwayat Commit

| Commit | Yang di-commit |
| --- | --- |
| `menambahkan pemilihan data dan formulir edit P13` | Kode aplikasi, foto, ekspor database, dan README. |
| `menyederhanakan README pertemuan 13` | `README.md`. |
| `menghapus index.html kosong pada pertemuan 13` | `index.html` kosong dihapus agar alamat folder membuka `index.php`. |
