# Daftar Belanja (`daftarbelanja.id`)

Situs kurasi barang murah & estetik pilihan (<Rp100rb) berbasis Hugo Extended dan Cloudflare Pages.

## Stack
- **SSG:** Hugo Extended (pin di `HUGO_VERSION`)
- **Search:** Pagefind (ditambahkan pada M2)
- **Hosting:** Cloudflare Pages (`daftarbelanja.pages.dev` untuk staging, `daftarbelanja.id` saat M4b)

## Build
```sh
# Staging (noindex sitewide)
hugo --minify --gc -e staging

# Production (M4b)
hugo --minify --gc -e production
```

## Referensi
- [PROJECT_BRIEF.md](PROJECT_BRIEF.md)
- [Patch rebrand.md](Patch%20rebrand.md)
