# MADA TREATMENT — Luxury Beauty & Homecare Booking Platform

MADA TREATMENT membutuhkan website sampel berstandar brand kecantikan premium untuk dipresentasikan kepada pemilik usaha: memadukan editorial visual yang hangat dan elegan dengan sistem booking homecare bertahap, kalkulator ongkir berbasis rute kendaraan Google Maps, pelacakan referral yang akurat, serta Admin Dashboard yang aman.

---

## User Review & Critical Decisions

> [!IMPORTANT]
> Keputusan utama berikut telah dikonfirmasi melalui sesi klarifikasi sebelumnya dan menjadi acuan utama pembangunan:

- **Bahasa Antarmuka (Confirmed)**: Bahasa Indonesia sebagai bahasa utama dengan aksen editorial berbahasa Inggris (mis. *"Your Beauty, Our Care"*, *"Have a Referral Code?"*, *"Book Homecare"*).
- **Database & Autentikasi (Confirmed)**: Cloud Firestore untuk penyimpanan permanen dan **Google Login** untuk autentikasi Admin (tanpa password yang tertanam di frontend).
- **Kalkulator Jarak & Area (Confirmed)**: Integrasi langsung Google Maps Platform (JavaScript API, Routes API, Places Autocomplete) dengan konfigurasi area layanan **Nglegok & Talun** (merujuk kontak pada poster *Soft Opening* yang diunggah), serta mode **DEMO fallback** yang diberi label jelas bila API key atau GPS tidak aktif.
- **Fotografi Editorial (Confirmed)**: Pembuatan 6 foto editorial mewah kustom (hero & perawatan inti) yang menyatu dengan palet brand, dipadukan secara terkurasi dengan identitas dan referensi poster asli.
- **Klaim Kesehatan & Konten DEMO (Safeguard)**: Seluruh deskripsi layanan (*V Shape*, *Anti Aging*, *Massage Kepala MHCA*) diformulasikan dengan bahasa perawatan kecantikan dan relaksasi yang aman—tanpa klaim medis atau janji hasil permanen. Harga, testimoni, koordinat pusat, dan tarif ongkir yang belum final akan diberi label **DEMO**.
- **Provisioning Saat Eksekusi**: Saat rencana ini disetujui, sistem akan memunculkan dialog persetujuan resmi AI Studio untuk mengaktifkan **Firebase (Firestore & Auth)** serta **Google Maps Platform API Key** sebelum kode integrasi dijalankan.

---

## 1. Overview & Core Concept

- **What It Does**: Platform digital lengkap untuk MADA TREATMENT yang terdiri dari dua dunia yang terpadu rapi:
  1. **Customer Editorial Storefront**: Halaman *Home/Beranda*, *About/Tentang Kami*, *Treatment Catalog*, *Promo* (*Soft Opening* 50K & *Low Budget* 100K), *Homecare*, dan *7-Step Booking System* dengan kalkulator rute serta kode referral otomatis/manual.
  2. **Protected Admin Dashboard**: Konsol operasional berbasis Google Login untuk mengelola pesanan, status booking, katalog layanan & promo, promotor & statistik referral (kunjungan vs penggunaan kode vs booking selesai), konfigurasi titik pusat serta tarif ongkir, dan profil kontak usaha.
- **Target Audience / Persona**:
  - *Pemilik Usaha & Stakeholder*: Mengevaluasi kualitas visual brand dan menguji langsung alur booking end-to-end hingga masuk ke dashboard.
  - *Pelanggan Homecare (area Nglegok, Talun, dan sekitarnya)*: Melihat katalog layanan, mengecek ongkir jarak tempuh ke rumah, memakai kode referral teman, lalu memesan jadwal dengan nyaman lewat HP.
  - *Admin / Promotor*: Admin mengatur pesanan & promo; promotor (seperti contoh *Ilzam* `ILZAM` dan *Ngilma* `NGILMA`) membagikan tautan `?ref=KODE` untuk melacak konversi.
- **Key Value**: Mengubah alur pemesanan manual yang semula hanya melalui chat WhatsApp menjadi pengalaman brand mewah yang transparan—harga jelas, jarak rute kendaraan terhitung akurat, diskon referral tervalidasi otomatis, dan seluruh pesanan tercatat rapi dalam satu database.

---

## 2. User Experience & Visual Design

### Key User Flows

1. **Discovery & Editorial Browsing**:
   - Pengunjung mendarat pada hero editorial *"Your Beauty, Our Care"*, langsung memahami layanan unggulan (*Low Budget 100K*, *Soft Opening 50K*, dan 7 layanan satuan), alasan memilih MADA TREATMENT, galeri visual, serta testimoni berlabel *DEMO*.
   - Navigasi satu baris yang rapi (*Beranda*, *Tentang*, *Layanan*, *Promo*, *Homecare*) dengan satu tombol aksi utama (*Book Homecare*), plus menu mobile ramah sentuh dan tautan tenang menuju *Admin Portal* di footer.
2. **Referral Arrival (`?ref=ILZAM`)**:
   - Saat pengunjung membuka tautan dengan parameter `?ref=ILZAM`, aplikasi segera memvalidasi kode ke server/database (tanpa membocorkan nomor WA promotor), mencatat peristiwa **kunjungan referral**, menyimpan atribusi di sesi browser, lalu menampilkan banner tipis pemberitahuan promotor aktif yang otomatis terbawa ke langkah booking.
3. **7-Step Homecare Booking Journey**:
   - **Step 1 — Pilih Treatment**: Pilih satu atau beberapa layanan maupun paket (*Soft Opening* / *Low Budget*) dengan ringkasan durasi & harga langsung.
   - **Step 2 — Pilih Jadwal**: Pilih tanggal & slot jam tersedia dengan validasi agar slot yang sudah terisi tidak bentrok.
   - **Step 3 — Data Pelanggan**: Nama lengkap, nomor WhatsApp, alamat singkat, dan catatan tambahan.
   - **Step 4 — Lokasi & Jarak**: Tombol *"Gunakan Lokasi Saya"* (GPS browser) atau pencarian alamat manual menggunakan *Places Autocomplete*, menampilkan peta interaktif, marker titik pusat & pelanggan, garis rute kendaraan, jarak tempuh (km), estimasi waktu, dan status jangkauan (0–3 km Gratis, >3–5 km Rp5.000, >5–10 km Rp10.000, >10 km Di luar jangkauan dengan tombol konfirmasi dinonaktifkan/arahan konsultasi WA).
   - **Step 5 — Referral**: Bagian *"Have a Referral Code?"* dengan kode terisi otomatis dari URL atau input manual, tombol *Apply Code* dan *Remove Code*, serta umpan balik valid/nonaktif/tidak ditemukan.
   - **Step 6 — Rincian Biaya**: Tampilan tabular rapi memisahkan Subtotal Treatment, Diskon Referral (berlaku pada harga treatment, bukan ongkir, sesuai konfigurasi admin), Jarak Perjalanan, Ongkir, dan Total Pembayaran.
   - **Step 7 — Konfirmasi & Struk**: Pemeriksaan akhir, penyimpanan booking dengan ID unik (mis. `MDT-2026-XXXX`), pencatatan konversi referral, layar sukses elegan lengkap dengan tombol *Kirim Ringkasan ke WhatsApp* (mengarah ke kontak Nglegok `085649779534` atau Talun `085645522317` sesuai konfigurasi).
4. **Admin Management Flow**:
   - Login menggunakan *Sign in with Google*, verifikasi hak akses admin terverifikasi, lalu masuk ke dashboard sidebar 6 menu: *Overview*, *Bookings*, *Treatments & Promo*, *Referrals & Funnel*, *Delivery Settings*, dan *Business Settings*.

### Visual Identity & Theme

- **Aesthetic Direction**: *Luxury Natural Beauty Editorial* — nuansa majalah kecantikan boutique yang hangat, tenang, feminin, dan lega dengan ornamen sangat minimalis.
- **Color Palette (Sesuai Poster Asli)**:
  - Dominant Canvas (`60%`): Warm Cream (`#FFF0E3`) dan Crisp White (`#FFFFFF`) sebagai ruang bernapas editorial.
  - Structural Surfaces & Ink (`30%`): Dark Brown (`#4B2B1E`) untuk teks utama dan kontras tinggi ($\ge 4.5:1$), hairline dividers gold tipis (`#D8B84E` pada opasitas halus), dan surface tint lembut.
  - Focused Accent Budget (`10%`): Peach Gold (`#DDA878`) untuk penekanan lembut & aksen sekunder; Terracotta (`#B6382B`) khusus untuk elemen promo terpilih dan aksi prioritas agar tetap elegan dan tidak ramai.
- **Typography & Hierarchy**:
  - *Display / Heading*: **Cormorant Garamond** (serif editorial berkarakter tinggi dengan `text-wrap: balance` agar tidak ada kata yatim).
  - *Body & Controls*: **Plus Jakarta Sans** (modern, hangat, mudah dibaca pada ukuran 15–16px).
  - *Metrics / Price / Booking ID*: **JetBrains Mono** atau `tabular-nums` agar nominal Rupiah, jarak km, dan angka dashboard sejajar presisi.
- **Component Styling & Restraint**:
  - Sudut membulat halus (*single-elevation depth*, bayangan atau hairline border saja — tanpa *cards within cards* dan tanpa garis aksen kiri tebal).
  - Metadata ditampilkan sebagai teks bersih tanpa *pill badge* berlebihan (dipisahkan tanda `·` atau `/`); *segmented tabs* hanya untuk filter kategori atau pemilihan step interaktif.
  - Top bar ketat 3 zona satu baris: Wordmark `MADA TREATMENT` — 5 link singkat — 1 tombol aksi `Book Homecare`.
- **Visual Asset Strategy (6 Slot Fotografi Editorial Kustom)**:
  1. Hero editorial spa & ritual kecantikan alami (`16:9`).
  2. *Totok Wajah* / acupressure beauty ritual (`4:3`).
  3. *Masker Spirulina* keramik & kuas bambu (`4:3`).
  4. *Double Cleansing & Peeling* ritual minimalis (`4:3`).
  5. *V Shape Treatment* / facial sculpting editorial (`4:3`).
  6. *Massage Kepala* & relaksasi homecare (`4:3`).
  - Slot layanan ke-7 (*Anti Aging*) dan galeri pendukung memakai komposisi editorial terkurasi serta referensi materi poster *Soft Opening* milik brand dengan *fallback container* bergaya sehingga tidak ada gambar kosong/rusak.

### Interactive Feedback & Motion

- Transisi mikro responsif ($\le 200\text{ms}$ dengan kurva *cubic-bezier* halus, hanya properti `transform` dan `opacity`).
- Skeleton loading saat mengambil data Firestore/rute peta, empty states informatif di tabel admin, validasi form inline yang jelas, toast notifikasi copy/simpan/error, serta pengamanan penuh agar navigasi tetap menghormati batas tinggi sticky mobile ($\le 15\%$).

---

## 3. Key Product Decisions & Trade-Offs

- **Split Referral Collection untuk Privasi (PII Isolation)**
  - *Chosen Approach*: Memisahkan dokumen publik `referralCodes/{CODE}` (hanya nama promotor, diskon, status aktif — tanpa nomor WhatsApp) dari dokumen admin `referrals/{promoterId}` (data lengkap promotor & nomor WA).
  - *Why*: Pelanggan wajib bisa memvalidasi `?ref=ILZAM` tanpa pernah membuka akses baca publik ke data kontak pribadi seluruh promotor.
  - *Alternatives Considered*: Menyimpan semuanya di satu koleksi `referrals` terbuka — ditolak karena berisiko membocorkan PII.
- **Pelacakan Funnel Referral Tiga Tingkat**
  - *Chosen Approach*: Memisahkan pencatatan `visit` (kunjungan URL `?ref=`), `code_applied` (validasi manual/otomatis di form booking), dan `booking_completed` (pesanan tersimpan di database) dalam koleksi `referralUsages`.
  - *Why*: Memenuhi prinsip laporan bisnis yang jujur—jumlah klik tidak disamakan dengan jumlah transaksi berhasil.
- **Google Maps Routes API + Server Geocoding Proxy**
  - *Chosen Approach*: Menggunakan `@vis.gl/react-google-maps`, `AdvancedMarkerElement`, `PlaceAutocompleteElement`, dan `Route.computeRoutes()` untuk jarak rute kendaraan asli, ditambah endpoint proxy backend (`/api/maps/geocode`) untuk reverse geocoding alamat dari GPS.
  - *Why*: Menghindari kegagalan CORS browser pada Geocoding REST API dan menghindari seluruh API legacy Google Maps yang sudah tidak aktif.
  - *Alternatives Considered*: Menghitung jarak garis lurus (Haversine) sebagai jarak utama — ditolak karena kurang akurat untuk tarif ongkir kendaraan; Haversine/titik preset hanya digunakan secara transparan dalam **Mode DEMO**.
- **Seeding Data Terkontrol Tanpa Write Otomatis saat Render**
  - *Chosen Approach*: Tampilan publik memiliki *editorial fallback showcase* jika database masih kosong, dan admin memiliki tombol eksplisit *"Muat Data Awal (DEMO)"* satu kali untuk memasukkan 7 treatment, paket promo, contoh promotor (`ILZAM`, `NGILMA`), serta konfigurasi Nglegok/Talun ke Firestore.
  - *Why*: Presentasi ke pemilik selalu tampak sempurna sejak detik pertama, namun tetap hemat kuota baca/tulis Firestore dan patuh pada prinsip keamanan database.

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

### Architecture & Component Diagram

```text
┌────────────────────────────────────────────────────────────────────────┐
│                      BROWSER CLIENT (React + Vite)                     │
│                                                                        │
│  ┌──────────────────────────┐    ┌──────────────────────────────────┐  │
│  │ Public Editorial Shell   │    │ Protected Admin Console          │  │
│  │  • Top Bar (3 Zones)     │    │  • Google Auth Gate (isAdmin)    │  │
│  │  • Home & Story          │    │  • Overview KPIs & Revenue       │  │
│  │  • Treatments & Promo    │    │  • Booking Status Manager        │  │
│  │  • Homecare & Gallery    │    │  • Treatments & Promo CRUD       │  │
│  │  • 7-Step Booking Engine │    │  • Referral Promoter & Funnel    │  │
│  └────────────┬─────────────┘    │  • Delivery Hub & Tier Config    │  │
│               │                  └─────────────────┬────────────────┘  │
│               ▼                                    ▼                   │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Service & Integration Layer                                      │  │
│  │  • Referral Attribution Hook (?ref= + session + validation)      │  │
│  │  • Maps Module (@vis.gl/react-google-maps + Routes + Demo Mode)  │  │
│  │  • Firebase Client SDK (Firestore + Google Auth + Error Handler) │  │
│  └──────────────────────────┬───────────────────────┬───────────────┘  │
└─────────────────────────────┼───────────────────────┼──────────────────┘
                              │                       │
                              ▼                       ▼
         ┌─────────────────────────────┐   ┌────────────────────────────┐
         │ Express Server (Port 3000)  │   │ Firebase Cloud Backend     │
         │  • /api/maps/geocode        │   │  • Google Auth             │
         │    (CORS-safe reverse/addr  │   │  • Cloud Firestore         │
         │     geocoding proxy)        │   │    (Hardened Rules v2)     │
         │  • /api/health              │   │  • Security Rules Verified │
         └─────────────────────────────┘   └────────────────────────────┘
```

### Data Model & State (Cloud Firestore Collections)

- **`admins/{uid}`**: Daftar admin terverifikasi (`email`, `displayName`, `role`, `createdAt`) — menjadi dasar pemeriksaan `isAdmin()` bersama bootstrapping email runtime terverifikasi (`ilzammuzaki0530@gmail.com`).
- **`treatments/{treatmentId}`**: Katalog layanan & paket promo (`name`, `category`: single/package/promo, `description`, `benefits[]` non-medis, `price`, `originalPrice`, `durationMinutes`, `imageKey`, `isPromo`, `promoLabel`, `isDemoPrice`, `isActive`, `sortOrder`).
- **`deliverySettings/default`**: Konfigurasi operasional pusat (`businessName`, `hubPreset`: Nglegok/Talun/Custom, `originAddress`, `originLat`, `originLng`, `maxDistanceKm`, `tiers[]` tarif jarak, `discountAppliesTo`, `whatsappNglegok`, `whatsappTalun`, `instagram`, `isDemoConfig`).
- **`customers/{customerId}`**: Profil ringkas pelanggan (`fullName`, `whatsapp`, `address`, `notes`, `createdAt`) — akses baca terbatas hanya untuk admin (PII isolation).
- **`bookings/{bookingId}`**: Data pesanan lengkap (`bookingCode`, `customerId`, `customerSnapshot`, `items[]`, `scheduleDate`, `scheduleSlot`, `address`, `customerLat`, `customerLng`, `distanceKm`, `durationText`, `distanceMode`: live/demo, `referralCode`, `promoterId`, `promoterName`, `treatmentSubtotal`, `discountAmount`, `deliveryFee`, `totalAmount`, `status`: new/confirmed/in_progress/completed/cancelled, `createdAt`, `updatedAt`). Publik hanya boleh `create` dengan validasi skema ketat; `read`/`update`/`delete` hanya admin.
- **`referrals/{promoterId}`**: Profil lengkap promotor untuk admin (`name`, `whatsapp`, `code`, `discountAmount`, `isActive`, `visitCount`, `codeUseCount`, `bookingCount`, `totalRevenue`, `createdAt`).
- **`referralCodes/{CODE}`**: Indeks publik ringan untuk validasi kode instan tanpa membocorkan PII (`code`, `promoterId`, `promoterName`, `discountAmount`, `isActive`).
- **`referralUsages/{usageId}`**: Log analitik funnel referral (`type`: visit/code_applied/booking_completed, `code`, `promoterId`, `bookingId`, `amount`, `createdAt`) untuk laporan admin terpisah.

### Interactive Component & State Mapping

- **Referral Attribution Flow**: Mendeteksi `?ref=` saat aplikasi dimuat → memvalidasi via `referralCodes/{CODE}` → menyimpan di state & `sessionStorage` → menulis event `visit` satu kali per sesi → otomatis mengisi Step 5 Booking.
- **Map & Distance Calculator Flow**: Switch mode jelas (*Live Google Maps* vs *Simulasi DEMO*) → GPS browser (`navigator.geolocation`) atau *Places Autocomplete* → memanggil `Route.computeRoutes()` (`DRIVE`) → memetakan `distanceKm` terhadap `tiers[]` di `deliverySettings` → jika `> maxDistanceKm`, mengunci tombol konfirmasi booking dan menawarkan tombol *Konsultasi Area Khusus via WhatsApp*.
- **Admin CRUD & Mutations**: Setiap aksi simpan/edit/hapus pada layanan, promo, promotor, status pesanan, maupun tarif ongkir memvalidasi field sesuai batasan `firebase-blueprint.json` sebelum menulis ke Firestore dan menggunakan toast umpan balik + error handler terstruktur.
- **Image Asset Fallback**: Setiap slot gambar memakai `referrerPolicy="no-referrer"`, `alt` deskriptif, dan state `onError` untuk beralih ke kartu tipografis hangat bila aset gagal dimuat.
- **Verification**: Setelah implementasi selesai, seluruh alur (TEST 1–TEST 10), ESLint security rules Firestore, pemeriksaan TypeScript, dan build produksi akan diverifikasi penuh.
