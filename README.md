# Portofolio Inovasi BPS Bengkulu Tengah

Situs portofolio statis yang menampilkan tiga inovasi digital BPS Kabupaten Bengkulu Tengah untuk pembinaan statistik sektoral: **Simdasi KCDA**, **DatVisualizer**, dan **PSS Bengkulu Tengah**.

**Live**: https://m-inovasi-bps.hgteop.easypanel.host

## Halaman
- `/` — beranda
- `/inovasi/` — ringkasan tiga inovasi (kartu dapat diklik ke detail)
- `/inovasi/simdasi-kcda/` — detail Simdasi KCDA
- `/inovasi/datvisualizer/` — detail DatVisualizer
- `/inovasi/pss-bengkulu-tengah/` — detail PSS Bengkulu Tengah

## Fitur
- Halaman detail dengan narasi, fitur unggulan, alur kerja, galeri screenshot ber-caption, dan lightbox.
- Navigasi konsisten: navbar sticky (Beranda + Inovasi), breadcrumb, tombol "Buka Aplikasi", prev/next antar-inovasi.
- Responsif, aksesibel, tanpa pelacak; tema warna mengikuti identitas tiap inovasi.

## Stack
- **Situs**: Zola 0.23.6 (SSG Rust) + Tera + CSS custom + JavaScript vanilla.
- **Server**: Rust (Axum + Tokio + tower-http) menyajikan `STATIC_DIR` dengan `/healthz`.
- **Deploy**: Docker image (dibangun di PC lokal) → GHCR → EasyPanel, domain `m-inovasi-bps.hgteop.easypanel.host`.

## Menjalankan
```powershell
$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"
.\.tools\zola\zola.exe build      # hasil di public/
cargo run                         # http://127.0.0.1:8080
```

## Testing
```powershell
$env:ZOLA_BIN = "$PWD\.tools\zola\zola.exe"
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
.\.tools\zola\zola.exe check --skip-external-links
cargo test
```

## Dokumentasi
- Kebutuhan: [`PRD.md`](PRD.md)
- Status: [`STATUS.md`](STATUS.md)
- Riwayat rilis: [`CHANGELOG.md`](CHANGELOG.md)
- Keputusan: [`docs/adr/`](docs/adr/)
- Runbook: [`docs/runbooks/deploy.md`](docs/runbooks/deploy.md)

## Kontribusi
Lihat [`CONTRIBUTING.md`](CONTRIBUTING.md).
