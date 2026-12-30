# Latihan Pertemuan 14

Pada pertemuan 14, saya melakukan:

1. Mempelajari ruang lingkup: memproses formulir edit (UPDATE).
2. Memeriksa aplikasi P13: daftar data, formulir edit, dan tambah data berjalan.
3. Menyalin proyek P13 ke folder `pertemuan-14` (tanpa README dan SQL).
4. Memeriksa basis data dan tabel `tbl_kontak_2611500062` (`id` primary key, AUTO_INCREMENT).
5. Mempelajari alur UPDATE: POST, validasi, simpan, redirect (PRG), lalu dibaca lagi (READ).
6. Memeriksa formulir: mode edit masih dicegah terkirim, mode tambah punya tombol Kirim dan Batal.
7. Mengaktifkan pengiriman formulir edit dengan menghapus `onsubmit="return false;"`.
8. Menambahkan input tersembunyi `aksi` (tambah/update) dan `id`.
9. Membedakan tombol: tambah (Kirim, Batal), edit (Simpan Perubahan, tautan Batal).
10. Memeriksa bahwa formulir hanya diproses saat metode permintaan `POST`.
11. Menolak aksi selain `tambah` dan `update`.
12. Memvalidasi `id` untuk aksi `update` sebagai bilangan bulat minimal 1.
13. Memeriksa urutan: metode, aksi, lalu primary key, masing-masing berhenti dengan `exit`.
14. Mengambil data teks dan checkbox dari `$_POST`; pilihan ganda dibuang dengan `array_unique()`.
15. Memeriksa normalisasi: `trim()`, pembatasan `HTML`/`CSS`, `array_unique()`, `array_values()`.
16. Merapikan validasi PHP agar sama untuk tambah dan edit.
17. Memastikan `$oldInput` memuat delapan isian formulir.
18. Menyimpan kesalahan dan isian ke session; simpan data hanya jika tidak ada kesalahan.
19. Memeriksa record ada di tabel sebelum diubah.
20. Menyusun kueri `UPDATE` delapan kolom dengan `WHERE id = ?`.
21. Menyiapkan statement UPDATE dengan `mysqli_prepare()`.
22. Mengikat sembilan parameter bertipe `ssisssssi`.
23. Menjalankan UPDATE dan menyimpan pesan berhasil atau gagal.
24. Menangani kegagalan `mysqli_prepare()`; proses tambah data tetap ada.
25. Memeriksa pola PRG: POST diproses, lalu `header()` dan `exit`.
26. Jika UPDATE gagal, kembali ke `index.php?id=...#contact`.
27. Memeriksa bahwa UPDATE gagal tetap membawa `id` yang sama.
28. Memeriksa pesan berhasil dan pesan kesalahan tampil di atas formulir.
29. Mengambil lalu menghapus session `blokir_form`.
30. Memeriksa isian disimpan ke session pada setiap kondisi gagal.
31. Menambahkan `$hasOldInput` untuk tahu ada isian lama atau tidak.
32. Isian terakhir diutamakan; kalau tidak ada, dipakai data dari database.
33. Menguji semester `0`: seluruh isian edit tetap tampil.
34. Menguji ID `abc` dan `999`: pesan tampil tanpa tombol Simpan; POST dengan ID `abc` memblokir formulir.
35. Memeriksa `aksi=tambah`, `aksi=update` dengan `id`, dan tanpa aksi jika record tidak ada.
36. Memeriksa tombol Simpan Perubahan hanya ada jika record ditemukan.
37. Menyembunyikan formulir saat diblokir (diuji sementara dengan `$blokirForm = true`, lalu dihapus).
38. Mengubah pesan data ID 5 lewat aplikasi, lalu memastikan perubahan tampil di daftar data.
39. Mengekspor database setelah pengujian.

## Riwayat Commit

| Commit | Yang di-commit |
| --- | --- |
| `mendokumentasikan ruang lingkup pengembangan P14` | README: ruang lingkup. |
| `memeriksa artefak P13 untuk pengembangan P14` | README: hasil pemeriksaan P13. |
| `menyiapkan direktori dan lingkungan pengembangan pertemuan-14` | Salinan kode P13 ke `pertemuan-14`. |
| `memeriksa kesiapan basis data dan tabel kontak P14` | README: hasil pemeriksaan basis data. |
| `mendokumentasikan pemahaman alur UPDATE P14` | README: alur UPDATE. |
| `memeriksa struktur formulir edit P14` | README: hasil pemeriksaan formulir. |
| `mengaktifkan pengiriman formulir edit melalui POST` | `index.php`: `onsubmit` dihapus. |
| `menambahkan aksi formulir dan primary key P14` | `index.php`: input tersembunyi `aksi` dan `id`. |
| `membedakan tombol formulir tambah dan edit P14` | `index.php`: tombol Simpan Perubahan dan tautan Batal. |
| `memeriksa metode permintaan formulir P14` | README: pemeriksaan metode POST. |
| `menambahkan pemeriksaan aksi formulir P14` | `index.php`: pemeriksaan `$aksiForm`. |
| `menambahkan validasi primary key untuk UPDATE P14` | `index.php`: validasi `id` dari POST. |
| `menyelesaikan pemeriksaan permintaan UPDATE P14` | README: urutan pemeriksaan permintaan. |
| `menyesuaikan pengambilan data formulir P14` | `index.php`: pengambilan data diringkas. |
| `mendokumentasikan normalisasi data masukan P14` | README: normalisasi data. |
| `menyesuaikan validasi data masukan P14` | `index.php`: validasi sisi peladen. |
| `menyusun nilai masukan formulir untuk P14` | README: isi larik `$oldInput`. |
| `menambahkan penanganan kesalahan validasi P14` | `index.php`: cabang kesalahan, update, dan tambah. |
| `menambahkan pemeriksaan keberadaan record untuk UPDATE P14` | `index.php`: `SELECT id` sebelum UPDATE. |
| `menyusun kueri UPDATE tabel kontak P14` | `index.php`: kueri `UPDATE`. |
| `menyiapkan statement UPDATE menggunakan mysqli_prepare` | `index.php`: `mysqli_prepare()`. |
| `mengikat parameter kueri UPDATE P14` | `index.php`: `mysqli_stmt_bind_param()`. |
| `menjalankan kueri UPDATE menggunakan mysqli P14` | `index.php`: eksekusi UPDATE. |
| `menyelesaikan proses UPDATE dan penanganan kegagalan P14` | `index.php`: penanganan gagal disiapkan. |
| `mendokumentasikan konsep PRG pada P14` | README: pola PRG. |
| `menambahkan redirect PRG berdasarkan hasil UPDATE P14` | `index.php`: tujuan redirect. |
| `mendokumentasikan pemertahanan konteks edit P14` | README: konteks edit. |
| `memeriksa penampilan flash message P14` | README: pesan berhasil dan gagal. |
| `menambahkan pengelolaan session untuk PRG P14` | `index.php`: `$blokirForm`. |
| `mempertahankan nilai masukan gagal UPDATE P14` | README: penyimpanan isian saat gagal. |
| `mengambil kembali nilai masukan dari session P14` | `index.php`: `$hasOldInput`. |
| `menentukan sumber nilai formulir berdasarkan session P14` | `index.php`: `$nilaiForm` dan `$minatForm`. |
| `mempertahankan nilai seluruh elemen formulir edit P14` | README: hasil uji isian lama. |
| `menangani kondisi primary key dan record tidak ditemukan P14` | README: hasil uji ID tidak valid. |
| `memastikan pemisahan aksi formulir tambah dan edit P14` | README: aksi tiap mode. |
| `memastikan formulir edit berdasarkan record yang ditemukan P14` | README: tombol sesuai record. |
| `mengatur penampilan formulir berdasarkan kondisi blokir P14` | `index.php`: `if (!$blokirForm)`. |
| `memverifikasi hasil UPDATE melalui READ P14` | README: verifikasi UPDATE. |
| `mengekspor basis data akhir P14` | `db_pwd_2611500062.sql` terbaru. |
