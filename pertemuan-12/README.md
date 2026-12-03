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

### B.3. Memeriksa Ketersediaan Basis Data dan Tabel Kontak

Pemeriksaan dilakukan melalui phpMyAdmin (`root`, tanpa password).

| No. | Atribut | Tipe Data | Ketentuan |
| --- | --- | --- | --- |
| 1 | `id` | int | PRIMARY KEY, AUTO_INCREMENT |
| 2 | `nama` | varchar(50) | - |
| 3 | `email` | varchar(255) | - |
| 4 | `semester` | tinyint | - |
| 5 | `tanggal` | date | - |
| 6 | `jenis_pesan` | varchar(20) | - |
| 7 | `minat` | varchar(50) | - |
| 8 | `prodi` | varchar(2) | - |
| 9 | `pesan` | varchar(300) | - |

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Basis data `db_pwd_2611500062` dan tabel `tbl_kontak_2611500062` tersedia | Berhasil |
| 2 | Tab **Structure**: 9 kolom sesuai tabel di atas | Sesuai |
| 3 | `id` memiliki indeks `PRIMARY` (BTREE) dan Extra `AUTO_INCREMENT` | Sesuai. Nilai `AUTO_INCREMENT` berikutnya = 4 |
| 4 | Tab **Browse** menampilkan data | Berhasil, 3 data (Budi Santoso, Citra Lestari, Andi Pratama) |

---

## C. Memahami Konsep Operasi CREATE dan MySQLi Prepared Statement

### C.1. Operasi CREATE dan Alur Penyimpanan Data

CREATE adalah operasi untuk menambahkan *record* baru ke tabel. Alur pada P12:

```
Pengguna mengisi formulir ─POST─> PHP mengambil data ─> normalisasi (trim, is_string)
  ─> validasi sisi peladen ──gagal──> simpan pesan error + old input ke session ─┐
                           └─lolos──> INSERT dengan prepared statement ──────────┤
                                                                                 ▼
                    redirect (PRG) ke index.php#contact ─GET─> tampilkan pesan + data (READ)
```

Data tidak langsung disimpan hanya karena formulir dikirim. Data harus lolos validasi lebih dulu.

### C.2. Risiko Injeksi SQL

Kueri yang menggabungkan masukan pengguna secara langsung, misalnya:

```php
$sql = "INSERT INTO tbl_kontak_2611500062 (nama) VALUES ('$nama')";
```

berisiko **SQL injection**. Jika `$nama` berisi tanda kutip `'` atau potongan SQL, susunan kueri bisa berubah. Karena itu, masukan pengguna tidak digabungkan langsung ke teks SQL.

### C.3. Peran MySQLi Prepared Statement

| Fungsi | Kegunaan |
| --- | --- |
| `mysqli_prepare()` | Menyiapkan perintah SQL dengan placeholder |
| `mysqli_stmt_bind_param()` | Mengikat nilai variabel ke placeholder |
| `mysqli_stmt_execute()` | Menjalankan statement dengan nilai yang telah diikat |
| `mysqli_stmt_close()` | Menutup statement |

Struktur SQL dikirim terpisah dari nilai parameter, sehingga nilai masukan tidak pernah dianggap bagian dari perintah SQL.

### C.4. Placeholder dan Binding Parameter

```sql
INSERT INTO tbl_kontak_2611500062
(nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan)
VALUES (?, ?, ?, ?, ?, ?, ?, ?)
```

Delapan `?` adalah placeholder untuk 8 nilai formulir. `id` tidak disertakan karena dibuat oleh `AUTO_INCREMENT`. Karakter tipe untuk `mysqli_stmt_bind_param()`:

| Karakter | Tipe | Keterangan |
| --- | --- | --- |
| `i` | Integer | Bilangan bulat |
| `d` | Double | Bilangan desimal |
| `s` | String | Teks |
| `b` | Blob | Data biner |

Urutan karakter tipe harus sama dengan urutan placeholder dan variabel. Untuk P12, tipenya `"ssisssss"` (semester = `i`, sisanya `s`).

---

## D. Menyiapkan Pemrosesan dan Validasi Data Formulir

### D.1. Mengaktifkan Session pada Halaman Utama

Bagian awal `index.php` diubah menjadi:

```php
<?php
session_start(); # P12
require_once("fungsi.php");
require_once("koneksi.php"); # P11
```

`session_start()` yang dimatikan pada P11 diaktifkan kembali karena P12 memakai session untuk pesan kesalahan, pesan berhasil, dan old input setelah redirect.

**Pengujian:** `session_start()` berada di baris 2, sebelum `require_once` dan sebelum keluaran HTML. `php -l` tidak menemukan galat. Respons halaman mengirim header `Set-Cookie: PHPSESSID=...`, artinya session aktif, dan tidak ada peringatan *headers already sent*. Hasil: **sesuai**.

### D.2. Memahami Pengiriman Data Formulir Menggunakan POST

Blok pemrosesan P9 (yang menyimpan `$_SESSION["form_data"]`) diganti dengan kerangka P12:

```php
// P12: Mengambil dan memvalidasi data formulir.
$errors = [];
if ($_SERVER["REQUEST_METHOD"] === "POST") {
	// Pemrosesan data formulir dilakukan di dalam blok ini.

	// Mengarahkan kembali browser ke halaman GET.
	header("Location: index.php#contact");
	exit;
}
```

- `$_SERVER["REQUEST_METHOD"]` berisi metode HTTP permintaan.
- `=== "POST"` memastikan pemrosesan hanya terjadi saat formulir dikirim.
- `$errors` menampung pesan kesalahan validasi.

**Pengujian:**

| Permintaan | Hasil aktual |
| --- | --- |
| GET `/pertemuan-12/` (membuka halaman) | HTTP 200, halaman tampil penuh, blok POST tidak dijalankan |
| POST ke `index.php` (`curl -X POST`) | HTTP **302 Found**, `Location: index.php#contact`, artinya blok POST dijalankan |
| Klik **Kirim** di peramban dengan data valid | Peramban berpindah ke `index.php#contact` lewat redirect |

Hasil: **sesuai**.

### D.3. Mengambil dan Menormalisasi Data Formulir

Di dalam blok POST ditambahkan pengambilan 7 data teks dengan pola yang sama untuk `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `prodi`, dan `pesan`:

```php
// Mengambil data teks dari formulir.
$nama = is_string($_POST["nama"] ?? null)
	? trim($_POST["nama"])
	: "";
```

- `?? null` memberi nilai pengganti jika elemen tidak dikirim.
- `is_string()` memastikan nilainya teks. Jika penyerang mengirim larik (misalnya `nama[]=x`), nilainya menjadi `""`.
- `trim()` membuang spasi di awal dan akhir.

**Pengujian (hasil aktual):**

| Masukan `$_POST["nama"]` | Hasil `$nama` |
| --- | --- |
| `"   Budi Santoso   "` (spasi di awal/akhir) | `"Budi Santoso"` |
| `["a@b.c"]` (larik, bukan teks) | `""` |
| tidak dikirim | `""` |

Ekspresi diuji dengan PHP CLI menggunakan kode yang sama. Pengiriman POST berisi larik (`nama[]=x&email[]=y`) ke halaman tidak menghasilkan Warning/Fatal (HTTP 302). Bukti trim pada data tersimpan diperiksa lagi pada E.6. Hasil: **sesuai**.

### D.4. Menerapkan Validasi Sisi Peladen

Setelah pengambilan data, ditambahkan 7 aturan validasi. Setiap pelanggaran menambahkan pesan ke `$errors`:

| Data | Aturan | Kode utama | Pesan |
| --- | --- | --- | --- |
| `nama` | 3–50 karakter | `strlen($nama) < 3 \|\| strlen($nama) > 50` | Nama harus diisi 3 sampai 50 karakter. |
| `email` | format email | `filter_var($email, FILTER_VALIDATE_EMAIL)` | Alamat email tidak valid. |
| `semester` | bilangan bulat 1–14 | `filter_var($semesterForm, FILTER_VALIDATE_INT)`, hasilnya disimpan di `$semesterValid` | Semester harus berupa angka 1 sampai 14. |
| `tanggal` | format `YYYY-MM-DD` dan tanggal nyata | `preg_match('/^\d{4}-\d{2}-\d{2}$/')` + `checkdate()` | Tanggal kunjungan tidak valid. |
| `jenis_pesan` | `pertanyaan` / `saran` | `in_array(..., true)` | Jenis pesan tidak valid. |
| `prodi` | `SI` / `TI` | `in_array(..., true)` | Program studi tidak valid. |
| `pesan` | wajib, maks. 300 | `$pesan === "" \|\| strlen($pesan) > 300` | Pesan harus diisi dan maksimal 300 karakter. |

**Pengujian (hasil aktual):** Potongan kode validasi dari `index.php` dijalankan dengan PHP CLI memakai satu data valid sebagai dasar, lalu satu nilai diubah per kasus:

| Kasus | Hasil `$errors` |
| --- | --- |
| Semua valid (Dewi Anggraini, dewi@example.com, 4, 2026-12-02, saran, SI, "Halo") | *(tidak ada error)* |
| nama `Ab` / nama 51 karakter | Nama harus diisi 3 sampai 50 karakter. |
| email `dewi@` | Alamat email tidak valid. |
| semester `0` / `15` / `2.5` | Semester harus berupa angka 1 sampai 14. |
| tanggal `2026-02-30` (tidak ada) / `02-12-2026` (format salah) | Tanggal kunjungan tidak valid. |
| jenis_pesan `keluhan` | Jenis pesan tidak valid. |
| prodi `MI` | Program studi tidak valid. |
| pesan hanya spasi (jadi kosong setelah `trim`) / 301 karakter | Pesan harus diisi dan maksimal 300 karakter. |

Pengujian melalui halaman web (POST) dilakukan pada D.6. Hasil: **sesuai**.

### D.5. Mengolah Pilihan Checkbox dan Menyiapkan Nilai Data

```php
// Mengambil data checkbox.
$minatInput = $_POST["minat"] ?? [];
$minatValid = [];

if (is_array($minatInput)) {
	foreach ($minatInput as $pilihan) {
		if (is_string($pilihan) && in_array($pilihan, ["HTML", "CSS"], true)) {
			$minatValid[] = $pilihan;
		}
	}
}

// Validasi topik yang diminati.
if (count($minatValid) === 0) {
	$errors[] = "Pilih minimal satu topik yang diminati.";
}

// Menggabungkan pilihan minat menjadi satu teks.
$minat = implode(", ", $minatValid);
```

Hanya nilai `HTML` atau `CSS` yang diterima. Nilai lain dibuang, lalu pilihan yang valid digabung menjadi teks untuk kolom `minat` (sesuai representasi P10). Kode `implode()` akan dipindah ke cabang "lolos validasi" pada E.1.

**Pengujian (hasil aktual):**

| Pilihan dikirim | `$minatValid` | `$minat` / pesan |
| --- | --- | --- |
| `HTML` (satu topik) | `["HTML"]` | `"HTML"` |
| `CSS` (satu topik) | `["CSS"]` | `"CSS"` |
| `HTML` + `CSS` (dua topik) | `["HTML","CSS"]` | `"HTML, CSS"` |
| tidak ada yang dipilih | `[]` | *Pilih minimal satu topik yang diminati.* |
| `JS` (nilai asing) | `[]` | *Pilih minimal satu topik yang diminati.* |
| `HTML`, `JS`, `["x"]`, `CSS` (campuran) | `["HTML","CSS"]` | `"HTML, CSS"` (nilai asing dan larik bersarang dibuang) |

`php -l` tidak menemukan galat. Hasil: **sesuai**.

### D.6. Menguji Validasi dan Normalisasi Data Formulir

Agar pesan PHP dapat diamati di halaman, ditambahkan:

- penyimpanan `$oldInput`, lalu jika `count($errors) > 0` maka `$_SESSION["form_errors"]` dan `$_SESSION["old_input"]` diisi (jika tidak ada error, data siap untuk INSERT pada Bagian E);
- setelah redirect (GET), pesan diambil dari session lalu dihapus (`unset`), dan ditampilkan sebagai daftar `<ul class="form-feedback-error">` di atas formulir. Kode ini dijelaskan lebih lanjut pada Bagian F.

Validasi JavaScript (`script.js`) memblokir pengiriman data tidak valid. Untuk menguji PHP secara langsung, atribut formulir **diubah sementara** menjadi `data-validation="nonaktif"`, lalu **dikembalikan** ke `data-validation="contact"` setelah pengujian.

**Pengujian melalui peramban (hasil aktual):**

| No. | Masukan | Pesan yang tampil setelah redirect ke `index.php#contact` |
| --- | --- | --- |
| 1 | nama `Ab`, email `dewi@`, semester `20`, tanggal kosong, jenis pesan & minat tidak dipilih, prodi kosong, pesan hanya spasi | 8 pesan: *Nama harus diisi 3 sampai 50 karakter.* · *Alamat email tidak valid.* · *Semester harus berupa angka 1 sampai 14.* · *Tanggal kunjungan tidak valid.* · *Jenis pesan tidak valid.* · *Pilih minimal satu topik yang diminati.* · *Program studi tidak valid.* · *Pesan harus diisi dan maksimal 300 karakter.* |
| 2 | nama `  Dewi Anggraini  ` (berspasi), email `dewi.example.com`, semester `0`, sisanya valid | Hanya 2 pesan: *Alamat email tidak valid.* · *Semester harus berupa angka 1 sampai 14.* Nama berspasi lolos karena sudah di-`trim` |
| 3 | Semua valid (Dewi Anggraini, dewi@example.com, 4, 2026-12-02, saran, HTML, SI, pesan) | Tidak ada pesan kesalahan. Belum ada INSERT, jumlah data tetap 3 |

Atribut formulir sudah kembali menjadi `data-validation="contact"`, dan `php -l` tidak menemukan galat. Hasil: **sesuai**. PHP tetap memvalidasi data meskipun validasi JavaScript dilewati.

---

## E. Mengimplementasikan Penyimpanan Data Menggunakan MySQLi Prepared Statement

### E.1. Menentukan Kueri INSERT pada Tabel Kontak

Pada cabang `else` (semua data lolos validasi), setelah `implode()`, ditambahkan:

```php
// Menyiapkan kueri INSERT.
$sqlInsert = "INSERT INTO tbl_kontak_2611500062
	(nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan)
	VALUES (?, ?, ?, ?, ?, ?, ?, ?)";
```

**Pengujian:** Nama tabel `tbl_kontak_2611500062` dan 8 kolom (`nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan`) sama dengan struktur di phpMyAdmin, tanpa `id` karena `AUTO_INCREMENT`. Ada **8 placeholder** `?` untuk 8 kolom. Kueri yang sama berhasil di-`PREPARE` langsung di MySQL (*prepare OK*), dan `php -l` tidak menemukan galat. Hasil: **sesuai**.

### E.2. Menyiapkan Statement Menggunakan `mysqli_prepare()`

```php
$stmt = mysqli_prepare($koneksi, $sqlInsert);

if ($stmt) {
	// Pengikatan parameter dan eksekusi statement.
} else {
	$_SESSION["form_errors"] = [
		"Kueri penyimpanan data gagal disiapkan."
	];

	$_SESSION["old_input"] = $oldInput;
	unset($_SESSION["status_validasi"]);
}
```

`mysqli_prepare()` memakai `$koneksi` (dari `koneksi.php`) dan `$sqlInsert`. Karena `MYSQLI_REPORT_OFF`, kegagalan menghasilkan `false` dan ditangani pada cabang `else`.

**Pengujian (hasil aktual, POST data valid lalu GET):**

| Kondisi | Hasil |
| --- | --- |
| Nama tabel di `$sqlInsert` diubah **sementara** menjadi `tbl_tidak_ada` | Halaman menampilkan *"Kueri penyimpanan data gagal disiapkan."* |
| Nama tabel dikembalikan ke `tbl_kontak_2611500062` | Tidak ada pesan gagal. Statement berhasil disiapkan (belum dieksekusi, jumlah data tetap 3) |

Hasil: **sesuai**.

### E.3. Mengikat Parameter Menggunakan `mysqli_stmt_bind_param()`

Di dalam `if ($stmt)`:

```php
// Mengikat nilai ke parameter kueri.
mysqli_stmt_bind_param(
	$stmt,
	"ssisssss",
	$nama,
	$email,
	$semesterValid,
	$tanggal,
	$jenisPesan,
	$minat,
	$prodi,
	$pesan
);
```

| Posisi | Kolom | Variabel | Tipe |
| --- | --- | --- | --- |
| 1 | nama | `$nama` | `s` |
| 2 | email | `$email` | `s` |
| 3 | semester | `$semesterValid` (hasil `FILTER_VALIDATE_INT`) | `i` |
| 4 | tanggal | `$tanggal` | `s` |
| 5 | jenis_pesan | `$jenisPesan` | `s` |
| 6 | minat | `$minat` (hasil `implode`) | `s` |
| 7 | prodi | `$prodi` | `s` |
| 8 | pesan | `$pesan` | `s` |

**Pengujian:** String tipe `"ssisssss"` panjangnya 8, sama dengan 8 variabel dan 8 placeholder. Karakter ke-3 adalah `i` untuk semester, dan urutan variabel sama dengan urutan kolom INSERT. POST data valid menghasilkan HTTP 302 tanpa Warning/ArgumentCountError (jumlah tipe dan variabel cocok). Hasil: **sesuai**.

### E.4. Menjalankan Kueri Menggunakan `mysqli_stmt_execute()`

Setelah `mysqli_stmt_bind_param()`:

```php
// Menjalankan kueri INSERT.
if (mysqli_stmt_execute($stmt)) {
	$_SESSION["status_validasi"] =
		"Data berhasil disimpan ke database.";

	unset($_SESSION["form_errors"]);
	unset($_SESSION["old_input"]);
} else {
	$_SESSION["form_errors"] = [
		"Data gagal disimpan ke database."
	];

	$_SESSION["old_input"] = $oldInput;
	unset($_SESSION["status_validasi"]);
}
```

| Hasil eksekusi | Penanganan session |
| --- | --- |
| Berhasil (`true`) | Pesan berhasil disimpan, error dan old input dihapus |
| Gagal (`false`) | Pesan gagal disimpan, old input dipertahankan, status berhasil dihapus |

**Pengujian:** Hasil `mysqli_stmt_execute()` diperiksa dengan `if`, dan kedua cabang memiliki penanganan session sesuai tabel di atas. `php -l` tidak menemukan galat. Pengujian penyimpanan nyata dilakukan pada E.6 setelah statement ditutup (E.5). Hasil: **sesuai**.

### E.5. Memeriksa Hasil Eksekusi dan Menutup Statement

Setelah blok `if (mysqli_stmt_execute($stmt)) { ... } else { ... }`, masih di dalam `if ($stmt)`:

```php
// Menutup statement setelah hasil eksekusi diperiksa.
mysqli_stmt_close($stmt);
```

Urutan alur di dalam `if ($stmt)` sekarang:

1. `mysqli_stmt_bind_param()` mengikat 8 nilai ke placeholder.
2. `mysqli_stmt_execute()` menjalankan INSERT.
3. Hasil eksekusi diperiksa (cabang berhasil / gagal mengisi session).
4. `mysqli_stmt_close($stmt)` melepaskan sumber daya statement.

**Pengujian:** `mysqli_stmt_close($stmt)` berada setelah pemeriksaan hasil eksekusi dan di dalam `if ($stmt)`, sehingga hanya dipanggil ketika statement berhasil disiapkan, dan tidak dipanggil sebelum kueri dijalankan. Cabang `else` (persiapan gagal) tidak memanggil `mysqli_stmt_close()` karena `$stmt` bernilai `false`. `php -l index.php` tidak menemukan galat sintaks. Hasil: **sesuai**.

### E.6. Menguji Penyimpanan Data dan Penanganan Kegagalan INSERT

Langkah pengujian:

1. Apache dan MySQL dijalankan melalui Laragon (Start All).
2. Halaman `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-12/index.php` dibuka di peramban.
3. Formulir diisi dengan data valid lalu dikirim.
4. Tabel `tbl_kontak_2611500062` pada basis data `db_pwd_2611500062` diperiksa.

Data uji yang dikirim:

| Kolom | Nilai dikirim |
| --- | --- |
| nama | Dewi Anggraini |
| email | dewi@example.com |
| semester | 2 |
| tanggal | 2026-12-03 |
| jenis_pesan | saran |
| minat | HTML, CSS (dua checkbox dicentang) |
| prodi | TI |
| pesan | Pengujian E.6 penyimpanan data P12. |

Hasil aktual:

| Pemeriksaan | Sebelum kirim | Sesudah kirim |
| --- | --- | --- |
| Jumlah record | 3 | 4 |
| Record baru | - | `id` 4, seluruh kolom sama dengan data uji (minat tersimpan `HTML, CSS`, semester tersimpan sebagai angka `2`) |
| Pesan di halaman | - | `Data berhasil disimpan ke database.` |

**Penanganan kegagalan INSERT:** Kegagalan `mysqli_stmt_execute()` tidak direproduksi, karena modul melarang mengubah struktur tabel atau menghapus data praktikum untuk memaksakannya. Yang dilakukan adalah **pemeriksaan kode**: cabang `else` dari `mysqli_stmt_execute()` menyimpan `["Data gagal disimpan ke database."]` ke `$_SESSION["form_errors"]`, menyimpan `$oldInput` ke `$_SESSION["old_input"]`, dan menghapus `$_SESSION["status_validasi"]`. Cabang `else` dari `if ($stmt)` menangani kegagalan persiapan dengan cara yang sama (pesan `Kueri penyimpanan data gagal disiapkan.`).

Hasil: satu pengiriman valid menghasilkan satu record baru dengan nilai yang sesuai — **sesuai**. Penanganan kegagalan: **sesuai berdasarkan pemeriksaan kode** (bukan pengujian kegagalan nyata).

## F. Menerapkan PRG, Flash Message, dan Old Input Value

### F.1. Pola Post-Redirect-Get (PRG)

Alur pada P12: formulir dikirim dengan `POST` → PHP memvalidasi dan menjalankan INSERT bila valid → hasil (pesan dan old input) disimpan ke session → peramban diarahkan kembali ke `index.php` dengan `GET` → halaman `GET` menampilkan hasil dari session. Dengan pola ini, memuat ulang halaman tidak mengirim ulang data `POST`.

### F.2. Mengarahkan Permintaan POST ke Halaman GET

Di akhir blok `if ($_SERVER["REQUEST_METHOD"] === "POST")`, sebelum keluaran HTML apa pun:

```php
// Mengarahkan kembali browser ke halaman GET.
header("Location: index.php#contact");
exit;
```

`exit` menghentikan eksekusi agar tidak ada keluaran setelah header pengalihan.

### F.3. Flash Message Menggunakan Session

| Kondisi | Session yang diisi |
| --- | --- |
| INSERT berhasil | `$_SESSION["status_validasi"] = "Data berhasil disimpan ke database."` |
| Validasi gagal | `$_SESSION["form_errors"] = $errors` |
| Persiapan / eksekusi INSERT gagal | `$_SESSION["form_errors"]` berisi pesan kegagalan |

Setelah redirect, halaman `GET` mengambil lalu langsung menghapus data tersebut sehingga pesan hanya tampil satu kali:

```php
$errors = $_SESSION["form_errors"] ?? [];
$statusValidasi = $_SESSION["status_validasi"] ?? "";
$oldInput = $_SESSION["old_input"] ?? [];

unset($_SESSION["form_errors"]);
unset($_SESSION["status_validasi"]);
unset($_SESSION["old_input"]);
```

Pesan ditampilkan di atas formulir: daftar `.form-feedback-error` jika ada kesalahan, atau `.form-feedback-success` jika tidak ada kesalahan dan pesan berhasil tersedia.

### F.4. Old Input Value

`$_SESSION["old_input"] = $oldInput;` dipakai ketika validasi gagal, ketika `mysqli_prepare()` gagal, dan ketika `mysqli_stmt_execute()` gagal. Nilainya dipulihkan ke setiap elemen formulir:

| Elemen | Cara pemulihan |
| --- | --- |
| `nama`, `email`, `semester`, `tanggal` | atribut `value="<?= htmlspecialchars($oldInput["..."] ?? "", ENT_QUOTES, "UTF-8") ?>"` |
| radio `jenis_pesan` | `<?= ($oldInput["jenis_pesan"] ?? "") === "pertanyaan" ? "checked" : "" ?>` (begitu pula `saran`) |
| checkbox `minat[]` | `<?= in_array("HTML", $oldInput["minat"] ?? [], true) ? "checked" : "" ?>` (begitu pula `CSS`) |
| select `prodi` | `<?= ($oldInput["prodi"] ?? "") === "SI" ? "selected" : "" ?>` (begitu pula `TI`) |
| textarea `pesan` | isi textarea `<?= htmlspecialchars($oldInput["pesan"] ?? "", ENT_QUOTES, "UTF-8") ?>` |

### F.5. Mengamankan Tampilan Nilai Masukan

Nilai old input ditampilkan melalui `htmlspecialchars(..., ENT_QUOTES, "UTF-8")`, sedangkan pesan kesalahan/keberhasilan dan data hasil READ ditampilkan melalui `bersihkan()` dari `fungsi.php` (yang juga memakai `htmlspecialchars()`). Karakter `<`, `>`, `&`, `"`, dan `'` diubah menjadi entitas HTML sehingga tidak dieksekusi peramban.

### F.6. Menguji PRG, Flash Message, dan Old Input

Pengujian dilakukan pada `localhost` (Laragon).

**1. Keberhasilan PRG dan flash message** (data valid: Eko Saputra, eko@example.com, semester 5, 2026-12-04, pertanyaan, CSS, SI):

| Pemeriksaan | Hasil aktual |
| --- | --- |
| Setelah klik Kirim | Peramban kembali ke `index.php#contact`, tampil `Data berhasil disimpan ke database.` |
| Formulir setelah berhasil | Kosong (old input dihapus) |
| Tabel | Record baru `id` 5 sesuai data; jumlah record 4 → 5 |
| Muat ulang halaman | Jenis navigasi `reload` (GET), tidak ada dialog kirim ulang, jumlah record tetap 5, pesan berhasil tidak tampil lagi |

**2. Validasi dan old input** (atribut formulir diubah sementara menjadi `data-validation="nonaktif"` agar validasi JavaScript tidak menahan pengiriman):

Data tidak valid yang dikirim: nama `Al`, email `salah-email`, semester `20`, tanggal 2026-12-05, jenis `saran`, minat `HTML`, prodi `TI`, pesan `Uji <b>tebal</b> & "kutip" <script>alert(1)</script>`.

| Pemeriksaan | Hasil aktual |
| --- | --- |
| Pesan kesalahan | `Nama harus diisi 3 sampai 50 karakter.`, `Alamat email tidak valid.`, `Semester harus berupa angka 1 sampai 14.` |
| Nilai teks/angka/tanggal | `Al`, `salah-email`, `20`, `2026-12-05` tampil kembali |
| Radio / checkbox / select | `saran` tercentang, `HTML` tercentang (`CSS` tidak), prodi `TI` terpilih |
| Textarea pesan | Teks tampil kembali apa adanya; di sumber HTML berbentuk `&lt;b&gt;...&lt;script&gt;`, tidak ada elemen `<b>`/`<script>` yang terbentuk |
| Tabel | Tidak ada record baru (tetap 5) |

Setelah pengujian, atribut dikembalikan ke `data-validation="contact"`.

Hasil: PRG, flash message, old input value, dan pengamanan keluaran — **sesuai**.

## G. Penugasan Pertemuan 12

Ekspor basis data `db_pwd_2611500062.sql` diperbarui dengan `mysqldump` (Laragon, MySQL 8.4.3) setelah seluruh pengujian, sehingga memuat struktur `tbl_kontak_2611500062` dan 5 record (3 data P11 + 2 data hasil pengujian P12: `id` 4 dari E.6 dan `id` 5 dari F.6).

| No | Ketentuan hasil akhir | Bagian | Status |
| --- | --- | --- | --- |
| 1 | Pemrosesan dan validasi data formulir dengan PHP metode `POST` | D.2–D.4 | Terpenuhi |
| 2 | Normalisasi data dan pengolahan checkbox sebelum penyimpanan | D.3, D.5 | Terpenuhi |
| 3 | Penyimpanan ke `tbl_kontak_2611500062` dengan MySQLi Prepared Statement | E.1–E.6 | Terpenuhi |
| 4 | PRG, flash message, dan old input value | F.1–F.6 | Terpenuhi |
| 5 | Pengamanan keluaran HTML dengan `htmlspecialchars()` | F.5 | Terpenuhi |
| 6 | Penampilan data tersimpan melalui operasi READ | Artefak P11 (bagian "Data Kontak dari Basis Data") | Terpenuhi — record `id` 4 dan 5 tampil setelah redirect |
| 7 | Dokumentasi README dan ekspor basis data terbaru | README ini, `db_pwd_2611500062.sql` | Terpenuhi |

Artefak P11 di `pertemuan-11/` tidak diubah selama pengerjaan P12.
