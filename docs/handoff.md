# Handoff — Portofolio Inovasi BPS Bengkulu Tengah

- **Tanggal handoff**: 2026-12-18
- **Versi**: 0.1.0 (live di produksi)
- **Status sesi**: development dihentikan; tidak ada pekerjaan wajib yang tersisa.
- **Sumber kebenaran status**: [`../STATUS.md`](../STATUS.md)

## Ringkasan produk

Situs portofolio statis berbahasa Indonesia untuk 3 inovasi BPS Kabupaten Bengkulu Tengah:

1. **Simdasi KCDA** — https://simdasi-kcda.beubsw.easypanel.host/
2. **DatVisualizer** — https://m-datvisualizer.hgteop.easypanel.host/
3. **PSS Bengkulu Tengah** — https://m-pss-crash-course.hgteop.easypanel.host/

Stack: Zola 0.23.6 (SSG) + binary Rust Axum yang menyajikan `STATIC_DIR` (tanpa nginx), image Docker dibangun di PC lokal lalu di-push ke GHCR, EasyPanel hanya pull image.

- **Live**: https://m-inovasi-bps.hgteop.easypanel.host
- **Repo**: https://github.com/tooncoderstis/portofolio-inovasi-bps
- **Image**: `ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0` dan `:latest` (linux/amd64), paket GHCR private
- **EasyPanel**: project `m`, service `inovasi-bps`, domain `m-inovasi-bps.hgteop.easypanel.host` (HTTPS → port 8080)

## Tahap selesai ✅

| Tahap | Judul | Status | Bukti |
|---|---|---|---|
| 1.1 | Fondasi & scaffold | ✅ | Dokumen proyek, ADR, runbook, CI, health files, `.gitignore`, `package.json` |
| 1.2 | Server Rust Axum + pipeline build | ✅ | `src/lib.rs`, `src/main.rs`, `Dockerfile`, `deploy/build-push.ps1`, 8 test server |
| 1.3 | Desain: beranda, ringkasan 3 inovasi, 3 detail | ✅ | 5 halaman Zola, CSS responsif, lightbox, dropdown; 5 test situs; UI terverifikasi Playwright |
| 1.4 | Deploy (GHCR + EasyPanel) & hub portofolio | ✅ | Image `0.1.0`/`latest`, service live, `/healthz` 200, 5 halaman 200, 404 kustom, CI hijau, `hub:report` sukses |

## Sisa pekerjaan / belum selesai ⬜ (opsional, tidak menghalangi)

| Item | Status | Catatan |
|---|---|---|
| Jadikan paket GHCR public | ⬜ | Butuh classic PAT dengan scope `write:packages`/`delete:packages`; token OAuth `gh` saat ini mengembalikan 404 di endpoint visibility. Saat ini EasyPanel memakai kredensial registry yang tersimpan di service (ADR 0003). |
| Tinjau PR Dependabot | ⬜ | Beberapa PR gagal: bump mayor `actions/checkout` (v4→v7) dan dependensi Cargo tertentu (mis. `tower-http`, `scraper`) belum cocok dengan kode/CI. |
| Rotasi kredensial registry GHCR | ⬜ | Kredensial read:packages disimpan di setting service EasyPanel `m`/`inovasi-bps`; rotasi bila token dicabut/diganti. |
| Project EasyPanel terpisah `m-inovasi-bps` | ⬜ | Tidak bisa dibuat karena kuota project akun penuh; service berada di project `m` (ADR 0003). |
| Pindah tag deploy ke `latest` | ⬜ | Deploy awal memakai tag immutable `0.1.0`; `latest` sudah tersedia bila ingin mengikuti `latest`. |

## Verifikasi terakhir

- `/healthz` → 200 `{"status":"ok","service":"portofolio-inovasi-bps","version":"0.1.0"}`
- `/`, `/inovasi/`, `/inovasi/simdasi-kcda/`, `/inovasi/datvisualizer/`, `/inovasi/pss-bengkulu-tengah/` → 200
- Rute tak dikenal → 404; header CSP/keamanan aktif
- Playwright live: tanpa overflow horizontal di 375/768/1440; dropdown + Escape→fokus; lightbox buka/geser/tutup berfungsi
- CI GitHub Actions pada commit `d357dd2` hijau (fmt, clippy, `zola check`, 13 test)
- Hub: `OK portofolio-inovasi-bps: 4 fase terbaca, 1 selesai (1.4)`

## Commit terakhir

- `d357dd2` — docs: catat deploy live 0.1.0, GHCR privat, dan service EasyPanel di project m
- `1bc3b1d` — feat: situs portofolio 3 inovasi BPS Bengkulu Tengah dengan Zola dan server Rust Axum

## Cara melanjutkan

```powershell
# Quality gate lokal (dot-source env lokal untuk cargo/zola/linker di PC ini)
. .\.tools\env.ps1
.\.tools\zola\zola.exe check --skip-external-links
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --locked

# Rilis image baru (lokal) lalu deploy via MCP EasyPanel
.\deploy\build-push.ps1 -Tag 0.1.1 -Push -AlsoLatest
# lalu updateAppSourceImage + deployAppService pada project m / service inovasi-bps
```

Lihat [`runbooks/deploy.md`](runbooks/deploy.md), ADR [`0002`](adr/0002-server-rust-axum-dan-deploy-easypanel.md) dan [`0003`](adr/0003-ghcr-private-dan-service-di-project-m.md).

## Kondisi mesin setelah sesi ditutup

- Tidak ada server lokal (`cargo run`/port 8080/8099) atau container Docker proyek yang berjalan.
- Proses Playwright/Chrome yang dipakai verifikasi UI sudah ditutup.
- Rahasia ada di `.env` lokal (gitignored), tidak pernah di-commit. Jangan menyalin kredensial ke dokumen.
