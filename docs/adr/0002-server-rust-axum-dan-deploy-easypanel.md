# ADR-0002: Server Rust Axum tanpa nginx & deploy EasyPanel via GHCR

- **Status**: Diterima
- **Tanggal**: 2026-12-18

## Konteks
Hasil build Zola berupa file statis (`public/`) dan perlu disajikan lewat HTTP di EasyPanel. Proyek Rust lain di server yang sama sudah berjalan sebagai binary Rust yang menyajikan `STATIC_DIR` pada `PORT` tertentu. Pemilik proyek meminta **tanpa nginx** dan **build image di PC lokal, bukan di server**. Target: project EasyPanel `m-inovasi-bps`, domain `m-inovasi-bps.hgteop.easypanel.host`, registry GHCR.

## Keputusan
- Binary Rust **Axum 0.8 + Tokio + tower-http** (`portofolio-inovasi-bps`) menyajikan isi `STATIC_DIR` (default `./public`), menyediakan `GET /healthz`, flag `--healthcheck`, kompresi gzip, header keamanan + CSP, cache header, dan halaman 404 kustom.
- `Dockerfile` multi-stage: stage Zola (build situs) → stage Rust (build binary release) → runtime `debian:bookworm-slim` non-root dengan `/app/static` dan `PORT=8080`.
- Image dibangun **lokal** dengan `deploy/build-push.ps1` (linux/amd64), di-push ke `ghcr.io/tooncoderstis/portofolio-inovasi-bps`, lalu EasyPanel hanya **pull** image. CI GitHub Actions hanya menjalankan quality gate (fmt, clippy, `zola check`, `cargo test`), tidak membangun image.
- Provisioning EasyPanel (project, app service source image, domain, deploy) dilakukan **programatik via MCP**.

## Alasan
- Konsisten dengan pola proyek Rust lain di server (binary + `STATIC_DIR` + `PORT=8080`).
- Tanpa nginx: lebih sedikit komponen, satu bahasa (Rust) untuk runtime, kontrol header & healthcheck ada di kode yang teruji.
- Build lokal menghindari build berat di server EasyPanel dan mengikuti preferensi pemilik proyek.

## Konsekuensi
- **Positif**: satu binary + aset statis; healthcheck & header keamanan teruji lewat `cargo test`; deploy cepat (pull image).
- **Negatif**: image dibangun manual di PC (tidak otomatis saat push ke `main`); paket GHCR harus public atau diberi kredensial registry agar EasyPanel bisa pull.
- **Lain-lain**: `APP_VERSION` disuntikkan sebagai build-arg dan ditampilkan di `/healthz`.

## Alternatif yang dipertimbangkan
- **nginx:alpine menyajikan `public/`** — diminta tidak dipakai karena server sudah menjalankan binary Rust.
- **Build image di GitHub Actions lalu deploy** — ditunda agar build tetap di PC lokal sesuai instruksi pemilik proyek.
- **Zola + hosting statis eksternal** — tidak dipilih karena target deploy EasyPanel dan pengelolaan domain terpusat.
