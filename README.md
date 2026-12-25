# Linimasa PWA — Paket Siap Hosting

Folder ini berisi aplikasi web & PWA Android **Linimasa** yang siap langsung di-hosting (gratis maupun berbayar) tanpa proses build tambahan.

## Isi Paket
- `index.html` — Aplikasi utama (peta satelit interaktif, pilih tanggal, tambah/edit/hapus pin lokasi manual, tab Tanggal/Perjalanan/Insight/Tempat, tema otomatis mengikuti sistem).
- `manifest.json` — Konfigurasi instalasi aplikasi Android (PWA standalone).
- `sw.js` — Service worker untuk caching cepat & shell offline.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi Android / layar utama.

## Cara Hosting Cepat (Wajib HTTPS agar bisa diinstal sebagai PWA)
1. **Netlify Drop**: Buka https://app.netlify.com/drop lalu drag & drop seluruh folder ini.
2. **Vercel / GitHub Pages**: Upload seluruh isi folder ini ke repositori GitHub dan aktifkan GitHub Pages (branch `main`, root `/`).
3. **cPanel / Shared Hosting**: Upload semua file di dalam folder ini ke `public_html/` (pastikan SSL/HTTPS aktif).

## Cara Instal di Android
1. Buka URL HTTPS website Anda di Google Chrome Android.
2. Ketuk menu titik tiga (`⋮`) di kanan atas.
3. Pilih **Instal aplikasi** / **Tambahkan ke layar utama**.
4. Ikon **Linimasa** akan muncul seperti aplikasi Android asli (layar penuh tanpa address bar browser).
