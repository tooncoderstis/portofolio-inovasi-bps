# Changelog

Semua perubahan penting didokumentasikan di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com) dan proyek ini menganut [Semantic Versioning](https://semver.org).

Status terkini: [`STATUS.md`](STATUS.md).

## [Unreleased]
### Added
- Scaffold dokumentasi proyek (PRD, STATUS, ADR, runbook), agen, dan health files.
- Situs statis Zola: beranda, halaman ringkasan `/inovasi/`, dan 3 halaman detail inovasi (Simdasi KCDA, DatVisualizer, PSS Bengkulu Tengah) dengan galeri screenshot & lightbox.
- Server Rust Axum (`/healthz`, header keamanan, gzip, 404 kustom) + Dockerfile multi-stage.
- CI GitHub Actions (fmt, clippy, `zola check`, `cargo test`).

## [0.1.0] - 2026-12-18
### Added
- Rilis awal portofolio inovasi BPS Bengkulu Tengah.
