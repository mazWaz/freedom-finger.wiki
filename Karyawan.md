# Karyawan

> **Ringkas:** mengambil data karyawan dari mesin, melengkapi nama, menambah karyawan baru, mendaftarkan jari/wajah/kartu/password dari komputer, serta menghapus dan memulihkan karyawan.

Semua ini ada di menu **Karyawan**.

![Menu Karyawan](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/karyawan.webp)

## Mengambil data dari mesin

Tekan **Ambil data dari mesin**. Aplikasi meminta daftar PIN dari mesin, lalu nama tiap karyawan satu per satu.

- Mesin menjawab sekitar **20 detik per karyawan**, jadi untuk 30 karyawan bisa sekitar 10 menit. Kemajuannya tampil di atas tabel, misalnya **Mengambil data karyawan: 5 dari 30**.
- Aplikasi boleh ditutup. Pengambilan dilanjutkan saat aplikasi hidup lagi.
- Karyawan baru yang didaftarkan langsung di mesin juga muncul di daftar ini dengan sendirinya.

## Tabel karyawan

| Kolom | Isi |
|---|---|
| **PIN** | Nomor karyawan di mesin (lihat [Istilah](Istilah)). |
| **Nama** | Nama lengkap. Di bawahnya tertulis nama yang tersimpan di mesin. |
| **Departemen** | Bagian atau divisi, misalnya Gudang atau Keuangan. |
| **Jadwal** | **Utama**, atau jadwal lain yang dibuat di menu **Jam kerja**. |
| **Terdaftar di mesin** | Yang sudah terdaftar, misalnya **2 jari, wajah, kartu**, atau **Belum ada**. |
| **Ikut rekap** | Sakelar. Matikan untuk akun yang tidak perlu dihitung, misalnya akun uji atau pemilik. Orangnya tidak tampil di Hari ini, Riwayat, dan Rekap. |

Nama, departemen, jadwal, dan **Ikut rekap** bisa langsung diubah di tabel dan **tersimpan otomatis**. Cukup klik lalu ketik.

> [!TIP]
> Mesin hanya menyimpan nama sampai **15 huruf**. Tulis nama lengkap di kolom **Nama** di aplikasi. Nama itu dipakai di semua layar dan laporan, tanpa mengubah nama di mesin.

Kolom **Cari nama atau PIN** di atas tabel membantu mencari karyawan dengan cepat.

## Menambah karyawan baru

1. Tekan **Tambah karyawan**.
2. Isi:
   - **PIN**: sudah terisi nomor berikutnya yang belum pernah dipakai. Boleh diganti, asal belum dipakai.
   - **Jadwal**: **Utama** atau jadwal lain.
   - **Nama lengkap**: di mesin tertulis 15 huruf pertamanya.
   - **Departemen** (boleh kosong).
   - **Hak di mesin**: **Karyawan** (biasa), **Admin**, atau **Subadmin**. Pilih **Karyawan** untuk hampir semua orang.
3. Tekan **Tambah ke mesin**.

Aplikasi memeriksa dulu bahwa PIN itu belum dipakai di mesin, lalu menambahkannya. Setelah berhasil, panel pendaftaran terbuka supaya Anda bisa langsung mendaftarkan jari atau wajah orang itu (lihat di bawah).

> [!NOTE]
> Setiap perintah ke mesin butuh waktu sekitar **20 detik sampai 2 menit**, karena mesin baru mengambil perintah saat "bertanya" ke komputer. Selama menunggu, layar tunggu dengan lingkaran berputar menutupi aplikasi. Ini normal.

## Panel data di mesin

Setiap baris karyawan punya **tombol bergambar mesin** di kolom **Terdaftar di mesin**. Tombol ini membuka panel berisi:

![Panel data karyawan di mesin](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/laci-karyawan.webp)

### Nama di mesin dan hak admin

- **Nama di mesin**: maksimal 15 huruf. Nama lengkap di aplikasi tidak ikut berubah.
- **Admin mesin**: sakelar. Admin bisa membuka menu mesin: menambah dan menghapus karyawan, mengubah pengaturan, dan menghapus data absen.
- Tekan **Simpan ke mesin**.

Jari, wajah, kartu, dan password orang itu **tidak hilang** saat nama atau hak admin diubah. Aplikasi mengambil data terbaru dari mesin, mengirimnya kembali bersama perubahan, lalu memeriksa hasilnya. Pesan berhasil menyebut jumlah jari sebelum dan sesudah.

> [!WARNING]
> Bila mesin tidak punya admin sama sekali, **siapa pun bisa membuka menu mesin**. Karena itu aplikasi memberi peringatan bila Anda akan mencabut hak admin terakhir, atau menghapus admin terakhir. Jadikan orang lain admin dulu.

### Mendaftarkan wajah, jari, kartu, atau password

Minta karyawan itu berdiri di depan mesin, lalu pilih salah satu:

- **Daftarkan wajah** (atau **Daftarkan ulang wajah**),
- pilih jari (**Jari 1** sampai **Jari 10**), lalu **Daftarkan jari**,
- **Daftarkan kartu** (atau **Ganti kartu**): kartu ditempelkan di mesin,
- **Atur password** (atau **Ganti password**): password diketik sendiri oleh karyawan di mesin, tidak lewat aplikasi.

Layar pendaftaran terbuka sendiri di mesin sekitar 20 detik sampai 2 menit kemudian. Ikuti petunjuk di layar mesin. Untuk jari, tempel bantalan jari rata, diam sampai bunyi, lalu angkat penuh; biasanya diulang 3 kali. Setelah berhasil, aplikasi menampilkan pesan terdaftar dan kolom **Terdaftar di mesin** ikut diperbarui.

Bila dalam 3 menit tidak ada kabar dari mesin (misalnya pendaftaran dibatalkan di mesin), aplikasi memberi tahu dan Anda bisa mencoba lagi.

### Menghapus karyawan dari mesin

Untuk karyawan yang keluar:

1. Buka panelnya dengan tombol bergambar mesin.
2. Di bagian bawah, ketik PIN orang itu di kotak **Ketik PIN ...**. Tombol **Hapus dari mesin** baru bisa ditekan setelah PIN cocok. Ini mencegah salah hapus.
3. Tekan **Hapus dari mesin**.

Setelah dihapus:

- orang itu tidak bisa absen lagi,
- **riwayat absennya tetap ada** di Riwayat dan Rekap, dan dihitung sampai tanggal dihapus,
- cadangan jari/wajahnya tetap tersimpan di aplikasi, jadi bisa dipulihkan.

## Karyawan yang dihapus

Di bawah tabel ada bagian **Karyawan yang dihapus** (klik untuk membuka). Isinya PIN, nama, tanggal dihapus, dan cadangan yang tersimpan.

- **Pulihkan**: mengirim orang itu kembali ke mesin dari cadangan (nama, hak akses, jari, wajah, kartu, dan password). Aplikasi memeriksa dulu bahwa PIN-nya tidak sedang dipakai orang lain di mesin, supaya tidak menimpa data orang lain.
- **Ikut rekap**: matikan untuk akun uji dan sejenisnya, supaya orangnya tidak tampil lagi di Riwayat dan Rekap.

> [!NOTE]
> PIN karyawan yang sudah dihapus tidak dipakai ulang untuk karyawan baru, supaya riwayat absen dua orang tidak tercampur.

## Bila perintah ke mesin gagal

| Pesan | Yang perlu dilakukan |
|---|---|
| **Mesin tidak menjawab...** | Pastikan mesin menyala dan terhubung (lihat status di kiri atas), lalu coba lagi. |
| **...mesin sedang dipakai (menu mesin terbuka)...** | Keluar dari menu di mesin sampai ke layar utama, lalu coba lagi. |
| **Mesin terputus sebelum mengambil perintah ini...** | Perintahnya tetap menunggu dan dijalankan saat mesin tersambung lagi. |
| **Belum ada mesin yang terhubung...** | Hubungkan mesin dulu. Lihat [Menghubungkan mesin](Menghubungkan-Mesin). |
