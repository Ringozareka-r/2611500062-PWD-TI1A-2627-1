# Pertemuan 11 – Integrasi PHP-MySQL dengan MySQLi dan Operasi READ

## Identitas

- Nama: Ringo Zareka Ramadan
- NIM: 2611500062
- Mata Kuliah: Pemrograman Web Dasar (IS205)
- Tahun Akademik: 2026/2027 Gasal

## Deskripsi

Pertemuan 11 melanjutkan hasil Pertemuan 10. Halaman PHP sekarang dihubungkan ke MySQL memakai MySQLi lewat file `koneksi.php`. Data kontak diambil dari tabel `tbl_kontak_2611500062` dengan `SELECT`, lalu ditampilkan di halaman web.

## B. Persiapan

### B.1. Baseline dari P10

Semua file dari `pertemuan-10` disalin ke `pertemuan-11`. Halamannya masih tampil normal: navigasi jalan, validasi JavaScript jalan, dan formulir masih bisa dikirim. Folder `pertemuan-10` tidak diubah.

### B.2. Struktur Folder

Lingkungannya masih sama, yaitu Laragon (Apache 2.4.69, PHP 8.3.36, MySQL 8.4.3). Alamat halamannya:

`http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/`

```
pertemuan-11/
├── index.php              (diubah di P11)
├── fungsi.php
├── koneksi.php            (file baru di P11)
├── script.js
├── style.css
├── README.md
├── db_pwd_2611500062.sql  (diekspor ulang di P11)
└── img/
    └── foto-profil.png
```

### B.3. Cek Database dari P10

Di phpMyAdmin, database `db_pwd_2611500062` dan tabel `tbl_kontak_2611500062` masih ada, dengan 9 kolom dan 3 data (Budi Santoso, Citra Lestari, Andi Pratama). Karena itu tidak perlu impor ulang.

## C. Konsep Integrasi PHP dan MySQL

- **PHP** berjalan di server dan mengatur logika aplikasi: membuat koneksi, menjalankan query, lalu mengolah hasilnya.
- **MySQL** adalah tempat datanya disimpan.
- **MySQLi** adalah ekstensi PHP untuk berkomunikasi dengan MySQL. Di P11 dipakai gaya prosedural: `mysqli_connect()`, `mysqli_query()`, dan `mysqli_fetch_assoc()`.

Alurnya kurang lebih begini: `index.php` memuat `koneksi.php`, koneksi dibuat, query `SELECT` dijalankan, hasilnya dimasukkan ke array, lalu ditampilkan dengan `foreach`. Kalau koneksi gagal, proses langsung dihentikan.

Parameter koneksi yang dipakai: host `localhost`, user `root`, password kosong (bawaan Laragon), dan database `db_pwd_2611500062`.

## D. File Koneksi

### D.1–D.4. Membuat `koneksi.php`

File `koneksi.php` dibuat sejajar dengan `index.php`, supaya pengaturan koneksi terpisah dan bisa dipakai ulang:

```php
<?php
// Konfigurasi koneksi ke basis data MySQL.
$host = "localhost";
$user = "root";
$password = "";
$database = "db_pwd_2611500062";

// Membuat koneksi PHP dengan MySQL menggunakan MySQLi.
mysqli_report(MYSQLI_REPORT_OFF);
$koneksi = mysqli_connect($host, $user, $password, $database);

// Memeriksa keberhasilan koneksi.
if (!$koneksi) {
  die("Koneksi ke basis data gagal.");
}
```

Sejak PHP 8.1, MySQLi otomatis melempar exception kalau terjadi error. Dengan `mysqli_report(MYSQLI_REPORT_OFF)` fitur itu dimatikan, jadi kegagalan dicek sendiri pakai `if (!$koneksi)`.

### D.5. Uji Koneksi Berhasil

Untuk mengetes, saya buat file sementara `uji_koneksi.php` yang isinya `require_once("koneksi.php");` lalu menampilkan teks "Koneksi ke basis data berhasil.". Saat dibuka, teks itu muncul. Setelah selesai, file ini dihapus dan tidak ikut di-commit.

### D.6. Uji Koneksi Gagal

Nama database saya ganti sementara jadi `db_tidak_tersedia`, lalu `koneksi.php` dibuka. Hasilnya muncul pesan **"Koneksi ke basis data gagal."** dan prosesnya berhenti. Di atasnya juga sempat muncul Warning dari PHP (`Unknown database`), karena di Laragon `display_errors` masih aktif. Setelah nama database dikembalikan ke `db_pwd_2611500062`, koneksi kembali normal.

### D.7. Ringkasan

File `koneksi.php` sudah jadi, koneksi berhasil maupun gagal sudah dicoba, dan file uji sementara sudah dihapus.

## E. Menghubungkan Koneksi ke `index.php`

### E.1–E.3. `require_once`

Bagian atas `index.php` diubah jadi:

```php
<?php
#dimatikan pada P11
#session_start();

require_once("fungsi.php");
#P11
require_once("koneksi.php");
```

`session_start()` saya matikan dulu karena di P11 data kontak diambil dari database, bukan dari session. `require_once` memastikan filenya ada dan hanya dimuat sekali. Pengecekan koneksi gagal cukup ditulis di `koneksi.php`, jadi tidak perlu diulang di `index.php`.

### E.4. Uji Integrasi (ada kendala)

Waktu pertama kali folder `/pertemuan-11/` dibuka, halamannya **kosong**. Setelah dicari, ternyata di folder itu masih ada file `index.html` kosong (0 byte) dari struktur awal repo. Apache di Laragon mendahulukan `index.html` dibanding `index.php`, jadi yang tampil file kosong itu. Setelah `index.html` dihapus, halaman Profil Mahasiswa tampil normal tanpa error dan tanpa pesan koneksi gagal.

### E.5. Ringkasan

Urutan pemuatannya sekarang: `index.php` → `fungsi.php` → `koneksi.php` → isi halaman.

## F. Mengambil Data (READ)

### F.1–F.3. Query `SELECT`

```php
// P11: Mengambil data kontak dari basis data menggunakan operasi READ.
$sql = "SELECT * FROM tbl_kontak_2611500062";
$hasil = mysqli_query($koneksi, $sql);
```

`SELECT *` artinya mengambil semua kolom dari tabel kontak. `mysqli_query()` menjalankan query lewat `$koneksi`. Kalau berhasil hasilnya berupa objek `mysqli_result`, kalau gagal hasilnya `false`.

### F.4. Cek Query Gagal

```php
if (!$hasil) {
	die("Kueri SELECT gagal dijalankan.");
}
```

Saya coba ganti nama tabel sementara menjadi tabel yang tidak ada. Hasilnya halaman hanya menampilkan "Kueri SELECT gagal dijalankan.". Setelah nama tabel dikembalikan, halaman normal lagi.

### F.5. `mysqli_fetch_assoc()`

```php
$dataKontak = [];
while ($baris = mysqli_fetch_assoc($hasil)) {
	$dataKontak[] = $baris;
}
```

`mysqli_fetch_assoc()` mengambil satu baris sebagai array asosiatif dengan key berupa nama kolom. `while` mengulangi sampai barisnya habis, dan setiap baris dimasukkan ke `$dataKontak`.

### F.6. Cek Isi Array

Untuk sementara saya tampilkan isinya pakai `var_dump($dataKontak)`. Hasilnya array berisi 3 data, masing-masing punya 9 key sesuai nama kolom. Ternyata semua nilai dikembalikan sebagai string, termasuk `id` dan `semester`. Setelah dicek, `var_dump` saya jadikan komentar supaya tidak tampil di halaman.

## G. Menampilkan Data di Halaman

### G.1–G.2. Mengganti Tampilan Session

Bagian hasil kontak yang sebelumnya menampilkan `$_SESSION["form_data"]` diganti supaya menampilkan data dari database. Judulnya juga diganti menjadi **Data Kontak dari Basis Data**, dan setiap data ditampilkan dalam `<section>` lewat `foreach`.

### G.3. Menampilkan dan Mengamankan Data

```php
<p><strong>Nama:</strong> <?= bersihkan($data["nama"]); ?></p>
...
<p><strong>Pesan:</strong> <?= nl2br(bersihkan($data["pesan"])); ?></p>
```

Semua kolom ditampilkan lewat `bersihkan()` (isinya `htmlspecialchars()`) supaya karakter seperti `<` dan `>` tidak dibaca sebagai HTML. Untuk kolom pesan ditambah `nl2br()` supaya baris baru tetap tampil.

Untuk mengetesnya, saya masukkan sementara satu data yang namanya `<b>Uji XSS</b>` dan pesannya berisi `<script>alert(1)</script>`. Di halaman, keduanya tampil sebagai teks biasa dan script-nya tidak jalan. Setelah itu data uji dihapus lagi.

### G.4–G.5. Kalau Data Kosong

```php
<?php if (count($dataKontak) > 0): ?>
	... foreach ...
<?php else: ?>
	<p>Belum ada data kontak yang tersimpan.</p>
<?php endif; ?>
```

Untuk mengetes, tabel saya kosongkan sementara dengan `TRUNCATE` (strukturnya tetap). Halaman lalu menampilkan "Belum ada data kontak yang tersimpan.". Setelah itu 3 data awal saya masukkan lagi, dan halaman kembali menampilkan ketiganya.

## H. Ekspor Basis Data

Database diekspor lagi dari phpMyAdmin (Export → Quick → SQL) dan file `pertemuan-11/db_pwd_2611500062.sql` ditimpa. Isinya sama dengan ekspor P10, karena datanya sudah dikembalikan seperti semula. File ini juga sudah saya coba impor ulang dan hasilnya sama.

## I. Hasil Akhir

| No. | Yang dikerjakan | Hasil |
| --- | --- | --- |
| 1 | Koneksi PHP–MySQL lewat `koneksi.php` | Berhasil, sudah dites berhasil dan gagal |
| 2 | Mengambil data dengan `SELECT` + cek query gagal | Berhasil |
| 3 | Mengolah hasil dengan `mysqli_fetch_assoc()` | Berhasil, 3 data masuk ke array |
| 4 | Menampilkan data dengan `foreach` | Berhasil |
| 5 | Keluaran diamankan dengan `bersihkan()` | Berhasil, tag HTML tampil sebagai teks |
| 6 | Pesan saat data kosong | Berhasil |
| 7 | File uji sementara dibersihkan | Sudah |
| 8 | Folder P10 tidak diubah | Ya |

## Cara Menjalankan

1. Buka Laragon lalu klik **Start All**.
2. Pastikan database `db_pwd_2611500062` sudah ada. Kalau belum, buat database itu lalu impor `pertemuan-11/db_pwd_2611500062.sql`.
3. Buka `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/`, lalu lihat bagian **Kontak → Data Kontak dari Basis Data**.

Catatan: di P11 formulir belum menyimpan data ke database. Itu dikerjakan di P12.
