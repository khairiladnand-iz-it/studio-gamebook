# Gamebook — Studio Gamebook

Salinan tempatan artifact **Studio Gamebook** dari claude.ai (artifact id `M9YYw2VJXs2owbPBy25EEv`, org `5a29966b-61f4-4098-9d7c-9eff2370e52e`).

Studio untuk menulis buku permainan interaktif (gamebook / choose your own adventure) dalam Bahasa Melayu:
tulis halaman, petakan cabang pilihan, atur barang / tanda / stat, uji main terus, semak jalan mati, kemudian
eksport JSON, HTML atau pakej GitHub Pages.

## Fail

- `index.html` — aplikasi penuh dalam satu fail (~980 KB, versi 24 Dis 2026 dengan rupa kaca): `<style>` + `<div id="app">` + `GB.BUNDLE` (CSS pemain + enjin) + enjin studio. Cerita contoh lalai ialah "Misi Pluto: Aurora Kristal Hitam"; "Rumah Api Tanjung Sepi" juga terbina.
- Buka terus `index.html` dalam pelayar; tiada pemasangan diperlukan.

## Nota

- Ditarik dari iframe artifact (`frame.claudeusercontent.com`) melalui `fetch(location.href)` di dalam iframe — skrip inject `__FRAME_PREAMBLE` / bridge runtime claude.ai tidak disertakan.
- Data studio yang disimpan dalam DB frame claude.ai (`/api/frame/db/.../call`) **tidak** disertakan — semak sama ada cerita dalam bundle ialah snapshot terkini atau hanya contoh.
- Repo ini dikongsi dengan Claude.
