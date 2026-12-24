# Panduan guna — Studio Gamebook (tempatan, tanpa claude.ai)

## Buka studio

1. Dua kali klik `index.html` (Chrome disyorkan). Itu sahaja — tiada pelayan, tiada internet, tiada akaun Claude.
2. Studio akan buka cerita contoh **"Rumah Api Tanjung Sepi"** (16 halaman) jika belum ada cerita tersimpan.

Diuji: `index.html` dibuka melalui `file://` → UI naik, cerita contoh dimuat, IndexedDB `gb-studio` dicipta (simpanan pelayar berfungsi, bukan mod "sementara").

## Di mana data disimpan

- **Cerita & gambar**: IndexedDB pelayar (DB `gb-studio`), ikut pelayar + laluan fail.
  Buka folder yang sama (`F:\Gamebook`), pelayar yang sama (Chrome). Kalau folder dipindah/dinamakan atau guna pelayar lain, cerita lama tidak akan kelihatan (data masih ada dalam pelayar asal).
- **Tema / tulisan / saiz**: `localStorage` kunci `gb.rupa`.
- **Backup**: menu **Terbit → Eksport JSON** (atau HTML satu fail). Buat ini sebelum tukar pelayar/komputer.
- Simpanan awan claude.ai (`/api/frame/db/...`) tidak lagi digunakan — studio jatuh ke simpanan pelayar secara automatik bila `window.claude` tiada.

## Karang cerita dengan Hermes / agy / Qwen

Skema cerita = JSON penuh: lihat `contoh-rumah-api.json` (diekstrak dari `GB.CONTOH` dalam `index.html`).

Bentuk JSON:

- `meta` — `title`, `subtitle`, `intro`, `pageSeed`, `penulis`, `studio` (gaya bahasa/arahan pengarang)
- `characters` — `{ id: { name, role, start (id halaman mula), stats:{skill,stamina,luck,waktu}, color, blurb } }`
- `stats` — `{ id: { label, max } }`
- `items` — `{ id: { label, desc } }`
- `globalFlags` — `{}` (bendera merentas watak)
- `nodes` — `{ id: { type ("pilihan" | "penamat" | ...), char, title, scene:{bg,time,props,chars}, text, alt?:[{if:["flag:x"],text}], choices?:[{text, to}], ending?:{title,kind} } }`
  - `kind` penamat: `sebenar | baik | pahit | buruk | gelap`; `time`: `pagi | siang | senja | malam | gerhana` (lihat enjin `GB.model`/`GB.engine` untuk semua syarat/kesan).

Aliran kerja yang dicadangkan:

1. Dalam studio: **Terbit → Eksport JSON** cerita yang ada → simpan di `contoh-rumah-api.json` sebagai rujukan.
2. Bagi Hermes / agy / Qwen: skema + gaya (`meta.studio`, bab yang mahu ditambah) → minta ia pulangkan JSON yang sah sahaja (boleh semak dengan `python -m json.tool` atau `node -e "JSON.parse(...)"`).
3. Dalam studio: **Import JSON** (atau ganti fail JSON dalam folder dan buka semula) → **Semak** (jalan mati, pautan rosak, imbangan) → **Uji** (main dalam pelayar).
4. Commit & push bila stabil (repo `studio-gamebook`, dikongsi dengan Claude).

## Fail dalam folder ini

- `index.html` — aplikasi Studio Gamebook (satu fail, ~794 KB)
- `contoh-rumah-api.json` — cerita contoh dalam JSON penuh (rujukan skema + bahan ujian import)
- `README.md` — nota asal artifact
- `PANDUAN.md` — fail ini

## Kemas kini 19 Dis 2026 — cerita Misi Pluto terbina dalam app

- `index.html` kini bawa cerita **Misi Pluto: Aurora Kristal Hitam** (41 halaman, 6 bab) sebagai `GB.MISI_PLUTO`.
- Buka `index.html` → jika tiada cerita tersimpan, studio terus buka Misi Pluto sebagai contoh (`Cerita contoh` → `Ini contoh`).
- Butang lain: **Cerita saya → Buka Misi Pluto** (muat semula sebagai contoh); **Buka contoh** masih memuatkan *Rumah Api Tanjung Sepi*.
- Fail JSON sumber: `F:\HERMES\attachments\misi-pluto-aurora-kristal-hitam-v3-6bab.json` (boleh diimport berasingan).

## Kemas kini 24 Dis 2026: rupa kaca dan peta bercahaya

- `index.html` diganti dengan Studio Gamebook versi terbaharu: rupa kaca gelap dengan aksen oren, dok terapung, peta yang "mekar" dan berdenyut, serta tema baharu (Kaca malam, Neon data, Oren pekat, Kaca siang) dalam butang **Aa**.
- Misi Pluto kekal sebagai cerita contoh lalai. **Cerita saya → Buka Rumah Api Tanjung Sepi** membuka contoh lama.
- Cerita yang sudah tersimpan dalam pelayar tidak terjejas: simpanan masih IndexedDB `gb-studio`.
- Sumber studio ada dalam repo peribadi `mahkota-di-hujung-takdir`, branch `studio-gamebook`, folder `studio/`. Fail ini dibina dengan `node studio/build.mjs` (pilihan `contoh: "misi-pluto"`).
