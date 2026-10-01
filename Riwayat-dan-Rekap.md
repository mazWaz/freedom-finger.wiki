# Riwayat dan rekap

> **Ringkas:** melihat absen per tanggal (Riwayat), menghitung rekap per karyawan (Rekap), dan memahami aturan hitungnya.

## Riwayat

Menu **Riwayat** menampilkan absen untuk rentang tanggal yang Anda pilih. Nilai awalnya **bulan ini**.

![Menu Riwayat](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/riwayat.webp)

### Memilih tanggal

Klik kotak tanggal untuk membuka kalender. Ada pilihan cepat: **Hari ini**, **Kemarin**, **Minggu ini**, **1 minggu terakhir**, **Bulan ini**, **Bulan lalu**, **1 bulan terakhir**, **2 bulan terakhir**, **3 bulan terakhir**, **6 bulan terakhir**, dan **1 tahun terakhir**.

Kolom **Cari nama atau PIN** menyaring karyawan.

### Tampilan Per hari

Tampilan awal (**Per hari**) berupa daftar hadir: nama karyawan ke bawah, tanggal ke samping. Setiap kotak berisi jam masuk dan jam pulang hari itu.

| Tanda di kotak | Artinya |
|---|---|
| Kotak merah dengan **+15**, **+1j07**, dan sejenisnya | Terlambat 15 menit, 1 jam 7 menit, dan seterusnya. |
| Kotak biru bertuliskan **Izin**, **Sakit**, **Cuti**, atau **Dinas luar** | Ada catatan izin. |
| **Alpa** | Hari kerja tanpa absen dan tanpa izin (tidak masuk). |
| Kotak abu-abu | Libur. |
| Jam pulang merah | Pulang cepat: absen pulang sebelum jam pulang jadwal. |
| **?** di jam pulang | Sudah lewat harinya, tetapi tidak ada absen pulang. |
| **11:40 (+1)** di jam pulang | Jam bebas: pulang keesokan harinya. |
| **pulang 11:40** | Jam bebas: hanya pulang dari masuk kemarin (dihitung hadir). |
| Jam bergaris bawah | Jam itu berasal dari koreksi manual. |

Arahkan kursor ke kotak untuk membaca keterangan lengkapnya. Hari ini ikut tampil, dan karyawan yang belum scan hari ini **belum** dianggap tidak masuk.

**Klik kotak** untuk membuka form [Koreksi absen](Izin-dan-Koreksi#koreksi-absen) dengan nama dan tanggal yang sudah terisi, misalnya untuk karyawan yang lupa absen masuk atau pulang.

### Tampilan Semua scan

Tombol **Semua scan** menampilkan setiap absen, dikelompokkan per hari, dengan kolom **Jam**, **Nama**, **Dihitung sebagai**, **Verifikasi**, dan **Mesin**. Bila ada lebih dari satu mesin, Anda bisa memilih satu mesin saja. Koreksi manual tampil bertanda **Manual** dengan keterangannya.

## Rekap

Menu **Rekap** menghitung absen setiap karyawan untuk satu bulan.

![Menu Rekap](https://github.com/mazWaz/freedom-finger/raw/main/docs/gambar/rekap.webp)

Pilih bulan di kotak pilihan (13 bulan terakhir), atau pilih **Pilih tanggal** untuk rentang sendiri.

### Arti kolom

| Kolom | Artinya |
|---|---|
| **Karyawan** | Nama dan departemen. Di bawahnya ada strip kecil, satu garis per hari: hadir, terlambat (merah), alpa, izin (biru), libur (abu-abu). Arahkan kursor ke garisnya untuk melihat tanggal dan statusnya. |
| **Hadir** | Jumlah hari hadir dari jumlah hari kerja, misalnya **20/22**. |
| **Terlambat** | Berapa kali terlambat, dengan total jam:menit di bawahnya. |
| **Pulang cepat** | Berapa kali pulang sebelum jam pulang, dengan total jam:menit di bawahnya. |
| **Lupa pulang** | Jumlah hari dengan absen masuk tetapi tanpa absen pulang. |
| **Alpa** | Jumlah hari kerja tanpa absen dan tanpa izin. |
| **Izin** | Jumlah hari izin, sakit, cuti, dan dinas luar. Arahkan kursor untuk rinciannya. |
| **Jam kerja** | Total jam dari absen masuk sampai absen pulang. |
| **Lembur** | Total lembur. Kolom ini hilang bila lembur tidak dihitung di hari mana pun. |

### Rincian per hari

**Klik nama karyawan** untuk melihat rincian per hari: tanggal, jam **Masuk** dan **Pulang**, **Status**, menit terlambat, menit pulang cepat, jam kerja, lembur, dan **Keterangan** (misalnya nama hari libur, catatan izin, atau "Manual 17:05: lupa absen pulang").

Di rincian ini ada tombol cepat:

- hari **Alpa**: **Catat izin** atau **Koreksi**,
- hari tanpa absen pulang: **Koreksi pulang**.

Nama karyawan dan tanggalnya sudah terisi di form. Tekan **← Semua karyawan** untuk kembali.

Kotak keterangan di atas tabel mengingatkan sampai tanggal berapa rekap dihitung dan aturan yang sedang dipakai. Tombol **Ubah aturan rekap** membuka menu **Jam kerja**.

## Aturan hitung

Aturan yang sama dipakai di Hari ini, Riwayat, Rekap, dan laporan Excel.

1. **Tombol masuk/pulang di mesin diabaikan.** Mesin kadang mengganti tombol itu sendiri menurut jam, jadi tidak bisa diandalkan.
2. **Scan pertama hari itu = masuk.**
3. **Scan terakhir hari itu = pulang**, bila jaraknya minimal 60 menit dari scan pertama (bisa diubah di **Jam kerja**). Scan yang lebih dekat dianggap scan ganda. Scan di antaranya tidak dihitung. Di hari **jam bebas**, scan terakhir selalu pulang, berapa pun jaraknya. Bila hari itu hanya ada masuk, scan berikutnya dalam 24 jam menjadi pulangnya, walau sudah lewat tengah malam: masuk Rabu 16:50 dan scan Kamis 11:40 = pulang Kamis 11:40, jam kerjanya (18 jam 50 menit) dihitung di hari Rabu, dan Kamis dihitung hadir.
4. **Terlambat** bila masuk lebih dari waktu toleransi (awal 15 menit) setelah jam masuk. **Menit terlambat dihitung dari jam masuk**, bukan dari akhir toleransi. Contoh: jam masuk 08:00, toleransi 15, scan 08:20 = terlambat 20 menit; scan 08:10 = tepat waktu.
5. **Pulang cepat** bila absen pulang sebelum jam pulang jadwal, dihitung dalam menit.
6. **Lupa pulang** bila ada absen masuk tetapi tidak ada absen pulang yang sah. Jam kerja hari itu dihitung 0.
7. **Alpa** bila hari kerja tanpa absen sama sekali dan tanpa catatan izin.
8. **Izin, sakit, cuti, dinas luar**: hari kerja dengan catatan ini tidak dihitung alpa, **walau ada scan**. Jam kerja hari itu dihitung 0.
9. **Libur** (hari yang bukan hari kerja, atau tanggal di menu **Hari libur**) tidak dihitung alpa. Bila ada yang tetap masuk dan lembur hari itu nyala, jam kerjanya dihitung lembur.
10. **Lembur** di hari kerja dihitung setelah jam pulang, bila minimal sebesar batas lembur (awal 60 menit). Lihat [Jam kerja dan hari libur](Jam-Kerja-dan-Hari-Libur#cara-lembur-dihitung).
11. **Koreksi absen** dihitung persis seperti scan biasa.
12. **Hari ini belum dihitung.** Rekap hanya menghitung sampai kemarin, karena hari ini belum selesai.
13. **Karyawan baru** dihitung mulai hari pertama dia ada (scan pertama, tanggal ditambahkan lewat aplikasi, atau catatan izin/koreksi pertamanya), jadi hari sebelum dia mulai kerja tidak dihitung alpa.
14. **Karyawan yang dihapus** dihitung sampai tanggal dihapus.

> [!TIP]
> Hasil rekap bisa disimpan ke Excel atau dicetak. Lihat [Export dan cetak](Export-dan-Cetak).
