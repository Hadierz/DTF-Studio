# R•CODE DTF STUDIO (PWA Ready)

Studio Sablon DTF Profesional oleh **R•CODE — IMAGINATION —** yang berjalan 100% di browser (*client-side*).

## Struktur File
- `index.html` — Aplikasi utama R•CODE DTF STUDIO
- `manifest.json` — Konfigurasi PWA untuk Android / iOS / Desktop
- `sw.js` — Service Worker untuk dukungan offline & instalasi PWA
- `icon-192.png` — Ikon aplikasi 192×192 px
- `icon-512.png` — Ikon aplikasi 512×512 px
- `icon-maskable-512.png` — Ikon adaptif (maskable) 512×512 px untuk launcher Android

## Cara Upload ke GitHub & Deploy di Vercel
1. Buat repositori baru di GitHub (misal: `rcode-dtf-studio`).
2. Unggah **semua file** di dalam folder ini (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`) ke folder utama (*root*) repositori tersebut.
3. Buka [Vercel](https://vercel.com), pilih **Add New Project**, impor repositori GitHub Anda, lalu klik **Deploy** (tanpa perlu pengaturan build apa pun).
4. Buka URL Vercel Anda melalui **Google Chrome di HP**, ketuk menu **⋮** di sudut kanan atas → pilih **Instal aplikasi** (*Install app*). Ikon lingkaran **R•CODE** akan langsung muncul di layar utama HP Anda.
