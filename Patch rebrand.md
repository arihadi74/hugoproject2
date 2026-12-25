# PATCH REBRAND — Daftar Belanja (menggantikan Racun Murah)
## PROJECT_BRIEF.md
- Judul & header: "Daftar Belanja (daftarbelanja.id)"
- §1 Brand: "Daftar Belanja — netral marketplace/kategori/harga. Domain produksi
  daftarbelanja.id (tersedia per RDAP PANDI Des 2026; beli saat M4b). ccTLD .id =
  geo-signal Indonesia. Biaya domain ±Rp225–250rb/tahun. Tagline: 'Kurasi barang
  murah & estetik pilihan.'"
- §1 Biaya: "Rp0/bulan sampai M4b; lalu + domain ±Rp250rb/tahun"
- §2 Staging: subdomain `daftarbelanja.pages.dev`
- §9 M4b: "beli daftarbelanja.id → custom domain CF → …"
- Semua kemunculan "Racun Murah"/"racunmurah" → "Daftar Belanja"/"daftarbelanja.id"

## Skeleton
- config/_default/hugo.toml: title = "Daftar Belanja"; baseURL staging = https://daftarbelanja.pages.dev/
- config/production/hugo.toml: baseURL = "https://daftarbelanja.id/"
- layouts/_default/baseof.html: teks brand header → "Daftar Belanja"
- layouts/index.html: "Racun terbaru" → "Pilihan terbaru"
- content/_index.md & tentang.md & disclosure.md: ganti nama brand
- README.md: judul & prompt agent
- TIDAK BERUBAH: data produk, sub_id, shortcode, link afiliasi, struktur klaster