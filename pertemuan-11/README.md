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

---

## C. Mengenal Integrasi PHP dengan MySQL Menggunakan MySQLi

### C.1. Peran PHP dan MySQL dalam Aplikasi Web

- **PHP** adalah bahasa sisi peladen (*server-side*) yang menjalankan logika aplikasi. Pada P11, PHP membuat koneksi ke MySQL, menjalankan `SELECT`, mengambil hasil, dan menyiapkan data untuk ditampilkan.
- **MySQL** adalah sistem manajemen basis data yang menyimpan data kontak secara terstruktur pada tabel `tbl_kontak_2611500062` (dibuat pada P10).

Singkatnya, PHP mengakses dan mengolah data, sedangkan MySQL menyimpan dan menyediakan data.

### C.2. Mengenal Ekstensi MySQLi

MySQLi (*MySQL Improved*) adalah ekstensi PHP untuk berkomunikasi dengan MySQL. Pada P11 digunakan gaya prosedural:

| Fungsi | Kegunaan |
| --- | --- |
| `mysqli_connect()` | Membuat koneksi PHP dengan MySQL |
| `mysqli_query()` | Menjalankan kueri SQL melalui koneksi |
| `mysqli_fetch_assoc()` | Mengambil satu baris hasil kueri sebagai larik asosiatif |

Pemeriksaan: ekstensi `mysqli` aktif pada PHP 8.3.36 di Laragon (`php -m` menampilkan `mysqli`).

### C.3. Memahami Alur Koneksi PHP dengan MySQL

```
index.php ──require_once──> koneksi.php ──mysqli_connect()──> MySQL (db_pwd_2611500062)
    │                              │
    │                     gagal? → die("Koneksi ke basis data gagal.")
    ▼
mysqli_query($koneksi, "SELECT ...") → mysqli_fetch_assoc() → $dataKontak → foreach → HTML
```

Jika koneksi gagal, data tidak dapat diambil. Karena itu keberhasilan koneksi diperiksa sebelum kueri dijalankan. Konfigurasi koneksi ditempatkan di `koneksi.php` agar dapat dipakai ulang.

### C.4. Mengenal Parameter Koneksi Basis Data

| Parameter | Keterangan | Nilai pada P11 |
| --- | --- | --- |
| Host | Alamat peladen MySQL | `localhost` |
| Username | Nama pengguna MySQL | `root` |
| Password | Kata sandi pengguna MySQL | `""` (kosong, sesuai MySQL lokal Laragon) |
| Database | Nama basis data | `db_pwd_2611500062` |

Ketidaksesuaian salah satu parameter (misalnya nama basis data salah) menyebabkan koneksi gagal.

---

## D. Membuat dan Menguji Berkas Koneksi PHP-MySQL

### D.1. Membuat Berkas `koneksi.php`

Berkas baru `koneksi.php` dibuat di `pertemuan-11/`, sejajar dengan `index.php`. Berkas ini memisahkan konfigurasi dan proses koneksi dari halaman utama agar dapat dimuat ulang oleh berkas PHP lain.

**Pengujian:** `pertemuan-11/koneksi.php` ada dan berada di direktori yang sama dengan `index.php`. Hasil: **berhasil**.

### D.2. Menentukan Parameter Koneksi

Parameter koneksi ditulis di awal `koneksi.php`:

```php
<?php
// Konfigurasi koneksi ke basis data MySQL.
$host = "localhost";
$user = "root";
$password = "";
$database = "db_pwd_2611500062";
```

**Pengujian:** Keempat parameter diperiksa. Nama basis data `db_pwd_2611500062` sama dengan basis data P10 (B.3), dan `php -l koneksi.php` menghasilkan *No syntax errors detected*. Hasil: **sesuai**.

### D.3. Menggunakan `mysqli_report(MYSQLI_REPORT_OFF)`

Ditambahkan setelah deklarasi parameter:

```php
// Membuat koneksi PHP dengan MySQL menggunakan MySQLi.
mysqli_report(MYSQLI_REPORT_OFF);
```

Sejak PHP 8.1, MySQLi secara bawaan melempar *exception* saat terjadi kesalahan. `MYSQLI_REPORT_OFF` mematikan pelaporan otomatis tersebut, sehingga kegagalan diperiksa secara eksplisit dengan percabangan `if`.

**Pengujian:** Nama fungsi `mysqli_report` dan konstanta `MYSQLI_REPORT_OFF` ditulis benar, karena konstanta dikenali PHP (`int(0)`), dan baris ini berada setelah deklarasi parameter. `php -l` tidak menemukan galat. Hasil: **sesuai**.

### D.4. Membuat Koneksi Menggunakan `mysqli_connect()`

Isi lengkap `koneksi.php`:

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

- Urutan parameter `mysqli_connect()`: host, username, password, nama basis data. Hasilnya disimpan di `$koneksi`.
- `!$koneksi` bernilai benar jika koneksi gagal. `die()` lalu menghentikan proses PHP dan menampilkan pesan.

**Pengujian:** Urutan kode diperiksa (parameter, `mysqli_report()`, `mysqli_connect()`, pemeriksaan `if (!$koneksi)`), dan `php -l koneksi.php` menghasilkan *No syntax errors detected*. Hasil: **sesuai**.

### D.5. Memeriksa dan Menguji Keberhasilan Koneksi

Karena `koneksi.php` tidak menampilkan apa pun saat berhasil, dibuat berkas sementara `uji_koneksi.php`:

```php
<?php
require_once("koneksi.php");

echo "Koneksi ke basis data berhasil.";
```

Berkas dibuka di `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/uji_koneksi.php` dengan Apache dan MySQL aktif.

**Pengujian:** Halaman menampilkan **"Koneksi ke basis data berhasil."** Setelah pengujian, `uji_koneksi.php` **dihapus** sehingga tidak menjadi bagian artefak akhir (tidak ikut di-commit). Hasil: **berhasil**.

### D.6. Menguji Penanganan Kegagalan Koneksi

Nilai `$database` pada `koneksi.php` diubah sementara menjadi:

```php
$database = "db_tidak_tersedia";
```

lalu `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/koneksi.php` dibuka.

**Hasil aktual saat gagal:**

```
Warning: mysqli_connect(): (HY000/1049): Unknown database 'db_tidak_tersedia' in ...\pertemuan-11\koneksi.php on line 10
Koneksi ke basis data gagal.
```

- Pesan **"Koneksi ke basis data gagal."** muncul sesuai kode `die()`, dan proses PHP berhenti.
- Baris *Warning* berasal dari PHP sendiri karena `display_errors` aktif di lingkungan pengembangan Laragon. `MYSQLI_REPORT_OFF` hanya mematikan *exception* MySQLi, bukan peringatan PHP. Kode error `1049` menunjukkan basis data tidak ditemukan.

**Pemulihan:** `$database` dikembalikan menjadi `db_pwd_2611500062`, lalu `koneksi.php` diakses lagi. Hasilnya halaman kosong (0 byte, HTTP 200) tanpa pesan gagal, artinya koneksi berhasil. Hasil: **berhasil**.

### D.7. Mendokumentasikan Hasil dan Perkembangan Tahap Koneksi

Ringkasan tahap koneksi:

| Tahap | Hasil aktual |
| --- | --- |
| Pembuatan `koneksi.php` (D.1) | Berkas dibuat sejajar `index.php` |
| Parameter (D.2) | `localhost` / `root` / `""` / `db_pwd_2611500062` |
| Implementasi MySQLi (D.3–D.4) | `mysqli_report(MYSQLI_REPORT_OFF)`, `mysqli_connect()`, `if (!$koneksi) die(...)` |
| Uji berhasil (D.5) | *"Koneksi ke basis data berhasil."* |
| Uji gagal (D.6) | *"Koneksi ke basis data gagal."* (disertai Warning PHP 1049) |

**Pengujian:** `koneksi.php` berisi kode akhir dengan `$database = "db_pwd_2611500062"`, `uji_koneksi.php` sudah tidak ada di direktori, dan riwayat commit D.1–D.6 sudah di-push ke GitHub (`origin/main`). Hasil: **sesuai**.

---

## E. Mengintegrasikan Koneksi ke Halaman Utama

### E.1. Memuat Berkas `koneksi.php` Menggunakan `require_once()`

`require_once()` memuat berkas lain ke berkas PHP, sekaligus memastikan berkas itu ada dan hanya dimuat sekali dalam satu eksekusi. Jika berkas tidak ditemukan, terjadi *fatal error*. Penulisan yang akan dipakai:

```php
require_once("koneksi.php");
```

Path `koneksi.php` relatif terhadap direktori berkas pemanggil (`pertemuan-11/`).

**Pengujian:** Nama berkas `koneksi.php` sama persis dengan berkas yang ada di `pertemuan-11/` (huruf kecil, sejajar `index.php`). Hasil: **sesuai**.

### E.2. Mengintegrasikan Koneksi pada `index.php`

Bagian awal `pertemuan-11/index.php` diubah menjadi:

```php
<?php
#dimatikan pada P11
#session_start();

require_once("fungsi.php"); #Penggunaan require_once() memastikan berkas tersebut tersedia dan tidak dimuat berulang kali.
#P11
require_once("koneksi.php");
```

- `session_start()` dimatikan karena pada P11 hasil kontak akan diambil dari basis data, bukan dari session.
- `fungsi.php` memuat fungsi `bersihkan()` dan `tebal()`.
- `koneksi.php` membuat koneksi MySQL, sehingga `$koneksi` tersedia untuk kode berikutnya.

Bagian kode lain tetap seperti baseline.

**Pengujian:** `php -l index.php` menghasilkan *No syntax errors detected*. Kedua berkas dimuat dengan `require_once()` dan nama berkasnya benar. Hasil: **sesuai**.

### E.3. Memeriksa Ketersediaan Koneksi pada Halaman Utama

Alur eksekusi:

1. `index.php` baris 5 memuat `fungsi.php`.
2. `index.php` baris 7 memuat `koneksi.php`, yang langsung menjalankan `mysqli_connect()`.
3. Jika gagal, `die()` di `koneksi.php` (baris 13–15) menghentikan seluruh proses, sehingga kode `index.php` setelahnya tidak dijalankan.
4. Jika berhasil, eksekusi berlanjut dan `$koneksi` dapat dipakai `index.php`.

Pemeriksaan kegagalan cukup ditulis sekali di `koneksi.php`, tidak perlu diulang di `index.php`.

**Pengujian:** `require_once("koneksi.php")` (baris 7) berada sebelum kode yang membutuhkan `$koneksi`, dan pemeriksaan `if (!$koneksi)` hanya ada di `koneksi.php`. Hasil: **sesuai**.

### E.4. Menguji Integrasi PHP dengan MySQL

`koneksi.php` sudah memakai `db_pwd_2611500062`, lalu halaman utama dibuka di `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/`.

**Galat yang ditemukan:** Percobaan pertama menampilkan **halaman kosong** (HTTP 200, `Content-Length: 0`).

- **Penyebab:** di `pertemuan-11/` ada berkas placeholder `index.html` berukuran 0 byte (dari struktur awal repositori). Konfigurasi Apache Laragon `DirectoryIndex index.html index.php` mendahulukan `index.html`, sehingga `index.php` tidak pernah dijalankan saat alamat folder dibuka.
- **Perbaikan:** placeholder kosong `pertemuan-11/index.html` dihapus (`git rm`). Struktur direktori P11 di modul memang tidak memuat `index.html`.

**Pengujian setelah perbaikan:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Respons alamat folder `/pertemuan-11/` | HTTP 200, `Content-Length: 5047`, `<title>Profil Mahasiswa</title>` |
| 2 | Pesan *"Koneksi ke basis data gagal."* | Tidak muncul |
| 3 | Pesan Warning/Fatal/Notice PHP | Tidak ada |
| 4 | Bagian halaman | `home`, `about`, `contact`, dan footer *© 2026 Ringo Zareka Ramadan [2611500062]* tampil |

Hasil: **berhasil**. Koneksi berjalan dan eksekusi berlanjut setelah `require_once("koneksi.php")`.

### E.5. Mendokumentasikan Hasil dan Perkembangan Tahap Integrasi

| Perubahan | Keterangan |
| --- | --- |
| `index.php` | `session_start()` dimatikan, ditambah `require_once("koneksi.php");` setelah `fungsi.php` |
| `index.html` (placeholder kosong) | Dihapus dari `pertemuan-11/` karena menutupi `index.php` |
| `koneksi.php` | Tetap: `localhost` / `root` / `""` / `db_pwd_2611500062` |

Alur pemuatan: `index.php` → `fungsi.php` → `koneksi.php` (koneksi dibuat dan diperiksa) → kode halaman.

**Pengujian:** `index.php` memuat `koneksi.php`, halaman utama dapat diakses tanpa pesan gagal, dan seluruh commit tahap E sudah di-push ke GitHub. Hasil: **sesuai**.

---

## F. Mengambil Data dari Basis Data Menggunakan Operasi READ

### F.1. Mengenal Perintah SQL `SELECT`

```sql
SELECT * FROM tbl_kontak_2611500062;
```

- `SELECT` mengambil data.
- `*` berarti seluruh kolom.
- `FROM` menentukan tabel sumber data.
- `tbl_kontak_2611500062` adalah tabel kontak saya.

### F.2. Menentukan Kueri `SELECT` pada Tabel Kontak

Ditambahkan pada `index.php` setelah `require_once("koneksi.php");`:

```php
// P11: Mengambil data kontak dari basis data menggunakan operasi READ.
$sql = "SELECT * FROM tbl_kontak_2611500062";
```

**Pengujian:** NIM pada nama tabel sudah diganti (`tbl_kontak_2611500062`). Tabel tersebut tersedia di `db_pwd_2611500062` (`SHOW TABLES LIKE 'tbl_kontak_2611500062'` mengembalikan 1 baris, sama dengan yang tampil di phpMyAdmin pada B.3). `php -l` tidak menemukan galat. Hasil: **sesuai**.

### F.3. Menjalankan Kueri Menggunakan `mysqli_query()`

Ditambahkan setelah deklarasi `$sql`:

```php
$hasil = mysqli_query($koneksi, $sql);
```

`mysqli_query()` menerima koneksi (`$koneksi` dari `koneksi.php`) dan perintah SQL (`$sql`). Untuk `SELECT` yang berhasil, hasilnya berupa objek `mysqli_result` yang disimpan di `$hasil`. Jika gagal, nilainya `false`.

**Pengujian:** `mysqli_query()` memakai `$koneksi` dan `$sql` yang sudah didefinisikan sebelumnya. `php -l` tidak menemukan galat, dan halaman tetap tampil (HTTP 200) tanpa Warning atau Fatal error. Hasil: **sesuai**.

### F.4. Memeriksa dan Menguji Keberhasilan Kueri `SELECT`

Ditambahkan setelah `mysqli_query()`:

```php
// P11: Memeriksa keberhasilan kueri SELECT.
if (!$hasil) {
	die("Kueri SELECT gagal dijalankan.");
}
```

**Pengujian:**

| Kondisi | Langkah | Hasil aktual |
| --- | --- | --- |
| Kueri gagal | `$sql` diubah sementara menjadi `SELECT * FROM tbl_tabel_tidak_tersedia`, lalu `/pertemuan-11/` dibuka | Halaman hanya menampilkan **"Kueri SELECT gagal dijalankan."** (tanpa Warning, karena `MYSQLI_REPORT_OFF` membuat `mysqli_query()` mengembalikan `false`) |
| Kueri berhasil | Nama tabel dikembalikan menjadi `tbl_kontak_2611500062` | Halaman *Profil Mahasiswa* tampil normal (HTTP 200), tanpa pesan gagal |

Hasil: **berhasil**.

### F.5. Mengambil Hasil Kueri Menggunakan `mysqli_fetch_assoc()`

Ditambahkan setelah pemeriksaan kueri:

```php
// P11: Mengambil hasil kueri sebagai larik asosiatif.
$dataKontak = [];
while ($baris = mysqli_fetch_assoc($hasil)) {
	$dataKontak[] = $baris;
}
```

- `$dataKontak` adalah larik penampung seluruh data kontak.
- `mysqli_fetch_assoc($hasil)` mengambil **satu baris** sebagai larik asosiatif (kunci = nama kolom). Nilainya `null` jika baris sudah habis.
- `while` terus berulang selama masih ada baris.
- `$dataKontak[] = $baris;` menambahkan setiap baris ke akhir larik.

**Pengujian:** `php -l` tidak menemukan galat, dan halaman tetap tampil (HTTP 200) tanpa Warning atau Fatal error. Isi larik diamati pada F.6. Hasil: **sesuai**.

### F.6. Memeriksa Hasil Pengambilan Data

Pemeriksaan sementara ditambahkan setelah perulangan `while`:

```php
// P11: Pengujian sementara hasil pengambilan data.
echo "<pre>";
var_dump($dataKontak);
echo "</pre>";
```

Keluaran aktual (diringkas):

```
array(3) {
  [0]=> array(9) {
    ["id"]=> string(1) "1"
    ["nama"]=> string(12) "Budi Santoso"
    ["email"]=> string(16) "budi@example.com"
    ["semester"]=> string(1) "3"
    ["tanggal"]=> string(10) "2026-11-20"
    ["jenis_pesan"]=> string(5) "saran"
    ["minat"]=> string(9) "HTML, CSS"
    ["prodi"]=> string(2) "SI"
    ["pesan"]=> string(35) "Mohon tambahkan contoh latihan CSS."
  }
  [1]=> array(9) { ["id"]=> "2", ["nama"]=> "Citra Lestari", ... }
  [2]=> array(9) { ["id"]=> "3", ["nama"]=> "Andi Pratama", ... }
}
```

**Pengujian:**

| Pemeriksaan | Hasil |
| --- | --- |
| Jumlah data | `array(3)`, sama dengan jumlah baris di tabel |
| Struktur setiap baris | `array(9)` dengan kunci `id`, `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, `pesan`, sesuai nama kolom |
| Tipe nilai | Semua nilai dikembalikan MySQLi sebagai `string`, termasuk `id` dan `semester` |

Setelah diperiksa, kode `var_dump()` **dijadikan komentar** (`/* ... */`) sehingga tidak lagi tampil di halaman (jumlah `<pre>` pada keluaran = 0). Hasil: **sesuai**.

---

## G. Menampilkan Data Basis Data pada Halaman Web

### G.1. Menggantikan Penyajian Data Session dengan Data Basis Data

Pada P10, bagian hasil kontak menampilkan `$_SESSION["form_data"]` (blok `<?php if (isset($_SESSION["form_data"])): ?>` beserta `$labelMap`). Pada P11, seluruh blok tersebut **diganti** dengan penyajian data dari `$dataKontak`. Elemen `<article id="hasilKontak" class="submission-result" aria-live="polite">` dipertahankan sebagai wadah, dan judulnya diubah menjadi **Data Kontak dari Basis Data**.

### G.2. Menampilkan Data Menggunakan Perulangan `foreach`

```php
<article id="hasilKontak" class="submission-result" aria-live="polite">
	<h3>Data Kontak dari Basis Data</h3>
	<?php foreach ($dataKontak as $data): ?>
		<section>
			<!-- Data kontak ditampilkan di sini. -->
		</section>
	<?php endforeach; ?>
</article>
```

Setiap `$data` adalah satu baris data kontak dari basis data.

**Pengujian:** `php -l` tidak menemukan galat. Keluaran halaman di dalam `#hasilKontak` berisi **3 elemen `<section>`**, sesuai 3 data di tabel. Bagian session P10 tidak lagi tampil. Hasil: **sesuai**.

### G.3. Menampilkan dan Mengamankan Atribut Data

Di dalam `<section>` pada perulangan `foreach` ditambahkan:

```php
<p><strong>ID:</strong> <?= bersihkan($data["id"]); ?></p>
<p><strong>Nama:</strong> <?= bersihkan($data["nama"]); ?></p>
<p><strong>Email:</strong> <?= bersihkan($data["email"]); ?></p>
<p><strong>Semester:</strong> <?= bersihkan($data["semester"]); ?></p>
<p><strong>Tanggal Kunjungan:</strong> <?= bersihkan($data["tanggal"]); ?></p>
<p><strong>Jenis Pesan:</strong> <?= bersihkan($data["jenis_pesan"]); ?></p>
<p><strong>Topik yang Diminati:</strong> <?= bersihkan($data["minat"]); ?></p>
<p><strong>Program Studi:</strong> <?= bersihkan($data["prodi"]); ?></p>
<p><strong>Pesan:</strong> <?= nl2br(bersihkan($data["pesan"])); ?></p>
```

- Indeks larik sama dengan nama kolom tabel.
- `bersihkan()` menjalankan `htmlspecialchars()`, sehingga karakter seperti `<`, `>`, dan `"` diubah menjadi entitas HTML (mencegah XSS).
- `nl2br()` dipakai **setelah** `bersihkan()` pada `pesan`, sehingga baris baru menjadi `<br />`, sementara tag lain tetap aman.

**Pengujian keamanan (data uji sementara):** Satu baris uji dimasukkan sementara (`id` 4) dengan `nama` = `<b>Uji XSS</b>` dan `pesan` berisi baris baru serta `<script>alert(1)</script>`. Keluaran HTML aktual:

```html
<p><strong>Nama:</strong> &lt;b&gt;Uji XSS&lt;/b&gt;</p>
<p><strong>Pesan:</strong> Baris pertama<br />
Baris kedua &lt;script&gt;alert(1)&lt;/script&gt;</p>
```

Tag HTML tampil sebagai teks (tidak dijalankan), tidak ada `<script>` mentah di keluaran, dan pergantian baris tampil sebagai `<br />`. Seluruh 9 atribut dari 4 baris tampil. Baris uji kemudian dihapus (`DELETE ... WHERE id=4`, `AUTO_INCREMENT` dikembalikan ke 4), sehingga tabel kembali berisi 3 data awal. Hasil: **berhasil**.

### G.4. Menangani Kondisi Ketika Data Tidak Tersedia

Perulangan dibungkus percabangan `if-else` dengan `count()`:

```php
<?php if (count($dataKontak) > 0): ?>
	<!-- Perulangan foreach untuk menampilkan data kontak. -->
	<?php foreach ($dataKontak as $data): ?>
		<section> ... </section>
	<?php endforeach; ?>
<?php else: ?>
	<p>Belum ada data kontak yang tersimpan.</p>
<?php endif; ?>
```

`foreach` hanya dijalankan jika `$dataKontak` berisi data. Jika kosong, halaman menampilkan pesan *"Belum ada data kontak yang tersimpan."*

**Pengujian:** `php -l index.php` menghasilkan *No syntax errors detected*. Pengujian tampilan dengan dan tanpa data dilakukan pada G.5. Hasil: **sesuai**.

### G.5. Menguji Penyajian Data dan Kondisi Ketika Tidak Ada Data Kontak

| No. | Langkah | Hasil aktual |
| --- | --- | --- |
| 1 | Memastikan `tbl_kontak_2611500062` memiliki data | 3 data (id 1–3) |
| 2–3 | Membuka `/pertemuan-11/` | Bagian **Data Kontak dari Basis Data** menampilkan 3 data: Budi Santoso, Citra Lestari, Andi Pratama |
| 4 | Memeriksa nilai setiap atribut | Semua 9 atribut sama dengan isi tabel (contoh: `id` 1, `budi@example.com`, semester 3, `2026-11-20`, `saran`, `HTML, CSS`, `SI`). Pesan dengan baris baru tampil sebagai `<br />` (diuji pada G.3) |
| 5 | Mengosongkan tabel lewat phpMyAdmin (tab **SQL**: `TRUNCATE TABLE tbl_kontak_2611500062;`), struktur tidak dihapus | `COUNT(*)` = 0, dan `DESCRIBE` masih menampilkan 9 kolom |
| 6 | Membuka halaman lagi | Muncul **"Belum ada data kontak yang tersimpan."**, dengan 0 elemen `<section>` data |
| 7 | Memasukkan kembali data awal lewat tab **SQL** phpMyAdmin (`INSERT INTO ... VALUES (1,...),(2,...),(3,...)`) | phpMyAdmin: *"3 rows inserted."* Halaman kembali menampilkan 3 data, dan `AUTO_INCREMENT` = 4 |

Hasil: **berhasil**. Data dari basis data tampil dengan benar, dan kondisi tanpa data ditangani.

---

## H. Mengekspor Basis Data dan Tabel Praktikum

### H.1. Mengekspor Basis Data melalui phpMyAdmin

Langkah: buka `http://localhost/phpmyadmin`, pilih `db_pwd_2611500062`, buka tab **Export**, pilih metode **Quick** dan format **SQL**, lalu klik **Export**. phpMyAdmin mengirim berkas `db_pwd_2611500062.sql` (header `Content-Disposition: attachment; filename="db_pwd_2611500062.sql"`).

### H.2. Memeriksa dan Menempatkan Berkas Ekspor

Berkas hasil ekspor menimpa `pertemuan-11/db_pwd_2611500062.sql`. Struktur akhir:

```
pertemuan-11/
├── index.php
├── fungsi.php
├── koneksi.php
├── script.js
├── style.css
├── README.md
├── db_pwd_2611500062.sql
└── img/
    └── foto-profil.png
```

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Perintah `CREATE TABLE tbl_kontak_2611500062` | Ada di baris 30, dengan 9 atribut |
| 2 | Perintah `INSERT INTO` berisi data kontak | Ada di baris 46, dengan 3 data (Budi Santoso, Citra Lestari, Andi Pratama) |
| 3 | Lokasi berkas | `pertemuan-11/db_pwd_2611500062.sql` |
| 4 | Perbedaan dengan berkas baseline P10 | Hanya baris komentar `Generation Time`, karena data sudah dipulihkan persis seperti semula pada G.5 |
| 5 | Uji impor ulang ke basis data sementara `tmp_cek_p11` | `CHECKSUM TABLE` sama dengan tabel asli (`16981302`). Basis data sementara kemudian dihapus |

Hasil: **berhasil**.

---

## I. Penugasan Pertemuan 11 – Pengujian Hasil Akhir

| No. | Ketentuan hasil akhir | Pemeriksaan aktual | Hasil |
| --- | --- | --- | --- |
| 1 | Koneksi PHP–MySQL dengan MySQLi melalui `koneksi.php` | `koneksi.php` memakai `mysqli_report(MYSQLI_REPORT_OFF)`, `mysqli_connect()`, dan `die()` saat gagal. Uji berhasil dan gagal sudah dilakukan (D.5–D.6) | Sesuai |
| 2 | Pengambilan data dengan `SELECT` | `$sql = "SELECT * FROM tbl_kontak_2611500062"` dijalankan dengan `mysqli_query()`, dan kegagalan kueri ditangani (F.4) | Sesuai |
| 3 | Pengolahan hasil dengan `mysqli_fetch_assoc()` dan larik | `while` mengisi `$dataKontak`, `var_dump` menunjukkan `array(3)` × `array(9)` (F.6) | Sesuai |
| 4 | Penyajian data dengan `foreach` | Halaman menampilkan 3 `<section>` data kontak | Sesuai |
| 5 | Pengamanan keluaran dengan `bersihkan()` | Seluruh atribut memakai `bersihkan()`, dan uji `<script>` tampil sebagai teks (G.3) | Sesuai |
| 6 | Penanganan data kosong | Tabel dikosongkan, lalu muncul *"Belum ada data kontak yang tersimpan."* (G.5) | Sesuai |
| 7 | Pemeriksaan sintaks | `php -l` untuk `index.php`, `koneksi.php`, `fungsi.php`: *No syntax errors detected* | Sesuai |
| 8 | Halaman akhir tanpa galat | `/pertemuan-11/` HTTP 200, tanpa Warning/Fatal/Notice. Kiriman formulir (POST) dialihkan `302` ke `index.php#contact` tanpa galat | Sesuai |
| 9 | Berkas sementara dibersihkan | `uji_koneksi.php` tidak ada, dan `var_dump()` dijadikan komentar | Sesuai |
| 10 | Artefak P10 tidak berubah | `git diff` pada `pertemuan-10/` sejak awal P11 kosong | Sesuai |
| 11 | Git/GitHub bertahap | Setiap subbagian di-commit dan di-push ke `origin/main` | Sesuai |

### Cara Menjalankan

1. Jalankan Laragon, klik **Start All**.
2. Pastikan basis data `db_pwd_2611500062` ada di phpMyAdmin. Jika belum, buat basis data tersebut lalu **Import** `pertemuan-11/db_pwd_2611500062.sql`.
3. Buka `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-11/`, lalu lihat bagian **Kontak > Data Kontak dari Basis Data**.

Catatan batas P11: formulir Kontak belum menyimpan data ke basis data (operasi `INSERT` dari PHP dibahas pada pertemuan berikutnya).
