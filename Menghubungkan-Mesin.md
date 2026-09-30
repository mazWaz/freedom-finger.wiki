# Menghubungkan mesin

> **Ringkas:** cara mengisi menu di mesin absensi supaya absen dikirim ke komputer yang memasang Freedom Finger.

Anda hanya perlu melakukan ini sekali. Setelah itu mesin mengirim setiap absen ke komputer secara otomatis.

## Sebelum mulai

- Mesin dan komputer tersambung ke **jaringan kantor yang sama** (router atau Wi-Fi yang sama).
- Aplikasi Freedom Finger sudah terpasang dan terbuka di komputer itu.
- Anda tahu cara masuk ke menu mesin. Bila menu mesin dikunci admin, minta admin mesin untuk membukanya.

## Cari tahu alamat komputer ini

Mesin perlu tahu ke mana harus mengirim absen. Alamat itu adalah **alamat IP** komputer Anda (lihat [Istilah](Istilah)). Aplikasi menampilkannya di tiga tempat:

- jendela **Hubungkan mesin absensi** (langkah 2),
- menu **Pengaturan**, bagian **Alamat untuk mesin**,
- halaman **Hari ini**, di bawah, selama mesin belum terhubung.

Contohnya: **Server IP 192.168.1.10**, **Server Port 8013**. Pakai angka yang tampil di aplikasi Anda, bukan contoh ini.

## Isi menu di mesin

Di mesin absensi, buka **Menu → Jaringan**, lalu isi persis seperti yang tampil di aplikasi:

| Isian di mesin | Isi dengan |
|---|---|
| **Mode** | **Internet** |
| **Server IP** | alamat IP komputer ini, misalnya `192.168.1.10` |
| **Server Port** | `8013` |
| **Server Req** | **Ya** |

Simpan, lalu keluar dari menu sampai mesin kembali ke layar utama.

> [!IMPORTANT]
> Mesin tidak mengirim apa pun selama menunya sedang terbuka. Selalu keluar ke layar utama setelah selesai.

## Tanda mesin sudah terhubung

Mesin biasanya muncul dalam sekitar 2 menit setelah menunya disimpan. Tandanya:

- di jendela **Hubungkan mesin absensi**, lingkaran berputar berubah menjadi tanda centang hijau dengan tulisan nama mesin dan **terhubung**,
- di kiri atas, di bawah tulisan Freedom Finger, muncul **1/1 mesin terhubung** berwarna hijau.

Coba minta satu karyawan absen. Namanya akan muncul di halaman **Hari ini** dalam beberapa detik.

Warna status di kiri atas:

| Tulisan | Artinya |
|---|---|
| **1/1 mesin terhubung** (hijau) | Semua mesin tersambung. |
| **1/2 mesin terhubung** (merah) | Ada mesin yang terputus. Absen dari mesin itu masuk setelah tersambung lagi. |
| **Belum ada mesin** | Belum pernah ada mesin yang menghubungi komputer ini. |

## Jaga agar alamat IP komputer tidak berubah

Router kantor biasanya membagikan alamat IP secara otomatis, dan alamat itu **bisa berganti**, misalnya setelah komputer atau router dinyalakan ulang. Bila berganti, mesin tetap mengirim ke alamat lama, sehingga absen tidak sampai ke komputer.

Solusinya adalah **reservasi IP** (disebut juga "IP tetap" atau "DHCP reservation"): router diatur supaya komputer ini selalu mendapat alamat yang sama. Pengaturan ini ada di halaman admin router. Bila Anda tidak terbiasa, minta bantuan admin jaringan, teknisi, atau penyedia internet Anda, dan sampaikan: *"Tolong reservasi IP untuk komputer ini supaya tidak berubah."*

Bila alamat IP komputer ternyata berubah, halaman **Hari ini** menampilkan peringatan merah seperti:

> IP komputer ini berubah dari 192.168.1.10 menjadi 192.168.1.23. Ubah Server IP di mesin ke 192.168.1.23, lalu minta admin jaringan mereservasi IP komputer ini di router supaya tidak berubah lagi.

Ikuti petunjuk itu: ubah **Server IP** di mesin ke alamat yang baru.

## Saat komputer mati

Komputer tidak perlu menyala 24 jam.

- Selama komputer atau aplikasi mati, **absen tidak hilang**. Mesin menyimpan absen yang belum terkirim.
- Saat aplikasi hidup lagi, aplikasi meminta mesin mengirim ulang semua absennya. Absen yang tertinggal biasanya masuk dalam sekitar 2 menit.

## Jam komputer harus benar

Aplikasi menyetel jam mesin otomatis bila selisihnya lebih dari 2 menit, **memakai jam komputer ini**. Jadi pastikan jam dan tanggal komputer benar (sebaiknya disetel otomatis dari internet oleh sistem operasi). Bila jam komputer salah, jam absen di mesin juga ikut salah.

## Lebih dari satu mesin

Bisa. Isi semua mesin dengan **Server IP** dan **Server Port** yang sama. Status di kiri atas menunjukkan berapa mesin yang tersambung, misalnya **2/2 mesin terhubung**.

Masalah saat menghubungkan? Lihat [Mengatasi masalah](Mengatasi-Masalah).
