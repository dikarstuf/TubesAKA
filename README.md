# Perkalian Matriks: Iteratif vs Strassen (jarak lokasi OSM Bandung)

## Jalankan lokal
    npx serve .
(Jangan buka index.html lewat klik ganda, karena Web Worker butuh server.)

## Deploy ke Vercel
- CLI: `npx vercel --prod` di folder ini.
- Atau unggah ke GitHub, lalu Vercel > Add New > Project > Import.
  Framework Preset: Other. Build Command dan Output Directory dikosongkan.

## Berkas
- core.js: algoritma dan pengukuran waktu
- worker.js: menjalankan benchmark di latar belakang
- app.js: antarmuka, tabel, grafik, unduh CSV
- data.js: lokasi contoh; data asli diambil dari Overpass API (OpenStreetMap, lisensi ODbL)
