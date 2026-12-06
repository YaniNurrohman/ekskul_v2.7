# Appweb Ekskul — Paket Siap Deploy (GitHub + Vercel + Google Apps Script)

## Struktur Folder
- `index.html` : Aplikasi web utama (Frontend)
- `js/config.js` : Konfigurasi URL Google Apps Script (`/exec`)
- `vercel.json` : Konfigurasi routing & header keamanan Vercel
- `backend-gas/Kode.gs` : Kode backend Google Apps Script terhubung Google Sheets

## Langkah Deploy Cepat
1. Buat Google Spreadsheet baru -> **Ekstensi > Apps Script** -> tempel `backend-gas/Kode.gs` -> jalankan `setupAppEnvironment()` -> Deploy Web App (`/exec`).
2. Masukkan URL `/exec` ke `js/config.js`.
3. Upload ke GitHub & Deploy ke Vercel.
4. Login awal Koordinator: username `koordinator`, password `123456`.
