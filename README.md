# Wildan Fauzy Blog (goblog)

Backup source mentah Hugo **Wildan Fauzy Blog** (wildan.fauzy.eu.org),
diperbarui 2026-12-12. Build dengan Hugo extended **0.172.1**:

    hugo --minify

Catatan:
- Aset biner lama (gambar/font) sudah ada di repo ini.
- Gambar baru 2026-12-11/12 disimpan sebagai `*.webp.b64` karena
  keterbatasan push teks; decode sebelum build:
  `find static -name '*.b64' | while read f; do base64 -d "$f" > "${f%.b64}"; done`
- Workflow siap deploy GitHub Pages ada di `docs/github-pages-hugo-workflow.yml`
  (izin GitHub App tidak bisa menulis `.github/workflows/` langsung).
  Buat deploy: salin ke `.github/workflows/hugo.yml`, lalu jalankan manual
  dari tab Actions (workflow_dispatch, tidak otomatis).
- Situs live saat ini di Cloudflare Pages, bukan GitHub Pages.
