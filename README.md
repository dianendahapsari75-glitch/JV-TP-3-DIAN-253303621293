## TP14 - Form Input dan Validasi (Character Manager v0.6)

## Screenshot
Error nama kosong:

![Error nama kosong](screenshot/tp14-error-kosong.png)

Error nama duplikat:

![Error nama duplikat](screenshot/tp14-error-duplikat.png)

Sukses, kartu baru tampil di daftar:

![Sukses dengan kartu baru](screenshot/tp14-sukses.png)

## Lokasi aturan validasi
Aturan MAGE tidak boleh di atas level 60 ditaruh di Model (Character) karena itu aturan bisnis tentang data karakter, bukan soal cara mengetik. Dengan begitu aturan tetap berlaku untuk data yang tidak melewati form, dan form cukup menampilkan ex.getMessage() tanpa perubahan pada CharacterFormPanel. Batas 20 karakter di daftar ditaruh di Model (CharacterManager) karena hanya manager yang mengetahui jumlah isi daftar, sedangkan satu object Character tidak bisa memeriksanya dan View sebaiknya tidak menghitung sendiri. Larangan spasi ganda di dalam nama ditaruh di View (CharacterFormPanel.validateName) karena menyangkut cara pengguna mengetik, sehingga cukup ditolak dengan pesan yang mengarahkan perbaikan di dekat field yang bersangkutan.

## Tabel uji
|No | Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap |
|---|--    -|---|---|---|
| 1 | Nama   kosong | Nama wajib diisi, border merah, fokus ke field nama | (isi) | View |
| 2 | Nama   berisi spasi saja | Nama wajib diisi, karena trim() | (isi) | View |
| 3 | Nama "Ab" | Nama harus 3-20 karakter | (isi) | View |
| 4 | Nama "Ar@juna1" | Nama hanya huruf dan spasi | (isi) | View |
| 5 | Nama "Ar  juna" (dua spasi) | Nama tidak boleh berisi spasi ganda | (isi) | View |
| 6 | Nama "arjuna" (Arjuna sudah ada) | Nama sudah dipakai | (isi) | View, memanggil isNameTaken di Model |
| 7 | MAGE, level 61, nama "Zed Dua" | MAGE tidak boleh level di atas 60 | (isi) | Model |
| 8 | MAGE, level 60, nama "Zed Satu" | Sukses, kartu baru tampil | (isi) | Tidak ada, lolos |
| 9 | Mengetik 100 di spinner level | Tidak diterima | (isi) | Komponen JSpinner dan commitEdit |
| 10 | Menambah karakter ketika daftar penuh | Daftar penuh: maksimal 20 karakter | (isi) | Model |

Catatan hasil nyata: (isi jika ada hasil yang berbeda dari harapan, lalu tulis tindakan perbaikannya. Contoh yang bisa dicek dari kode: setiap pesan dari Model selalu menandai spinner level dengan border merah, termasuk pesan "Daftar penuh" yang sebenarnya tidak berkaitan dengan level. Perbaikan yang direncanakan adalah membedakan jenis kesalahan Model sehingga field yang ditandai sesuai penyebabnya.)

## Kompromi sementara pada sprint ini
Tombol Simpan memakai ActionListener minimal berupa lambda yang langsung memanggil onSave(), sehingga satu class menangani peristiwa, membaca input, dan memutuskan apa yang dilakukan, padahal pemisahan itu baru dibahas penuh di Pertemuan 9. Form juga memanggil manager.addCharacter() langsung dari View, sehingga View mengetahui cara kerja Model dan keduanya saling terikat. Kompromi ini dipilih agar alur validasi dan umpan balik bisa diuji lebih dulu, dan nantinya dirapikan dengan menaruh logika ini di perantara (Controller) sehingga View hanya meneruskan peristiwa.

## Bagian D
Google Docs: [Klik di sini](https://docs.google.com/document/d/1vtAFFo-Ib5FaMI1suDCLjX7u2ScYpY1Vp-vLQ5RRC94/edit?usp=sharing)