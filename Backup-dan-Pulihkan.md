# Backup dan pulihkan

> **Ringkas:** bagaimana data Anda dicadangkan otomatis, cara membuat backup sendiri, dan cara memulihkan data dari backup.

Backup adalah salinan data Anda: semua absen, data karyawan (termasuk data jari dan wajah), izin, koreksi, dan pengaturan. Bila komputer rusak atau data terhapus, backup dipakai untuk mengembalikannya.

![Menu Backup](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/backup.webp)

## Backup otomatis

Anda tidak perlu melakukan apa pun:

- Aplikasi membuat backup **sekali sehari**, saat aplikasi **pertama kali hidup hari itu**.
- **30 backup terakhir** disimpan. Yang lebih lama dihapus otomatis.
- Backup di hari yang sama menimpa backup hari itu.

Folder bawaannya adalah **Freedom Finger Backup** di folder pengguna Anda, misalnya:

| Komputer | Folder backup bawaan |
|---|---|
| Windows | `C:\Users\<nama pengguna>\Freedom Finger Backup` |
| Mac | `/Users/<nama pengguna>/Freedom Finger Backup` |
| Linux | `/home/<nama pengguna>/Freedom Finger Backup` |

Folder ini sengaja bukan folder Dokumen, karena folder Dokumen sering disinkronkan ke OneDrive atau layanan cloud lain, sedangkan backup berisi data jari dan wajah.

Setiap backup terdiri dari dua file bertanggal, misalnya `freedom-finger-2026-09-30.db` (absen dan data karyawan) dan `aplikasi-2026-09-30.json` (nama lengkap, jam kerja, izin, dan pengaturan lain).

## Menu Backup

Menu **Backup** menunjukkan kapan backup terakhir dibuat, misalnya **Backup terakhir hari ini, pukul 08:02**. Bila backup terakhir sudah lebih dari 7 hari, tulisannya menjadi peringatan merah.

| Tombol | Fungsinya |
|---|---|
| **Backup sekarang** | Membuat backup saat itu juga. |
| **Pulihkan dari backup…** | Mengganti semua data dengan isi sebuah backup. |
| **Ganti folder** | Memilih folder lain untuk backup, misalnya flashdisk atau hard disk eksternal. |

> [!TIP]
> Sesekali salin folder backup ke tempat lain, misalnya hard disk eksternal yang disimpan di lemari terkunci. Bila komputer hilang atau rusak, backup di komputer yang sama ikut hilang.

## Memulihkan dari backup

1. Buka menu **Backup**, tekan **Pulihkan dari backup…**.
2. Pilih file backup, misalnya `freedom-finger-2026-09-30.db`.
3. Baca konfirmasinya, lalu tekan **Pulihkan**.
4. Aplikasi **mulai ulang** dengan sendirinya dan memakai data dari backup.

Yang perlu Anda tahu:

- **Database lama tidak dibuang.** Absen dan data karyawan sebelum dipulihkan disimpan sebagai `absensi-sebelum-pulih.db` di folder data aplikasi, jadi masih bisa dipilih lagi lewat **Pulihkan dari backup…**.
- File `aplikasi-<tanggal>.json` dengan tanggal yang sama, di folder yang sama dengan file `.db`, ikut dipulihkan (nama lengkap, jam kerja, izin, koreksi, dan sebagainya). Karena itu jangan mengganti nama kedua file backup.
- **Kata sandi aplikasi dan pengaturan backup komputer ini tidak ikut berubah.**
- **Absen yang masuk sesudah backup dibuat tidak hilang:** saat aplikasi hidup lagi, aplikasi menarik ulang absen dari mesin.

## Pindah ke komputer baru

1. Di komputer lama, buka menu **Backup**, tekan **Backup sekarang**.
2. Salin dua file backup terbaru (`freedom-finger-<tanggal>.db` dan `aplikasi-<tanggal>.json`) ke komputer baru, misalnya lewat flashdisk. Simpan keduanya di folder yang sama.
3. Pasang Freedom Finger di komputer baru. Lihat [Memasang aplikasi](Memasang-Aplikasi).
4. Buat kata sandi, lalu buka menu **Backup** dan tekan **Pulihkan dari backup…**. Pilih file `.db` tadi.
5. Ubah **Server IP** di mesin ke alamat IP komputer baru. Lihat [Menghubungkan mesin](Menghubungkan-Mesin).
6. Tutup aplikasi di komputer lama lewat menu tray **Keluar (absen tidak diterima)**, lalu uninstall.

> [!WARNING]
> Backup berisi **data sidik jari dan wajah** karyawan. Simpan di tempat aman dan jangan dibagikan atau diunggah ke tempat umum.
