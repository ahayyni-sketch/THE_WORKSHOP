# THE WORKSHOP – Sistem Inventaris

Aplikasi inventaris berbasis web (HTML + CSS + JavaScript murni) untuk demo tugas project.
Data disimpan di **localStorage** browser, jadi tidak membutuhkan database atau backend.

## Struktur
```
the-workshop-inventory/
├── public/
│   └── index.html     # seluruh aplikasi
├── vercel.json        # konfigurasi Vercel
├── package.json
├── .gitignore
└── README.md
```

## Jalankan lokal
```bash
npx serve public
```
atau cukup buka `public/index.html` di browser.

## Upload ke GitHub
```bash
git init
git add .
git commit -m "Initial commit: The Workshop Inventory"
git branch -M main
git remote add origin https://github.com/USERNAME/the-workshop-inventory.git
git push -u origin main
```

## Deploy ke Vercel
1. Buka https://vercel.com/new lalu login dengan GitHub.
2. Import repository `the-workshop-inventory`.
3. Pengaturan: **Framework Preset = Other**, Build Command dikosongkan, Output Directory = `public` (sudah diatur di `vercel.json`).
4. Klik **Deploy**.

## Catatan
- Data bersifat per-browser (localStorage). Membersihkan data browser akan mengembalikan ke data awal (seed).
- Untuk versi produksi, ganti penyimpanan dengan database (mis. Supabase / Vercel Postgres).
