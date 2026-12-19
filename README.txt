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

PLAY STORE (opsional): 1) Selesaikan situs di https dan buat APK/AAB lewat pwabuilder.com.
2) Daftar akun Google Play Console (biaya pendaftaran sekali bayar). 3) Siapkan kebijakan privasi (situs menyimpan data hanya di perangkat; sinkron GitHub opsional),
ikon 512px, tangkapan layar, dan deskripsi. 4) Unggah AAB, isi formulir konten (aplikasi anak-anak/edukasi), lalu kirim untuk ditinjau.

BERKAS OPSIONAL DI REPO (dibaca otomatis oleh aplikasi):
- juz30.json  : data Juz 30 (dibuat lewat tombol "Simpan juz30.json").
- kata30.json : arti dan latin per kata (tombol "kata30.json").
- soal.json   : soal buatan guru untuk semua murid (menu Soal Guru).
- lagu.json   : daftar lagu/audio, mis. [{"judul":"Lagu Hijaiyah","file":"lagu-hijaiyah.mp3","ket":"Alif sampai Ya"}]
  Unggah berkas mp3-nya ke repo yang sama.
- Kirana-Pintar-Bahasa-Arab.apk : bila ada, tombol unduh APK aktif otomatis di menu Unduh Aplikasi.

APK OTOMATIS DI GITHUB: buat berkas .github/workflows/build-apk.yml (isi dari berkas build-apk.yml), lalu buka tab Actions > Build APK > Run workflow.
Setelah selesai (sekitar 5-10 menit), APK ada di Releases > "APK Android". Setiap perubahan index.html membangun ulang APK.
