# Pertemuan 10 – Analisis Kebutuhan Data dan Dasar MySQL Satu Tabel

| Keterangan | Isi |
| --- | --- |
| Nama | Ringo Zareka Ramadan |
| NIM | 2611500062 |
| Mata Kuliah | Pemrograman Web Dasar (IS205) |
| Tahun Akademik | 2026/2027 Gasal |

Pertemuan 10 melanjutkan aplikasi formulir Kontak dari Pertemuan 9. Data formulir dianalisis, dirancang menjadi satu tabel MySQL, dibuat melalui phpMyAdmin, diisi data awal, lalu diekspor ke berkas SQL.

---

## B. Persiapan Pengembangan P10

### B.1. Kondisi Awal dan Verifikasi Artefak Baseline P10

Artefak P9 disalin ke direktori `pertemuan-10/` sebagai baseline. Kode dan fitur P9 dipertahankan.

Struktur direktori `pertemuan-10/`:

```
pertemuan-10/
├── index.php
├── fungsi.php
├── script.js
├── style.css
├── README.md
└── img/
    └── foto-profil.png
```

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Berkas `index.php`, `fungsi.php`, `script.js`, `style.css`, `README.md`, dan `img/foto-profil.png` tersedia | Berhasil, semua berkas ada |
| 2 | Pemeriksaan sintaks `php -l index.php` dan `php -l fungsi.php` | Berhasil, *No syntax errors detected* |
| 3 | Halaman `pertemuan-10/index.php` dibuka melalui `localhost` | Berhasil, status HTTP 200, foto profil tampil |
| 4 | Validasi JavaScript saat formulir dikirim kosong | Berhasil, muncul pesan *"Nama lengkap harus diisi 3 sampai 50 karakter."* |
| 5 | Mengirim formulir dengan data contoh (Andi Pratama, andi@example.com, semester 2, 2026-11-15, pertanyaan, HTML + CSS, TI, pesan) | Berhasil, halaman dialihkan ke `index.php#contact` dan bagian *Data Formulir yang Dikirim* menampilkan seluruh data |
| 6 | Artefak `pertemuan-09/` tidak diubah | Berhasil, tidak ada perubahan pada `pertemuan-09/` |

### B.2. Struktur Direktori `pertemuan-10/` dan Persiapan Lingkungan MySQL

Lingkungan pengembangan lokal menggunakan **Laragon**. Layanan dijalankan melalui tombol **Start All**.

| Keterangan | Isi |
| --- | --- |
| Lokasi direktori proyek | `C:\laragon\www\2611500062-PWD-TI1A-2627-1\pertemuan-10\` |
| Alamat aplikasi P10 | `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php` |
| Peladen web | Apache 2.4.69 |
| PHP | 8.3.36 |
| MySQL | 8.4.3 |

**Cara menjalankan:**

1. Buka Laragon, klik **Start All**.
2. Buka `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php` pada peramban.

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Layanan Apache (`httpd`) berjalan | Berhasil, proses `httpd` aktif |
| 2 | Layanan MySQL (`mysqld`) berjalan pada port 3306 | Berhasil, `SELECT VERSION();` menghasilkan `8.4.3` |
| 3 | Aplikasi P10 diakses melalui `localhost` | Berhasil, status HTTP 200 |

### B.3. Persiapan phpMyAdmin

phpMyAdmin digunakan untuk membuat basis data, membuat tabel, memasukkan data awal, memeriksa struktur dan data, serta mengekspor basis data ke berkas SQL.

Catatan kondisi awal: saat pertama dibuka, `http://localhost/phpmyadmin/` menampilkan **403 Forbidden** karena phpMyAdmin belum terpasang pada Laragon (direktori `C:\laragon\etc\apps\phpMyAdmin\` belum ada). phpMyAdmin 5.2.3 kemudian diunduh dari situs resmi `phpmyadmin.net` (checksum SHA-256 cocok), diekstrak ke `C:\laragon\etc\apps\phpMyAdmin\`, dan diberi `config.inc.php` dengan `AllowNoPassword = true` agar dapat login sebagai `root` tanpa kata sandi.

Langkah login:

1. Buka `http://localhost/phpmyadmin/`.
2. Isi **Username** = `root`, kosongkan **Password**, klik **Log in**.

**Pengujian:**

| No. | Pemeriksaan | Hasil |
| --- | --- | --- |
| 1 | Halaman `http://localhost/phpmyadmin/` dapat dibuka | Berhasil (setelah phpMyAdmin dipasang), status HTTP 200 |
| 2 | Login dengan `root` dan password kosong | Berhasil, masuk ke halaman utama phpMyAdmin 5.2.3 |
| 3 | phpMyAdmin terhubung dengan MySQL | Berhasil, panel *Database server* menampilkan `Server: localhost via TCP/IP`, `Server version: 8.4.3 - MySQL Community Server`, `User: root@localhost` |

---

## C. Analisis Kebutuhan Data Formulir Kontak

### C.1. Mengidentifikasi Data Formulir Kontak P9

Bagian formulir Kontak pada `pertemuan-10/index.php` (`<form id="contactForm" ... method="post">`) diperiksa. Atribut `name` pada setiap elemen menjadi nama data yang dikirimkan.

| No. | Data | Atribut `name` | Jenis Input | Baris pada `index.php` |
| --- | --- | --- | --- | --- |
| 1 | Nama lengkap | `nama` | Text | 211 |
| 2 | Email | `email` | Email | 216 |
| 3 | Semester | `semester` | Number | 221 |
| 4 | Tanggal kunjungan | `tanggal` | Date | 226 |
| 5 | Jenis pesan | `jenis_pesan` | Radio (`pertanyaan`, `saran`) | 231, 233 |
| 6 | Topik yang diminati | `minat[]` | Checkbox (`HTML`, `CSS`) | 239, 241 |
| 7 | Program studi | `prodi` | Select (`SI`, `TI`) | 247 |
| 8 | Pesan | `pesan` | Textarea | 256 |

**Pengujian:** Kode formulir pada `index.php` diperiksa dengan pencarian atribut `name="..."`. Hasil: terdapat tepat **delapan** data dengan atribut `name` dan jenis input sesuai tabel di atas. Khusus `minat[]`, pengguna dapat memilih lebih dari satu pilihan (HTML dan CSS).

### C.2. Menentukan Data yang Akan Disimpan ke Basis Data

Data yang disimpan ke basis data dibatasi pada **delapan data yang dikirim melalui formulir Kontak**:

1. `nama` (nama lengkap)
2. `email`
3. `semester`
4. `tanggal` (tanggal kunjungan)
5. `jenis_pesan`
6. `minat` (topik yang diminati)
7. `prodi` (program studi)
8. `pesan`

Informasi profil mahasiswa pada halaman (variabel `$nim`, `$namaMahasiswa`, `$programStudi`, `$semester`, `$ipk`, dan seterusnya di bagian *Tentang Saya*) **tidak** termasuk data formulir Kontak, sehingga tidak disimpan ke tabel. Setiap data formulir akan menjadi satu kolom pada satu tabel MySQL.

**Pengujian:** Delapan data di atas dicocokkan dengan elemen formulir pada `index.php` (baris 208–262). Seluruhnya berasal dari elemen di dalam `<form id="contactForm">`, dan tidak ada variabel profil yang dikirim melalui formulir. Hasil: **sesuai**.

### C.3. Menangani Field `minat` yang Memiliki Beberapa Pilihan

Pilihan topik menggunakan dua checkbox dengan `name="minat[]"`. Tanda `[]` membuat PHP menerima nilai dalam bentuk larik, misalnya:

```php
$minat = ["HTML", "CSS"];
```

Karena P10 hanya memakai satu tabel, beberapa pilihan disimpan dalam **satu kolom `minat`** sebagai teks yang dipisahkan koma dan spasi:

| Pilihan Pengguna | Nilai yang Disimpan |
| --- | --- |
| HTML | `HTML` |
| CSS | `CSS` |
| HTML dan CSS | `HTML, CSS` |

Ini penyederhanaan untuk kebutuhan pembelajaran, bukan bentuk normalisasi basis data yang ideal.

**Pengujian:** Pada `index.php` baris 239 dan 241, kedua checkbox menggunakan `name="minat[]"` dengan nilai `value="HTML"` dan `value="CSS"`. Panjang teks terpanjang (`HTML, CSS`) adalah 9 karakter. Hasil: **sesuai**.

---

## D. Merancang Struktur Tabel MySQL

### D.1. Menentukan Nama Basis Data dan Tabel

Pola penamaan: `db_pwd_nim` dan `tbl_kontak_nim`, dengan `nim` diganti NIM saya (`2611500062`).

| Keterangan | Nama |
| --- | --- |
| Nama basis data | `db_pwd_2611500062` |
| Nama tabel | `tbl_kontak_2611500062` |

**Pengujian:** Penulisan nama diperiksa: prefiks `db_pwd_` dan `tbl_kontak_` diikuti NIM `2611500062` (10 digit) tanpa spasi. Hasil: **sesuai pola**.

### D.2. Menentukan Atribut dan Tipe Data

| No. | Atribut | Tipe Data | Keterangan | Dasar dari formulir P9 |
| --- | --- | --- | --- | --- |
| 1 | `nama` | `VARCHAR(50)` | Nama lengkap, maks. 50 karakter | `maxlength="50"` |
| 2 | `email` | `VARCHAR(255)` | Alamat email | `type="email"` |
| 3 | `semester` | `TINYINT` | Nomor semester | `min="1" max="14"` |
| 4 | `tanggal` | `DATE` | Tanggal kunjungan | `type="date"` (format `YYYY-MM-DD`) |
| 5 | `jenis_pesan` | `VARCHAR(20)` | `pertanyaan` atau `saran` | nilai radio terpanjang 10 karakter |
| 6 | `minat` | `VARCHAR(50)` | Satu atau beberapa pilihan sebagai teks | nilai terpanjang `HTML, CSS` (9 karakter) |
| 7 | `prodi` | `VARCHAR(2)` | Kode program studi `SI` atau `TI` | nilai option 2 karakter |
| 8 | `pesan` | `VARCHAR(300)` | Isi pesan, maks. 300 karakter | `maxlength="300"` |

Keterangan tipe data:

- `VARCHAR(n)`: teks dengan panjang maksimal `n` karakter.
- `TINYINT`: bilangan bulat kecil (−128 s.d. 127), cukup untuk semester 1–14.
- `DATE`: nilai tanggal.

**Pengujian:** Nama kedelapan atribut dicocokkan dengan atribut `name` formulir (C.1) dan ukuran tipe data dicocokkan dengan batasan input (`maxlength`, `min`/`max`, nilai option/radio/checkbox). Hasil: **sesuai**.

### D.3. Menentukan Primary Key dan AUTO_INCREMENT

Ditambahkan atribut `id` sebagai kunci utama untuk membedakan setiap baris data, termasuk jika ada nama yang sama.

| Atribut | Tipe Data | Ketentuan | Keterangan |
| --- | --- | --- | --- |
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Identitas unik setiap data kontak |

Dengan `AUTO_INCREMENT`, nilai `id` bertambah otomatis (1, 2, 3, ...) setiap ada data baru, sehingga `id` tidak perlu diisi saat memasukkan data.

**Pengujian:** Rancangan diperiksa: atribut `id` bertipe `INT`, ditetapkan sebagai `PRIMARY KEY`, dan memakai `AUTO_INCREMENT`. Hasil: **sesuai**.

### D.4. Memeriksa Rancangan Struktur Tabel

Rancangan akhir tabel `tbl_kontak_2611500062` terdiri atas **sembilan atribut**:

| No. | Atribut | Tipe Data | Ketentuan |
| --- | --- | --- | --- |
| 1 | `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| 2 | `nama` | `VARCHAR(50)` | - |
| 3 | `email` | `VARCHAR(255)` | - |
| 4 | `semester` | `TINYINT` | - |
| 5 | `tanggal` | `DATE` | - |
| 6 | `jenis_pesan` | `VARCHAR(20)` | - |
| 7 | `minat` | `VARCHAR(50)` | - |
| 8 | `prodi` | `VARCHAR(2)` | - |
| 9 | `pesan` | `VARCHAR(300)` | - |

**Pengujian:** Seluruh delapan data formulir P9 terwakili (atribut 2–9), tipe data sesuai karakteristik masing-masing, dan hanya `id` yang ditetapkan sebagai `PRIMARY KEY` dengan `AUTO_INCREMENT`. Hasil: **sesuai**.

---

## E. Membuat Basis Data dan Tabel Menggunakan phpMyAdmin

### E.1. Membuka phpMyAdmin

Laragon dijalankan (Apache dan MySQL aktif), kemudian `http://localhost/phpmyadmin/` dibuka dan login dengan `root` tanpa password (lihat B.3).

**Pengujian:** phpMyAdmin 5.2.3 terbuka dan menampilkan antarmuka pengelolaan basis data. Panel navigasi kiri menampilkan basis data bawaan `information_schema`, `mysql`, `performance_schema`, dan `sys`. Hasil: **berhasil**.

### E.2. Membuat Basis Data `db_pwd_2611500062`

Langkah:

1. Pada phpMyAdmin, buka menu **Databases**.
2. Isi nama basis data `db_pwd_2611500062`.
3. Collation dibiarkan bawaan phpMyAdmin: `utf8mb4_0900_ai_ci`.
4. Klik **Create**.

**Pengujian:** Basis data `db_pwd_2611500062` muncul pada panel navigasi kiri dan daftar basis data, lalu phpMyAdmin menampilkan pesan *"No tables found in database."* (basis data masih kosong). Nama sesuai NIM `2611500062`. Hasil: **berhasil**.

### E.3. Membuat Tabel `tbl_kontak_2611500062`

Langkah:

1. Pilih basis data `db_pwd_2611500062` pada panel navigasi.
2. Pada **Create new table**, isi nama tabel `tbl_kontak_2611500062`.
3. Isi **Number of columns** = `9`.
4. Klik **Create**.

**Pengujian:** Formulir pembuatan tabel tampil dengan *Table name* `tbl_kontak_2611500062` dan menyediakan **9 baris kolom** (Name, Type, Length/Values, Default, Collation, dan seterusnya) untuk diisi. Hasil: **berhasil**.

### E.4. Mengisi Struktur Sembilan Kolom

Struktur diisi sesuai rancangan Bagian D:

| No. | Name | Type | Length/Values | Index | A_I |
| --- | --- | --- | --- | --- | --- |
| 1 | `id` | INT | - | PRIMARY | Dicentang |
| 2 | `nama` | VARCHAR | 50 | - | Tidak dicentang |
| 3 | `email` | VARCHAR | 255 | - | Tidak dicentang |
| 4 | `semester` | TINYINT | - | - | Tidak dicentang |
| 5 | `tanggal` | DATE | - | - | Tidak dicentang |
| 6 | `jenis_pesan` | VARCHAR | 20 | - | Tidak dicentang |
| 7 | `minat` | VARCHAR | 50 | - | Tidak dicentang |
| 8 | `prodi` | VARCHAR | 2 | - | Tidak dicentang |
| 9 | `pesan` | VARCHAR | 300 | - | Tidak dicentang |

Saat memilih **PRIMARY** pada kolom `id`, phpMyAdmin menampilkan dialog *Add index* (Index name `PRIMARY`, kolom `id [int]`), lalu diklik **Go**. Pengaturan lain dibiarkan bawaan, kemudian diklik **Save**.

**Pengujian:** Setelah **Save**, phpMyAdmin menampilkan halaman *Table structure* `tbl_kontak_2611500062` dengan **9 kolom**: `id int` (Extra: `AUTO_INCREMENT`), `nama varchar(50)`, `email varchar(255)`, `semester tinyint`, `tanggal date`, `jenis_pesan varchar(20)`, `minat varchar(50)`, `prodi varchar(2)`, `pesan varchar(300)`. Bagian *Indexes* menampilkan Keyname `PRIMARY`, Type `BTREE`, Unique `Yes`, Column `id`. Hasil: **berhasil**.

### E.5. Mengenal Perintah DDL `CREATE DATABASE` dan `CREATE TABLE`

Pembuatan basis data dan tabel pada E.2–E.4 dapat ditulis dengan perintah **DDL (Data Definition Language)**:

```sql
-- Membuat basis data
CREATE DATABASE db_pwd_2611500062;

-- Memilih basis data agar perintah berikutnya dijalankan di dalamnya
USE db_pwd_2611500062;

-- Membuat tabel beserta sembilan atributnya
CREATE TABLE tbl_kontak_2611500062 (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(50),
    email VARCHAR(255),
    semester TINYINT,
    tanggal DATE,
    jenis_pesan VARCHAR(20),
    minat VARCHAR(50),
    prodi VARCHAR(2),
    pesan VARCHAR(300)
);
```

Pemahaman:

- `CREATE DATABASE` sama dengan langkah E.2 (menu **Databases** > **Create**).
- `USE` sama dengan memilih basis data pada panel navigasi phpMyAdmin.
- `CREATE TABLE` sama dengan langkah E.3–E.4 (mengisi nama tabel, 9 kolom, tipe data, PRIMARY, dan A_I).

**Pengujian:** Perintah `SHOW CREATE TABLE tbl_kontak_2611500062;` dijalankan untuk melihat DDL yang dibuat phpMyAdmin. Hasilnya memuat nama tabel, sembilan atribut, dan tipe data yang sama dengan perintah di atas, serta `PRIMARY KEY (id)` dan `AUTO_INCREMENT` pada `id`. Perbedaannya, phpMyAdmin menambahkan `NOT NULL` pada setiap kolom karena pilihan **Null** dibiarkan tidak dicentang (bawaan), serta `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci`. Hasil: **sesuai**.

### E.6. Memeriksa Struktur Tabel dan Memperbaiki Ketidaksesuaian

Struktur diperiksa melalui tab **Structure** pada phpMyAdmin dan perintah:

```sql
DESCRIBE tbl_kontak_2611500062;
```

Hasil `DESCRIBE`:

```
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int          | NO   | PRI | NULL    | auto_increment |
| nama        | varchar(50)  | NO   |     | NULL    |                |
| email       | varchar(255) | NO   |     | NULL    |                |
| semester    | tinyint      | NO   |     | NULL    |                |
| tanggal     | date         | NO   |     | NULL    |                |
| jenis_pesan | varchar(20)  | NO   |     | NULL    |                |
| minat       | varchar(50)  | NO   |     | NULL    |                |
| prodi       | varchar(2)   | NO   |     | NULL    |                |
| pesan       | varchar(300) | NO   |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
```

**Pengujian:** Tab **Structure** dan `DESCRIBE` sama-sama menunjukkan **9 atribut** dengan tipe data dan panjang karakter sesuai rancangan D.4. Atribut `id` memiliki Key `PRI` dan Extra `auto_increment`. Tidak ditemukan ketidaksesuaian, sehingga tidak ada perbaikan. Hasil: **sesuai**.

---

## F. Memasukkan dan Memeriksa Data Awal

### F.1. Memasukkan Data Menggunakan Fasilitas Insert

Langkah: pilih `db_pwd_2611500062` > `tbl_kontak_2611500062` > tab **Insert**, isi atribut `nama` sampai `pesan`, biarkan `id` kosong, lalu klik **Go**. Dua baris diisi sekaligus pada formulir Insert (opsi *Ignore* pada baris kedua dinonaktifkan).

Data yang dimasukkan:

| nama | email | semester | tanggal | jenis_pesan | minat | prodi | pesan |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Budi Santoso | budi@example.com | 3 | 2026-11-20 | saran | HTML, CSS | SI | Mohon tambahkan contoh latihan CSS. |
| Citra Lestari | citra@example.com | 1 | 2026-11-22 | pertanyaan | CSS | TI | Bagaimana cara membuat tata letak responsif? |

Untuk Budi yang memilih HTML dan CSS, nilai `minat` diisi `HTML, CSS` sesuai C.3.

**Pengujian:** phpMyAdmin menampilkan pesan *"2 rows inserted. Inserted row id: 2"* tanpa pesan kesalahan. Pada menu **Browse**, `id` terbentuk otomatis: Budi Santoso = `1`, Citra Lestari = `2`. Hasil: **berhasil**.

### F.2. Mengenal Perintah SQL `INSERT` sebagai Alternatif

`INSERT` termasuk **DML (Data Manipulation Language)** untuk menambahkan data ke tabel. Perintah berikut dijalankan melalui tab **SQL** pada tabel `tbl_kontak_2611500062`:

```sql
INSERT INTO tbl_kontak_2611500062
    (nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan)
VALUES
    ('Andi', 'andi@example.com', 2, '2026-11-15',
     'pertanyaan', 'HTML, CSS', 'TI', 'Saya ingin belajar pemrograman web.');
```

Atribut `id` tidak dicantumkan karena nilainya dibuat otomatis oleh `AUTO_INCREMENT`.

**Pengujian:** Nama tabel benar, daftar atribut berisi 8 kolom, dan jumlah serta urutan nilai (8 nilai) sesuai urutan atribut. Setelah klik **Go**, phpMyAdmin menampilkan *"1 row inserted. Inserted row id: 3"*. Data Andi mendapat `id` = `3`. Hasil: **berhasil**.

### F.3. Memeriksa Data Menggunakan Fasilitas Browse

Tabel `tbl_kontak_2611500062` dibuka pada tab **Browse**. phpMyAdmin menampilkan *"Showing rows 0 - 2 (3 total)"*:

| id | nama | email | semester | tanggal | jenis_pesan | minat | prodi | pesan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Budi Santoso | budi@example.com | 3 | 2026-11-20 | saran | HTML, CSS | SI | Mohon tambahkan contoh latihan CSS. |
| 2 | Citra Lestari | citra@example.com | 1 | 2026-11-22 | pertanyaan | CSS | TI | Bagaimana cara membuat tata letak responsif? |
| 3 | Andi | andi@example.com | 2 | 2026-11-15 | pertanyaan | HTML, CSS | TI | Saya ingin belajar pemrograman web. |

**Pengujian:** Data pada tab Browse sama dengan data yang dimasukkan pada F.1 (id 1–2) dan F.2 (id 3). Nilai `id` terbentuk otomatis berurutan 1, 2, 3, dan kolom `minat` tampil sebagai teks (`HTML, CSS` dan `CSS`). Tidak ada data yang hilang atau berubah. Hasil: **sesuai**.

### F.4. Memeriksa Kesesuaian Data dan Memperbaiki Ketidaksesuaian

Seluruh data diperiksa terhadap ketentuan atribut dan formulir P9. Selain pemeriksaan visual pada tab Browse, dijalankan query pemeriksaan (1 = sesuai):

```sql
SELECT id,
  CHAR_LENGTH(nama) BETWEEN 3 AND 50              AS nama_ok,
  email REGEXP '^[^@ ]+@[^@ ]+\.[^@ ]+$'         AS email_ok,
  semester BETWEEN 1 AND 14                        AS smt_ok,
  tanggal IS NOT NULL                              AS tgl_ok,
  jenis_pesan IN ('pertanyaan','saran')            AS jp_ok,
  minat IN ('HTML','CSS','HTML, CSS')              AS minat_ok,
  prodi IN ('SI','TI')                             AS prodi_ok,
  CHAR_LENGTH(pesan) BETWEEN 1 AND 300             AS pesan_ok
FROM tbl_kontak_2611500062;
```

Hasil: semua kolom bernilai `1` untuk `id` 1, 2, dan 3.

| Ketentuan | Hasil |
| --- | --- |
| `nama` berisi nama pengguna (3–50 karakter) | Sesuai |
| `email` berisi alamat email | Sesuai |
| `semester` berisi nomor semester (1–14) | Sesuai (3, 1, 2) |
| `tanggal` berformat tanggal | Sesuai (`YYYY-MM-DD`) |
| `jenis_pesan` berisi `pertanyaan` atau `saran` | Sesuai |
| `minat` berisi `HTML`, `CSS`, atau `HTML, CSS` | Sesuai |
| `prodi` berisi `SI` atau `TI` | Sesuai |
| `pesan` maksimal 300 karakter | Sesuai |

**Perbaikan:** Data `id` = 3 hanya berisi nama panggilan `Andi`, padahal label formulir meminta *Nama Lengkap*. Data diperbaiki melalui fasilitas **Edit** pada tab Browse, nilai `nama` diubah menjadi `Andi Pratama`, lalu diklik **Go**. phpMyAdmin menjalankan:

```sql
UPDATE `tbl_kontak_2611500062` SET `nama` = 'Andi Pratama' WHERE `tbl_kontak_2611500062`.`id` = 3;
```

**Pengujian:** phpMyAdmin menampilkan *"1 row affected."*, dan tab Browse menampilkan `id` 3 dengan nama `Andi Pratama`. Data lain tidak berubah. Hasil: **berhasil**.

---

## G. Mengekspor Struktur dan Data Basis Data

### G.1. Menentukan Pengaturan Ekspor

Ekspor dilakukan pada basis data `db_pwd_2611500062` melalui tab **Export** dengan pengaturan:

| Pengaturan | Nilai |
| --- | --- |
| Export method | **Quick** (menampilkan opsi minimal, mengekspor seluruh tabel dengan pengaturan bawaan) |
| Format | **SQL** (struktur dan data disimpan sebagai perintah SQL) |

**Pengujian:** Halaman Export menampilkan judul *Exporting tables from "db_pwd_2611500062" database*, opsi *Quick - display only the minimal options* terpilih, dan Format `SQL`. Hasil: **sesuai**.

### G.2. Mengekspor Basis Data ke Format SQL

Langkah:

1. Pilih `db_pwd_2611500062` pada panel navigasi phpMyAdmin.
2. Buka tab **Export**.
3. Pilih metode **Quick** dan format **SQL**.
4. Klik **Export**. phpMyAdmin mengirim berkas dengan nama `db_pwd_2611500062.sql` (header `Content-Disposition: attachment; filename="db_pwd_2611500062.sql"`).
5. Berkas disimpan ke direktori `pertemuan-10/`.

Struktur direktori setelah ekspor:

```
pertemuan-10/
├── index.php
├── fungsi.php
├── script.js
├── style.css
├── README.md
├── db_pwd_2611500062.sql
└── img/
    └── foto-profil.png
```

**Pengujian:** Berkas `pertemuan-10/db_pwd_2611500062.sql` ada dengan ukuran sekitar 2 KB, dan namanya sesuai pola `db_pwd_nim.sql`. Hasil: **berhasil**.

### G.3. Memeriksa Berkas Hasil Ekspor

Berkas `db_pwd_2611500062.sql` dibuka dan diperiksa:

| No. | Pemeriksaan | Lokasi pada berkas | Hasil |
| --- | --- | --- | --- |
| 1 | Perintah `CREATE TABLE` untuk `tbl_kontak_2611500062` | baris 30 | Ada, memuat 9 atribut: `id int`, `nama varchar(50)`, `email varchar(255)`, `semester tinyint`, `tanggal date`, `jenis_pesan varchar(20)`, `minat varchar(50)`, `prodi varchar(2)`, `pesan varchar(300)` |
| 2 | Bagian `INSERT INTO` berisi data awal | baris 46–49 | Ada, 3 baris data (Budi Santoso, Citra Lestari, Andi Pratama) |
| 3 | Kunci utama dan auto increment | baris 58–59 dan 68–69 | `ADD PRIMARY KEY (id)` dan `MODIFY id int NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4` |
| 4 | Nama tabel dan atribut cocok dengan struktur Bagian E | - | Sesuai |
| 5 | Data cocok dengan tampilan Browse Bagian F (termasuk perbaikan `Andi Pratama`) | - | Sesuai |

Catatan: phpMyAdmin menulis `PRIMARY KEY` dan `AUTO_INCREMENT` sebagai perintah `ALTER TABLE` terpisah setelah data dimasukkan. Hasil akhirnya tetap sama dengan rancangan.

**Pengujian tambahan (impor ulang):** Berkas SQL diimpor ke basis data sementara `tmp_cek_p10`. Perintah `CHECKSUM TABLE` menghasilkan nilai yang sama untuk tabel asli dan tabel hasil impor (`16981302`), dan `DESCRIBE` menunjukkan struktur yang sama. Basis data sementara kemudian dihapus. Artinya berkas ekspor lengkap dan dapat dipakai ulang. Hasil: **berhasil**.

---

## H. Penugasan Pertemuan 10 – Pengujian Hasil Akhir

| No. | Ketentuan hasil akhir | Pemeriksaan aktual | Hasil |
| --- | --- | --- | --- |
| 1 | Analisis kebutuhan data berdasarkan formulir Kontak P9 | Bagian C: 8 data formulir teridentifikasi, `minat[]` direpresentasikan sebagai teks dipisah koma | Sesuai |
| 2 | Satu tabel MySQL dengan sembilan atribut | `information_schema.COLUMNS` untuk `tbl_kontak_2611500062` = **9 kolom**, `id` PRIMARY KEY + AUTO_INCREMENT | Sesuai |
| 3 | Data awal dimasukkan dan diperiksa | `SELECT COUNT(*)` = **3 data**, dimasukkan lewat Insert (2) dan SQL `INSERT` (1), diperiksa lewat Browse dan diperbaiki lewat Edit | Sesuai |
| 4 | Ekspor struktur dan data ke `db_pwd_2611500062.sql` | Berkas ada di `pertemuan-10/`, memuat `CREATE TABLE` dan `INSERT INTO`, dan lolos uji impor ulang | Sesuai |
| 5 | Dokumentasi proses, cara menjalankan, dan hasil pengujian aktual | README ini (Bagian B–H) | Sesuai |
| 6 | Git/GitHub dikelola bertahap | Setiap subbagian di-commit dan di-push ke GitHub secara terpisah | Sesuai |
| 7 | Artefak P9 tidak berubah | `git diff` pada `pertemuan-09/` sejak awal P10 kosong | Sesuai |
| 8 | Aplikasi P10 tetap berjalan | `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php` status HTTP 200 | Sesuai |

### Cara Menjalankan / Memulihkan Basis Data

1. Jalankan Laragon, klik **Start All**.
2. Buka `http://localhost/phpmyadmin/`, login `root` tanpa password.
3. Jika basis data belum ada, buat basis data `db_pwd_2611500062`, pilih basis data tersebut, buka tab **Import**, pilih berkas `pertemuan-10/db_pwd_2611500062.sql`, lalu klik **Import**.
4. Buka tabel `tbl_kontak_2611500062` pada tab **Browse** untuk melihat data.
5. Aplikasi web P10 dibuka di `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php`. Pada P10, formulir belum terhubung ke MySQL; integrasi PHP–MySQL dibahas pada pertemuan berikutnya.
