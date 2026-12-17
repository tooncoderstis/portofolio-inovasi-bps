# STATUS — Portofolio Inovasi BPS Bengkulu Tengah

> **Sumber kebenaran status & progres.** Baca file ini dulu sebelum melanjutkan pekerjaan.
> Riwayat rilis: [`CHANGELOG.md`](CHANGELOG.md) · Keputusan: [`docs/adr/`](docs/adr/) · Kebutuhan: [`PRD.md`](PRD.md).
> **Jangan simpan kredensial di file ini.**

- **Terakhir diperbarui**: 2026-12-18
- **Versi produksi aktif**: 0.1.0 (target)
- **Platform**: Zola 0.23.6 (situs statis) + Rust Axum (server) · Docker image GHCR · EasyPanel

## TL;DR (konteks 30 detik)
Portofolio 5 halaman untuk 3 inovasi BPS Bengkulu Tengah (Simdasi KCDA, DatVisualizer, PSS Bengkulu Tengah). Situs dihasilkan Zola lalu disajikan binary Rust Axum di `m-inovasi-bps.hgteop.easypanel.host`. Situs, server Rust, dan test sudah hijau; sedang dikerjakan fase 1.4 (push GHCR, provisioning EasyPanel, verifikasi live, lapor hub).

## Checklist Tahap
| Tahap | Judul | Status |
|---|---|---|
| 1.1 | Fondasi & scaffold | ✅ |
| 1.2 | Server Rust Axum + pipeline build | ✅ |
| 1.3 | Desain: beranda, ringkasan 3 inovasi, 3 detail | ✅ |
| 1.4 | Deploy (GHCR + EasyPanel) & hub portofolio | 🔄 |

> Fase dikerjakan: tandai 🔄 saat mulai dan ✅ saat selesai, lalu jalankan `npm run hub:report` di tiap perubahan — hub portofolio mengirim notifikasi (inbox + Web Push).

## Kondisi saat ini
- Situs statis (Zola 0.23.6) 5 halaman + server Rust Axum + Dockerfile + CI tersusun; quality gate lokal hijau (fmt, clippy, zola check, 13 test).
- UI terverifikasi via Playwright lokal: tanpa overflow horizontal di 375/768/1440, dropdown & lightbox berfungsi.
- Zola 0.23.6 lokal tersedia di `.tools/zola/zola.exe` (tidak di-commit).
- Rust 1.100.1 lokal di `~/.cargo/bin`. PC lokal tanpa MSVC build tools: build memakai `rust-lld` + Windows SDK hasil `xwin splat` (`.tools/xwin-sdk`), dimuat lewat `. .tools/env.ps1` (lokal, tidak di-commit).

## Yang belum selesai / menunggu
| Item | Catatan |
|---|---|
| Deploy EasyPanel | Perlu build lokal + push GHCR & provisioning via MCP |
| Verifikasi live | Cek `/healthz` + 5 halaman + UI live via Playwright |

## Cara menjalankan & menguji
```sh
.tools/zola/zola.exe build          # hasil di public/
cargo test                          # test situs + server (butuh zola di PATH/ZOLA_BIN)
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo run                           # server lokal di http://127.0.0.1:8080
```

## Rilis
`pwsh deploy/build-push.ps1 -Image ghcr.io/tooncoderstis/portofolio-inovasi-bps -Tag 0.1.0 -Push` → deploy via MCP EasyPanel. Detail: [`docs/runbooks/deploy.md`](docs/runbooks/deploy.md).

## Referensi cepat
- PRD: `PRD.md` · Changelog: `CHANGELOG.md` · ADR: `docs/adr/README.md` · Runbook: `docs/runbooks/deploy.md`
