# MADA TREATMENT

> Pemesanan tidak memakai peta atau GPS. Pelanggan menulis alamat lengkap, lalu admin mengisi ongkir di dashboard. Bagian di bawah tentang Google Maps tidak lagi diperlukan.

Website pemesanan layanan kecantikan dan homecare **MADA TREATMENT** (*Your Beauty, Our Care*) dengan katalog layanan, promo, kalkulator jarak homecare, pelacakan kode referral, dan dashboard admin.

## File HTML Tunggal (`mada-treatment.html`)

Seluruh tampilan, kode JavaScript, CSS, serta 10 gambar (6 foto editorial + 4 poster asli) sudah digabung ke dalam **1 file HTML mandiri**: `mada-treatment.html`. File ini bisa langsung dibuka di browser (`file://`), dibagikan, atau diunggah ke hosting statis tanpa perlu folder tambahan.

Untuk membangun ulang file tunggal setelah ada perubahan kode:

```bash
npm run build:single
```

> File `mada-treatment.html` sengaja tidak menyertakan API key rahasia, sehingga kalkulator jarak berjalan otomatis dalam mode **Simulasi DEMO**, dan semua data booking/referral/admin tersimpan di browser (`localStorage`).

## Cara Menjalankan di GitHub Pages

Repository ini sebelumnya menampilkan layar putih di GitHub Pages karena belum memiliki proses build otomatis (GitHub Pages membaca file mentah `index.html` yang mengarah ke `/src/main.tsx`), menggunakan path aset absolut, dan membutuhkan server backend Express.

Sekarang sudah diperbaiki agar berjalan lancar baik di **GitHub Pages (mode statis)** maupun di **server Node.js / Express (mode full-stack)**:

1. Push / sinkronkan perubahan terbaru ke branch `main` atau `master` di GitHub.
2. Buka repository GitHub Anda → **Settings** → **Pages**.
3. Pada bagian **Build and deployment → Source**, pilih **GitHub Actions**.
4. Tunggu workflow `Deploy MADA TREATMENT to GitHub Pages` selesai di tab **Actions**. Setelah selesai, website akan tampil di URL GitHub Pages Anda.

> **Catatan mode statis (GitHub Pages):** Karena GitHub Pages tidak menjalankan server Node.js, data booking, referral, dan pengaturan admin otomatis disimpan di browser (`localStorage`) lengkap dengan kode awal `ILZAM` dan `NGILMA`.
>
> **Opsional Google Maps:** Jika ingin peta live Google Maps aktif di GitHub Pages, tambahkan secret bernama `VITE_GOOGLE_MAPS_API_KEY` di **Settings → Secrets and variables → Actions**. Tanpa secret tersebut, kalkulator jarak tetap berfungsi menggunakan mode **Simulasi DEMO**.

## Cara Menjalankan untuk Usaha Sungguhan (Full-Stack)

Hanya mode ini yang menyimpan pesanan secara terpusat. Butuh hosting Node.js 22.18+ dengan disk permanen.

```bash
npm install
npm run build
ADMIN_PASSWORD="ganti-dengan-password-kuat" DATA_DIR=/lokasi/disk/permanen npm start
```

Untuk pengembangan lokal: `npm run dev`

Environment variables (lihat `.env.example`):

- `ADMIN_PASSWORD`: wajib di produksi.
- `DATA_DIR`: folder database. Cadangkan secara berkala.
- `GOOGLE_MAPS_API_KEY`: key khusus server (Routes API + Geocoding) untuk memverifikasi jarak.
- `VITE_GOOGLE_MAPS_API_KEY`: key browser untuk peta, batasi dengan HTTP referrer. Isi sebelum `npm run build`.

Tanpa key Google Maps, jarak dari GPS hanya perkiraan dan ditandai "belum dikonfirmasi" di admin.

## Keterbatasan Mode Statis (GitHub Pages / file HTML)

Pesanan, referral, dan perubahan admin hanya tersimpan di browser masing-masing orang. Pesanan baru sampai ke Anda jika pelanggan menekan tombol WhatsApp. Gunakan hanya untuk contoh tampilan.
