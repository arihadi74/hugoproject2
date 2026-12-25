# PROJECT BRIEF — Racun Murah (racunmurah.com)
> Situs kurasi afiliasi marketplace Indonesia. Untuk dieksekusi agent (Antigravity / VSCode+Cline).
> v1.0 FINAL · Desember 2026 · Owner: Ari
> **Cara eksekusi:** kerjakan milestone §9 berurutan, berhenti & laporkan di tiap akhir milestone.
> Aturan §6 (SEO) dan §7 (compliance) NON-NEGOTIABLE. Semua data contoh/placeholder wajib
> diganti data riset nyata sebelum M4a.

## 1. Ringkasan
- **Apa:** situs kurasi produk murah & estetik (<Rp100rb). Model "riset & kurasi", BUKAN review
  pribadi (owner tidak memiliki produk).
- **Monetisasi:** multi-program afiliasi. MVP: Shopee (komisi dasar ≤4% cap Rp10rb/pesanan +
  Komisi XTRA seller 5–30%). Berikutnya: Tokopedia/TikTok Shop, Lazada (§12).
- **Kriteria produk:** non-elektronik · XTRA ≥15% · toko Star/Star+/Mall · rating ≥4,8 · terjual ≥1.000.
- **Audiens:** perempuan muda/hijabers/anak kos/pekerja kantoran Indonesia, 18–35.
- **Brand:** Racun Murah — netral marketplace & kategori. Domain produksi racunmurah.com
  (tersedia per cek registry Des 2026; BELI SAAT M4b, bukan sekarang). Tanpa elemen merek
  marketplace di nama/domain/logo. Handle medsos seragam.
- **Platform:** WEB-ONLY. Native app TIDAK direncanakan (kebijakan Play "Webviews & Affiliate
  Spam"). Retensi via channel Telegram; PWA opsional M5+.
- **Biaya:** Rp0/bulan sampai M4b; lalu + domain ±Rp160rb/tahun.

## 2. Stack & lingkungan
- Hugo **Extended** (pin versi stabil terbaru di `HUGO_VERSION`) · repo GitHub · Cloudflare Pages
- Build CF: `hugo --minify --gc -e staging && npx pagefind --site public` · output `public`
- **Staging (sekarang):** `<proyek>.pages.dev`, environment `staging` → noindex sitewide.
  JANGAN pakai GitHub Pages (masalah subpath baseURL).
- **Produksi (M4b):** environment `production` → baseURL domain + indexable.
- `baseURL` hanya di config per environment; JANGAN hardcode domain di konten/template.
- Tema custom minimal: system fonts, tanpa framework JS, WebP + lazyload.
- Search: Pagefind · Analytics: Cloudflare Web Analytics + Google Search Console.
- Single source of truth produk: `data/products/*.yaml`.
- Tool riset: ekstensi Chrome (S-Market Scraper / BigSeller) + Shopee Reviews Extractor.

## 3. Arsitektur informasi (topic cluster)
```
/                      Home: racun minggu ini + navigasi klaster
/fashion-aksesoris/    Klaster 1 — PRIORITAS (XTRA 13–30%): tas, cardigan, pin hijab, kacamata
/beauty/               Klaster 2 — lip tint, cushion, parfum lokal
/rumah-kos/            Klaster 3 — bulan ke-2: lunch box, storage, alat makan
/momen/<event>/        Lintas klaster: lebaran, 12-12, gajian
/metodologi/ /tentang/ /disclosure/
```
- Hub klaster = pillar (keyword head); listicle = long-tail ("10 tas selempang di bawah 50rb").
- Internal link: artikel ↔ hub ↔ artikel sekelompok; lintas klaster hanya bila kontekstual.
- Tag harga/audiens: halaman filter otomatis `noindex,follow`; hanya tag kurasi berpengantar yang diindex.
- Ekspansi: 8–10 artikel solid di klaster 1 dulu, baru klaster 2.

## 4. Model data
`data/products/<id>.yaml` (satu file per produk):
```yaml
id: tas-01
nama: "Tas Selempang Wanita Bahan Kulit Sintetis X"
klaster: fashion-aksesoris
platform: shopee              # shopee | tokopedia | tiktok | lazada
harga_perkiraan: 49000        # tampil "±Rp49rb · harga per {harga_update}"
harga_update: "2026-12-25"    # WAJIB diisi tiap audit mingguan
rating_shopee: 4.9            # teks beratribusi saja, JANGAN schema
jumlah_ulasan: 12400
terjual: "10rb+"
komisi: "18%"                 # internal, tidak tampil publik
toko: "Nama Toko (Star+)"
link_affiliate: "https://s.shopee.co.id/xxxx"
sub_id: "tas-selempang-50rb-01-shopee"   # <slug>-<posisi>-<platform>
alt_links: []                 # fase 2: [{platform, url, sub_id, komisi}]
gambar: "img/produk/tas-01/main.webp"    # path di static/, hanya aset berizin
sumber_gambar: "bank-konten-affiliate"   # atau "izin-seller-<tanggal>"
plus_pembeli: ["jahitan rapi", "muat HP + dompet"]
minus_pembeli: ["tali kurang panjang untuk crossbody"]
sumber_ulasan: "1.240 ulasan Shopee, diakses 25 Des 2026"
cocok_untuk: "kuliah & kerja casual"
aktif: true                   # false bila habis / komisi turun / dihapus
```
Shortcode:
- `{{< produk id="tas-01" >}}` → kartu: gambar, nama, ±harga+tanggal, rating beratribusi,
  plus/minus, cocok untuk, CTA "Cek di {Platform} →" (label dinamis dari `platform`;
  tombol sekunder per `alt_links` bila terisi). % komisi tidak pernah tampil publik.
- `{{< banding ids="tas-01,tas-02" >}}` → tabel perbandingan.

## 5. Template artikel kurasi (WAJIB semua listicle)
- Judul `[N] [Produk] [batas harga/benefit]` · slug Indonesia · 1.200–2.000 kata.
- Struktur: (1) intro: untuk siapa + kriteria seleksi + link /metodologi/ + disclosure singkat →
  (2) tabel banding → (3) N item: foto resmi, spesifikasi listing, **"Kata pembeli: plus… minus…"**
  (sintesis ulasan + sumber + tanggal akses), cocok untuk siapa, CTA → (4) tips memilih (edukasi)
  → (5) FAQ 3–5.
- Aturan: DILARANG klaim "saya pakai/coba"; selalu sertakan minus; harga selalu
  "±RpX · harga per [tanggal]" + ajakan cek; superlatif hanya dengan data; "Terakhir diperbarui"
  = tanggal audit terakhir.
- Ritme: 2 listicle/minggu.

## 6. SEO teknis (checklist, non-negotiable)
- [ ] Schema: `Article` + `ItemList` (+ `FAQPage` bila ada FAQ). **DILARANG `Review`/`AggregateRating`**
      untuk rating marketplace (larangan agregasi situs lain).
- [ ] Semua link afiliasi: `rel="sponsored nofollow noopener" target="_blank"`.
- [ ] Link internal di konten: shortcode `ref`/`relref`; aset via `relURL`. Larangan URL absolut internal.
- [ ] sitemap.xml, robots.txt, canonical, OG/Twitter, alt text deskriptif.
- [ ] CWV: LCP <2,5s · CLS <0,1 · INP <200ms (Lighthouse ≥95).
- [ ] Tag/filter otomatis noindex,follow; staging noindex sitewide sampai M4b.
- [ ] Partial "Terakhir diperbarui" + kesegaran data per halaman.

## 7. Compliance & trust (non-negotiable)
- Disclosure afiliasi di awal artikel + halaman /disclosure/ (menyebut semua program aktif).
- Tanpa testimoni palsu, tanpa gambar/video AI "seolah memegang produk".
- Aset publik HANYA: bank konten affiliate · izin tertulis seller (simpan bukti) · embed video
  kreator dengan kredit · grafis buatan sendiri. Gambar hasil scraping = riset internal saja.
- Rating marketplace = teks beratribusi, tanpa schema review.
- /metodologi/: kriteria seleksi, sumber data, audit mingguan, keterbatasan ("tidak menguji fisik;
  harga dapat berubah"). /tentang/: persona penulis nyata + profil medsos.

## 8. Pipeline data — MANUAL MINGGUAN (jalur resmi MVP)
Scrape = snapshot, bukan live. Refresh via audit mingguan; format "±harga per tanggal" adalah
kebijakan permanen (harga final berbeda per user karena voucher/koin).
**Checklist Senin (±1 jam):**
1. Ekspor CSV via ekstensi: harga, rating, terjual, stok semua produk aktif.
2. Cek XTRA di dashboard; produk XTRA <15% / habis → `aktif: false`.
3. Update YAML: harga, rating, ulasan, terjual, `harga_update` = hari ini, `komisi`.
4. Produk baru: kurasi + aset berizin → `scripts/fetch_assets.py` (download massal dari CSV
   berizin → resize + WebP → `static/img/produk/<id>/`).
5. Commit → CF rebuild otomatis; update "Terakhir diperbarui" artikel terdampak.
6. Video: embed, tidak di-download. Scraping hemat & hanya riset internal (risiko ToS).
**Upgrade path (DI LUAR MVP):** picu bila komisi rutin >±Rp70rb/bulan ATAU >100 produk →
Apify terjadwal → webhook → GitHub Actions → rebuild; atau Affiliate Open API bila akses
individu dibuka. Kebijakan tampilan harga tetap sama.

## 9. Milestone (berurutan; lapor tiap selesai)
- **M0** Init: Hugo + config staging/production + struktur §3 + deploy CF Pages.
  *Selesai: URL pages.dev hidup (noindex), Lighthouse ≥95.*
- **M1** Data layer: schema YAML §4 + shortcode produk & banding + 5 produk contoh.
  *Selesai: kartu & tabel render benar.*
- **M2** SEO layer: schema partials, sitemap, OG, Pagefind, noindex logic, halaman
  metodologi/tentang/disclosure. *Selesai: Rich Results Test tanpa error.*
- **M3** Konten: hub klaster 1 + 3 listicle sesuai §5, data riset nyata (ganti semua placeholder).
  *Selesai: lolos §6 & §5.*
- **M4a Soft launch:** tetap pages.dev noindex; uji end-to-end link afiliasi + sub_id; 5 artikel;
  feedback terbatas.
- **M4b Domain launch:** beli racunmurah.com → custom domain CF → build `-e production` →
  301 pages.dev→domain (redirect rule CF) → GSC property baru + sitemap → update bio medsos
  + 10 pin Pinterest.
- **M5** Operasi: 2 artikel/minggu + audit §8 + laporan sub_id per platform → gandakan pemenang.
  Aktifkan channel Telegram deal harian; evaluasi PWA installable + web push.
- **M6** Diversifikasi (§12): daftar Tokopedia/TikTok Shop → `alt_links` 10 produk pemenang →
  uji artikel lintas marketplace → evaluasi EPC per platform.

## 10. KPI 90 hari
30 produk terkurasi · 15 artikel terindex · 1.000 klik organik/bulan akhir bulan 3 ·
komisi pertama bulan 1–2 · 100% produk aktif `harga_update` ≤7 hari.
Metrik utama: klik afiliasi per artikel & EPC, bukan traffic semata.

## 11. Risiko & mitigasi
- Core update situs affiliate → sintesis + metodologi transparan; diversifikasi traffic
  (Pinterest, TikTok, Telegram) sejak M4b.
- XTRA berubah → audit mingguan. Harga basi → format "±harga per tanggal" + CTA.
- Scraping ToS/hak cipta → frekuensi rendah, riset internal; aset publik jalur berizin.
- Ketergantungan 1 program → brand netral + `platform`/`alt_links` siap sejak M1; §12 terjadwal.

## 12. Roadmap multi-platform
Prinsip: arsitektur siap sejak hari 1, pendaftaran bertahap. Jangan daftar semua sebelum ada traffic.
- **Fase 1 (bulan 1–3):** Shopee saja.
- **Fase 2 (picu: komisi ≥Rp300rb/bulan ATAU skema komisi berubah merugikan):** Tokopedia via
  aplikasi TikTok (Shop Tokopedia) — ≤10% cap Rp20rb + ekstra toko ≤20%. Isi `alt_links` 10 produk teratas.
- **Fase 3 (picu: EPC Fase 2 ≥ Shopee):** Lazada via Involve Asia/Admitad. Pantau pencairan.
- **Fase 4:** artikel pembanding lintas marketplace = information gain unik.
- **Pajak:** mulai 1 Jan 2027 komisi afiliator TikTok Shop dipotong PPh 22 0,5% — hitung di EPC.
- Semua link tetap `sponsored nofollow noopener`; disclosure menyebut semua program aktif.