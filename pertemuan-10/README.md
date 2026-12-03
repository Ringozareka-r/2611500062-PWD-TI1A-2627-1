# Pertemuan 10 – Analisis Kebutuhan Data dan Dasar MySQL Satu Tabel

## Identitas

- Nama: Ringo Zareka Ramadan
- NIM: 2611500062
- Mata Kuliah: Pemrograman Web Dasar (IS205)
- Tahun Akademik: 2026/2027 Gasal

## Deskripsi

Pertemuan 10 melanjutkan formulir Kontak dari Pertemuan 9. Di sini data dari formulir dianalisis dulu, lalu dibuatkan satu tabel MySQL lewat phpMyAdmin, diisi beberapa data awal, kemudian basis datanya diekspor ke file SQL. Pada pertemuan ini formulir belum tersambung ke database.

## B. Persiapan

### B.1. Baseline dari P9

Isi folder `pertemuan-09` disalin ke `pertemuan-10` sebagai titik awal. Setelah disalin saya cek halaman masih bisa dibuka lewat localhost, foto profil tampil, validasi JavaScript masih jalan, dan formulir masih bisa dikirim seperti di P9. Folder `pertemuan-09` tidak diubah.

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

### B.2. Lingkungan MySQL

Saya memakai Laragon (Apache 2.4.69, PHP 8.3.36, MySQL 8.4.3). Semua layanan dijalankan dengan tombol **Start All**, lalu halaman dibuka di:

`http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php`

### B.3. phpMyAdmin

Waktu pertama dibuka, `http://localhost/phpmyadmin/` malah muncul **403 Forbidden** karena ternyata phpMyAdmin belum terpasang di Laragon saya. Jadi saya unduh dulu phpMyAdmin 5.2.3 dari situs resminya, ekstrak ke `C:\laragon\etc\apps\phpMyAdmin\`, dan atur `AllowNoPassword` supaya bisa login sebagai `root` tanpa password. Setelah itu phpMyAdmin bisa dibuka dan sudah terhubung ke MySQL 8.4.3.

## C. Analisis Kebutuhan Data

### C.1. Data pada Formulir Kontak

Dari formulir Kontak di `index.php` ada 8 data yang dikirim (dilihat dari atribut `name`):

1. `nama` – text
2. `email` – email
3. `semester` – number
4. `tanggal` – date
5. `jenis_pesan` – radio (`pertanyaan` / `saran`)
6. `minat[]` – checkbox (`HTML`, `CSS`), bisa pilih lebih dari satu
7. `prodi` – select (`SI` / `TI`)
8. `pesan` – textarea

### C.2. Data yang Disimpan

Yang disimpan ke database hanya 8 data dari formulir di atas. Data profil mahasiswa di bagian *Tentang Saya* (NIM, IPK, dan lain-lain) tidak ikut disimpan karena bukan bagian dari formulir Kontak.

### C.3. Field `minat`

Karena checkbox memakai `name="minat[]"`, PHP menerimanya sebagai array. Supaya tetap cukup satu tabel, pilihan disimpan di satu kolom sebagai teks yang dipisah koma, misalnya `HTML`, `CSS`, atau `HTML, CSS`. Cara ini memang bukan normalisasi yang ideal, tapi cukup untuk latihan.

## D. Rancangan Tabel

### D.1. Nama Basis Data dan Tabel

- Basis data: `db_pwd_2611500062`
- Tabel: `tbl_kontak_2611500062`

### D.2–D.4. Atribut, Tipe Data, dan Primary Key

Ukuran tipe data saya sesuaikan dengan batasan di formulir (`maxlength`, `min`/`max`, dan nilai pilihan yang ada). Ditambah kolom `id` sebagai primary key dengan `AUTO_INCREMENT` supaya tiap baris punya identitas sendiri walaupun namanya sama.

| Atribut | Tipe Data | Keterangan |
| --- | --- | --- |
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT |
| `nama` | VARCHAR(50) | sesuai `maxlength="50"` |
| `email` | VARCHAR(255) | alamat email |
| `semester` | TINYINT | angka 1–14 |
| `tanggal` | DATE | format `YYYY-MM-DD` |
| `jenis_pesan` | VARCHAR(20) | `pertanyaan` / `saran` |
| `minat` | VARCHAR(50) | contoh `HTML, CSS` |
| `prodi` | VARCHAR(2) | `SI` / `TI` |
| `pesan` | VARCHAR(300) | sesuai `maxlength="300"` |

Jadi totalnya ada 9 atribut.

## E. Membuat Basis Data dan Tabel di phpMyAdmin

### E.1–E.2. Membuat Basis Data

Login ke phpMyAdmin, buka menu **Databases**, isi `db_pwd_2611500062`, collation dibiarkan bawaan (`utf8mb4_0900_ai_ci`), lalu klik **Create**. Database baru muncul di panel kiri dan masih kosong.

### E.3–E.4. Membuat Tabel

Pilih database tadi, buat tabel `tbl_kontak_2611500062` dengan 9 kolom, lalu isi nama, tipe, dan panjang sesuai rancangan di atas. Pada kolom `id` dipilih index **PRIMARY** dan dicentang **A_I**. Setelah **Save**, tab Structure menampilkan 9 kolom dan `id` sudah jadi primary key dengan auto increment.

### E.5. Versi Perintah SQL (DDL)

Langkah di atas sebenarnya sama dengan perintah berikut:

```sql
CREATE DATABASE db_pwd_2611500062;
USE db_pwd_2611500062;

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

Waktu saya cek dengan `SHOW CREATE TABLE`, hasil dari phpMyAdmin hampir sama. Bedanya phpMyAdmin menambahkan `NOT NULL` di tiap kolom (karena opsi Null tidak dicentang) dan menuliskan engine `InnoDB`.

### E.6. Cek Struktur

Struktur dicek lagi lewat tab Structure dan `DESCRIBE tbl_kontak_2611500062;`. Semua kolom dan tipenya sudah sesuai rancangan, jadi tidak ada yang perlu diperbaiki.

## F. Data Awal

### F.1. Insert lewat phpMyAdmin

Dua data dimasukkan sekaligus lewat tab **Insert** (kolom `id` dibiarkan kosong):

- Budi Santoso – budi@example.com – semester 3 – 2026-11-20 – saran – HTML, CSS – SI
- Citra Lestari – citra@example.com – semester 1 – 2026-11-22 – pertanyaan – CSS – TI

`id` terisi otomatis 1 dan 2.

### F.2. Insert lewat Perintah SQL

Data ketiga dimasukkan lewat tab **SQL**:

```sql
INSERT INTO tbl_kontak_2611500062
    (nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan)
VALUES
    ('Andi', 'andi@example.com', 2, '2026-11-15',
     'pertanyaan', 'HTML, CSS', 'TI', 'Saya ingin belajar pemrograman web.');
```

Data ini mendapat `id` 3.

### F.3–F.4. Cek dan Perbaikan Data

Di tab **Browse** ketiga data tampil dengan benar. Nilai setiap kolom juga sudah sesuai aturan formulir (semester 1–14, prodi `SI`/`TI`, dan seterusnya).

Ada satu yang saya perbaiki: data `id` 3 cuma berisi nama panggilan `Andi`, padahal formulirnya minta nama lengkap. Lewat tombol **Edit** namanya saya ubah jadi `Andi Pratama`.

## G. Ekspor Basis Data

Ekspor dilakukan dari tab **Export** di database `db_pwd_2611500062` dengan metode **Quick** dan format **SQL**. File hasilnya, `db_pwd_2611500062.sql`, saya simpan di folder `pertemuan-10/`.

Waktu dibuka, isi filenya sudah lengkap: ada `CREATE TABLE` dengan 9 kolom, `INSERT INTO` dengan 3 data (termasuk nama `Andi Pratama` yang sudah diperbaiki), serta primary key dan auto increment di bagian `ALTER TABLE`. Saya juga coba impor file ini ke database sementara untuk memastikan bisa dipakai lagi, dan hasilnya sama dengan tabel aslinya. Database sementara itu lalu dihapus.

## H. Hasil Akhir

| No. | Yang dikerjakan | Hasil |
| --- | --- | --- |
| 1 | Analisis 8 data formulir Kontak | Selesai |
| 2 | Tabel `tbl_kontak_2611500062` dengan 9 atribut | Berhasil dibuat |
| 3 | Memasukkan dan memeriksa 3 data awal | Berhasil |
| 4 | Ekspor ke `db_pwd_2611500062.sql` | Berhasil, bisa diimpor ulang |
| 5 | Halaman P10 tetap bisa dibuka di localhost | Berhasil |
| 6 | Folder P9 tidak diubah | Ya |

## Cara Menjalankan

1. Buka Laragon lalu klik **Start All**.
2. Buka `http://localhost/phpmyadmin/` dan login sebagai `root` tanpa password.
3. Kalau database belum ada, buat `db_pwd_2611500062`, lalu impor file `pertemuan-10/db_pwd_2611500062.sql` lewat tab **Import**.
4. Halaman web bisa dibuka di `http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-10/index.php`.
