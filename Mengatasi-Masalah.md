# Mengatasi masalah

> **Ringkas:** gejala yang sering terjadi dan cara mengatasinya, langkah demi langkah.

## Mesin tidak terhubung

Tandanya: di kiri atas tertulis **Belum ada mesin** atau **0/1 mesin terhubung** berwarna merah.

Periksa berurutan:

1. **Menu mesin sedang terbuka?** Mesin tidak mengirim apa pun selama menunya terbuka. Keluar sampai ke layar utama, lalu tunggu 2 menit.
2. **Mesin menyala dan tersambung ke jaringan kantor?** Kabel jaringan terpasang, atau Wi-Fi mesin tersambung ke jaringan yang sama dengan komputer.
3. **Isian menu mesin sudah benar?** Buka **Menu → Jaringan** di mesin dan cocokkan dengan menu **Pengaturan** di aplikasi, bagian **Alamat untuk mesin**: **Mode Internet**, **Server IP** sama dengan IP komputer, **Server Port 8013**, **Server Req Ya**.
4. **IP komputer berubah?** Bila halaman **Hari ini** menampilkan peringatan IP berubah, ubah **Server IP** di mesin ke IP yang baru. Lihat [Menghubungkan mesin](Menghubungkan-Mesin#jaga-agar-alamat-ip-komputer-tidak-berubah).
5. **Firewall menghalangi?** Di Windows, installer sudah membuka port 8013. Di Mac, pastikan Freedom Finger diizinkan menerima koneksi masuk (**System Settings → Network → Firewall → Options**). Di Linux, buka port 8013, misalnya `sudo ufw allow 8013/tcp`.
6. **Cari mesin.** Di menu **Mesin**, tekan **Cari mesin**. Hasilnya menunjukkan apakah mesin ditemukan dan dalam mode apa, beserta petunjuknya. Lihat [Perawatan mesin](Perawatan-Mesin#cari-mesin-di-jaringan).

## Alamat IP komputer berubah

Halaman **Hari ini** menampilkan peringatan merah **IP komputer ini berubah dari ... menjadi ...**.

1. Di mesin, buka **Menu → Jaringan**, ubah **Server IP** ke IP yang baru (tertulis di peringatan).
2. Minta admin jaringan atau teknisi **mereservasi IP** komputer ini di router supaya tidak berubah lagi.

## Absen tidak muncul

1. Pastikan mesin terhubung (lihat di atas).
2. Bila komputer baru saja dinyalakan, tunggu sekitar 2 menit. Absen selama komputer mati sedang ditarik dari mesin.
3. Di menu **Mesin**, tekan **Tarik ulang semua log**. Absen yang sudah ada tidak menjadi ganda.
4. Bila hanya satu orang yang tidak muncul: periksa sakelar **Ikut rekap** orang itu di menu **Karyawan**, dan kosongkan kolom pencarian.

## Nama karyawan tidak muncul (tertulis "PIN 12")

Aplikasi belum tahu nama untuk PIN itu.

- Di menu **Karyawan**, tekan **Ambil data dari mesin**, lalu tunggu sampai selesai (sekitar 20 detik per karyawan), atau
- langsung ketik nama lengkapnya di kolom **Nama** pada baris PIN itu.

## Jam mesin selisih dengan jam komputer

Aplikasi menyetel jam mesin otomatis bila selisihnya lebih dari 2 menit. Untuk menyetel saat itu juga, buka menu **Mesin** dan tekan **Setel jam sekarang**.

Jam mesin selalu disamakan dengan **jam komputer**. Bila jam komputer sendiri salah, perbaiki dulu jam dan tanggal komputer (sebaiknya disetel otomatis oleh sistem operasi).

## Jam absen bertanggal aneh, misalnya tahun 2015

Ini terjadi bila mesin sempat mati listrik dan jamnya kembali ke tanggal lama. Aplikasi menyetel ulang jam mesin secara otomatis begitu mesin tersambung lagi. Absen yang terlanjur tercatat dengan tanggal salah perlu dicatat ulang sebagai [koreksi absen](Izin-dan-Koreksi#koreksi-absen) di tanggal yang benar.

## Perintah ke mesin lama atau gagal

Perintah dari aplikasi (tambah karyawan, daftarkan jari, setel jam, dan lainnya) baru diambil mesin saat mesin "bertanya" ke komputer, yaitu **20 detik sampai 2 menit** kemudian. Menunggu selama itu normal.

| Pesan | Penyebab dan solusi |
|---|---|
| **...mesin sedang dipakai (menu mesin terbuka)...** | Seseorang sedang membuka menu di mesin. Keluar dari menu sampai layar utama, lalu coba lagi. |
| **Mesin tidak menjawab...** | Mesin mati, terputus, atau sibuk. Pastikan mesin terhubung, lalu coba lagi. |
| **Mesin terputus sebelum mengambil perintah ini...** | Perintahnya tetap menunggu dan dijalankan saat mesin tersambung lagi. |
| **...mesin tidak mengambil perintah dalam 10 menit** | Mesin mati atau terputus terlalu lama. Periksa sambungan mesin, lalu ulangi perintahnya. |

## Pendaftaran jari gagal

Bila mesin menolak sidik jari (misalnya gambar sidik jari tidak cukup): tempelkan bantalan jari rata di sensor, diam sampai berbunyi, lalu angkat penuh. Jari jangan terlalu kering atau basah. Ulangi dari aplikasi dengan **Daftarkan jari**.

## "Aplikasi gagal mulai ... port 8013 dipakai program lain"

Program lain sedang memakai port 8013, misalnya program server `freedom-finger` yang dipasang sebagai layanan, atau Freedom Finger versi lain. Tutup atau uninstall program itu, lalu buka lagi aplikasinya.

## Backup gagal

Pesan **Backup gagal ...** biasanya muncul bila folder backup tidak bisa ditulis, misalnya flashdisk tujuan tidak terpasang. Buka menu **Backup**, tekan **Ganti folder**, pilih folder yang ada, lalu tekan **Backup sekarang**.

## Windows: "Windows protected your PC"

Installer belum bertanda tangan digital, jadi Windows memberi peringatan. Klik **More info**, lalu **Run anyway**.

## Mac: aplikasi "rusak" atau tidak bisa dibuka

Aplikasi belum bertanda tangan Apple. Buka **Terminal**, jalankan perintah ini, lalu buka aplikasinya lagi:

```sh
xattr -cr "/Applications/Freedom Finger.app"
```

## Kolom lembur tidak ada di Rekap

Lembur hanya dihitung di hari yang sakelar **Lembur**-nya nyala di menu **Jam kerja**. Bila semua sakelar lembur mati, kolom Lembur disembunyikan. Lihat [Jam kerja dan hari libur](Jam-Kerja-dan-Hari-Libur).

## Rekap hari ini kosong

Rekap tidak menghitung hari ini karena harinya belum selesai. Hari ini baru dihitung besok. Untuk melihat absen hari ini, buka halaman **Hari ini**.

Masalah Anda belum terjawab? Laporkan di [Issues](https://github.com/mazWaz/freedom-finger/issues). Sebutkan sistem operasi komputer, versi aplikasi, dan pesan yang muncul. Jangan menyertakan data pribadi karyawan.
