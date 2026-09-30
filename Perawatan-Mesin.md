# Perawatan mesin

> **Ringkas:** memeriksa keadaan mesin, menyetel jamnya, menarik ulang absen, me-restart mesin, dan mencari mesin di jaringan, semuanya dari komputer.

Buka menu **Mesin**.

![Menu Mesin](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/mesin.webp)

## Kartu mesin

Setiap mesin yang pernah terhubung punya satu kartu. Di sampingnya tertulis **terhubung**, atau **terputus sejak** tanggal dan jam tertentu.

| Baris | Artinya |
|---|---|
| **Jam mesin** | Jam di mesin, dibanding jam komputer ini: **sama dengan jam PC**, atau misalnya **40 detik lebih cepat dari jam PC**. Berwarna merah bila selisihnya lebih dari 2 menit. |
| **Cloud ID** | Nomor pengenal mesin (lihat [Istilah](Istilah)). |
| **IP** | Alamat mesin di jaringan kantor. |
| **Terakhir aktif** | Kapan mesin terakhir menghubungi komputer ini. |
| **Firmware** | Versi program di dalam mesin. |
| **Bisa mendaftarkan** | Cara absen yang didukung mesin, misalnya Password, Kartu, Wajah, Jari. |
| **Karyawan tercatat** | Jumlah karyawan mesin ini yang datanya sudah ada di aplikasi. |

> [!NOTE]
> Jam mesin **disetel otomatis** bila selisihnya dengan jam komputer lebih dari 2 menit. Karena itu jam komputer harus benar.

## Tombol perintah

| Tombol | Fungsinya |
|---|---|
| **Setel jam sekarang** | Menyamakan jam mesin dengan jam komputer saat itu juga. |
| **Tarik ulang semua log** | Meminta mesin mengirim ulang semua absen yang tersimpan di dalamnya. Absen yang sudah ada tidak menjadi ganda. Berguna bila Anda curiga ada absen yang belum masuk. |
| **Restart mesin** | Menyalakan ulang mesin. Aplikasi meminta konfirmasi dulu, karena selama sekitar 1 menit mesin tidak bisa dipakai absen. |

Mesin baru mengambil perintah saat "bertanya" ke komputer, yaitu sekitar 20 detik sampai 2 menit kemudian. Selama menunggu, kartu mesin menulis **menunggu mesin mengambil perintah**. Hasilnya muncul di kartu, misalnya **12 log baru dari 1530 log di mesin**. Perintah yang tidak diambil mesin dalam 10 menit dianggap gagal.

Tombol perintah mati selama mesin terputus.

## Mesin terputus

Bila mesin terputus, kartunya menampilkan catatan merah berisi hal yang perlu diperiksa:

1. Mesin menyala dan tersambung ke jaringan kantor.
2. Menu **Jaringan** di mesin berisi **Mode Internet**, **Server IP** komputer ini, **Server Port 8013**, dan **Server Req Ya**.
3. Menu mesin tidak sedang terbuka.

Absen dari mesin yang terputus tidak hilang. Absen itu masuk setelah mesin tersambung lagi.

## Cari mesin di jaringan

Tombol **Cari mesin** mencari mesin absensi di jaringan kantor (sampai 10 detik). Setiap mesin yang ditemukan tampil dengan alamat IP, perkiraan modenya, dan petunjuk:

| Tulisan | Artinya |
|---|---|
| **terhubung ke server ini** | Mesin sudah mengirim ke komputer ini. Tidak perlu apa-apa. |
| **Kemungkinan mode Internet** | Mesin mungkin sedang mengirim ke tempat lain, atau menunya belum diatur. Ikuti isian menu yang tertulis di petunjuknya. |
| **Mode Lokal** | Mesin sedang di mode Lokal, sehingga tidak mengirim absen ke mana pun. Ubah ke **Mode Internet** sesuai petunjuk. |
| **Mode Lokal, password beda** | Sama seperti di atas; mesin memakai password komunikasi yang berbeda. |

Tombol **Panduan hubungkan mesin** membuka panduan 4 langkah. Lihat [Menghubungkan mesin](Menghubungkan-Mesin).
