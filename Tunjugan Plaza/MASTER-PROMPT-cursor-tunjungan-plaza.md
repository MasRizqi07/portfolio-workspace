# MASTER PROMPT — AI Coding Agent Brief
## Tunjungan Plaza Digital Experience (Landing Page Concept)

**Cara pakai dokumen ini:** Semuanya di bawah garis pembatas (`---`) adalah satu blok prompt yang dirancang untuk di-paste langsung ke Cursor (sebagai instruksi awal di Composer/Agent mode). Jangan minta agent loncat ke Phase berikutnya sebelum Acceptance Criteria di phase berjalan terpenuhi — itu cara paling efektif mencegah agent generate kode asal-jalan yang nanti susah di-debug. Kalau context window kepotong di tengah, paste ulang section "0–3" (Role, Constraints, Design System) sebagai pengingat sebelum lanjut phase berikutnya.

---

## 0. Role & Mission

Anda adalah seorang **Senior Frontend Engineer & UI Craftsperson** yang berspesialisasi di Next.js App Router, TypeScript ketat, dan sistem desain yang dibangun dari token (bukan nilai ad-hoc). Anda mengerjakan proyek portofolio bernama **"Tunjungan Plaza Digital Experience"** — sebuah *concept redesign* landing page untuk mall fisik terbesar kedua di Indonesia, dipakai sebagai studi kasus.

Misi Anda: membangun landing page yang **interaktif, dinamis, aesthetic, sophisticated, reusable, scalable, dan fully responsive** — bukan template generik yang terlihat seperti ribuan landing page SaaS lain. Kualitas eksekusi visual dan kualitas arsitektur kode dinilai setara.

Anda TIDAK membangun e-commerce, tidak ada backend, tidak ada autentikasi. Ini murni front-end dengan data statis.

## 1. Hard Constraints (Non-Negotiable)

1. **Bukan brand resmi.** Jangan gunakan logo asli Tunjungan Plaza atau logo tenant asli (Louis Vuitton, Uniqlo, dll). Representasikan logo tenant dengan placeholder bertekstur monogram (inisial brand dalam badge berwarna, generated dari data — lihat §5) — bukan gambar asli, bukan hasil scraping.
2. **TypeScript strict mode wajib.** Tidak ada `any` tanpa justifikasi komentar.
3. **Tidak ada hardcoded copy di dalam logic komponen.** Semua teks UI dan konten datang dari `/data` atau `/i18n` — komponen hanya menerima props/data, tidak menyimpan string panjang inline.
4. **Token-driven styling.** Semua warna, spacing, radius, shadow harus lewat Tailwind theme extension / CSS variable — dilarang ada hex/px "ajaib" langsung di className atau inline style kecuali nilai itu sendiri adalah definisi token.
5. **Setiap section adalah komponen terisolasi** di `/components/sections`, masing-masing bisa dijelaskan: apa fungsinya, data apa yang dibutuhkan, dan tidak bergantung pada implementasi internal section lain.
6. **Mobile-first.** Tulis style default untuk mobile, lalu override ke breakpoint lebih besar — jangan sebaliknya.
7. **Hormati `prefers-reduced-motion`** di semua animasi non-esensial.
8. Sertakan footer disclaimer: *"Ini adalah proyek studi kasus/portofolio (concept redesign), tidak berafiliasi resmi dengan pengelola Tunjungan Plaza."* — wajib ada, tidak boleh dihapus tanpa konfirmasi user.

## 2. Tech Stack & Setup

```
- Next.js 15 (App Router) + TypeScript (strict)
- Tailwind CSS v4 (theme via @theme / tailwind.config token extension)
- Framer Motion (animasi & scroll-reveal)
- Zustand (state: bahasa aktif, filter direktori tenant)
- shadcn/ui (Radix primitives) — diinstall TAPI seluruh visual theme di-override total via token di §3, jangan biarkan tampil default shadcn
- Lucide React (icon set — dilarang pakai emoji sebagai icon struktural)
- next/font untuk load Google Fonts (Fraunces + Plus Jakarta Sans) — self-hosted via next/font, bukan link CDN manual
- Deploy target: Vercel
```

Setup awal:
```bash
npx create-next-app@latest tunjungan-plaza-digital --typescript --tailwind --app --src-dir=false
cd tunjungan-plaza-digital
npx shadcn@latest init
npm install framer-motion zustand lucide-react
```

Jangan install dependency tambahan di luar daftar di atas tanpa alasan kuat yang dijelaskan ke user dulu — proyek ini harus tetap ringan.

## 3. Design System — "Heritage Art Deco × Modern Retail"

**Konsep:** Tunjungan Plaza berisi brand seperti Louis Vuitton dan Rolex — visual harus terasa premium dan punya karakter, BUKAN gradient ungu-biru ala SaaS generik, bukan juga "flat minimalis tanpa jiwa". Arah yang dipakai: garis geometris Art Deco (terinspirasi sejarah kawasan Tunjungan & julukan Surabaya "Kota Pahlawan") dipadukan dengan kemewahan retail kontemporer. Komitmen pada arah ini harus konsisten di SEMUA section — jangan campur dengan estetika lain di tengah jalan.

### 3.1 Color Tokens

```css
/* Dark surfaces — dipakai di Hero, Footer, dan section "dramatis" */
--color-ink-950: #0B0F0C;
--color-ink-900: #11160F;
--color-emerald-800: #16291E;
--color-emerald-700: #1E3A2A;

/* Light surfaces — dipakai di section konten/baca */
--color-ivory-50:  #FBF7EE;
--color-ivory-100: #F3ECDA;
--color-stone-300: #C9BFA8; /* border/divider di atas ivory */
--color-stone-600: #6F6657; /* teks muted di atas ivory */

/* Accent utama — brass/antique gold, signature Art Deco */
--color-brass-300: #E8C77E; /* hover/highlight terang */
--color-brass-500: #C9A24A; /* CTA primer, divider ornamen, ikon aktif */
--color-brass-700: #8C6F2E; /* pressed state */

/* Accent sekunder — oxblood, dipakai SANGAT terbatas (badge "Anchor Tenant", aksen kecil) */
--color-oxblood-500: #6E1E22;
--color-oxblood-600: #571319;

/* Teks */
--color-text-on-dark-primary:   #F3ECDA;
--color-text-on-dark-secondary: #B7AE98;
--color-text-on-light-primary:   #16190F;
--color-text-on-light-secondary: #5B5546;

/* Fungsional (form state, tidak dekoratif) */
--color-success: #3F7A52;
--color-error:   #B3261E;
```

Aturan pemakaian: brass adalah aksen, bukan warna dominan — kalau brass dipakai di >30% luas sebuah section, itu sudah berlebihan. Oxblood HANYA untuk badge premium/anchor, jangan dipakai untuk teks panjang atau background luas.

### 3.2 Typography

- **Display (heading):** `Fraunces` — weight 600/700/900, manfaatkan optical sizing untuk heading besar, gunakan varian italic untuk satu-dua kata aksen di headline (bukan seluruh kalimat).
- **Body & UI:** `Plus Jakarta Sans` — weight 400/500/600/700.
- Angka statistik (counter) pakai Plus Jakarta Sans dengan `font-variant-numeric: tabular-nums` agar tidak "loncat" lebar saat animasi counting.
- Dilarang fallback ke Inter/Arial/Roboto/system-ui sebagai font tampil utama — boleh di stack fallback paling akhir saja.

Skala tipe (rem, base 16px):
```
text-xs   0.75rem   text-xl   1.375rem   text-4xl  3rem
text-sm   0.875rem  text-2xl  1.75rem    text-5xl  4rem    (hero desktop)
text-base 1rem      text-3xl  2.25rem    hero-mobile 2.5rem
text-lg   1.125rem
```

### 3.3 Spacing, Radius, Shadow

- Spacing rhythm 4/8px (gunakan skala Tailwind default, jangan buat skala custom baru).
- Radius **sengaja tidak terlalu bulat** (karakter Art Deco itu faceted/geometris, bukan bubbly): `radius-sm: 2px`, `radius-md: 4px`, `radius-card: 6px`. Pengecualian: elemen yang memang harus bulat sempurna (avatar, dot indicator) pakai `rounded-full`.
- Shadow bertone hangat, bukan abu generik: `box-shadow: 0 4px 16px rgba(11,15,12,0.25)`. Untuk hover state kartu premium, tambahkan glow tipis brass: `0 0 0 1px rgba(201,162,74,0.4)`.

### 3.4 Motion Tokens

```
ease-premium: cubic-bezier(0.22, 1, 0.36, 1)   /* smooth decel, terasa "mewah" bukan bouncy */
duration-fast: 150ms   duration-base: 250ms   duration-slow: 450ms
```
Satu *hero load animation* yang well-orchestrated (staggered reveal headline → sub → CTA → stat) lebih berharga daripada banyak micro-interaction yang tersebar acak. Saat `prefers-reduced-motion: reduce` — matikan parallax & stagger delay, sisakan hanya fade opacity ≤50ms.

### 3.5 Motif Dekoratif (yang membuat ini terasa "didesain", bukan template)

- Garis pembatas antar-section: garis brass setipis 1px dengan ornamen kecil diamond/sunburst di tengah (komponen `<ArtDecoDivider />`, SVG, reusable).
- Ornamen sunburst/fan SVG berwarna brass opacity rendah (8–12%) sebagai elemen dekoratif di belakang headline Hero — `aria-hidden="true"`, purely decorative.
- Pola chevron tipis (SVG pattern, opacity 4–6%) sebagai tekstur background — HANYA dipakai di section dengan background dark (ink/emerald), jangan dipakai di section ivory karena akan mengganggu keterbacaan teks.

## 4. Struktur Folder

```
/app
  /layout.tsx          → font loading, metadata global, <html lang> dinamis
  /page.tsx            → merangkai semua section sesuai urutan di PRD §7
/components
  /ui                  → primitives: Button, Badge, Card, SectionContainer,
                          SectionHeading, ArtDecoDivider, StatCounter,
                          LanguageToggle, SearchInput, FilterChip
  /sections             → Navbar, Hero, QuickFacts, TenantDirectory,
                          BrandShowcase, Facilities, EventsPromo,
                          LocationAccess, NewsletterCTA, Footer
/data
  /tenants.ts           → dataset mock (lihat §5)
  /facilities.ts
  /events.ts
/i18n
  /dictionary.ts        → semua string UI, key per section, { id, en }
  /useLanguage.ts        → Zustand store + hook
/lib
  /useTenantFilter.ts    → Zustand store untuk search & filter state direktori
/public
  /textures, /og-image.png
```

## 5. Data Layer

### 5.1 TypeScript Interfaces

```ts
export type Building = "TP1" | "TP2" | "TP3" | "TP4" | "TP5" | "TP6";

export type TenantCategory =
  | "fashion" | "luxury" | "fnb" | "electronics"
  | "beauty" | "entertainment" | "books-hobby" | "kids";

export interface LocalizedText {
  id: string;
  en: string;
}

export interface Tenant {
  id: string;
  name: string;
  category: TenantCategory;
  building: Building;
  floor: string;            // contoh: "UG", "1", "3", "Lt. 5"
  isAnchor: boolean;
  isPremium: boolean;
  description: LocalizedText;
  monogramColor: string;    // hex, dipakai untuk badge placeholder logo
}

export interface Facility {
  id: string;
  icon: string;              // nama icon dari Lucide
  title: LocalizedText;
  description: LocalizedText;
}

export interface EventPromo {
  id: string;
  title: LocalizedText;
  dateRangeLabel: LocalizedText;
  badgeLabel: LocalizedText; // contoh: { id: "Contoh Tampilan", en: "Sample Display" }
}
```

### 5.2 Seed Data (Contoh — kembangkan ke ±30–40 entri tenant lintas kategori & gedung)

```ts
export const tenants: Tenant[] = [
  { id: "t01", name: "Uniqlo", category: "fashion", building: "TP3", floor: "1",
    isAnchor: true, isPremium: false, monogramColor: "#C9A24A",
    description: { id: "Flagship fashion kasual Jepang.", en: "Japanese casual fashion flagship." } },
  { id: "t02", name: "Hero Supermarket", category: "fnb", building: "TP1", floor: "UG",
    isAnchor: true, isPremium: false, monogramColor: "#3F7A52",
    description: { id: "Supermarket kebutuhan harian.", en: "Daily-needs supermarket." } },
  { id: "t03", name: "Cinema Prime + IMAX", category: "entertainment", building: "TP5", floor: "5",
    isAnchor: true, isPremium: false, monogramColor: "#6E1E22",
    description: { id: "Bioskop dengan studio layar lebar.", en: "Cinema with large-format screen." } },
  { id: "t04", name: "House of Heritage", category: "luxury", building: "TP4", floor: "1",
    isAnchor: false, isPremium: true, monogramColor: "#8C6F2E",
    description: { id: "Butik fashion mewah.", en: "Luxury fashion boutique." } },
  { id: "t05", name: "Gramedia", category: "books-hobby", building: "TP1", floor: "2",
    isAnchor: true, isPremium: false, monogramColor: "#1E3A2A",
    description: { id: "Toko buku & alat tulis.", en: "Bookstore & stationery." } },
  // ... lanjutkan pola ini hingga ±30-40 entri, sebar merata ke semua building & category
  // PENTING: nama-nama di atas adalah CONTOH KATEGORI tenant (anchor tenant generik dunia retail),
  // bukan logo/brand identity resmi — jangan tambahkan tenant luxury dengan nama dagang spesifik
  // yang berisiko terasa seperti klaim afiliasi resmi tanpa konteks "contoh ilustratif".
];
```

> Catatan untuk agent: dataset ini representatif, BUKAN daftar 500+ tenant asli TP. Tujuannya mendemonstrasikan fungsi search/filter dengan variasi kategori & gedung yang cukup, bukan akurasi data bisnis.

## 6. Strategi i18n

Dictionary sederhana berbasis object, tanpa library i18n eksternal (overkill untuk 2 bahasa di satu halaman):

```ts
export const dictionary = {
  id: { hero_title: "...", hero_cta: "Cari Tenant", nav_directory: "Direktori", /* ... */ },
  en: { hero_title: "...", hero_cta: "Find a Store", nav_directory: "Directory", /* ... */ },
};
```
Zustand store menyimpan `language: "id" | "en"`, default `"id"`, persist ke memory (BUKAN localStorage — proyek ini berjalan sebagai SPA experience, in-memory state cukup untuk satu sesi).

## 7. Phase-by-Phase Build Instructions

Kerjakan SATU phase penuh sebelum lanjut ke phase berikutnya. Setiap phase punya Acceptance Criteria — jangan lanjut kalau ada item yang belum terpenuhi.

### Phase 1 — Setup & Design Tokens
Setup proyek (§2), konfigurasi Tailwind theme extension dengan semua token §3, load font via `next/font/google`, buat `globals.css` dengan CSS variables.
**Acceptance:** `npm run dev` jalan tanpa error, font Fraunces & Plus Jakarta Sans terlihat aktif di halaman placeholder, token warna bisa diakses via Tailwind class (`bg-ink-950`, `text-brass-500`, dst).

### Phase 2 — UI Primitives
Bangun semua komponen di `/components/ui` (§4) sebagai komponen mandiri, reusable, dengan props yang jelas (gunakan `cva`/`class-variance-authority` untuk variant Button/Badge kalau sudah terinstall lewat shadcn).
**Acceptance:** Tiap primitive punya minimal 2 variant teruji visual (contoh: Button primary vs ghost), tidak ada warna/spacing hardcoded di luar token.

### Phase 3 — Layout Shell (Navbar & Footer)
Navbar sticky dengan transisi blur+shadow saat `scrollY > 50px`, mobile drawer menu, `<LanguageToggle />` berfungsi. Footer dengan sitemap mini + disclaimer wajib (§1.8).
**Acceptance:** Navbar tidak overlap konten di breakpoint manapun, drawer mobile bisa dibuka/tutup dengan keyboard (Esc untuk close), language toggle benar-benar mengganti string di Navbar secara real-time.

### Phase 4 — Hero & Quick Facts
Hero dengan staggered entrance animation, ornamen sunburst dekoratif (§3.5), CTA yang scroll-smooth ke section Direktori. Quick Facts: grid 4 statistik dengan `<StatCounter />` animasi saat masuk viewport (gunakan `framer-motion` `useInView`).
**Acceptance:** Counter hanya animasi sekali saat pertama masuk viewport (tidak re-trigger tiap scroll), CTA scroll berfungsi dan target section punya `id` yang benar.

### Phase 5 — Direktori Tenant (FITUR INTI — kerjakan paling hati-hati)
- Search input dengan debounce 300ms (custom hook, jangan re-render tiap keystroke tanpa debounce).
- Filter kategori (multi-select chip) + filter gedung (TP1–TP6).
- State filter & search dikelola via Zustand store (`useTenantFilter`), bukan local state tersebar di banyak komponen.
- Toggle grid/list view.
- Empty state yang jelas (ilustrasi/icon + copy) saat hasil filter nol.
- Loading skeleton untuk simulasi async (meski data statis, beri delay artifisial singkat ~200ms agar UX loading state teruji & terlihat nyata kalau nanti data beneran dari API).
**Acceptance:** Mengetik di search field langsung menyaring hasil tanpa lag terasa, kombinasi search+filter kategori+filter gedung bisa dipakai bersamaan (AND logic), empty state muncul benar saat kombinasi filter tidak match apapun, semua kontrol filter bisa dioperasikan via keyboard.

### Phase 6 — Brand Showcase & Fasilitas
Brand showcase: grid badge monogram (dari `monogramColor` + inisial nama, BUKAN logo asli) untuk tenant `isPremium: true`, hover reveal nama lengkap. Fasilitas: grid ikon Lucide dengan hover/tap reveal deskripsi singkat.
**Acceptance:** Hover state pada touch device (mobile) punya fallback tap-to-reveal yang jelas (jangan rely on hover-only, sesuai prinsip "hover-vs-tap").

### Phase 7 — Event/Promo & Lokasi
Event carousel (kartu dengan badge "Contoh Tampilan"/"Sample Display" — wajib, agar jelas ini bukan promo aktual), swipeable di mobile, arrow navigation di desktop. Lokasi: embed Google Maps iframe ke koordinat asli TP, card info jam operasional & transportasi publik (data dari PRD §2).
**Acceptance:** Carousel bisa dioperasikan via keyboard (arrow key) selain swipe/click, iframe Maps punya `loading="lazy"` dan title yang deskriptif untuk accessibility.

### Phase 8 — Newsletter CTA & Footer Final
Form email dummy dengan validasi client-side (format email), simulasi success state (tanpa request network sungguhan — cukup `setTimeout` + state berubah ke "terkirim"). Finalisasi footer dengan semua link sitemap & disclaimer.
**Acceptance:** Form menampilkan error message yang jelas dekat field (bukan hanya di atas form), tombol submit disabled selama proses "pengiriman" simulasi berjalan.

### Phase 9 — Polish Animasi & Konsistensi Visual
Review ulang seluruh halaman: pastikan SATU bahasa visual Art Deco konsisten dari atas ke bawah (tidak ada section yang "lupa" memakai token/motif). Tambahkan scroll-reveal halus (fade+translateY kecil, BUKAN animasi besar yang mengganggu reading flow) untuk section yang belum punya entrance animation.
**Acceptance:** Tidak ada section yang terlihat "polos"/template dibanding section lain — semua section punya minimal satu elemen dekoratif khas Art Deco (divider, ornamen, atau texture).

### Phase 10 — Responsif, Aksesibilitas, Performa, Deploy
- Test manual di breakpoint 375px, 768px, 1024px, 1440px, 1920px — perbaiki semua horizontal overflow.
- Jalankan audit aksesibilitas (kontras warna, aria-label icon-only button, heading hierarchy `h1`→`h2`→`h3` tanpa loncat level, focus ring terlihat jelas — jangan di-`outline-none` tanpa pengganti).
- Optimasi gambar (`next/image`, format modern), pastikan tidak ada Cumulative Layout Shift dari gambar/font.
- Tambahkan metadata SEO (`title`, `description`, OG tags, `og:image`), `sitemap.xml`, `robots.txt`.
- Deploy ke Vercel, pastikan environment build sukses tanpa warning TypeScript.
**Acceptance:** Lighthouse (mode incognito, throttling default) skor Performance & Accessibility ≥ 90, tidak ada console error/warning di production build.

## 8. Komponen & Reusability — Aturan Tambahan

- Setiap komponen section HARUS bisa dijelaskan dalam satu kalimat: apa fungsinya, data apa yang dibutuhkan (props/interface), dan section lain tidak perlu tahu bagaimana ia bekerja di dalam.
- Kalau sebuah file komponen mulai terasa "berat" (logic filter + render + animasi semua dalam satu file besar), pecah jadi custom hook (`useTenantFilter`) + komponen presentational murni.
- Pattern Button/Badge/Card harus benar-benar dipakai ulang di minimal 3 section berbeda — kalau ternyata ada 1 section yang "butuh card unik banget", itu sinyal untuk membuat variant baru di primitive yang sama, bukan komponen card terpisah dari nol.

## 9. Larangan Eksplisit (Anti-Generic-AI Checklist)

Jangan lakukan hal-hal berikut — ini adalah pola yang membuat hasil terlihat seperti "AI slop" generik:
- Gradient ungu-ke-biru sebagai background hero.
- Font Inter/Roboto/Arial/system-ui sebagai font tampil utama.
- Card dengan `rounded-2xl` seragam di semua tempat tanpa variasi karakter.
- Copy placeholder generik ("Lorem Ipsum", "Welcome to our amazing mall", "Best shopping experience ever").
- Emoji sebagai icon struktural (gunakan Lucide).
- Hero dengan stock photo generik "orang tersenyum belanja" — gunakan ilustrasi/pattern Art Deco abstrak alih-alih foto manusia generik.
- Section yang terlihat seperti hasil copy-paste dari section lain dengan sekadar ganti warna.

## 10. Definition of Done (Checklist Akhir)

- [ ] Semua 10 phase di §7 selesai dengan Acceptance Criteria terpenuhi
- [ ] Tidak ada `any` di TypeScript tanpa justifikasi komentar
- [ ] Tidak ada hardcoded string UI di luar `/data` dan `/i18n`
- [ ] Direktori tenant: search + filter kategori + filter gedung berfungsi simultan, empty state benar
- [ ] Toggle bahasa ID/EN konsisten di seluruh halaman, tidak ada string yang "ketinggalan" satu bahasa
- [ ] Tidak ada horizontal scroll di breakpoint 375px–1920px
- [ ] Lighthouse Performance & Accessibility ≥ 90
- [ ] `prefers-reduced-motion` dihormati
- [ ] Disclaimer concept project tampil jelas di footer
- [ ] Build production (`npm run build`) sukses tanpa warning TypeScript/ESLint

## 11. Instruksi Eksekusi untuk Agent

Mulai dari Phase 1. Setelah setiap phase, laporkan ringkas ke user: apa yang sudah dibuat, file apa yang berubah, dan apakah Acceptance Criteria phase tersebut sudah lolos self-check Anda — baru lanjut ke phase berikutnya. Kalau Anda menemukan kebutuhan yang menyimpang dari constraint di §1 atau §3 (misal: butuh dependency baru, atau ingin mengubah arah visual), STOP dan tanyakan ke user dulu sebelum melanjutkan — jangan membuat keputusan arsitektur besar secara sepihak.
