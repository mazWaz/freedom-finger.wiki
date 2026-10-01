# Absen hari ini

> **Ringkas:** cara membaca halaman **Hari ini**: siapa yang sudah datang, siapa yang terlambat, dan siapa yang belum datang.

Halaman **Hari ini** adalah halaman pertama yang tampil saat aplikasi dibuka. Isinya diperbarui langsung setiap ada karyawan yang absen, tanpa perlu menekan apa pun.

![Halaman Hari ini](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/hari-ini.webp)

## Sebaran jam scan

Garis waktu paling atas menunjukkan kapan karyawan absen hari ini. Satu titik = satu kali absen ("scan").

| Tanda | Artinya |
|---|---|
| Titik penuh | Scan pertama seseorang hari ini (jam datang). |
| Titik penuh merah | Scan pertama yang terlambat. |
| Titik kosong | Scan berikutnya (misalnya saat pulang). |
| Garis putus-putus **Masuk** dan **Pulang** | Jam masuk dan jam pulang menurut jadwal. |
| Bidang berwarna tipis setelah garis Masuk | Waktu toleransi terlambat. |

Arahkan kursor ke sebuah titik untuk melihat nama dan jamnya. Bila kantor Anda memakai lebih dari satu jadwal, tiap jadwal punya warna sendiri (diatur di menu **Jam kerja**).

## Ringkasan dan saringan

Di bawah garis waktu ada kalimat ringkas, misalnya **12 dari 15 karyawan sudah datang**. Pada hari libur atau hari tanpa jadwal kerja, tulisannya berubah, misalnya **Hari ini bukan hari kerja.**

Tombol saringan di bawahnya menampilkan kelompok karyawan tertentu:

| Saringan | Isinya |
|---|---|
| **Semua** | Semua karyawan yang dijadwalkan hari ini atau yang sudah absen. |
| **Belum datang** | Dijadwalkan kerja hari ini, belum absen, dan tidak ada catatan izin. |
| **Terlambat** | Scan pertama lewat dari jam masuk ditambah toleransi. |
| **Izin** | Punya catatan izin, sakit, cuti, atau dinas luar untuk hari ini. |
| **Tepat waktu** | Datang sebelum batas toleransi. |
| **Di luar jadwal** | Absen di hari yang bukan jadwal kerjanya, misalnya hari libur. |

Kolom **Cari nama atau PIN** di sebelah kanan menyaring kartu berdasarkan nama atau PIN.

## Kartu karyawan

Setiap karyawan punya satu kartu. Isinya:

- **Nama**, dan nama jadwalnya bila kantor memakai lebih dari satu jadwal.
- **Jam datang** dan keterangannya, misalnya **terlambat 12 mnt** atau **tepat waktu**.
- Keterangan tambahan, misalnya **pulang 17:05**, **koreksi manual**, atau **jadwal masuk 08:00** untuk yang belum datang.

Kartu yang baru absen disorot sebentar. Bila kartunya banyak, kartu dibagi ke beberapa halaman.

**Klik kartu** untuk membuka rinciannya: status hari ini, jadwal hari ini, daftar semua scan beserta caranya (Jari, Wajah, Kartu, Password, atau koreksi manual), dan dua tombol:

- **Catat izin, sakit, atau cuti** (atau **Ubah catatan izin** bila sudah ada),
- **Tambah koreksi absen**, untuk karyawan yang lupa scan.

Lihat [Izin dan koreksi](Izin-dan-Koreksi).

## Semua scan hari ini

Bagian **Semua scan hari ini** di bawah (klik untuk membuka) berisi daftar semua absen hari ini, terbaru di atas. Kolomnya:

| Kolom | Isi |
|---|---|
| **Jam** | Jam scan. |
| **Nama**, **PIN** | Siapa yang scan. |
| **Dihitung sebagai** | **Masuk** atau **Pulang** menurut aturan rekap (lihat di bawah). Tanda "–" berarti scan itu tidak dihitung. |
| **Verifikasi** | Cara absen: Jari, Wajah, Kartu, Password, atau Manual (koreksi). |

> [!NOTE]
> Tombol masuk/pulang di mesin **tidak dipakai**. Aplikasi menghitung sendiri: scan pertama hari itu = **Masuk**, scan terakhir = **Pulang** bila jaraknya minimal 60 menit (bisa diubah) dari scan pertama. Scan yang lebih dekat dianggap scan ganda. Di hari jam bebas, scan terakhir selalu pulang, dan masuk tanpa pulang dipasangkan dengan scan berikutnya dalam 24 jam walau sudah besoknya. Lihat [Riwayat dan rekap](Riwayat-dan-Rekap#aturan-hitung).

## Pesan di atas halaman

Kadang ada kotak merah di bagian atas halaman:

- **Belum ada mesin terhubung...**: mesin belum pernah tersambung. Lihat [Menghubungkan mesin](Menghubungkan-Mesin).
- **1 dari 2 mesin terhubung...**: ada mesin yang terputus. Absennya masuk setelah tersambung lagi.
- **IP komputer ini berubah...**: ubah **Server IP** di mesin sesuai petunjuk. Lihat [Menghubungkan mesin](Menghubungkan-Mesin#jaga-agar-alamat-ip-komputer-tidak-berubah).
