# Wildan Fauzy Blog (goblog)

Backup source mentah Hugo **Wildan Fauzy Blog** (wildan.fauzy.eu.org),
diperbarui 2026-12-12. Build dengan Hugo extended **0.172.1**:

    hugo --minify

Catatan:
- Aset biner lama (gambar/font) sudah ada di repo ini.
- Gambar baru 2026-12-11/12 disimpan sebagai `*.webp.b64` karena
  keterbatasan push teks; decode sebelum build:
  `find static -name '*.b64' | while read f; do base64 -d "$f" > "${f%.b64}"; done`
- Workflow pengganti GitHub Pages ada di `docs/github-pages-hugo-workflow.yml`.
  Salin isinya menimpa `.github/workflows/hugo.yml`, lalu jalankan manual
  dari tab Actions (workflow_dispatch, tidak otomatis).
- Build GitHub Pages mengoverride baseURL menjadi
  `https://nadliw45.github.io/goblog/` dan mengaktifkan canonify URLs,
  tanpa mengubah `config.toml` situs utama. Workflow sengaja tidak
  menyalin `CNAME`, jadi Pages memakai alamat github.io.
- Situs utama tetap live di Cloudflare Pages; GitHub Pages adalah salinan.
