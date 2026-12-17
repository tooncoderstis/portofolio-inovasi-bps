# STATUS — Portofolio Inovasi BPS Bengkulu Tengah

> **Sumber kebenaran status & progres.** Baca file ini dulu sebelum melanjutkan pekerjaan.
> Riwayat rilis: [`CHANGELOG.md`](CHANGELOG.md) · Keputusan: [`docs/adr/`](docs/adr/) · Kebutuhan: [`PRD.md`](PRD.md).
> **Jangan simpan kredensial di file ini.**

- **Terakhir diperbarui**: 2026-12-18
- **Versi produksi aktif**: 0.1.0
- **Platform**: Zola 0.23.6 (situs statis) + Rust Axum (server) · Docker image GHCR · EasyPanel

## TL;DR (konteks 30 detik)
Portofolio 5 halaman untuk 3 inovasi BPS Bengkulu Tengah (Simdasi KCDA, DatVisualizer, PSS Bengkulu Tengah). Situs dihasilkan Zola lalu disajikan binary Rust Axum di `https://m-inovasi-bps.hgteop.easypanel.host`. Fase 1.1–1.4 selesai: situs, server, test, CI, image GHCR `0.1.0`/`latest`, deploy EasyPanel, verifikasi live, dan lapor hub.

## Checklist Tahap
| Tahap | Judul | Status |
|---|---|---|
| 1.1 | Fondasi & scaffold | ✅ |
| 1.2 | Server Rust Axum + pipeline build | ✅ |
| 1.3 | Desain: beranda, ringkasan 3 inovasi, 3 detail | ✅ |
| 1.4 | Deploy (GHCR + EasyPanel) & hub portofolio | ✅ |

> Fase dikerjakan: tandai 🔄 saat mulai dan ✅ saat selesai, lalu jalankan `npm run hub:report` di tiap perubahan — hub portofolio mengirim notifikasi (inbox + Web Push).

## Kondisi saat ini
- **Live**: `https://m-inovasi-bps.hgteop.easypanel.host` — `/healthz` 200 (`version: 0.1.0`), 5 halaman 200, rute tak dikenal 404, header keamanan/CSP aktif.
- Situs statis (Zola 0.23.6) 5 halaman + server Rust Axum + Dockerfile + CI; quality gate lokal & CI `main` hijau (fmt, clippy, `zola check`, 13 test).
- UI terverifikasi via Playwright (lokal & live): tanpa overflow horizontal di 375/768/1440, dropdown & Escape→fokus, lightbox buka/geser/tutup berfungsi.
- Image: `ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0` dan `:latest` (linux/amd64), dibangun lokal via `deploy/build-push.ps1`.
- EasyPanel: project `m`, service `inovasi-bps`, domain `m-inovasi-bps.hgteop.easypanel.host` (HTTPS → port 8080). Paket GHCR masih **private**; EasyPanel menarik image dengan kredensial registry yang tersimpan di service (lihat ADR 0003).
- Zola 0.23.6 lokal di `.tools/zola/zola.exe`; Rust 1.100.1 lokal di `~/.cargo/bin`. PC lokal tanpa MSVC build tools: build memakai `rust-lld` + Windows SDK hasil `xwin splat` (`.tools/xwin-sdk`) lewat `. .tools/env.ps1` (lokal, tidak di-commit).

## Yang belum selesai / menunggu
Tidak ada item wajib — development sesi ini dihentikan. Detail lengkap ada di [`docs/handoff.md`](docs/handoff.md).

| Item | Status | Catatan |
|---|---|---|
| Jadikan paket GHCR public | ⬜ | Butuh classic PAT (`write:packages`/`delete:packages`); saat ini private + kredensial registry di service EasyPanel |
| Tinjau PR Dependabot | ⬜ | Beberapa PR gagal karena bump mayor `actions/checkout` dan dependensi Cargo tertentu |
| Rotasi kredensial registry GHCR | ⬜ | Bila token read:packages dicabut/diganti |
| Project EasyPanel terpisah `m-inovasi-bps` | ⬜ | Kuota project penuh; service berada di project `m` (ADR 0003) |
| Pindah tag deploy ke `latest` | ⬜ | Deploy awal memakai tag immutable `0.1.0`; `latest` sudah di-push |

## Cara menjalankan & menguji
```sh
.tools/zola/zola.exe build          # hasil di public/
cargo test                          # test situs + server (butuh zola di PATH/ZOLA_BIN)
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo run                           # server lokal di http://127.0.0.1:8080
```

## Rilis
`.\deploy\build-push.ps1 -Image ghcr.io/tooncoderstis/portofolio-inovasi-bps -Tag 0.1.0 -Push -AlsoLatest` → deploy via MCP EasyPanel (`m`/`inovasi-bps`). Detail: [`docs/runbooks/deploy.md`](docs/runbooks/deploy.md).

## Referensi cepat
- PRD: `PRD.md` · Changelog: `CHANGELOG.md` · ADR: `docs/adr/README.md` · Runbook: `docs/runbooks/deploy.md` · Handoff: `docs/handoff.md`
