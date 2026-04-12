# vsp-website

## Overview
vsp-website adalah portal pribadi milik Virgiawan Sagarmata Patabuga yang menyatukan profil, kerangka riset, dan paparan karya terbaru tanpa mengekspos informasi operasional sensitif. Repositori ini hanya menyimpan "data plane" (kode Astro + aset statis) sementara dokumentasi arsitektur, keputusan desain, dan SOP pengelolaan ditempatkan secara terpusat di [vsp-docs](https://github.com/vspatabuga/vsp-docs).

## Architecture
* Frontend: Astro 3.x dengan pengaturan zero-JS default dan bundling `npm`.
* Deployment: Build artefak statis dihasilkan oleh `npm run build` lalu di-deploy ke hosting yang mendukung edge/SSR minimal.
* Assets: Tidak ada backend node/DB; koneksi ke layanan eksternal hanya lewat API read-only.

## Tech Stack
| Layer | Komponen |
| --- | --- |
| **Framework** | Astro 3.x (TypeScript/MDX optional). |
| **Bundler** | Vite + Rollup (terkonfigurasi dalam `astro.config.mjs`). |
| **Styling** | CSS modular dan image optimization bawaan Astro. |
| **Security** | Custom proprietary license (All Rights Reserved) + Dependabot/npm audit. |

## Getting Started
1. Clone dan instal dependencies:
   ```bash
   git clone git@github.com:vspatabuga/vsp-website.git
   cd vsp-website
   npm install
   ```
2. Jalankan perintah lokal:
   ```bash
   npm run dev
   ```
3. Ketika siap deploy, bangun artefak:
   ```bash
   npm run build
   ```

## Deployment
* Artefak dist dihasilkan di `dist/` dan diunggah ke CDN statis.
* Sesuaikan environment (mis. `PUBLIC_PROFILE_TITLE`) di secret hosting (tidak disimpan di repo).
* Lakukan `npm run preview` untuk memverifikasi build sebelum deploy final.

## Security & Maintenance
* Repositori ini **tidak menyimpan** kredensial/artifak sensitif. Jangan commit file `.env`, `.log`, atau `node_modules/`.
* Dependabot alerts dan security updates aktif melalui `.github/dependabot.yml`. Pantau tab Security untuk patch otomatis.
* Jika menemukan kerentanan, laporkan via GitHub Issue berlabel `security` atau email ke `security@vspatabuga.com`. Tanggung jawab tim akan merespons dalam 48 jam.

## License & Attribution
Copyright (c) 2026 Virgiawan Sagarmata Patabuga. All rights reserved.
*Proprietary and Confidential. Unauthorized copying or reuse is strictly prohibited.*

---
Silakan lihat [vsp-docs/projects/vsp-personal/vsp-website](https://github.com/vspatabuga/vsp-docs/tree/main/projects/vsp-personal/vsp-website) untuk detail arsitektur, desain keamanan, dan pipeline DevOps.
