# AGENTS.md — Portofolio Inovasi BPS Bengkulu Tengah

## Project Bootstrap (WAJIB DIBACA DULU)

> Hemat token & jaga konteks antar sesi. Urutan baca:
> 1. `STATUS.md` — kondisi & pekerjaan terkini (satu-satunya sumber kebenaran progres).
> 2. `PRD.md` — **jangan baca penuh**; hanya buka section yang relevan dengan tugas.
> 3. `docs/adr/` — 1–2 ADR yang terkait perubahan.
> 4. Ekor `CHANGELOG.md` bila perlu konteks rilis.

Aturan kerja:
- Ikuti DoD: `kode → test → formatter → entri CHANGELOG → update STATUS → ADR bila keputusan → npm run hub:report`.
- **Mulai fase**: tandai baris fase di `STATUS.md` menjadi 🔄, lalu jalankan `npm run hub:report` (status hub jadi *dikerjakan*). **Fase selesai**: tandai ✅ lalu `npm run hub:report` lagi (status hub jadi *selesai*). Tiap perubahan status memicu notifikasi (inbox + Web Push) di aplikasi portofolio.
- Conventional Commits; jangan commit rahasia (`.env` di-ignore).
- Setiap route/endpoint ber-mutasi harus punya test; untuk situs statis, setiap halaman diverifikasi oleh `tests/site.rs`.
- Deploy ke EasyPanel dilakukan **programatik** (MCP/CLI), bukan klik UI manual — lihat `docs/runbooks/deploy.md`.
- **Build image hanya di PC lokal** (`deploy/build-push.ps1`); EasyPanel hanya pull image. Jangan build di server.
- Proyek ini **melapor ke hub portofolio** (lihat `docs/hub/project-convention.md` di repo portofolio).
- Untuk proyek baru/scaffold, gunakan skill `aasaprojectkit`.

## Peta cepat repo
- `content/` → konten Zola; data inovasi di front matter `content/inovasi/<slug>/index.md` (di dalam tabel `[extra]`).
- `templates/` → Tera (`base.html`, `index.html`, `inovasi-list.html`, `inovasi-page.html`, `404.html`).
- `static/` → `css/style.css`, `js/main.js`, `screenshoot/*.png`, `favicon.svg`, `robots.txt`.
- `src/lib.rs` → router Axum & handler statis; `src/main.rs` → entrypoint + `--healthcheck`.
- `tests/site.rs` → verifikasi HTML hasil `zola build`; `tests/server.rs` → test router.
- `deploy/build-push.ps1` → build image linux/amd64 + push GHCR (hanya di PC lokal).

## Perintah penting
```powershell
$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"
.\.tools\zola\zola.exe build
.\.tools\zola\zola.exe check --skip-external-links
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo run
```
