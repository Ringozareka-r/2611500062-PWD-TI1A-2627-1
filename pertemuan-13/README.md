# Latihan Pertemuan 13

CRUD - UPDATE I: Pemilihan Data dan Formulir Edit.

Pada pertemuan 13, perubahan yang diterapkan:

1. Menyalin artefak dari pertemuan 12 ke folder `pertemuan-13`.
2. Menambahkan tautan Edit pada setiap record data kontak berdasarkan primary key.
3. Menerima dan memvalidasi parameter `id` melalui GET.
4. Mengambil satu record memakai MySQLi prepared statement.
5. Menampilkan data lama pada formulir edit (prefill).
6. Mencegah pengiriman formulir pada mode edit. Penyimpanan perubahan (UPDATE) dikerjakan pada P14.

## B.1 Pemeriksaan Artefak Baseline P12

- Direktori sumber: `pertemuan-12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Berhasil
- Fitur CREATE: Berhasil

**Catatan hasil pemeriksaan:** Aplikasi P12 dapat dijalankan melalui localhost dan data kontak tampil. Penyimpanan data baru dengan kode P12 berhasil.

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada. Fitur CREATE diuji pada salinan sementara basis data.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:** `C:\laragon\www\2611500062-PWD-TI1A-2627-1\pertemuan-13`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_2611500062.sql`: Tersedia
- `img/foto-profil.png`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P13:** http://localhost/2611500062-PWD-TI1A-2627-1/pertemuan-13/

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Berhasil

**Catatan hasil pemeriksaan:** Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada.

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2611500062`
- Nama tabel: `tbl_kontak_2611500062`
- Atribut primary key: `id`
- Tipe data `id`: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: 5
- Record yang tersedia untuk pengujian: ID 1, 2, 3, 4, dan 5

**Hasil pemeriksaan:**

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya

**Catatan:** Tidak ada kendala.

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key

| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | id=1 | Sesuai |
| 2 | Dipilih | id=2 | Sesuai |

**Catatan hasil pengujian:** Tautan Edit membuka URL dengan ID record yang sesuai.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET

| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| --- | --- | --- |
| 1 | Bilangan bulat positif | Lolos validasi |
| `abc` | Bukan bilangan bulat | Ditolak |
| `0` | Di bawah batas minimal 1 | Ditolak |

**Catatan hasil pengujian:** ID 1 lolos, sedangkan `abc` dan `0` menampilkan pesan "ID data tidak valid."

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

```sql
SELECT * FROM tbl_kontak_2611500062 WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID bertipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record sebagai larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan Kondisi

| Kondisi | Pesan aplikasi |
| --- | --- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |

### 4. Hasil Pengujian

| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| --- | --- | --- | --- |
| 1 | Record tersedia | Data berhasil ditemukan. | Sesuai |
| 999 | Record tidak tersedia | Data dengan ID tersebut tidak ditemukan. | Sesuai |

### 5. Catatan Hasil Pengujian

ID 1 sampai 5 ditemukan, sedangkan ID 999 tidak ditemukan.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## G.1 Penentuan Sumber Nilai Formulir

| Variabel | Fungsi |
| --- | --- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |

**Hasil pemeriksaan kode:**

- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai

**Catatan hasil pemeriksaan:** Sumber nilai formulir sudah dibedakan antara data hasil SELECT dan old input.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## G.2 Pengolahan Data Minat untuk Checkbox

```php
$minatForm = $recordDitemukan
	? array_map("trim", explode(",", $dataEdit["minat"]))
	: ($oldInput["minat"] ?? []);
```

- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
- Contoh: teks `HTML, CSS` menjadi larik `["HTML", "CSS"]`

**Catatan hasil pemeriksaan:** Data minat dari basis data diubah menjadi larik dengan `explode()` dan `trim`. Jika record tidak ditemukan, dipakai old input atau larik kosong.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## G.3 Penerapan Nilai Awal pada Input dan Textarea

| Elemen | Sumber nilai | Pengamanan keluaran | Hasil |
| --- | --- | --- | --- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` | Sesuai |
| Email | `$nilaiForm["email"]` | `bersihkan()` | Sesuai |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` | Sesuai |
| Tanggal | `$nilaiForm["tanggal"]` | `bersihkan()` | Sesuai |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` | Sesuai |

**Catatan hasil pemeriksaan:** Keempat input dan textarea memakai `$nilaiForm` serta diamankan dengan `bersihkan()`.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## G.4 Pengujian Prefill Radio, Checkbox, dan Select

**Data pilihan pada record yang diuji:**

- ID record: 1
- Jenis pesan: Saran
- Minat: HTML, CSS
- Program studi: Sistem Informasi

| Elemen | Data pada record | Hasil tampilan |
| --- | --- | --- |
| Radio jenis pesan | Saran | Sesuai |
| Checkbox HTML | Dipilih | Sesuai |
| Checkbox CSS | Dipilih | Sesuai |
| Select program studi | Sistem Informasi | Sesuai |

**Pemeriksaan formulir tambah:**

- Radio jenis pesan: Sesuai
- Checkbox minat: Sesuai
- Select program studi: Sesuai

**Catatan hasil pengujian:** Pilihan radio, checkbox, dan select pada mode edit sesuai data record. Pada mode tambah, old input tetap tampil setelah validasi gagal.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## G.5 Pengujian Mode Formulir Tambah dan Edit

### 1. Mode Tambah

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
- Validasi JavaScript: Berfungsi

### 2. Mode Edit

- Data awal formulir: Sesuai
- Tombol Kirim: Tidak ditampilkan
- Tombol Batal: Tidak ditampilkan
- Keterangan penyimpanan perubahan P14: Ditampilkan
- Pengiriman formulir edit: Dicegah

**Catatan hasil pengujian:** Mode tambah menampilkan tombol Kirim dan Batal serta validasi JavaScript berjalan. Mode edit hanya menampilkan data awal dan tidak mengirim formulir.

**Batas implementasi P13:** Formulir edit belum menyimpan perubahan. Operasi UPDATE dikembangkan pada P14.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.


## Riwayat Commit

| Commit | Yang di-commit |
| --- | --- |
| `menambahkan pemilihan data dan formulir edit P13` | `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, `img/foto-profil.png`, `db_pwd_2611500062.sql`, dan `README.md` (bagian A-G dalam satu commit). |
