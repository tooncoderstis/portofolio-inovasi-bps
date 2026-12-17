# PRD: Portofolio Inovasi BPS Bengkulu Tengah

**Status**: dikembangkan — rilis 0.1.0 sedang disusun.
**Versi dokumen**: 0.1
**Terkait**: `STATUS.md`, `CHANGELOG.md`, `docs/adr/`

> Dokumen ini menjawab **apa & kenapa**. Progres ada di `STATUS.md`, riwayat rilis di `CHANGELOG.md`, keputusan teknis di `docs/adr/`.

## 1. Ringkasan Produk

BPS Kabupaten Bengkulu Tengah memiliki tiga inovasi digital yang mendukung pembinaan statistik sektoral: **Simdasi KCDA** (portal data Kecamatan Dalam Angka), **DatVisualizer** (tool dashboard dari Google Spreadsheet), dan **PSS Bengkulu Tengah** (platform e-learning & monitoring pembinaan statistik sektoral). Saat ini ketiganya tersebar sebagai aplikasi terpisah tanpa satu etalase yang menceritakan nilai, fitur, dan dampaknya.

Portofolio Inovasi BPS adalah **situs web statis** berbahasa Indonesia yang menampilkan ketiga inovasi tersebut: satu halaman beranda, satu halaman ringkasan tiga inovasi yang ringkas dan menarik, serta satu halaman detail untuk tiap inovasi (narasi, fitur unggulan, alur kerja, dan galeri screenshot). Setiap halaman detail menautkan langsung ke aplikasi live-nya.

Untuk siapa: pimpinan dan pegawai BPS, OPD Kabupaten Bengkulu Tengah, publik, serta calon mitra/kolaborator yang ingin memahami inovasi secara cepat.

## 2. Prinsip Desain Utama

- **Ringkas dulu, mendalam kemudian**: `/inovasi/` memberi gambaran utuh dalam sekali pandang; detail tersedia satu klik.
- **Jalur navigasi selalu jelas**: navbar sticky di semua halaman, breadcrumb di halaman detail, tombol kembali ke beranda, dan navigasi antar-inovasi (sebelumnya/berikutnya).
- **Konten adalah data**: seluruh isi tiap inovasi tersimpan sebagai front matter terstruktur; beranda dan halaman ringkasan membaca sumber yang sama.
- **Statis, cepat, aman**: HTML/CSS/JS statis, tanpa pelacak pihak ketiga, tanpa data pribadi.
- **Identitas tetap terjaga**: warna aksen tiap inovasi mengikuti aplikasi aslinya (gold untuk Simdasi KCDA, oranye untuk DatVisualizer, teal untuk PSS Bengkulu Tengah).

## 3. Peran Pengguna (Roles)

| Role | Deskripsi | Akses |
|---|---|---|
| Pengunjung publik | Pimpinan/pegawai BPS, OPD, masyarakat, mitra | Membaca semua halaman, membuka aplikasi live, mengunduh tidak diperlukan |
| Pengelola konten (Aasa) | Memperbarui narasi/screenshot melalui repo | Edit `content/` & `static/`, buka PR |

## 4. Fase / Modul Pengembangan

```
FASE 1 -> Fondasi & scaffold (dokumen, agen, repo, CI)
FASE 1 -> Server Rust Axum + pipeline build Zola
FASE 1 -> Desain: beranda, halaman ringkasan 3 inovasi, 3 halaman detail
FASE 1 -> Deploy (GHCR + EasyPanel via MCP) & hub portofolio
BACKLOG -> Dwibahasa (ID/EN), halaman tentang/kontak terpisah, pencarian, analitik privasi
```

### 4.1 Beranda (`/`)
- Hero dengan judul, ringkasan nilai, dan CTA "Jelajahi inovasi" ke `/inovasi/`.
- Tiga kartu inovasi (dapat diklik ke detail) dengan screenshot utama, tagline, dan 3 sorotan.
- Bagian "Benang merah" yang menghubungkan ketiga inovasi.
- **Acceptance criteria**: tautan ke `/inovasi/` dan ketiga halaman detail ada; tampil baik pada 375 px, 768 px, 1440 px.

### 4.2 Halaman ringkasan inovasi (`/inovasi/`)
- Menampilkan tepat tiga kartu banner besar, sangat ringkas namun menarik (nomor, nama, satu kalimat nilai, sorotan, cuplikan screenshot, warna aksen).
- Seluruh kartu dapat diklik menuju halaman detail masing-masing; tersedia pula tautan "Kembali ke beranda".
- **Acceptance criteria**: tepat 3 kartu, masing-masing `<a>`/berisi tautan ke detail; urutan 01–03 konsisten.

### 4.3 Halaman detail inovasi (`/inovasi/<slug>/`)
- Hero (nama, tagline, ringkasan, tombol "Buka Aplikasi" ke URL EasyPanel), breadcrumb, metadata ringkas.
- Sekilas: Masalah → Solusi → Manfaat; fitur unggulan; alur kerja; galeri screenshot ber-caption & alt (lightbox); narasi lengkap per bagian.
- Navigasi bawah: prev/next inovasi, "Semua Inovasi", dan "Kembali ke beranda".
- **Acceptance criteria**: URL aplikasi benar untuk tiap inovasi; jumlah screenshot 2 (Simdasi), 4 (DatVisualizer), 4 (PSS); semua gambar memiliki alt & caption; tidak ada link internal rusak.

### 4.4 Server & deployment
- Binary Rust (Axum) menyajikan hasil build Zola (`STATIC_DIR`), `/healthz`, header keamanan, kompresi gzip, halaman 404 kustom.
- Image dibangun **di PC lokal** lalu di-push ke `ghcr.io/tooncoderstis/portofolio-inovasi-bps`; EasyPanel hanya pull image (tanpa build di server).
- **Acceptance criteria**: `https://m-inovasi-bps.hgteop.easypanel.host/healthz` → 200; beranda & semua halaman → 200.

## 5. Model Data

Tidak ada basis data. Data inovasi = front matter TOML pada `content/inovasi/<slug>/index.md`:

| Field | Tipe | Keterangan |
|---|---|---|
| `title`, `tagline`, `summary` | string | Identitas & ringkasan |
| `weight`, `number` | int/string | Urutan 01–03 |
| `app_url` | URL | Tautan aplikasi live |
| `accent` | `amber \| orange \| teal` | Tema warna |
| `problem`, `solution`, `benefit` | string | Kartu sekilas |
| `highlights[]` | string[] | Poin ringkas untuk kartu |
| `features[]` | `{title, description}` | Fitur unggulan |
| `workflow[]` | `{title, description}` | Alur kerja (opsional) |
| `screenshots[]` | `{src, alt, caption}` | Galeri (file di `static/screenshoot/`) |
| `sections[]` | `{heading, paragraphs[], bullets[]}` | Narasi lengkap |

Relasi: section `inovasi/_index.md` memiliki 3 halaman; beranda & halaman ringkasan me-loop `section.pages` terurut `weight`.

## 6. Non-Functional Requirements

- **Performa**: halaman statis, gambar `loading="lazy"` kecuali hero; gzip aktif; tanpa framework JS.
- **Aksesibilitas**: kontras teks WCAG AA, skip link, navigasi keyboard, `alt` deskriptif, fokus terlihat, `prefers-reduced-motion`.
- **SEO**: title & meta description per halaman, Open Graph dasar, `sitemap.xml` dari Zola.
- **Keamanan**: CSP ketat tanpa inline script/style, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`; tidak ada form/input pengguna; container non-root.
- **Aksesibilitas bahasa**: seluruh konten dalam Bahasa Indonesia.

## 7. KPI & Metrik Keberhasilan

| Area | Metrik | Target |
|---|---|---|
| Kelengkapan | Halaman yang terbit | 5 (beranda, ringkasan, 3 detail) |
| Kualitas | Link internal rusak | 0 |
| Kualitas | Test otomatis (`cargo test`) | Semua lolos |
| Akses | Waktu muat beranda (lokal) | < 1 dtk tanpa cache |
| Ketersediaan | `/healthz` produksi | 200 |

## 8. Kepatuhan & Keamanan

- Tidak memproses data pribadi; tidak ada cookie/analitik/pelacak.
- Screenshot berasal dari aplikasi milik BPS; tidak memuat data pribadi (data agregat statistik).
- Rahasia (API key EasyPanel, `HUB_INGEST_SECRET`, token registry) tidak pernah masuk repo; `.env` di-ignore.
- Checklist: secret scan sebelum push, paket GHCR public hanya berisi aset situs, dependency di-audit via `cargo audit` (backlog CI).

## 9. Risiko & Mitigasi

| # | Risiko | Dampak | Mitigasi |
|---|---|---|---|
| 1 | Aplikasi inovasi berpindah URL | Tautan mati | `app_url` terpusat di front matter; perbarui 1 file |
| 2 | Screenshot basi | Informasi menyesatkan | Caption menyebut konteks; mudah diganti di `static/screenshoot/` |
| 3 | Paket GHCR privat → EasyPanel gagal pull | Deploy gagal | Set visibilitas paket public / sediakan kredensial registry |
| 4 | Perubahan desain merusak navigasi | Pengalaman pengguna turun | Test situs memverifikasi tautan & struktur tiap build |

## 10. Out of Scope

- CMS/admin panel, formulir kontak, login, basis data.
- Dwibahasa, blog, analitik.
- Build image di server EasyPanel.

## 11. Ringkasan Keputusan

| # | Pertanyaan | Keputusan |
|---|---|---|
| 1 | Stack | Zola (SSG Rust) + server Rust Axum, tanpa nginx — ADR-0001, ADR-0002 |
| 2 | Jumlah halaman | 5: beranda, ringkasan (`/inovasi/`), 3 detail |
| 3 | Target deploy | EasyPanel project `m-inovasi-bps`, domain `m-inovasi-bps.hgteop.easypanel.host`, image GHCR |
| 4 | Bahasa | Indonesia |
| 5 | Build image | Lokal (PC), bukan di server |
| 6 | Pelaporan progres | Hub portofolio via `npm run hub:report` |
