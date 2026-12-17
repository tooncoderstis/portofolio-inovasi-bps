# ADR-0003: Paket GHCR privat & service EasyPanel di project `m`

- **Status**: Diterima
- **Tanggal**: 2026-12-18

## Konteks
ADR-0002 menargetkan project EasyPanel baru `m-inovasi-bps` dengan service `web` dan paket GHCR yang public. Saat provisioning via MCP:
- Akun EasyPanel menolak pembuatan project baru: `You are not allowed to create more projects (BAD_REQUEST)` — kuota project sudah penuh.
- `PATCH /user/packages/container/portofolio-inovasi-bps/visibility` dengan token OAuth `gh` mengembalikan `404`, karena endpoint visibility GitHub hanya mendukung personal access token (classic) dengan scope `write:packages`/`delete:packages`.
- Akibatnya EasyPanel gagal pull (`error from registry: denied`/`unauthorized`) saat image masih privat tanpa kredensial.

## Keputusan
- Service ditempatkan di project EasyPanel `m` yang sudah ada, dengan nama `inovasi-bps`; domain tetap `https://m-inovasi-bps.hgteop.easypanel.host` (HTTPS → `http://` port `8080`).
- Paket GHCR `ghcr.io/tooncoderstis/portofolio-inovasi-bps` dibiarkan **private**. EasyPanel menarik image memakai `username`/`password` registry yang disimpan di source service (kredensial read:packages yang sama dengan service GHCR privat lain di project `m`), diisi lewat `updateAppSourceImage`.
- Image yang dideploy adalah tag immutable `0.1.0` (bukan `latest`); `latest` tetap di-push untuk kenyamanan.

## Alasan
- Kuota project EasyPanel tidak bisa ditambah tanpa menghapus project lain, dan menghapus project berisiko mengganggu layanan yang berjalan.
- Tidak tersedia classic PAT di lingkungan saat ini; membagikan kredensial registry yang sudah ada di EasyPanel menghindari pembuatan token baru dan tetap menjaga paket tetap privat.
- Tag SemVer memudahkan rollback tanpa bergantung pada `latest`.

## Konsekuensi
- **Positif**: deploy selesai tanpa menghapus project lain; image tetap privat; rollback cukup ganti tag.
- **Negatif**: service tidak berada di project terpisah sesuai target awal; kredensial registry tersimpan di EasyPanel dan perlu dirotasi bila dicabut.
- **Lain-lain**: dokumentasi (`STATUS.md`, runbook deploy) dan `deploy/build-push.ps1` diperbarui mengikuti kondisi aktual. Paket bisa dijadikan public nanti dengan classic PAT bila diinginkan.
