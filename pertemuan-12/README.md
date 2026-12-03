# Latihan Pertemuan 12

Pada pertemuan 12, saya melakukan:

1. Menyalin artefak dari pertemuan 11 ke folder `pertemuan-12`.
2. Mengaktifkan lagi `session_start()` di `index.php`.
3. Mengambil data formulir dengan metode POST, lalu merapikannya dengan `trim()`.
4. Menambahkan validasi di PHP untuk nama, email, semester, tanggal, jenis pesan, minat, prodi, dan pesan.
5. Menyimpan data formulir ke tabel `tbl_kontak_2611500062` memakai prepared statement (`mysqli_prepare()`, `mysqli_stmt_bind_param()`, `mysqli_stmt_execute()`, dan `mysqli_stmt_close()`).
6. Menerapkan PRG, yaitu setelah formulir dikirim halaman diarahkan kembali ke `index.php#contact`.
7. Menampilkan pesan berhasil atau pesan error lewat session (flash message).
8. Menampilkan kembali isian formulir (old input) kalau ada data yang salah, memakai `htmlspecialchars()`.
9. Menguji dengan mengirim 2 data baru (Dewi Anggraini dan Eko Saputra), lalu mengekspor ulang database ke `db_pwd_2611500062.sql`.
