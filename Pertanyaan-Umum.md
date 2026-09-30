# Pertanyaan umum

> **Ringkas:** jawaban singkat untuk pertanyaan yang paling sering muncul.

### Apakah komputer harus menyala 24 jam?

Tidak. Nyalakan saja di jam kerja. Selama komputer mati, mesin menyimpan absen sendiri. Saat aplikasi hidup lagi, absen yang tertinggal ditarik dari mesin dalam sekitar 2 menit.

### Apakah absen hilang saat komputer mati atau listrik padam?

Tidak. Mesin menyimpan setiap absen yang belum diterima komputer, lalu mengirimnya setelah aplikasi hidup lagi. Bila mesin sendiri sempat mati listrik, jam mesin bisa kembali ke tanggal lama; aplikasi menyetel jamnya lagi secara otomatis. Lihat [Mengatasi masalah](Mengatasi-Masalah#jam-absen-bertanggal-aneh-misalnya-tahun-2015).

### Apakah perlu internet?

Tidak. Mesin dan komputer cukup tersambung ke jaringan kantor yang sama. Internet hanya dipakai untuk memeriksa dan mengunduh versi baru aplikasi.

### Berapa biayanya?

Gratis. Freedom Finger adalah perangkat lunak sumber terbuka (open source) dengan lisensi MIT atau Apache-2.0. Tidak ada biaya langganan.

### Di mana data saya disimpan? Apakah aman?

Semua data disimpan **hanya di komputer yang memasang aplikasi**, tidak dikirim ke internet. Folder datanya:

| Komputer | Folder data aplikasi |
|---|---|
| Windows | `C:\Users\<nama pengguna>\AppData\Roaming\io.github.mazwaz.freedom-finger-dashboard` |
| Mac | `/Users/<nama pengguna>/Library/Application Support/io.github.mazwaz.freedom-finger-dashboard` |
| Linux | `/home/<nama pengguna>/.local/share/io.github.mazwaz.freedom-finger-dashboard` |

Di dalamnya ada `absensi.db` (absen dan data karyawan, termasuk data jari dan wajah) dan `aplikasi.json` (nama lengkap, jam kerja, izin, koreksi, dan pengaturan). Backup otomatis dibuat setiap hari; lihat [Backup dan pulihkan](Backup-dan-Pulihkan).

Karena berisi data jari dan wajah, jaga komputer ini dan folder backup-nya dari orang yang tidak berhak.

### Saya lupa kata sandi aplikasi

Kata sandi hanya mengunci tampilan aplikasi, bukan data. Bila lupa, kata sandi bisa dibuat ulang oleh orang yang bisa membuka folder data aplikasi:

1. Tutup aplikasi sepenuhnya lewat menu tray **Keluar (absen tidak diterima)**. Langkah ini penting; bila aplikasi masih jalan, perubahan Anda bisa tertimpa.
2. Buka folder data aplikasi (lihat tabel di atas).
3. Buka file `aplikasi.json` dengan Notepad (Windows) atau TextEdit (Mac).
4. Cari bagian `"auth": { ... }`, lalu ganti seluruh isinya menjadi `"auth": null`. Hati-hati agar tanda kurung dan koma lainnya tidak ikut terhapus.
5. Simpan file, lalu buka aplikasi lagi. Aplikasi meminta Anda membuat kata sandi baru.

> [!TIP]
> Bila ragu, minta bantuan orang yang memasang aplikasi ini, atau salin dulu file `aplikasi.json` sebelum diubah.

### Bisakah memakai lebih dari satu mesin?

Bisa. Isi semua mesin dengan **Server IP** dan **Server Port** yang sama. Status di kiri atas menunjukkan jumlah mesin yang tersambung, misalnya **2/2 mesin terhubung**. Karyawan yang sama boleh absen di mesin mana saja, asal jari atau wajahnya terdaftar di mesin itu; absennya digabung di rekap. Sejauh ini aplikasi baru diuji di kantor dengan satu mesin sungguhan.

### Mesin apa saja yang didukung?

Sudah diuji dengan **Fingerspot Revo WF-206BNC**. Mesin lain yang menunya punya **Mode Internet**, **Server IP**, dan **Server Port** mungkin juga bisa, tetapi belum diuji. Bila Anda mencobanya, ceritakan hasilnya di [Issues](https://github.com/mazWaz/freedom-finger/issues).

### Bisakah dipakai bersamaan dengan layanan cloud dari penjual mesin?

Tidak bersamaan. Satu mesin hanya mengirim ke satu alamat (**Server IP**). Setelah mesin diarahkan ke komputer Freedom Finger, absen tidak lagi masuk ke layanan cloud.

### Apakah koreksi absen mengubah data di mesin?

Tidak. Izin dan koreksi hanya disimpan di aplikasi. Log absen asli di mesin tidak pernah diubah, jadi tetap bisa dipakai sebagai bukti.

### Kenapa nama di mesin terpotong?

Mesin hanya menyimpan nama sampai 15 huruf. Tulis nama lengkap di menu **Karyawan**; nama lengkap itu yang dipakai di semua layar dan laporan.

### Bagaimana pindah ke komputer baru?

Buat backup di komputer lama, pasang aplikasi di komputer baru, pulihkan dari backup, lalu ubah **Server IP** di mesin. Langkah lengkapnya ada di [Backup dan pulihkan](Backup-dan-Pulihkan#pindah-ke-komputer-baru).

### Apakah Freedom Finger buatan Fingerspot?

Bukan. Freedom Finger adalah proyek independen dan tidak berafiliasi dengan Fingerspot.

Pertanyaan Anda tidak ada di sini? Lihat [Mengatasi masalah](Mengatasi-Masalah) atau tanyakan di [Issues](https://github.com/mazWaz/freedom-finger/issues).
