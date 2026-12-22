SMARTSAVE MAHASISWA - VERSI FITUR ANGGARAN HARIAN

Isi folder:
- index.html: halaman login dan dashboard
- style.css: tampilan responsif
- script.js: login, transaksi, anggaran harian, tabungan, dan wishlist
- assets/: seluruh logo dan ilustrasi yang digunakan oleh halaman login dan dashboard

FITUR UTAMA
1. Daftar akun dan login.
2. Catat pemasukan dan pengeluaran beserta kategori dan riwayatnya.
3. Atur jumlah uang untuk digunakan dan jumlah hari penggunaan.
4. Sistem menghitung batas harian dari sisa dana dibagi sisa hari, dengan batas maksimal Rp50.000 per hari.
5. Dashboard menampilkan batas hari ini, pengeluaran hari ini, dan sisa batas.
6. Peringatan ditampilkan ketika pengeluaran harian melewati batas.
7. Saat hari berganti, sisa batas hari sebelumnya otomatis dialihkan ke tabungan bebas. Perhitungan batas hari berikutnya memakai sisa dana dan sisa hari.
8. Tabungan bebas dapat dialokasikan ke Wishlist atau Dana Cadangan.
9. Wishlist dapat dibuat, diedit, dihapus, dan dipantau progresnya.
10. Logo dan ikon asli dipertahankan di folder assets dan dipanggil menggunakan jalur relatif assets/nama-file.

CONTOH PERHITUNGAN
Jika anggaran Rp1.000.000 digunakan selama 30 hari, batas awal sekitar Rp33.333 per hari (tidak melebihi batas maksimum Rp50.000). Jika pengguna hanya memakai Rp20.000, sisa batas hari itu sekitar Rp13.333 akan masuk ke tabungan bebas saat hari berikutnya dibuka. Batas hari berikutnya dihitung ulang dari sisa dana anggaran dibagi sisa hari, maksimal Rp50.000.

CARA MENJALANKAN
Buka index.html melalui browser untuk pengujian lokal.
Untuk GitHub Pages, unggah isi folder smartsave-web ke root repository. Pastikan index.html, style.css, script.js, dan folder assets berada sejajar di root repository.

CATATAN
Data akun dan transaksi disimpan di localStorage browser. Data tidak tersinkronisasi antarperangkat dan belum menggunakan database online. Gunakan untuk demo/pengujian, bukan menyimpan data keuangan sensitif atau password penting.
