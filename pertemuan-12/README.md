# Pertemuan 12 – Operasi CREATE dengan MySQLi Prepared Statement

## Identitas

- Nama: Ringo Zareka Ramadan
- NIM: 2611500062
- Mata Kuliah: Pemrograman Web Dasar (IS205)
- Tahun Akademik: 2026/2027 Gasal

## Deskripsi

Pertemuan 12 melanjutkan hasil Pertemuan 11. Sekarang formulir Kontak sudah benar-benar menyimpan data ke tabel `tbl_kontak_2611500062`. Data dari formulir divalidasi dulu oleh PHP, lalu disimpan memakai MySQLi Prepared Statement. Setelah dikirim, halaman diarahkan kembali dengan pola Post-Redirect-Get (PRG), pesan hasilnya ditampilkan lewat session (flash message), dan isian formulir tidak hilang kalau ada yang salah (old input).

## B. Persiapan

### B.1–B.2. Baseline dari P11

Semua file dari `pertemuan-11` disalin ke `pertemuan-12`. Halaman masih tampil normal dan 3 data kontak dari database masih muncul. Folder `pertemuan-11` tidak diubah.

Sama seperti di P11, di folder ini juga ada file `index.html` kosong yang membuat halaman tampil blank. File itu saya hapus.

```
pertemuan-12/
├── index.php              (diubah di P12)
├── fungsi.php
├── koneksi.php
├── script.js
├── style.css
├── README.md
├── db_pwd_2611500062.sql  (diekspor ulang di akhir P12)
└── img/
    └── foto-profil.png
```

Alamat halaman: `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-12/`

### B.3. Cek Database

Database `db_pwd_2611500062` dan tabel `tbl_kontak_2611500062` masih ada, dengan 9 kolom dan 3 data dari pertemuan sebelumnya.

## C. Konsep CREATE dan Prepared Statement

**CREATE** artinya menambah data baru ke tabel. Di P12 alurnya seperti ini: formulir dikirim (POST), PHP mengambil dan merapikan datanya, lalu divalidasi. Kalau ada yang salah, pesan error dan isian lama disimpan ke session. Kalau semua benar, data disimpan dengan `INSERT`. Setelah itu halaman di-redirect kembali ke `index.php#contact`.

Kalau input pengguna langsung digabung ke query, misalnya `"... VALUES ('$nama')"`, aplikasinya rawan **SQL injection**, karena tanda kutip atau potongan SQL dari pengguna bisa mengubah isi query. Karena itu dipakai **prepared statement**. Query ditulis dengan placeholder `?`, dan nilainya dikirim terpisah:

- `mysqli_prepare()` untuk menyiapkan query
- `mysqli_stmt_bind_param()` untuk mengisi nilai ke placeholder
- `mysqli_stmt_execute()` untuk menjalankan query
- `mysqli_stmt_close()` untuk menutup statement

Tipe data untuk `bind_param` ditulis dengan huruf: `i` untuk integer, `d` untuk desimal, `s` untuk string, dan `b` untuk blob. Di sini dipakai `"ssisssss"`, yaitu semester sebagai `i` dan sisanya `s`.

## D. Pemrosesan dan Validasi Formulir

### D.1. Session

`session_start()` yang di P11 dimatikan, saya aktifkan lagi di baris paling atas, karena P12 butuh session untuk pesan dan old input.

### D.2. Cek Metode POST

```php
$errors = [];
if ($_SERVER["REQUEST_METHOD"] === "POST") {
	// proses formulir ...

	header("Location: index.php#contact");
	exit;
}
```

Blok ini hanya jalan kalau formulir dikirim. Saat halaman dibuka biasa (GET), blok ini dilewati.

### D.3. Mengambil dan Merapikan Data

```php
$nama = is_string($_POST["nama"] ?? null)
	? trim($_POST["nama"])
	: "";
```

Pola yang sama dipakai untuk `email`, `semester`, `tanggal`, `jenis_pesan`, `prodi`, dan `pesan`. `trim()` membuang spasi di depan dan belakang. `is_string()` berguna supaya kalau ada yang iseng mengirim array (misalnya `nama[]=x`), nilainya dianggap kosong dan tidak bikin error.

### D.4. Validasi di Server

Aturan validasi yang dipakai:

- nama 3–50 karakter
- email harus valid (`FILTER_VALIDATE_EMAIL`)
- semester harus bilangan bulat 1–14 (`FILTER_VALIDATE_INT`)
- tanggal harus berformat `YYYY-MM-DD` dan tanggalnya benar-benar ada (`checkdate()`, jadi `2026-02-30` ditolak)
- jenis pesan hanya `pertanyaan` atau `saran`
- prodi hanya `SI` atau `TI`
- pesan wajib diisi dan maksimal 300 karakter

Setiap aturan yang dilanggar menambahkan satu pesan ke `$errors`.

### D.5. Checkbox Minat

```php
$minatInput = $_POST["minat"] ?? [];
$minatValid = [];

if (is_array($minatInput)) {
	foreach ($minatInput as $pilihan) {
		if (is_string($pilihan) && in_array($pilihan, ["HTML", "CSS"], true)) {
			$minatValid[] = $pilihan;
		}
	}
}
```

Yang diterima hanya `HTML` dan `CSS`, nilai lain dibuang. Minimal harus ada satu pilihan. Saat disimpan, pilihannya digabung dengan `implode(", ", $minatValid)`, jadi hasilnya `HTML`, `CSS`, atau `HTML, CSS`, sama seperti format di P10.

### D.6. Uji Validasi

Karena JavaScript sudah menahan data yang salah sebelum dikirim, untuk mengetes validasi PHP atribut formulir saya ubah sementara jadi `data-validation="nonaktif"`.

- Semua isian salah atau kosong: muncul 8 pesan error sekaligus.
- Nama diberi spasi di depan dan belakang, email `dewi.example.com`, semester `0`: hanya muncul 2 error (email dan semester). Namanya lolos karena spasinya sudah di-`trim`.
- Semua isian benar: tidak ada error.

Setelah itu atributnya dikembalikan jadi `data-validation="contact"`.

## E. Menyimpan Data dengan Prepared Statement

### E.1–E.2. Query INSERT dan `mysqli_prepare()`

Bagian ini hanya dijalankan kalau `$errors` kosong:

```php
$minat = implode(", ", $minatValid);

$sqlInsert = "INSERT INTO tbl_kontak_2611500062
	(nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan)
	VALUES (?, ?, ?, ?, ?, ?, ?, ?)";

$stmt = mysqli_prepare($koneksi, $sqlInsert);
```

Kolom `id` tidak ditulis karena sudah otomatis dari `AUTO_INCREMENT`. Kalau `mysqli_prepare()` gagal, muncul pesan "Kueri penyimpanan data gagal disiapkan." dan isian formulir disimpan ke session.

### E.3. `mysqli_stmt_bind_param()`

```php
mysqli_stmt_bind_param(
	$stmt,
	"ssisssss",
	$nama, $email, $semesterValid, $tanggal,
	$jenisPesan, $minat, $prodi, $pesan
);
```

Jumlah huruf tipe (8), jumlah variabel (8), dan jumlah `?` (8) harus sama, dan urutannya harus sesuai urutan kolom di query.

### E.4–E.5. Menjalankan Query dan Menutup Statement

```php
if (mysqli_stmt_execute($stmt)) {
	$_SESSION["status_validasi"] = "Data berhasil disimpan ke database.";
	unset($_SESSION["form_errors"]);
	unset($_SESSION["old_input"]);
} else {
	$_SESSION["form_errors"] = ["Data gagal disimpan ke database."];
	$_SESSION["old_input"] = $oldInput;
	unset($_SESSION["status_validasi"]);
}

mysqli_stmt_close($stmt);
```

`mysqli_stmt_close()` ditaruh setelah hasil eksekusi dicek, dan masih di dalam `if ($stmt)`. Dengan begitu statement hanya ditutup kalau memang berhasil disiapkan.

### E.6. Uji Penyimpanan

Saya isi formulir dengan data yang benar:

> Dewi Anggraini, dewi@example.com, semester 2, 2026-12-03, saran, HTML + CSS, TI, "Pengujian E.6 penyimpanan data P12."

Setelah dikirim, muncul pesan "Data berhasil disimpan ke database.". Di phpMyAdmin, data bertambah dari 3 jadi 4. Data baru dapat `id` 4 dan semua kolomnya sesuai dengan yang diisi (minat tersimpan `HTML, CSS`).

Untuk kasus INSERT gagal, saya tidak bisa memaksanya tanpa merusak struktur tabel, dan modul juga melarang itu. Jadi bagian ini hanya saya cek dari kodenya: kalau `mysqli_stmt_execute()` mengembalikan `false`, pesan gagal dan isian lama akan disimpan ke session.

## F. PRG, Flash Message, dan Old Input

### F.1–F.2. Post-Redirect-Get

Setelah POST selesai diproses, browser diarahkan kembali ke halaman GET:

```php
header("Location: index.php#contact");
exit;
```

Dengan cara ini, kalau halaman di-refresh, browser tidak mengirim ulang formulir. `exit` dipakai supaya tidak ada kode yang jalan lagi setelah redirect.

### F.3. Flash Message

Setelah redirect, pesan diambil dari session lalu langsung dihapus, supaya hanya tampil sekali:

```php
$errors = $_SESSION["form_errors"] ?? [];
$statusValidasi = $_SESSION["status_validasi"] ?? "";
$oldInput = $_SESSION["old_input"] ?? [];

unset($_SESSION["form_errors"]);
unset($_SESSION["status_validasi"]);
unset($_SESSION["old_input"]);
```

Kalau ada error, pesannya tampil sebagai daftar merah di atas formulir. Kalau tidak ada error dan penyimpanannya berhasil, yang tampil pesan hijau.

### F.4–F.5. Old Input

Kalau validasi atau penyimpanan gagal, isian sebelumnya dimasukkan lagi ke formulir:

```php
value="<?= htmlspecialchars($oldInput["nama"] ?? "", ENT_QUOTES, "UTF-8") ?>"
```

- Untuk input teks, email, angka, tanggal, dan textarea, isiannya dikembalikan lewat `htmlspecialchars()`.
- Untuk radio dan checkbox, ditambahkan `checked` kalau nilainya cocok.
- Untuk select prodi, ditambahkan `selected`.

`htmlspecialchars()` penting di sini supaya kalau ada yang mengetik tag HTML atau script, isinya tetap tampil sebagai teks dan tidak dijalankan.

### F.6. Uji PRG, Flash Message, dan Old Input

**Data benar** (Eko Saputra, eko@example.com, semester 5, 2026-12-04, pertanyaan, CSS, SI):
Setelah klik Kirim, halaman kembali ke bagian Kontak dengan pesan "Data berhasil disimpan ke database." dan formulirnya kosong lagi. Data ini masuk dengan `id` 5. Waktu halaman di-refresh, tidak ada data dobel (jumlahnya tetap 5) dan pesan hijaunya sudah hilang.

**Data salah** (dengan `data-validation="nonaktif"` sementara):
Saya isi nama `Al`, email `salah-email`, dan semester `20`, sedangkan sisanya diisi benar. Pesannya saya isi dengan `<b>tebal</b>` dan `<script>alert(1)</script>`. Setelah dikirim muncul 3 pesan error (nama, email, semester), dan semua isian kembali terisi, termasuk radio *Saran*, checkbox *HTML*, dan prodi *TI*. Isi pesan tampil sebagai teks biasa dan script-nya tidak jalan. Tidak ada data baru yang masuk ke tabel.

Setelah itu atributnya dikembalikan ke `data-validation="contact"`.

## G. Hasil Akhir

Database diekspor ulang ke `db_pwd_2611500062.sql`. Sekarang isinya 5 data: 3 data lama ditambah 2 data dari pengujian (Dewi Anggraini dan Eko Saputra).

| No. | Yang diminta | Hasil |
| --- | --- | --- |
| 1 | Proses dan validasi formulir dengan PHP (POST) | Sudah |
| 2 | Normalisasi data dan pengolahan checkbox | Sudah |
| 3 | Simpan data dengan MySQLi Prepared Statement | Sudah, data baru masuk ke tabel |
| 4 | PRG, flash message, dan old input | Sudah |
| 5 | Keluaran diamankan dengan `htmlspecialchars()` | Sudah |
| 6 | Data yang tersimpan tampil di halaman (READ) | Sudah, data id 4 dan 5 ikut tampil |
| 7 | README dan ekspor database terbaru | Sudah |

Folder `pertemuan-11` tidak diubah selama mengerjakan P12.

## Cara Menjalankan

1. Buka Laragon lalu klik **Start All**.
2. Pastikan database `db_pwd_2611500062` sudah ada. Kalau belum, buat database itu lalu impor `pertemuan-12/db_pwd_2611500062.sql` lewat phpMyAdmin.
3. Buka `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-12/`.
4. Isi formulir di bagian **Kontak** lalu klik **Kirim**. Data yang tersimpan akan muncul di bagian **Data Kontak dari Basis Data**.
