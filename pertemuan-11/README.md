# Latihan Pertemuan 11

Pada pertemuan 11, saya melakukan:

1. Menyalin artefak dari pertemuan 10 ke folder `pertemuan-11`.
2. Membuat file `koneksi.php` untuk menghubungkan PHP ke MySQL memakai `mysqli_connect()`.
3. Menguji koneksi berhasil dengan file sementara `uji_koneksi.php` (sudah dihapus), lalu menguji koneksi gagal dengan nama database yang salah.
4. Memuat `koneksi.php` di `index.php` dengan `require_once`.
5. Menghapus file `index.html` kosong yang membuat halaman tampil blank.
6. Mengambil data kontak dari database dengan `SELECT` dan `mysqli_query()`, lalu memasukkannya ke array dengan `mysqli_fetch_assoc()`.
7. Menampilkan data kontak di halaman dengan `foreach` dan `bersihkan()`.
8. Menambahkan pesan "Belum ada data kontak yang tersimpan." kalau tabel kosong.
9. Mengekspor ulang database ke file `db_pwd_2611500062.sql`.
