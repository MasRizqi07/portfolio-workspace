# Product Requirement Document (PRD)
## Tunjungan Plaza Digital Experience — Landing Page Concept Redesign

| | |
|---|---|
| **Versi** | 1.0 |
| **Tanggal** | 17 Juni 2026 |
| **Disusun untuk** | Pacoel — Informatics Engineering, ITATS |
| **Status** | Draft untuk implementasi via AI Agent (Cursor) |
| **Tipe Proyek** | Studi kasus / portofolio — *concept redesign*, bukan produk resmi |

---

### 0. Disclaimer & Framing Proyek

Dokumen ini membahas **konsep redesign landing page** dengan studi kasus **Tunjungan Plaza, Surabaya** — bukan proyek komisi resmi dari pihak pengelola (PT Pakuwon Jati Tbk) maupun klaim afiliasi dengan brand asli. Pendekatan ini mengikuti praktik umum di industri UI/UX (*case study redesign*) di mana sebuah brand nyata dipakai sebagai subjek riset untuk mendemonstrasikan kemampuan analisis, arsitektur informasi, dan eksekusi front-end.

Implikasi praktis dari framing ini terhadap scope teknis:
- **Tidak** menggunakan aset visual resmi (logo, foto interior asli, foto produk tenant) — semua direpresentasikan dengan placeholder, ilustrasi, atau foto stok bertema netral.
- **Boleh** menggunakan data faktual publik (nama, alamat, sejarah, daftar tenant, jam operasional umum) sebagai dasar konten, karena ini adalah informasi publik, bukan aset berhak cipta.
- Embed Google Maps ke lokasi asli **diperbolehkan** (linking lokasi bukan pelanggaran apa pun).
- Footer/halaman wajib mencantumkan label *"Concept Project — Unofficial Fan Redesign"* agar tidak menyesatkan pengunjung yang menemukan situs ini secara tidak sengaja.

---

### 1. Ringkasan Eksekutif

Tunjungan Plaza adalah pusat perbelanjaan terbesar kedua di Indonesia (setelah Pakuwon Mall, sama-sama dimiliki Pakuwon Jati), berdiri sejak 1986, dan menjadi landmark kota Surabaya. Skalanya — 6 gedung terhubung (TP1–TP6), 500+ tenant, ratusan brand premium — menjadikannya subjek yang ideal untuk studi kasus *digital flagship experience*: bagaimana sebuah institusi retail fisik raksasa direpresentasikan secara digital dengan cara yang modern, interaktif, dan tidak terasa seperti "brosur PDF yang di-HTML-kan".

Proyek ini akan menghasilkan landing page satu halaman (single-page application feel, multi-section, scroll-driven) dengan satu fitur interaktif inti: **direktori tenant yang bisa dicari dan difilter** — elemen yang paling membedakan ini dari landing page mall generik yang biasanya cuma galeri foto statis.

### 2. Latar Belakang & Riset

| Atribut | Data |
|---|---|
| Nama resmi | Tunjungan Plaza (TP), kompleks TP1–TP6 |
| Alamat | Jl. Jendral Basuki Rahmat No. 8–12 & Jl. Embong Malang No. 1–31, Kedungdoro, Tegalsari, Surabaya |
| Dibuka | TP1: 15 Des 1986 · TP2: 1991 · TP3: 1996 · TP4: 2001 · TP5: Sept 2015 · TP6: 23 Sept 2017 |
| Pengembang/Pemilik | PT Pakuwon Jati Tbk |
| Luas lantai sewa | ±170.000–360.000 m² (sumber bervariasi tergantung metode hitung) |
| Jumlah tenant | 500–600+ outlet |
| Anchor tenant | Matahari & Sogo Department Store, Uniqlo (flagship pertama di luar Jakarta), H&M, Zara, Informa, Ace Hardware, Hero Supermarket, Gramedia, Cinema XXI + IMAX (studio IMAX pertama TP, 2015) |
| Brand premium | Louis Vuitton, Burberry, Rolex, Balenciaga, YSL, Tory Burch, Kate Spade, Michael Kors, Coach, Longchamp, Furla, Omega, Swarovski, Apple Premium Reseller |
| F&B unggulan | Din Tai Fung, Genki Sushi, food court TP3 lantai 5 |
| Parkir | ±6.500 mobil |
| Transportasi publik | Suroboyo Bus & Trans Semanggi Suroboyo — halte Kaliasin / Embong Malang |
| Fasilitas pendukung | Convention center, 4 atrium utama, area bermain anak, baby spa, coworking space, ballroom |
| Terintegrasi dengan | Menara Mandiri, Pakuwon Center/Tower, Sheraton Surabaya Hotel & Towers, Four Points by Sheraton, Regency Condominium, The Peak Residence, One Icon |
| Positioning publik | *"If you have not visited Tunjungan Plaza, you have not visited Surabaya."* — landmark & pusat perbelanjaan paling banyak dikunjungi di Jawa Timur |

**Insight kunci dari riset:** skala TP yang masif (500+ tenant lintas 6 gedung) adalah masalah arsitektur informasi sekaligus peluang fitur. Pengunjung digital butuh cara cepat menemukan tenant spesifik tanpa scroll galeri foto — ini justifikasi langsung untuk fitur direktori tenant interaktif sebagai jantung produk.

### 3. Problem Statement

Landing page mall pada umumnya (termasuk pola yang lazim ditemui di situs resmi mall-mall besar Indonesia) cenderung statis: galeri foto, daftar promo dalam bentuk poster JPG, dan navigasi yang tidak dioptimalkan untuk pencarian cepat. Untuk entitas dengan skala TP (500+ tenant, 6 gedung), pendekatan statis ini tidak scalable secara UX — pengunjung kesulitan menjawab pertanyaan sederhana seperti *"di lantai mana ada toko sepatu olahraga?"* tanpa membaca peta cetak.

**Opportunity:** membangun landing page yang memperlakukan data tenant sebagai *data*, bukan sekadar gambar — sehingga bisa dicari, difilter, dan disajikan secara dinamis, sambil tetap menjaga estetika premium yang sepadan dengan positioning brand (mall berisi Louis Vuitton dan Rolex tidak boleh terlihat seperti template e-commerce generik).

### 4. Tujuan Proyek & Success Metrics

| Tujuan | Indikator Keberhasilan (kualitatif, karena ini concept project tanpa data produksi) |
|---|---|
| Showcase kemampuan arsitektur front-end modern | Lighthouse Performance & Accessibility ≥ 90 di build produksi |
| Membuktikan kemampuan desain non-generik | Tidak ada elemen yang terlihat seperti template SaaS default (no purple gradient hero, no stock "happy shoppers" cliché) |
| Mendemonstrasikan interaktivitas nyata, bukan dekoratif | Direktori tenant berfungsi penuh: search debounce, filter kategori, filter gedung/lantai, empty state |
| Reusability & scalability komponen | Setiap section adalah komponen terisolasi, menerima data via props/content file — tidak ada hardcoded copy di dalam logic komponen |
| Responsif penuh | Tidak ada horizontal scroll atau elemen pecah di breakpoint 375px–1920px |

### 5. Target Pengguna / Persona

1. **Warga Surabaya & sekitarnya (primary)** — sudah familiar dengan TP secara fisik, mencari info cepat: jam buka, promo, lokasi tenant spesifik.
2. **Wisatawan domestik/turis** — TP adalah destinasi wajib menurut narasi pemasaran kota; persona ini butuh konteks (sejarah singkat, peta akses, transportasi) yang tidak dibutuhkan warga lokal.
3. **Evaluator/reviewer proyek (sekunder, tapi penting untuk konteks portofolio)** — dosen, recruiter, atau siapa pun yang menilai kualitas teknik & desain proyek ini sebagai artefak portofolio.

### 6. Lingkup Proyek (Scope)

**In-scope:**
- Single-page landing dengan section terstruktur (lihat §7)
- Direktori tenant interaktif: search, filter kategori, filter gedung (TP1–TP6), grid/list view
- Toggle bahasa Indonesia/English (i18n ringan berbasis dictionary, tanpa backend)
- Mock data layer (tidak ada API/CMS sungguhan — data tenant adalah dataset statis representatif, bukan daftar 500+ tenant asli)
- Embed Google Maps lokasi asli
- Animasi scroll-reveal & micro-interaction
- Optimasi SEO dasar (metadata, OG tags) dan aksesibilitas (WCAG AA)

**Out-of-scope (ditegaskan agar Cursor agent tidak over-engineer):**
- Autentikasi/login pengguna
- E-commerce/checkout/keranjang belanja
- CMS admin panel sungguhan untuk mengubah konten
- Data real-time stok/promo (semua promo adalah dummy/placeholder)
- Backend/database — proyek murni front-end dengan data statis di repo

### 7. Information Architecture / Sitemap

```
/ (single page, scroll-anchored sections)
├── Navbar (sticky, blur-on-scroll, language toggle, jump-link ke direktori)
├── Hero — headline, CTA cari tenant, quick stats
├── Tentang & Fakta Singkat — angka kunci (tahun berdiri, jumlah tenant, luas, parkir)
├── Direktori Tenant (FITUR UTAMA) — search bar, filter kategori & gedung, grid hasil
├── Brand Unggulan — showcase anchor & premium tenant (logo grid/marquee)
├── Fasilitas & Pengalaman — ikon grid: bioskop IMAX, food court, area anak, parkir, akses difabel
├── Event & Promosi — kartu carousel (dummy/placeholder, ditandai "contoh tampilan")
├── Lokasi & Akses — embed peta asli, alamat, transportasi publik, jam operasional
├── CTA Newsletter / Ikuti Kami — placeholder form (tanpa backend, simulasi state submit)
└── Footer — sitemap mini, sosial media (placeholder), disclaimer concept project
```

### 8. Functional Requirements

| # | Section | Requirement | Interaktivitas |
|---|---|---|---|
| F1 | Navbar | Sticky, berubah style saat scroll (blur+shadow), menu mobile via drawer, toggle bahasa | Tinggi |
| F2 | Hero | Headline + sub, CTA utama scroll ke direktori, animasi entrance staggered, statistik berjalan (counter) | Sedang |
| F3 | Quick Facts | Counter animasi saat masuk viewport (jumlah tenant, gedung, tahun beroperasi, kapasitas parkir) | Sedang |
| F4 | Direktori Tenant | Search input dengan debounce 300ms, filter multi-kategori (fashion, F&B, elektronik, dst), filter gedung TP1–TP6, toggle grid/list, empty state saat hasil nol, loading skeleton | **Sangat tinggi** |
| F5 | Brand Showcase | Grid logo placeholder dengan hover reveal nama brand, opsional infinite marquee untuk premium brand | Sedang |
| F6 | Fasilitas | Grid ikon dengan hover/tap reveal deskripsi singkat | Sedang |
| F7 | Event & Promo | Carousel kartu (swipe di mobile, arrow di desktop), badge "Contoh Tampilan" | Sedang |
| F8 | Lokasi | Google Maps embed (iframe, real koordinat), info transportasi publik, jam operasional dalam card | Rendah |
| F9 | Newsletter CTA | Form email dummy, validasi client-side, simulasi success state (tanpa kirim data ke mana pun) | Sedang |
| F10 | Footer | Link sitemap (anchor scroll), disclaimer, social icon placeholder | Rendah |

### 9. Non-Functional Requirements

- **Performance:** Largest Contentful Paint < 2.5s pada koneksi 4G simulasi; gambar lazy-loaded & next/image; tidak ada layout shift dari font loading (gunakan `font-display: swap` + size-adjust).
- **Accessibility:** Kontras warna minimum 4.5:1 untuk teks normal; semua elemen interaktif keyboard-navigable; aria-label pada icon-only button; hormati `prefers-reduced-motion`.
- **Responsiveness:** Mobile-first; breakpoint diuji di 375px, 768px, 1024px, 1440px, 1920px; tidak ada horizontal scroll di breakpoint manapun.
- **i18n:** Struktur dictionary terpisah dari logic komponen — menambah bahasa ketiga di masa depan tidak boleh menyentuh kode komponen, hanya file data.
- **Reusability/Scalability:** Komponen UI primitif (Button, Badge, Card, SectionContainer) dipakai ulang di semua section; tidak ada duplikasi style inline; design token terpusat (CSS variables / Tailwind theme extension), bukan hex/px ad-hoc di tiap komponen.
- **SEO:** Metadata lengkap per halaman (title, description, OG image, OG locale), heading hierarchy yang valid (satu `h1`, turunan logis ke `h2`/`h3`), sitemap.xml & robots.txt dasar.

### 10. Arah Visual & Desain

Mengingat positioning TP sebagai mall premium berisi brand seperti Louis Vuitton, Rolex, dan Burberry, arah visual **tidak** boleh jatuh ke estetika "template SaaS modern" generik (gradient ungu-biru, font Inter/Roboto, kartu rounded-2xl seragam tanpa karakter). Arah yang direkomendasikan: **"Heritage Art Deco × Modern Retail"** — menghubungkan akar sejarah kawasan Tunjungan & Surabaya (Kota Pahlawan, arsitektur kolonial di sekitar kawasan ini) dengan kemewahan retail kontemporer. Detail token desain lengkap (warna, tipografi, motif geometris) didefinisikan dalam dokumen prompt implementasi (lihat lampiran prompt Cursor) agar konsisten dipakai oleh AI agent saat eksekusi.

### 11. Arsitektur Teknis & Stack yang Direkomendasikan

| Layer | Pilihan | Justifikasi |
|---|---|---|
| Framework | Next.js 15 (App Router) + TypeScript | Konsisten dengan kurikulum *Modul Web Modern* yang sedang dipelajari; SSG cocok untuk landing page statis |
| Styling | Tailwind CSS v4 | Token-based, cepat untuk membangun design system konsisten |
| Animasi | Framer Motion | Standar untuk scroll-reveal & micro-interaction di proyek-proyek sebelumnya |
| State ringan | Zustand | Untuk state filter direktori & preferensi bahasa yang perlu diakses lintas komponen tanpa prop-drilling |
| UI Primitif | shadcn/ui (dikustomisasi penuh via token, bukan default theme) | Aksesibilitas built-in (Radix), tapi visual harus di-override total agar tidak terlihat default |
| Ikon | Lucide React | Konsisten, vector-based, sesuai guideline anti-emoji-as-icon |
| Hosting | Vercel | Native untuk Next.js, deploy gratis untuk proyek portofolio |

### 12. Data Model (Mock Data Layer)

Karena tidak ada backend, seluruh data tenant/fasilitas/event disimpan sebagai TypeScript object statis di dalam repo (`/data`). Skema inti:

```
Tenant {
  id, name, category, building (TP1–TP6), floor,
  isAnchor: boolean, isPremium: boolean,
  description: { id: string, en: string },
  logoPlaceholderColor: string  // dipakai untuk placeholder visual, bukan logo asli
}

Facility {
  id, icon, title: { id, en }, description: { id, en }
}

EventPromo {
  id, title: { id, en }, dateRange, badgeLabel, imagePlaceholder
}
```

Detail lengkap interface TypeScript dan dataset contoh ada di dokumen prompt implementasi.

### 13. Strategi Konten & Bahasa

Bilingual toggle ID/EN dengan Bahasa Indonesia sebagai default (mayoritas pengunjung lokal), English sebagai opsi untuk turis/reviewer internasional. Semua string UI disimpan di dictionary terpisah (bukan hardcoded di JSX) supaya scalable.

### 14. Risiko, Batasan & Asumsi

| Item | Catatan |
|---|---|
| Risiko brand/trademark | Dimitigasi via framing "concept project" + disclaimer eksplisit + tidak memakai aset visual resmi |
| Data tenant tidak lengkap (500+ asli) | Diterima sebagai batasan disengaja — dataset mock representatif (±30–40 entri) cukup untuk mendemonstrasikan fitur search/filter tanpa perlu replikasi penuh |
| Tidak ada backend | Asumsi disengaja sesuai scope "landing page", bukan platform manajemen mall |
| Asumsi scope diputuskan tanpa konfirmasi eksplisit dari user pada sesi ini | Lihat catatan asumsi di pesan chat — default yang dipilih: framing portofolio/case-study, scope multi-section + direktori tenant, bahasa bilingual ID/EN |

### 15. Roadmap / Phase Breakdown (high-level)

1. Setup proyek & design token
2. UI primitives & layout shell (navbar/footer)
3. Hero & quick facts
4. Direktori tenant (fitur inti)
5. Brand showcase & fasilitas
6. Event/promo & lokasi
7. Newsletter CTA & footer
8. Polish animasi & micro-interaction
9. QA responsif & aksesibilitas
10. Performance pass & deployment

*(Breakdown detail per-phase dengan instruksi teknis lengkap ada di dokumen terpisah: `MASTER-PROMPT-cursor-tunjungan-plaza.md`, yang dirancang untuk dieksekusi langsung oleh AI coding agent di Cursor.)*

---
*Dokumen ini disusun berdasarkan riset publik (Wikipedia, situs resmi Pakuwon Jati, artikel travel) per Juni 2026. Data kuantitatif (luas, jumlah tenant) bervariasi antar sumber dan digunakan sebagai estimasi representatif, bukan angka resmi terverifikasi.*
