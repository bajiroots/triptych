# TRIPTYCH

Situs satu halaman untuk studio desain fiktif TRIPTYCH: satu gerak kamera yang terus-menerus melintasi lukisan-lukisan Indonesia berstatus domain publik. Altar tertutup bergambar Merapi meletus di malam hari terbuka ke lanskap Jawa, kamera terbang menuju Merapi dan masuk ke cahaya emas, lalu cerita berakhir pada segel lilin di atas naskah Jawa.

Live: https://triptych-4ae.pages.dev

## Isi

- `index.html`: seluruh situs. JS murni, WebGL1 yang ditulis tangan, gulir bawaan, tanpa build step.
- `seam.json`: posisi x celah emas per frame (S1 hasil pelacakan, S2 tepi daun yang membuka).
- `frames/`: 8 klip × 121 frame WebP dalam dua lebar (16:9: 1600/1024, 3:4: 720/540), plus `stills/` untuk versi statis.

Tanpa JS, dengan `prefers-reduced-motion`, atau dengan `?static`, halaman tampil sebagai dokumen statis yang tetap terbaca.

## Menjalankan secara lokal

```bash
python3 -m http.server 8123
```

## Deploy

```bash
npx wrangler pages deploy . --project-name triptych --branch main
```

## Kredit karya (domain publik, via Wikimedia Commons)

- Raden Saleh: *Merapi, Letusan Malam* (1865), *Letusan Merapi di Siang Hari* (1865), *Lanskap Jawa dengan Merbabu dan Merapi* (1862), *Hutan dan Rumah Pribumi*, *Hutan Jawa* (Smithsonian American Art Museum)
- Mas Pirngadie: *Lanskap dengan Sawah Terasering* (1931)
- *Serat Jaya Lengkara Wulang* (1803), British Library

Gerak kamera, ruang, lilin, dan segel dirender untuk situs ini.

## Cache frame

Frame disajikan dengan cache `immutable`. Setiap kali frame dirender ulang, naikkan `VER` di `index.html` (dan `?v=` pada stills) supaya browser memuat versi baru.
