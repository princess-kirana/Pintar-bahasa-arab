KIRANA PINTAR BAHASA ARAB v1.2.0 — CARA UPLOAD KE GITHUB PAGES

1. Buat repository baru di github.com (Public), misalnya: kirana-arab
2. Klik "Add file" > "Upload files", unggah SEMUA file ini (jangan dalam folder):
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png
3. Klik "Commit changes".
4. Buka Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
5. Tunggu 1-3 menit. Alamat aplikasi: https://USERNAME.github.io/kirana-arab/
6. Buka di Chrome Android, tekan tombol "Pasang" di Beranda (atau menu titik tiga > Tambahkan ke layar utama).

MEMPERBARUI: ganti index.html di GitHub. Naikkan nomor versi (VER di index.html dan C di sw.js).
Catatan: file tetap bisa dibuka langsung tanpa GitHub, tetapi mode pasang/offline hanya jalan lewat https.

MEMBUAT APK (opsional, setelah situs berjalan di https):
1. Buka pwabuilder.com di Chrome, tempel alamat GitHub Pages Anda, tekan Start.
2. Pastikan manifest dan service worker terdeteksi (butuh manifest.webmanifest dan sw.js).
3. Pilih Package for stores > Android > Generate, lalu unduh paketnya (ada file .apk).
4. Buka file .apk di HP dan izinkan "install dari sumber tidak dikenal". Untuk Play Store dibutuhkan akun developer.

SINKRON GITHUB (v1.4.0): buat repo PRIVATE baru. Di GitHub: Settings > Developer settings > Fine-grained tokens > Generate new token,
pilih hanya repo cadangan, izin Repository permissions > Contents: Read and write. Tempel nama repo (pemilik/nama-repo) dan token di aplikasi:
Catatan > Sinkron GitHub.
