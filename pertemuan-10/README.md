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
