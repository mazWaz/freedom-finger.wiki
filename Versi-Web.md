# Versi web

> **Ringkas:** Freedom Finger yang dibuka dari browser, untuk kantor yang punya komputer server yang menyala terus. Setiap orang masuk dengan user dan kata sandinya sendiri.

Selain aplikasi desktop, Freedom Finger punya **versi web**. Menu dan tampilannya sama dengan aplikasi desktop (Hari ini, Riwayat, Rekap, Izin & koreksi, Karyawan, Jam kerja, Hari libur, Mesin, Pengaturan), tetapi dibuka lewat browser (Chrome, Edge, Firefox, Safari) dari komputer mana pun di jaringan kantor. Cocok bila beberapa orang, misalnya admin, HR, dan atasan, perlu membuka absensi dari komputernya masing-masing.

## Desktop atau web?

| Hal | Aplikasi desktop | Versi web |
|---|---|---|
| Dipasang di | Satu komputer yang menyala di jam kerja | Komputer server yang menyala terus (24 jam) |
| Dibuka dari | Komputer itu saja | Browser di komputer mana pun di jaringan kantor |
| Masuk | Satu kata sandi untuk komputer itu | User dan kata sandi per orang |
| Memasang | Unduh installer, lalu klik | Perlu teknisi: satu perintah Docker, atau beberapa perintah di terminal |
| Backup | Menu **Backup**, juga otomatis setiap hari | Dilakukan teknisi (lihat [di bawah](#backup-dan-update)) |
| Update | Otomatis | Dilakukan teknisi |
| Absen selama komputer mati | Ditarik saat aplikasi dibuka | Tidak perlu: server menyala terus |

> [!TIP]
> Bila ragu, pakai [aplikasi desktop](Memasang-Aplikasi). Versi web baru terasa manfaatnya bila ada komputer server yang selalu menyala dan lebih dari satu orang yang perlu membuka absensi.

## Bun atau Next.js?

Versi web tersedia dalam dua pilihan dengan isi dan tampilan yang **sama persis**. Bedanya hanya teknologi di servernya. Pilih yang paling dikuasai teknisi Anda:

| Pilihan | Folder kode | Cocok untuk |
|---|---|---|
| **Bun** | [`examples/bun-web`](https://github.com/mazWaz/freedom-finger/tree/main/examples/bun-web) | Paling ringan, tanpa langkah build. Butuh [Bun](https://bun.com) 1.3 atau lebih baru. |
| **Next.js** | [`examples/next-web`](https://github.com/mazWaz/freedom-finger/tree/main/examples/next-web) | Tim yang terbiasa dengan React dan Next.js. Butuh Node.js 20.9 atau lebih baru. |

Pakai salah satu saja.

## Pasang dengan Docker (paling ringkas)

Untuk komputer server **Linux** yang sudah terpasang [Docker](https://docs.docker.com/engine/install/). Satu perintah menjalankan dua bagian sekaligus: **server Freedom Finger** (menerima absen dari mesin di port 8013) dan **halaman web** (port 3000). Tidak perlu memasang Bun, Node.js, atau program server.

1. Ambil kodenya: `git clone https://github.com/mazWaz/freedom-finger`, atau unduh ZIP dari halaman GitHub.
2. Masuk ke salah satu folder, lalu siapkan pengaturan:

   ```sh
   cd freedom-finger/examples/bun-web     # atau examples/next-web
   cp .env.example .env
   ```

3. Buka `.env`, isi `FREEDOM_FINGER_TOKEN` dengan teks acak minimal 16 karakter, misalnya hasil perintah `openssl rand -hex 24`.
4. Jalankan:

   ```sh
   docker compose up -d --build
   ```

5. Isi menu mesin dengan IP komputer server dan port **8013**. Isiannya tampil di `http://<IP komputer server>:8013`. Lihat juga [Menghubungkan mesin](Menghubungkan-Mesin).
6. Buka `http://<IP komputer server>:3000` dari browser, lalu [buat user pertama](#pertama-kali-dibuka-buat-user-pertama).

Keduanya hidup lagi sendiri setelah komputer dinyalakan ulang. Ukurannya kecil: server ±3,4 MB, halaman web ±41 MB (Bun) atau ±58 MB (Next.js).

> [!NOTE]
> Server di Docker memakai jaringan komputer itu, supaya mesin bisa mengirim absen ke port 8013 dan **Cari mesin** bisa memindai jaringan kantor. Ini hanya berjalan penuh di Linux. Di Docker Desktop (Mac atau Windows), pasang program server langsung (lihat langkah 1 di bawah), isi `FREEDOM_FINGER_TOKEN` dengan `FKWEB_TOKEN` dari `freedom-finger.env`, lalu jalankan halaman web saja: `docker compose up -d --build web`. Cara yang sama berlaku bila server sudah terpasang langsung.

## Memasang tanpa Docker (untuk teknisi)

Langkah ringkasnya di bawah. Rincian lengkap, termasuk semua pengaturan, ada di README masing-masing folder kode di atas.

1. **Pasang program server Freedom Finger** di komputer server sebagai layanan. Lihat [Untuk developer](Untuk-Developer#program-server). Server inilah yang menerima absen dari mesin.
2. **Isi menu mesin** dengan IP komputer server. Lihat [Menghubungkan mesin](Menghubungkan-Mesin).
3. **Ambil kodenya**: `git clone https://github.com/mazWaz/freedom-finger`, atau unduh ZIP dari halaman GitHub, lalu buka folder `examples/bun-web` atau `examples/next-web`.
4. **Isi pengaturan**: salin `.env.example` menjadi `.env`, lalu isi `FREEDOM_FINGER_TOKEN` dengan nilai `FKWEB_TOKEN` dari file `freedom-finger.env` di folder data server Freedom Finger (`C:\FreedomFinger` di Windows, `/opt/freedom-finger` di Linux dan Mac).
5. **Jalankan**:

   ```sh
   # Bun
   bun install
   bun run start

   # Next.js
   npm install
   npm run build
   npm start
   ```

6. **Jadikan layanan** supaya jalan sendiri setelah komputer dinyalakan ulang: systemd di Linux, NSSM atau Task Scheduler di Windows.
7. **Buka firewall** untuk port halaman web (bawaan **3000**), khusus jaringan kantor, supaya komputer lain bisa membukanya.
8. **Buka dari browser**: `http://<IP komputer server>:3000`.

> [!WARNING]
> Jangan menjalankan aplikasi desktop di komputer server yang sama: aplikasi desktop dan program server sama-sama memakai port 8013.

> [!WARNING]
> Versi web tidak memakai HTTPS. Pakai hanya di jaringan kantor. Bila harus dibuka dari luar kantor, pasang di balik reverse proxy dengan HTTPS (misalnya Caddy atau nginx), dan jangan membuka port 8013 maupun 3000 langsung ke internet.

## Pindah dari aplikasi desktop

- **Jam kerja, nama lengkap karyawan, izin, koreksi, hari libur**: salin file `aplikasi.json` dari folder data aplikasi desktop (lihat [Pertanyaan umum](Pertanyaan-Umum)) ke folder data versi web (`DATA_DIR`, bawaannya folder `data` di folder kode) **sebelum** versi web dinyalakan. Kata sandi aplikasi desktop di file itu tidak dipakai. Dengan Docker: `docker compose cp aplikasi.json web:/data/aplikasi.json`, lalu `docker compose restart web`.
- **Absen lama**: setelah mesin terhubung ke server, buka menu **Mesin** dan tekan **Tarik ulang semua log**. Absen yang masih tersimpan di mesin ditarik ke server. Lihat [Perawatan mesin](Perawatan-Mesin).
- **Karyawan dan data jari/wajah**: tekan **Ambil data dari mesin** di menu **Karyawan**.

## Pertama kali dibuka: buat user pertama

Selama belum ada pengguna sama sekali, halaman login meminta Anda membuat **user pertama**:

1. Isi **User**: 3–32 karakter, huruf kecil, angka, titik, garis bawah, atau strip. Contoh: `admin`, `rina.hr`.
2. Isi **Kata sandi** (minimal 8 karakter) dan **Ulangi kata sandi**.
3. Tekan **Buat user dan masuk**.

> [!IMPORTANT]
> Siapa pun yang pertama membuka halaman ini bisa membuat user pertama. Buat segera setelah versi web dinyalakan.

Setelah itu langkahnya sama dengan aplikasi desktop: jendela **Hubungkan mesin absensi** terbuka sendiri bila belum ada mesin. Lanjutkan dari [Memulai](Memulai#2-hubungkan-mesin-absensi).

## Masuk dan keluar

- Setiap orang masuk dengan user dan kata sandinya sendiri.
- Lima kali salah kata sandi berturut-turut mengunci user itu selama 5 menit.
- Tekan **Keluar** di kiri bawah bila memakai komputer bersama.
- Selama halamannya terbuka, Anda tetap masuk. Anda perlu masuk lagi bila aplikasi tidak dibuka selama 12 jam, atau setelah server web dinyalakan ulang.

## Mengelola pengguna

Di menu **Pengaturan**, bagian **Pengguna**:

- **Tambah pengguna**: isi user dan kata sandi, lalu beri tahu orangnya.
- **Hapus**: orang itu tidak bisa masuk lagi, dan sesinya yang sedang terbuka langsung berakhir. Anda tidak bisa menghapus user yang sedang Anda pakai.
- **Ganti kata sandi saya**: perangkat lain yang masuk dengan user Anda harus masuk lagi.

Semua pengguna punya hak yang sama, termasuk menambah dan menghapus pengguna lain. Hapus user orang yang sudah tidak bertugas.

## Lupa kata sandi

- **Satu orang lupa**: minta pengguna lain menghapus user orang itu di **Pengaturan**, lalu membuatnya lagi.
- **Semua orang lupa**: teknisi menghentikan server web, menghapus file `users.json` di folder data versi web, lalu menyalakannya lagi. Halaman login kembali meminta user pertama. Absen, karyawan, dan pengaturan tidak ikut terhapus.

## Dipakai beberapa orang bersamaan

Data diambil ulang setiap menit, jadi perubahan orang lain muncul sendiri. Bila dua orang menyimpan perubahan hampir bersamaan, yang kedua mendapat pesan **"Data baru saja diubah pengguna lain..."**. Tampilan sudah diperbarui; ulangi saja perubahannya, supaya perubahan orang pertama tidak tertimpa.

## Bedanya saat dipakai

- **Export Excel dan CSV** diunduh ke folder Unduhan browser. Lihat [Export dan cetak](Export-dan-Cetak).
- **Cetak** memakai dialog cetak browser, yang juga bisa menyimpan sebagai PDF.
- Tidak ada tombol **Kunci aplikasi**; pakai **Keluar**.
- Tidak ada menu **Backup** dan update otomatis.

## Backup dan update

Dilakukan teknisi di komputer server. Dengan Docker:

- **Backup absen dan karyawan**: `docker compose exec freedom-finger /freedom-finger --data /data backup /data/backup.db`, lalu salin keluar dengan `docker compose cp freedom-finger:/data/backup.db .`. File ini berisi data jari dan wajah: simpan di tempat aman.
- **Backup pengaturan versi web**: `docker compose cp web:/data ./backup-web`.
- **Update**: ambil kode terbaru, lalu `docker compose up -d --build`. Untuk memperbarui server ke rilis terbaru: `docker compose build --no-cache freedom-finger`, lalu `docker compose up -d`.

Tanpa Docker:

- **Backup absen dan karyawan**: `freedom-finger backup FILE` (aman saat server berjalan). File ini berisi data jari dan wajah: simpan di tempat aman.
- **Backup pengaturan versi web**: salin folder data versi web (`aplikasi.json` dan `users.json`).
- **Update**: ambil kode terbaru, lalu nyalakan ulang server web. Untuk Next.js, jalankan `npm run build` dulu.

Lanjut: [Untuk developer](Untuk-Developer)
