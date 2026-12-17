# Kebijakan Keamanan

## Melaporkan kerentanan
Jangan buka issue publik untuk kerentanan yang belum diperbaiki. Hubungi pengelola repo melalui GitHub Security Advisory (tab **Security** → **Report a vulnerability**) atau email pemilik repo (`tooncoderstis`). Kami akan menindaklanjuti dalam 7 hari kerja.

## Praktik
- Jangan commit rahasia (`.env` di-ignore).
- Rotasi kredensial yang pernah terekspos.
- Secret scan sebelum push; dependency audit (`cargo audit`) di backlog CI.
- Server menerapkan CSP ketat, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`; container berjalan sebagai user non-root.
- Ikuti OWASP ASVS untuk verifikasi keamanan.
