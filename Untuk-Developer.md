# Untuk developer

> **Ringkas:** titik awal bila Anda ingin menyambungkan mesin Fingerspot ke aplikasi Anda sendiri. Rinciannya ada di dokumen repo.

Selain aplikasi desktop, proyek ini menyediakan **program server** `freedom-finger` dan **SDK Rust**. Server menerima data dari mesin (Mode Internet) dan menyediakan API HTTP yang bentuknya mengikuti developer.fingerspot.io, jadi aplikasi Anda (bahasa apa pun) bisa membaca absen dan mengirim perintah ke mesin.

## Program server

1. Unduh satu file dari [rilis terbaru](https://github.com/mazWaz/freedom-finger/releases/latest): `freedom-finger.exe` (Windows), `freedom-finger-linux-x64` atau `freedom-finger-linux-arm64` (Linux), `freedom-finger-macos-arm64` atau `freedom-finger-macos-x64` (Mac).
2. Pasang sebagai layanan (jalan sendiri saat komputer menyala), dengan hak admin:

   ```sh
   .\freedom-finger.exe install          # Windows, terminal "Run as administrator"
   sudo ./freedom-finger-linux-x64 install   # Linux/macOS, setelah chmod +x
   ```

3. Isi menu mesin seperti yang tampil di layar, lalu buka `http://localhost:8013` untuk melihat status.

Perintah lain: `freedom-finger status`, `freedom-finger cari` (cari mesin), `freedom-finger backup FILE`, `freedom-finger uninstall`.

> [!WARNING]
> Jangan menjalankan program server dan aplikasi desktop di komputer yang sama: keduanya memakai port 8013.

## API

Panggil `POST http://<server>:8013/api/<endpoint>` dengan header `Authorization: Bearer <token>`. Token dibuat otomatis di file `freedom-finger.env` di folder data. Absen baru dan hasil perintah bisa diterima realtime lewat `GET /api/events` (Server-Sent Events).

```sh
curl -s http://localhost:8013/api/get_attlog -H "Authorization: Bearer $TOKEN" \
  -d '{"start_date":"2026-09-29","end_date":"2026-09-29"}'
```

## Contoh aplikasi web

Dua contoh menunjukkan cara memakai API dari server lain, sekaligus menjadi [versi web](Versi-Web) siap pakai dengan login user dan kata sandi: [`examples/bun-web`](https://github.com/mazWaz/freedom-finger/tree/main/examples/bun-web) (Bun) dan [`examples/next-web`](https://github.com/mazWaz/freedom-finger/tree/main/examples/next-web) (Next.js). Isinya sama. Pada keduanya token API hanya disimpan di server web: browser memanggil server web, lalu server web meneruskan permintaan ke Freedom Finger dengan token, hanya untuk user yang sudah login. Pilih Bun bila ingin yang paling ringan tanpa langkah build, atau Next.js bila tim Anda memakai React.

## Dokumen

| Dokumen | Isi |
|---|---|
| [README](https://github.com/mazWaz/freedom-finger#readme) | Ringkasan, perintah, pengaturan (`FKWEB_*`), build |
| [docs/api.md](https://github.com/mazWaz/freedom-finger/blob/main/docs/api.md) | Semua endpoint, contoh request dan balasan, event realtime |
| [docs/openapi.yaml](https://github.com/mazWaz/freedom-finger/blob/main/docs/openapi.yaml) | Spesifikasi OpenAPI 3.1 untuk Swagger UI atau generator klien |
| [docs/operasional.md](https://github.com/mazWaz/freedom-finger/blob/main/docs/operasional.md) | Menjalankan server, pekerjaan sehari-hari lewat API, masalah umum, keamanan |
| [docs/arsitektur.md](https://github.com/mazWaz/freedom-finger/blob/main/docs/arsitektur.md) | Susunan kode dan cara menambah perintah atau endpoint |
| [docs/protokol.md](https://github.com/mazWaz/freedom-finger/blob/main/docs/protokol.md) | Spesifikasi protokol FkWeb (mesin mode Internet) dan handshake untuk pencarian mesin |

## Kode

| Folder | Isi |
|---|---|
| `crates/freedom-finger` | Program dan library server: menerima data mesin, API, SQLite |
| `crates/freedom-finger-sdk` | SDK Rust: protokol FkWeb (Mode Internet) |
| `examples/tauri-dashboard` | Aplikasi desktop (Tauri): contoh menanam server di aplikasi Rust dan memakai API-nya |
| `examples/bun-web` | Versi web dengan server Bun dan halaman tanpa framework: contoh memakai API dari server lain, dengan login user |
| `examples/next-web` | Versi web yang sama dengan Next.js (React): route handler, server action, dan login di Next.js |

Build dari sumber butuh [rustup](https://rustup.rs): `cargo build --release` dan `cargo test --workspace`. Lisensi: MIT atau Apache-2.0, pilih salah satu.
