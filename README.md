# Lumintu Snack POS — Panda Edition

Aplikasi kasir PWA offline untuk Android, dibuat dengan HTML/CSS/JavaScript dan IndexedDB. Bisa di-host gratis menggunakan GitHub Pages.

## Fitur versi 1.0.0
- Dashboard omzet, jumlah transaksi, produk dan stok menipis
- Kasir dengan keranjang, diskon, metode pembayaran dan kembalian
- Manajemen produk, kategori, harga modal, stok dan SKU/barcode
- Pengurangan stok otomatis saat transaksi
- Riwayat transaksi, detail dan cetak ulang nota
- Laporan omzet, modal barang terjual dan estimasi laba kotor
- Pencatatan pengeluaran operasional
- Ekspor CSV dan backup/pemulihan JSON
- PWA dan cache offline
- Koneksi printer BLE yang kompatibel dengan Web Bluetooth/ESC-POS
- Dialog cetak alternatif Android

## Deploy ke GitHub Pages dari HP
1. Buat akun/login GitHub di Chrome.
2. Buka https://github.com/new
3. Repository name: `lumintu-snack-pos`; pilih **Public**; klik **Create repository**.
4. Di repository, pilih **Add file → Upload files**.
5. Unggah semua isi folder proyek ini (bukan ZIP-nya): `index.html`, `style.css`, `app.js`, `manifest.webmanifest`, `sw.js`, folder `assets`, dan folder `.github`.
6. Isi commit message, lalu klik **Commit changes**.
7. Buka **Settings → Pages**.
8. Pada **Build and deployment**, pilih **Deploy from a branch**.
9. Branch: `main`, folder: `/ (root)`, lalu **Save**.
10. Tunggu proses selesai. URL aplikasi akan berbentuk `https://USERNAME.github.io/lumintu-snack-pos/`.

Alternatif: workflow GitHub Actions yang tersedia dapat digunakan dengan memilih GitHub Actions sebagai source pada Settings → Pages.

## Pasang di Android
1. Buka URL GitHub Pages di Chrome Android.
2. Tunggu halaman selesai dimuat.
3. Menu Chrome (⋮) → **Tambahkan ke layar utama** / **Install app**.
4. Buka aplikasi dari ikon di layar utama.
5. Buat produk dan kategori, lalu mulai transaksi.

## Bluetooth 58 mm — penting
Web Bluetooth hanya mendukung perangkat BLE/GATT yang kompatibel, bukan printer Bluetooth Classic SPP pada umumnya. Tombol **Hubungkan Bluetooth BLE** meminta izin perangkat dan mencari karakteristik GATT yang bisa ditulis. Implementasi ini mengirim teks ESC/POS dasar dalam potongan data. Printer yang memakai protokol/vendor UUID khusus, membutuhkan pairing Classic, atau encoding khusus mungkin tidak kompatibel.

Jika printer Panda tidak muncul/terhubung:
- Periksa buku manual atau spesifikasi apakah printer mendukung BLE atau hanya Bluetooth Classic (SPP).
- Coba aplikasi Android bawaan printer untuk memastikan printer dan kertas berfungsi.
- Gunakan tombol **Cetak melalui Android** sebagai alternatif jika sistem Android/aplikasi printer menyediakan jalur cetak.
- Untuk dukungan printer Classic SPP yang lebih luas, dibutuhkan aplikasi Android native/bridge (misalnya aplikasi wrapper berbasis Capacitor dengan plugin Bluetooth serial yang sesuai). Itu bukan kemampuan GitHub Pages/browser murni.

## Penyimpanan dan batasan
- Data tersimpan di IndexedDB pada browser/perangkat yang digunakan.
- “Unlimited” berarti tidak ada batas jumlah produk yang ditetapkan oleh aplikasi; kapasitas nyata mengikuti ruang penyimpanan browser/perangkat.
- Data lokal tidak otomatis tersinkron antar HP. Jangan hapus data browser atau uninstall sebelum membuat backup.
- GitHub Pages adalah hosting statis, bukan database cloud.
- Laporan laba adalah laba kotor berdasarkan harga modal produk; belum mengurangi pengeluaran operasional.
- QRIS/transfer/debit dicatat sebagai metode pembayaran manual; aplikasi tidak memproses pembayaran secara langsung.
- Barcode pada versi ini dapat dicari dengan memasukkan/scan kode melalui kolom pencarian jika scanner bertindak sebagai keyboard.

## Struktur file
- `index.html` — struktur UI
- `style.css` — tampilan responsif
- `app.js` — database, transaksi, laporan, printer BLE
- `manifest.webmanifest` — konfigurasi PWA
- `sw.js` — cache offline
- `.github/workflows/pages.yml` — workflow deploy

## Backup rutin
Masuk Pengaturan → Unduh backup JSON. Simpan file backup di Google Drive atau media lain. Untuk mengembalikan data, pilih Pulihkan backup JSON.
