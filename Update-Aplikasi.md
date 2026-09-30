# Update aplikasi

> **Ringkas:** cara aplikasi memberi tahu versi baru dan memasangnya, tanpa perlu mengunduh ulang.

## Cara kerjanya

Mulai **versi 0.4.0**, aplikasi memeriksa sendiri apakah ada versi baru:

- saat aplikasi dibuka, dan
- sekali sehari selama aplikasi menyala.

Pemeriksaan ini butuh internet. Tanpa internet, aplikasi tetap jalan seperti biasa dan mencoba lagi besok.

## Memasang versi baru

1. Bila ada versi baru, tombol hijau **Pasang versi ...** (misalnya **Pasang versi 0.4.1**) muncul di **kiri bawah**, di atas tombol **Kunci aplikasi**.
2. Tekan tombol itu. Aplikasi menjelaskan versi baru dan versi yang terpasang sekarang.
3. Tekan **Pasang sekarang**, atau **Nanti** untuk menunda. Tombolnya tetap ada sampai Anda memasangnya.
4. Aplikasi mengunduh dan memasang versi baru, lalu **mulai ulang sendiri** dalam sekitar 1 menit. Di Windows, jendela kecil installer muncul sebentar; bila Windows meminta izin administrator, pilih **Yes**.

Yang perlu Anda tahu:

- **Data tidak berubah.** Absen, karyawan, pengaturan, dan kata sandi tetap sama.
- Selama aplikasi mulai ulang, absen tetap tersimpan di mesin dan masuk setelah aplikasi hidup lagi.
- Paket update **ditandatangani secara digital** oleh pembuat aplikasi. Aplikasi memeriksa tanda tangan itu sebelum memasang, jadi paket palsu atau rusak tidak akan terpasang.

Bila update gagal (misalnya internet putus), aplikasi menampilkan pesan **Update gagal**. Coba lagi nanti, atau unduh installer terbaru dari [halaman rilis](https://github.com/mazWaz/freedom-finger/releases/latest) dan pasang seperti biasa. Data tetap aman karena installer tidak menghapus data.

## Dari versi 0.2.0

Versi 0.2.0 belum punya fitur update otomatis. Bila komputer Anda masih memakai versi 0.2.0, **pasang versi terbaru secara manual sekali** dari [halaman rilis](https://github.com/mazWaz/freedom-finger/releases/latest). Setelah itu, update berikutnya berjalan otomatis.

> [!TIP]
> Sebelum update, tidak ada yang perlu Anda siapkan. Bila ingin lebih tenang, tekan **Backup sekarang** di menu **Backup** dulu.
