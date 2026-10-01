# Apa itu Freedom Finger

> **Ringkas:** cara kerja Freedom Finger dalam bahasa sederhana, dan apa saja yang perlu Anda siapkan.

## Cara kerjanya

Bayangkan tiga benda di kantor Anda:

1. **Mesin absensi.** Karyawan menempelkan jari, wajah, atau kartu di sini.
2. **Jaringan kantor.** Router atau Wi-Fi yang sama dipakai mesin dan komputer.
3. **Komputer dengan aplikasi Freedom Finger.** Komputer ini menerima absen dari mesin dan menyimpannya.

Setiap kali karyawan absen, mesin langsung mengirim datanya lewat jaringan kantor ke komputer itu. Aplikasi menampilkannya dalam hitungan detik di halaman **Hari ini**, lalu menghitung rekap bulanan.

```
Mesin absensi  --->  jaringan kantor (router / Wi-Fi)  --->  komputer dengan Freedom Finger
```

## Kenapa memakai Freedom Finger

- **Tanpa cloud dan tanpa langganan.** Data tidak dikirim ke server di internet. Aplikasinya gratis.
- **Data tetap di kantor.** Semua absen, data karyawan, dan data jari/wajah tersimpan di komputer Anda sendiri.
- **Komputer tidak perlu menyala 24 jam.** Selama komputer mati, mesin menyimpan absen sendiri. Begitu aplikasi hidup lagi, absen yang tertinggal ditarik dari mesin dalam sekitar 2 menit.
- **Lengkap untuk kebutuhan kantor kecil dan menengah:** absen hari ini, riwayat, rekap bulanan (hadir, terlambat, pulang cepat, lupa absen pulang, alpa, izin, jam kerja, lembur), izin dan koreksi, export Excel, backup otomatis, serta kelola karyawan di mesin dari komputer.

## Yang Anda butuhkan

| Kebutuhan | Keterangan |
|---|---|
| Mesin absensi | Sudah diuji dengan **Fingerspot Revo WF-206BNC**. Mesin lain yang menunya punya **Mode Internet**, **Server IP**, dan **Server Port** mungkin juga bisa, tetapi belum diuji. |
| Komputer | Windows 10/11 64-bit, Mac (Apple Silicon atau Intel), atau Linux 64-bit. |
| Jaringan | Mesin dan komputer tersambung ke jaringan kantor yang sama (router atau Wi-Fi yang sama). Internet tidak wajib. |
| Bantuan teknisi (sekali saja) | Supaya alamat IP komputer tidak berubah-ubah, minta admin jaringan atau teknisi "mereservasi IP" komputer ini di router. Lihat [Menghubungkan mesin](Menghubungkan-Mesin). |

> [!NOTE]
> Satu mesin hanya bisa mengirim ke satu tujuan. Bila mesin Anda sekarang mengirim ke layanan cloud, setelah diarahkan ke Freedom Finger absen tidak lagi masuk ke layanan cloud itu.

## Pilihan dalam satu proyek

| Produk | Untuk siapa |
|---|---|
| **Aplikasi desktop** | Pengguna biasa: admin kantor dan HR. Sebagian besar wiki ini membahas aplikasi ini. |
| **Versi web** | Kantor dengan komputer server yang menyala terus, dan beberapa orang yang membuka absensi dari browser masing-masing. Dipasang teknisi. Lihat [Versi web](Versi-Web). |
| **Program server dan SDK** | Developer yang ingin menyambungkan mesin ke aplikasinya sendiri. Lihat [Untuk developer](Untuk-Developer). |

> [!NOTE]
> Freedom Finger adalah proyek independen dan tidak berafiliasi dengan Fingerspot.

Lanjut: [Memasang aplikasi](Memasang-Aplikasi)
