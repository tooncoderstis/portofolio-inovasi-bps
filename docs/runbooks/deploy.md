# Runbook Deploy — Portofolio Inovasi BPS

Prinsip: **build di PC lokal**, push image ke GHCR, EasyPanel hanya **pull** image. Provisioning lewat MCP EasyPanel (programatik, tanpa klik UI). Jangan pernah build di server.

- **Repo**: `tooncoderstis/portofolio-inovasi-bps` (public)
- **Image**: `ghcr.io/tooncoderstis/portofolio-inovasi-bps:<tag>` (paket public)
- **EasyPanel**: project `m-inovasi-bps`, service `web`, domain `https://m-inovasi-bps.hgteop.easypanel.host`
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
pwsh deploy/build-push.ps1 -Tag 0.1.0 -Push
```

Skrip membangun `ghcr.io/tooncoderstis/portofolio-inovasi-bps:0.1.0` dan `:latest` untuk `linux/amd64`, lalu push. Cek paket GHCR **public**:

```powershell
gh api -X PATCH /user/packages/container/portofolio-inovasi-bps/visibility -f visibility=public
```

## 4. Provisioning EasyPanel via MCP

Gunakan tool `easypanel` (`search_procedures` dulu untuk skema persis, lalu `execute_query` / `execute_mutation`).

1. `listProjectsAndServices` → pastikan project `m-inovasi-bps` belum/sudah ada.
2. Bila belum: `createProject { name: "m-inovasi-bps" }`.
3. `createAppService`:
   ```jsonc
   {
     "projectName": "m-inovasi-bps",
     "serviceName": "web",
     "source": { "type": "image", "image": "ghcr.io/tooncoderstis/portofolio-inovasi-bps:latest" },
     "env": "PORT=8080\nSTATIC_DIR=/app/static\nAPP_VERSION=0.1.0\nTZ=Asia/Jakarta",
     "resources": { "cpuLimit": 0, "cpuReservation": 0, "memoryLimit": 0, "memoryReservation": 0 }
   }
   ```
   (Bila service sudah ada, perbarui image dengan `updateAppSourceImage`.)
4. `createDomain`:
   ```jsonc
   {
     "certificateResolver": "", "host": "m-inovasi-bps.hgteop.easypanel.host",
     "https": true, "id": "", "middlewares": [], "path": "/", "wildcard": false,
     "destinationType": "service",
     "serviceDestination": { "path": "/", "port": 8080, "projectName": "m-inovasi-bps", "protocol": "http", "serviceName": "web" }
   }
   ```
5. `deployAppService { projectName: "m-inovasi-bps", serviceName: "web", forceRebuild: false }`.
6. Verifikasi: `GET https://m-inovasi-bps.hgteop.easypanel.host/healthz` = 200; `/`, `/inovasi/`, dan 3 halaman detail = 200.

## 5. Rollback

Ubah image ke tag sebelumnya (`ghcr.io/tooncoderstis/portofolio-inovasi-bps:<tag-lama>`) via `updateAppSourceImage`, lalu `deployAppService`.

## 6. Lapor progres ke hub

```powershell
npm run hub:report
```

Fase di `STATUS.md`: tandai 🔄 saat mulai, ✅ saat selesai, jalankan `npm run hub:report` tiap perubahan.
