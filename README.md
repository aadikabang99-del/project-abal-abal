# Cara membuat video animasi lokasi

Paket ini berisi 2 file:
- `map-animation.html` — animasi peta (menggunakan Leaflet + OpenStreetMap) yang terbang/zoom dari tampilan luas ke titik koordinat **-6.8260143, 107.6925102**, lalu menjatuhkan pin dan menampilkan label koordinat.
- `record-video.js` — skrip Node.js (pakai Playwright) untuk merekam animasi tersebut menjadi file video.

Video tidak dibuat langsung di sini karena proses ini butuh memuat data peta dari internet (OpenStreetMap) dan menjalankan browser untuk merekam — keduanya perlu dijalankan di komputer kamu sendiri.

## Langkah-langkah

1. **Install Node.js** kalau belum ada (https://nodejs.org).

2. Buka terminal di folder ini, lalu jalankan:
   ```
   npm install playwright
   npx playwright install chromium
   ```

3. Jalankan skrip perekam:
   ```
   node record-video.js
   ```
   Browser akan terbuka secara headless, memuat animasi peta, dan merekamnya selama 8 detik. Hasilnya berupa file `.webm` di folder `output/`.

4. **(Opsional)** Konversi ke `.mp4` supaya lebih universal, pakai [ffmpeg](https://ffmpeg.org/):
   ```
   ffmpeg -i output/NAMA_FILE.webm -c:v libx264 -pix_fmt yuv420p output/lokasi.mp4
   ```

## Kustomisasi

Buka `map-animation.html`, di bagian atas script ada beberapa variabel yang bisa diubah:
- `TARGET_LAT`, `TARGET_LNG` — ganti koordinat tujuan.
- `START_ZOOM` — level zoom awal (semakin kecil, semakin jauh/luas).
- `END_ZOOM` — level zoom akhir saat sampai di lokasi.
- `FLY_DURATION_SEC` — lama animasi terbang (detik).

Kalau durasi animasi diubah, sesuaikan juga `RECORD_SECONDS` di `record-video.js` supaya rekaman tidak terpotong.

## Alternatif tanpa install apa pun

Kalau tidak mau install Node.js/Playwright, `map-animation.html` bisa langsung dibuka di browser (klik dua kali filenya) untuk melihat animasinya secara langsung — lalu rekam layar memakai aplikasi screen recorder biasa (misalnya OBS Studio, atau fitur screen record bawaan Windows/Mac/HP).
