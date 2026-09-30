# Export dan cetak

> **Ringkas:** menyimpan riwayat dan rekap ke Excel atau CSV, dan mencetaknya (termasuk menyimpan sebagai PDF).

Tombol **Excel**, **CSV**, dan **Cetak** ada di kanan atas tabel, di menu **Riwayat** dan **Rekap**. Yang disimpan atau dicetak adalah **tampilan yang sedang terbuka**, dengan rentang tanggal yang sedang dipilih.

## Excel (.xlsx)

1. Pilih rentang tanggal (atau bulan di Rekap).
2. Tekan **Excel**.
3. Pilih folder dan nama file, lalu simpan.

File bisa dibuka di Microsoft Excel, LibreOffice, atau Google Sheets. Tanggal, jam, dan angka tersimpan sebagai angka sungguhan, jadi bisa langsung dijumlahkan atau disaring.

| Dari menu | Isi file Excel |
|---|---|
| **Riwayat**, tampilan **Per hari** | Daftar hadir: karyawan ke bawah, tanggal ke samping. |
| **Riwayat**, tampilan **Semua scan** | Setiap scan. |
| **Rekap** | Dua lembar: **Ringkasan** (satu baris per karyawan) dan **Rincian** (satu baris per karyawan per hari). |

Lembar **Ringkasan** di Rekap berisi: PIN, Nama, Departemen, Jadwal, Hari kerja, Hadir, Terlambat (kali dan menit), Pulang cepat (kali dan menit), Lupa absen pulang, Alpa, Izin, Sakit, Cuti, Dinas luar, Jam kerja (jam), dan Lembur (jam). Kolom lembur tidak ada bila lembur tidak dihitung di hari mana pun.

Nama file awalnya berisi rentang tanggal, misalnya `rekap-absen-2026-09-01_2026-09-30.xlsx`.

## CSV

Tombol **CSV** menyimpan satu tabel sebagai file teks yang dipisah koma. Format ini berguna untuk dimasukkan ke program gaji atau aplikasi lain. File ini juga bisa dibuka di Excel.

Di menu **Rekap**, CSV berisi ringkasan semua karyawan. Bila rincian satu karyawan sedang terbuka, CSV berisi rincian per hari karyawan itu.

## Cetak dan PDF

1. Tekan **Cetak**.
2. Jendela cetak dari sistem operasi terbuka. Pilih printer, atau pilih **Simpan sebagai PDF** (namanya bisa sedikit berbeda di tiap komputer, misalnya **Save as PDF** atau **Microsoft Print to PDF**).

Hasil cetak memakai kertas **A4 mendatar**. Judulnya berisi nama kantor (bila diisi di **Pengaturan**) dan periodenya. Menu dan tombol tidak ikut tercetak, sedangkan warna kotak di daftar hadir Riwayat tetap tercetak. Di Riwayat tampilan **Semua scan**, semua scan di rentang itu ikut tercetak, bukan hanya halaman yang sedang tampil.

> [!TIP]
> Isi **Nama kantor** di menu **Pengaturan** supaya judul laporan Excel dan hasil cetak menyebut nama kantor Anda.
