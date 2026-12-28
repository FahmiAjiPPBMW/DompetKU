# Dompet PWA — Panduan instalasi

## Isi aplikasi
Frontend responsif (HTML/CSS/JS), PWA installable, login pertama, dashboard, transaksi, rekap harian/mingguan/bulanan, filter, ekspor CSV, kategori, budget bulanan, 54 tema warna, mode terang/gelap. Data disimpan di Google Spreadsheet melalui Apps Script.

## A. Siapkan Spreadsheet dan Apps Script
1. Buat Google Spreadsheet baru.
2. Pilih **Extensions → Apps Script**.
3. Tempel isi `Code.gs`, simpan.
4. Jalankan `setupDatabase()` sekali dari editor dan berikan izin. Sheet `Users`, `Transactions`, dan `Budgets` akan dibuat.
5. Pilih **Deploy → New deployment → Web app**.
6. Execute as: **Me**. Who has access: **Anyone** (sesuaikan kebijakan akun Google Anda).
7. Deploy dan salin URL yang berakhiran `/exec`.

## B. Hubungkan frontend
1. Buka `app.js`.
2. Ganti `PASTE_APPS_SCRIPT_WEB_APP_URL_HERE` dengan URL `/exec` hasil deploy.
3. Simpan file.

## C. Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload seluruh file folder ini ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
5. Setelah aktif, buka URL `https://USERNAME.github.io/NAMA-REPO/`.
6. Di Android Chrome pilih menu browser → **Install app** atau **Add to Home screen**.

## D. Login
Buka aplikasi dan pilih **Daftar pertama** untuk membuat akun pertama. Setelah akun pertama dibuat, pendaftaran publik ditutup otomatis. Login berikutnya menggunakan email dan password minimal 8 karakter.

## Catatan penting keamanan dan teknis
- Backend starter ini menggunakan JSONP GET agar GitHub Pages dapat berkomunikasi dengan Apps Script lintas domain tanpa preflight CORS. Operasi tulis membawa payload kecil di query string. Ini pendekatan MVP dengan batasan keamanan/ukuran, bukan rancangan ideal untuk layanan keuangan produksi.
- Password di-hash dengan SHA-256 bersalt, sesi disimpan di CacheService Apps Script selama 6 jam. Untuk penggunaan serius, tambahkan proteksi brute-force, audit keamanan, backup, pemulihan akun, dan API POST/CORS melalui backend/proxy yang sesuai.
- Deploy `Anyone` berarti endpoint dapat dipanggil publik; data transaksi tetap difilter berdasarkan token sesi. Jangan membagikan URL spreadsheet dan jangan masukkan data sangat sensitif.
- Service worker menyimpan file aplikasi untuk akses shell offline. Sinkronisasi dan pembacaan data transaksi tetap membutuhkan internet.
- Google Apps Script memiliki kuota penggunaan. Versi ini cocok sebagai MVP pribadi, belum dioptimalkan untuk banyak pengguna atau volume transaksi tinggi.
- Logo SVG adalah interpretasi grafis dompet cokelat dan monogram dari referensi.
