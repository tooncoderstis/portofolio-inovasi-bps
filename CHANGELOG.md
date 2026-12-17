# Changelog

Semua perubahan penting didokumentasikan di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com) dan proyek ini menganut [Semantic Versioning](https://semver.org).

Status terkini: [`STATUS.md`](STATUS.md).

## [Unreleased]

## [0.1.0] - 2026-12-18
### Added
- Scaffold dokumentasi proyek (PRD, STATUS, ADR, runbook), agen, dan health files.
- Situs statis Zola: beranda, halaman ringkasan `/inovasi/`, dan 3 halaman detail inovasi (Simdasi KCDA, DatVisualizer, PSS Bengkulu Tengah) dengan galeri screenshot & lightbox.
- Server Rust Axum (`/healthz`, header keamanan, gzip, 404 kustom) + Dockerfile multi-stage.
- Test situs (`tests/site.rs`) dan test server (`tests/server.rs`), plus CI GitHub Actions (fmt, clippy, `zola check`, `cargo test`).
- Build & push image lokal `deploy/build-push.ps1` ke GHCR (`0.1.0`, `latest`).
- Deploy EasyPanel: project `m`, service `inovasi-bps`, domain `https://m-inovasi-bps.hgteop.easypanel.host` (ADR 0003).
- Pelaporan progres ke hub portofolio (`npm run hub:report`).
