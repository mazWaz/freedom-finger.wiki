# Memasang aplikasi

> **Ringkas:** cara mengunduh dan memasang Freedom Finger di Windows, Mac, atau Linux.

Pasang aplikasi di **satu komputer** yang akan menerima absen dari mesin. Pilih komputer yang paling sering menyala di jam kerja, misalnya komputer admin atau resepsionis.

> [!TIP]
> Ingin membuka absensi dari browser di beberapa komputer, dengan user per orang? Lihat [Versi web](Versi-Web). Versi web butuh komputer server yang menyala terus dan dipasang oleh teknisi.

## Unduh

Buka halaman [rilis terbaru](https://github.com/mazWaz/freedom-finger/releases/latest), lalu unduh file sesuai komputer Anda:

| Komputer | File yang diunduh |
|---|---|
| Windows 10/11 64-bit | `freedom-finger-desktop-windows-x64-setup.exe` |
| Mac (Apple Silicon dan Intel) | `freedom-finger-desktop-macos.dmg` |
| Linux 64-bit (Ubuntu, Debian, dan sejenisnya) | `freedom-finger-desktop-linux-x64.deb` |
| Linux 64-bit (distro lain) | `freedom-finger-desktop-linux-x64.AppImage` |

File lain di halaman rilis (misalnya `freedom-finger.exe` atau `freedom-finger-linux-x64`) adalah program server untuk developer. Pengguna biasa tidak memerlukannya.

## Windows

1. Klik dua kali `freedom-finger-desktop-windows-x64-setup.exe`.
2. Bila muncul layar biru **"Windows protected your PC"**, klik **More info**, lalu **Run anyway**. Pesan ini muncul karena installer belum bertanda tangan digital, bukan karena berbahaya.
3. Bila Windows meminta izin administrator, pilih **Yes**. Installer memasang aplikasi untuk semua pengguna komputer ini.
4. Ikuti langkah installer sampai selesai, lalu buka **Freedom Finger**.

> [!NOTE]
> Installer Windows otomatis membuka **port 8013** di firewall Windows, khusus untuk jaringan lokal. Port ini adalah "pintu" tempat mesin mengirim absen. Saat aplikasi di-uninstall, aturan firewall itu ikut dihapus.

## Mac

1. Buka `freedom-finger-desktop-macos.dmg`.
2. Seret ikon **Freedom Finger** ke folder **Applications**.
3. Buka **Freedom Finger** dari folder Applications.
4. Bila Mac menolak membuka aplikasi (misalnya muncul pesan aplikasi rusak atau tidak bisa diverifikasi), buka aplikasi **Terminal**, tempel perintah di bawah, tekan Enter, lalu buka aplikasinya lagi:

   ```sh
   xattr -cr "/Applications/Freedom Finger.app"
   ```

   Perintah ini hanya menghapus tanda "diunduh dari internet" pada aplikasi. Pesan itu muncul karena aplikasi belum bertanda tangan Apple.
5. Bila Mac bertanya apakah Freedom Finger boleh menerima koneksi masuk, pilih **Allow** (Izinkan). Tanpa izin ini mesin tidak bisa mengirim absen.

## Linux

**File `.deb` (Ubuntu, Debian, Linux Mint, dan sejenisnya):** klik dua kali file itu untuk memasang lewat pusat aplikasi, atau jalankan di terminal:

```sh
sudo apt install ./freedom-finger-desktop-linux-x64.deb
```

**File `.AppImage` (distro lain):** jadikan file itu bisa dijalankan, lalu buka:

```sh
chmod +x freedom-finger-desktop-linux-x64.AppImage
./freedom-finger-desktop-linux-x64.AppImage
```

> [!TIP]
> Bila komputer Linux Anda memakai firewall (misalnya `ufw`), buka port 8013 untuk jaringan kantor supaya mesin bisa mengirim absen, misalnya `sudo ufw allow 8013/tcp`.

## Setelah terpasang

- **Aplikasi jalan sendiri setiap Anda login ke komputer.** Saat jalan sendiri, aplikasi langsung masuk ke tray (ikon kecil di pojok layar, dekat jam) tanpa membuka jendela.
- **Menutup jendela tidak mematikan aplikasi.** Jendela hanya disembunyikan, dan aplikasi tetap menerima absen di tray.
- Untuk membuka lagi, klik ikon Freedom Finger di tray, atau pilih **Buka Freedom Finger** dari menunya.
- Menu tray **Keluar (absen tidak diterima)** benar-benar mematikan aplikasi. Selama mati, absen tetap tersimpan di mesin dan ditarik lagi saat aplikasi dibuka.
- Aplikasi hanya boleh jalan satu kali per komputer. Membuka aplikasi lagi hanya memunculkan jendela yang sudah ada.

> [!WARNING]
> Jangan memasang Freedom Finger di dua komputer untuk mesin yang sama. Mesin hanya mengirim ke satu alamat (Server IP), jadi hanya satu komputer yang menerima absen.

Lanjut: [Memulai](Memulai)
