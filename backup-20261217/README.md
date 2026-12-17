# Backup wildan.fauzy.eu.org — 2026-12-17

Backup lengkap sumber situs wildan.fauzy.eu.org (Hugo, folder lokal `goblog-full`)
sebelum proyek Cloudflare Pages `blg-direct` dihapus atas perintah pemilik.

Isi arsip: 908 entri (content, layouts, static termasuk gambar/font, data,
config.toml, archetypes, .github). Dikecualikan hanya hasil build yang bisa
dibuat ulang: `public/`, `resources/`, `.wrangler/`, `.hugo_build.lock`.

Arsip dipecah jadi 10 bagian base64 (part-00 sampai part-09, masing-masing
maks 4 MB) karena batas unggah.

SHA-256 arsip utuh:
`052f0c5cc63596307eb93508b92356ffcc00e16122049e946bdd8e446ec12645`

## Cara restore

```bash
cat wildan-fauzy-site.tar.gz.b64.part-* | base64 -d > wildan-fauzy-site.tar.gz
sha256sum wildan-fauzy-site.tar.gz   # cocokkan dengan hash di atas
tar -xzf wildan-fauzy-site.tar.gz     # menghasilkan folder goblog-full/
cd goblog-full && hugo --minify       # build ulang
```
