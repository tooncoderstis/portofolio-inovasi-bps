# Runbook Deploy — Portofolio Inovasi BPS

Prinsip: **build di PC lokal**, push image ke GHCR, EasyPanel hanya **pull** image. Provisioning lewat MCP EasyPanel (programatik, tanpa klik UI). Jangan pernah build di server.

- **Repo**: `tooncoderstis/portofolio-inovasi-bps` (public)
- **Image**: `ghcr.io/tooncoderstis/portofolio-inovasi-bps:<tag>` (paket private; EasyPanel menariknya dengan kredensial registry yang tersimpan di service)
- **EasyPanel**: project `m`, service `inovasi-bps`, domain `https://m-inovasi-bps.hgteop.easypanel.host` (lihat ADR 0003)
- **Healthcheck**: `GET /healthz` → `200`

## 1. Prasyarat lokal (Windows)

- Rust (`~/.cargo/bin`), Docker Desktop (linux/amd64), `gh` login (`tooncoderstis`), `node` ≥ 20.
- Zola 0.23.6: `.tools/zola/zola.exe` (tidak di-commit; unduh dari rilis resmi `getzola/zola`).
- Login GHCR sekali: `gh auth token | docker login ghcr.io -u tooncoderstis --password-stdin`.
- MCP EasyPanel aktif di opencode (`EASYPANEL_API_KEY`).

## 2. Quality gate lokal

```powershell
$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"
$env:ZOLA_BIN = "$PWD\.tools\zola\zola.exe"     # opsional; test mencari path ini otomatis
.\.tools\zola\zola.exe check --skip-external-links
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## 3. Build & push image (lokal)

```powershell
.\deploy\build-push.ps1 -Tag 0.1.0 -Push -AlsoLatest
```

Skrip membangun `ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0` dan `:latest` untuk `linux/amd64`, lalu push. Pastikan Docker login GHCR memakai token yang valid:

```powershell
gh auth token | docker login ghcr.io -u tooncoderstis --password-stdin
```

Paket GHCR saat ini **private** (perubahan visibility lewat REST API hanya didukung classic PAT dengan scope `write:packages`/`delete:packages`; token OAuth `gh` mengembalikan 404). EasyPanel menarik image memakai kredensial registry yang tersimpan di service.

## 4. Provisioning EasyPanel via MCP

Gunakan tool `easypanel` (`search_procedures` dulu untuk skema persis, lalu `execute_query` / `execute_mutation` / `execute_destructive`; `updateAppSourceImage` dan `deployAppService` wajib lewat `execute_destructive`).

1. `listProjectsAndServices` → cek project/service yang ada. Akun EasyPanel sudah mencapai batas jumlah project, sehingga service ditempatkan di project `m` dengan nama `inovasi-bps` (ADR 0003), bukan project baru `m-inovasi-bps`.
2. `createAppService` (bila service belum ada):
   ```jsonc
   {
     "projectName": "m",
     "serviceName": "inovasi-bps",
     "source": { "type": "image", "image": "ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0" },
     "env": "PORT=8080\nSTATIC_DIR=/app/static\nAPP_VERSION=0.1.0\nTZ=Asia/Jakarta",
     "resources": { "cpuLimit": 0, "cpuReservation": 0, "memoryLimit": 0, "memoryReservation": 0 }
   }
   ```
3. `updateAppSourceImage` untuk memastikan tag image dan kredensial registry (`username`, `password`) terpasang:
   ```jsonc
   {
     "projectName": "m", "serviceName": "inovasi-bps",
     "image": "ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0",
     "username": "<user GHCR>", "password": "<token read:packages>"
   }
   ```
   Jangan pernah menuliskan nilai kredensial ke file/dokumen; ambil dari service lain yang sudah memakai GHCR atau dari secret manager.
4. `createDomain` (bila domain belum ada):
   ```jsonc
   {
     "certificateResolver": "", "host": "m-inovasi-bps.hgteop.easypanel.host",
     "https": true, "id": "", "middlewares": [], "path": "/", "wildcard": false,
     "destinationType": "service",
     "serviceDestination": { "path": "/", "port": 8080, "projectName": "m", "protocol": "http", "serviceName": "inovasi-bps" }
   }
   ```
5. `deployAppService { projectName: "m", serviceName: "inovasi-bps", forceRebuild: false }`.
6. Verifikasi: `GET https://m-inovasi-bps.hgteop.easypanel.host/healthz` = 200; `/`, `/inovasi/`, dan 3 halaman detail = 200; rute tak dikenal = 404.

## 5. Rollback

Ubah image ke tag sebelumnya (`ghcr.io/tooncoderstis/portofolio-inovasi-bps:<tag-lama>`) via `updateAppSourceImage`, lalu `deployAppService`.

## 6. Lapor progres ke hub

```powershell
npm run hub:report
```

Fase di `STATUS.md`: tandai 🔄 saat mulai, ✅ saat selesai, jalankan `npm run hub:report` tiap perubahan.
