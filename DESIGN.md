# Design System — Internet Rakyat Salatiga

## Visual World

**Papan Info Posko Salatiga** — papan informasi posko warga berbahasa sehari-hari yang terbaca tuntas dalam hitungan detik di layar HP maupun desktop, dengan pembagian garis tegas `2px` dan plakat tombol WhatsApp kontras tinggi.

## Palette & Tokens

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F7F6F4` | Latar papan putih gading hangat |
| `--surface` | `#FFFFFF` | Latar tabel rincian biaya, papan peta, dan FAQ |
| `--crimson` | `#C81837` | Pita header atas, badge kecepatan, topi peta, dan banner penutup |
| `--ink` | `#131317` | Teks utama dan garis batas tegas `2px` |
| `--ink-muted` | `#4A4A52` | Teks pendukung dan keterangan |
| `--emerald` | `#15803D` | Plakat tombol aksi utama WhatsApp |
| `--emerald-hover` | `#116631` | Status hover tombol WhatsApp |

## Typography

- **Display (`--font-display`):** `Rethink Sans`, fallback `Segoe UI`, `system-ui`, `sans-serif`.
- **Body (`--font-body`):** `Oxygen`, fallback `Segoe UI`, `system-ui`, `sans-serif`.
- Angka harga memakai `font-variant-numeric: tabular-nums`.

## Components & Assets

- **Header:** Pita merah `#C81837` berisi logo IRA putih (`assets/plates/ira-logo.png`), judul situs, tautan jangkar, dan tombol pil nomor WhatsApp.
- **Hero Dispatch Board:** Kolom kiri menampilkan harga `Rp100.000 / Bulan`, kecepatan `100 Mbps`, tabel rincian biaya `Rp0`, dan tombol WhatsApp pra-isi; kolom kanan menampilkan peta cakupan asli Salatiga (`assets/plates/salatiga-map.png`) beserta tag area yang langsung membuka WhatsApp.
- **Mobile Sticky Bar:** Tombol WhatsApp menempel di bagian bawah layar pada viewport `<= 720px`.

