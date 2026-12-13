# Blumora Bouquet — GitHub Pages

Website statis Blumora Bouquet yang siap dipublikasikan menggunakan GitHub Pages.

## Cara memasang di GitHub

1. Ekstrak folder/ZIP ini di komputer.
2. Buat repository baru di GitHub, misalnya `blumora-bouquet`.
3. Unggah **seluruh isi folder** ini ke bagian paling utama (root) repository. Pastikan `index.html` berada langsung di root, bukan di dalam subfolder lain.
4. Buka **Settings → Pages** pada repository.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
7. Tunggu proses publikasi selesai. URL website akan ditampilkan di bagian GitHub Pages.

## Catatan sebelum digunakan

- Website ini berupa HTML, CSS, dan JavaScript statis; tidak memerlukan Node.js, npm, database, atau proses build.
- Foto dan ilustrasi yang sudah tertanam sebagai data URI tetap berada di dalam `index.html`.
- Google Fonts memerlukan koneksi internet. Jika tidak tersedia, website memakai font cadangan.
- Atur nomor WhatsApp dan Instagram toko melalui menu **Pengaturan toko** di website. Gunakan nomor WhatsApp dengan kode negara, tanpa tanda `+`, spasi, atau tanda hubung (contoh format Indonesia: `62812xxxxxxxx`).
- Data keranjang, wishlist, dan pengaturan disimpan di browser pengunjung melalui `localStorage`; data tersebut tidak tersinkron ke perangkat lain dan tidak tersimpan di server.
- Produk, harga, stok, dan testimoni contoh masih perlu disesuaikan dengan informasi toko yang sebenarnya sebelum website dipublikasikan.
