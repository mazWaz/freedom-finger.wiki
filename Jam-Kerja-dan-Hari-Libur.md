# Jam kerja dan hari libur

> **Ringkas:** mengisi jam kerja kantor, jadwal khusus (misalnya shift atau paruh waktu), aturan terlambat dan lembur, serta hari libur, supaya rekap dihitung benar.

Semua pengaturan di sini **tersimpan otomatis** dan **langsung dipakai** oleh Hari ini, Riwayat, dan Rekap.

![Menu Jam kerja](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/jam-kerja.webp)

## Jadwal utama

Buka menu **Jam kerja**. Kartu **Utama** berlaku untuk semua karyawan, kecuali yang dipilihkan jadwal lain di menu **Karyawan**.

Nilai awalnya: **Senin sampai Jumat, 08:00 sampai 17:00**, Sabtu dan Minggu libur.

Setiap baris hari berisi:

| Kolom | Artinya |
|---|---|
| **Kerja** | Sakelar. Nyala = hari kerja. Mati = hari libur (tertulis **Libur**). |
| **Jam kerja** | Jam masuk dan jam pulang hari itu. Tiap hari boleh berbeda, misalnya Jumat pulang lebih awal. |
| **Bebas** | Centang = jam bebas: datang dan pulang kapan saja. Scan pertama = masuk, scan terakhir = pulang, berapa pun jaraknya. Bila hari itu hanya ada masuk, scan berikutnya dalam 24 jam (walau sudah besoknya) menjadi pulangnya. Tidak ada terlambat, pulang cepat, atau lembur; hari tanpa scan tetap alpa. |
| **Lembur** | Sakelar. Nyala = lembur hari itu dihitung. |
| **Maks. jam** | Lembur paling lama yang dihitung hari itu, dalam jam (0,5 sampai 24). Kosong (**bebas**) = tanpa batas. Hanya tampil bila **Lembur** hari itu nyala. |

Jam pulang harus setelah jam masuk. Bila tidak, aplikasi menolak dan memberi pesan.

## Jadwal lain (shift, paruh waktu)

Bila sebagian karyawan punya jam berbeda, misalnya karyawan toko yang masuk 10:00 sampai 18:00 termasuk Sabtu:

1. Tekan **Tambah jadwal lain**. Kartu baru muncul dengan nama seperti **Jadwal 2**, berisi salinan jam jadwal utama.
2. Klik namanya dan ganti, misalnya **Shift Toko**.
3. Atur hari dan jamnya.
4. Di menu **Karyawan**, pilih jadwal ini di kolom **Jadwal** untuk karyawan yang bersangkutan.

**Warna jadwal:** bulatan warna di samping nama jadwal bisa diklik untuk memilih warna. Warna ini dipakai di halaman **Hari ini** (tanda jadwal di kartu dan garis jam masuk/pulang), supaya mudah membedakan jadwal.

Tombol **Hapus** di kartu jadwal menghapus jadwal itu. Karyawannya kembali ke jadwal **Utama**.

## Aturan rekap

Bagian **Aturan rekap** berlaku untuk semua jadwal:

| Pengaturan | Nilai awal | Artinya |
|---|---|---|
| **Toleransi terlambat** | 15 menit | Datang sampai 15 menit setelah jam masuk masih dianggap tepat waktu. Tetapi bila lewat, **menit terlambat dihitung dari jam masuk**. Contoh: masuk 08:00, toleransi 15, scan 08:20 = terlambat 20 menit. |
| **Scan kedua dihitung pulang bila minimal ... menit setelah masuk** | 60 menit | Scan yang lebih dekat dari ini dianggap scan ganda (misalnya karyawan menempel jari dua kali). Tidak berlaku di hari jam bebas: di sana scan terakhir selalu pulang. |
| **Lembur dihitung mulai ... menit setelah jam pulang** | 60 menit | Lembur di bawah batas ini dihitung 0. Bila sudah lewat batas, seluruh waktu setelah jam pulang dihitung lembur. |

Semua angka diisi dalam menit, 0 sampai 600.

### Cara lembur dihitung

- **Di hari kerja:** lembur = jam pulang sebenarnya dikurangi jam pulang jadwal, bila minimal sebesar batas lembur. Contoh: jadwal pulang 17:00, batas 60 menit, scan pulang 18:30 = lembur 1 jam 30 menit. Scan pulang 17:40 = lembur 0.
- **Di hari libur** (hari yang **Kerja**-nya mati, atau tanggal di menu **Hari libur**): seluruh jam dari scan pertama sampai scan terakhir dihitung lembur, bila sakelar **Lembur** hari itu nyala.
- **Maks. jam** memotong lembur hari itu, misalnya maksimal 3 jam.

Bila **Lembur** mati di semua hari di semua jadwal, kolom Lembur disembunyikan di Rekap dan di laporan.

Tombol **Kembalikan jam kerja dan aturan ke nilai awal** mengembalikan jadwal utama dan aturan rekap ke nilai awal di atas.

## Hari libur

Buka menu **Hari libur**.

1. Pilih tanggal.
2. Isi keterangan, misalnya **Tahun Baru**.
3. Tekan **Tambah**.

Hari libur **tidak dihitung alpa**. Karyawan yang tetap masuk di hari libur dihitung lembur bila sakelar **Lembur** untuk hari (Senin, Selasa, dan seterusnya) tanggal itu nyala.

Daftar menunjukkan hari libur yang akan datang, misalnya **12 hari lagi**. Hari libur yang sudah lewat dilipat di bagian **Sudah lewat**. Tombol **Hapus** menghapus tanggal libur.

> [!NOTE]
> Libur nasional **belum terisi otomatis**. Tambahkan sendiri tanggal merah dan cuti bersama yang berlaku di kantor Anda.
