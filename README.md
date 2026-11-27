# Forum Sinergi dan Solusi Permasalahan Layanan Pelanggan

File utama pada repository: `index.html` (satu file, tanpa build).

## 1. Firebase Authentication dan profil
File utama memakai Firebase project `teknisicustomer` untuk Authentication dan Firestore.
- Aktifkan metode Email/Password di Firebase Authentication. Google Sign-In hanya diperlukan jika fitur Google dipakai.
- Pendaftaran pelanggan membuat profil `users/{UID}` secara otomatis dengan role `Customer`.
- Teknisi dibuat admin di Authentication, lalu dibuatkan dokumen Firestore `users/{UID}` dengan ID dokumen sama persis seperti UID Authentication. Isinya minimal: `role` (string `Teknisi`), `active` (boolean `true`), `name`, dan `email`.
- Login teknisi yang berhasil di Authentication tetapi belum punya profil Firestore akan ditolak aplikasi.
- Atur Firestore Rules agar pelanggan hanya dapat membaca dan mengubah tiket miliknya, sedangkan teknisi aktif dapat menangani tiket sesuai tugasnya. Jangan mengandalkan penyaringan di halaman sebagai pengamanan database.

## 2. Pasang ke GitHub Pages
1. Buat repository baru di GitHub, unggah `index.html`.
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Alamat web muncul di halaman yang sama (sekitar 1 menit).

## 3. Fitur nama dan lampiran
- Nama PIC dan perusahaan/instansi dicocokkan tanpa membedakan huruf besar-kecil. Jika sudah ada tiket dengan nama yang sama di perusahaan yang sama, ejaan yang pertama tersimpan akan dipakai untuk tiket baru.
- Foto/video dapat dipilih dari perangkat. Batas total file lokal adalah 1 MB per kiriman; file disimpan bersama data tiket. Untuk file lebih besar, tempelkan tautan berbagi HTTPS dari Google Drive atau layanan penyimpanan lain. Pastikan izin tautan mengizinkan tim terkait untuk melihatnya.
- Lampiran pada balasan juga terlihat di thread dengan aturan yang sama. Catatan internal tetap tidak terlihat pelanggan.
- Isi lampiran lokal tidak diunggah ke Google Drive secara otomatis; lampiran disimpan bersama data tiket di Firestore.

## 4. Deploy ke GitHub Pages
GitHub Pages hanya menyajikan file web; Firebase Authentication dan Firestore tetap menjadi layanan backend.
1. Ubah nama `index (1).html` menjadi `index.html` sebelum diunggah.
2. Unggah hanya file aplikasi dan dokumentasi yang memang boleh dipublikasikan. Jangan unggah password atau file catatan akses.
3. Di repository GitHub, buka Settings > Pages, pilih branch `main` dan folder `/ (root)`.
4. Pastikan domain GitHub Pages sudah ditambahkan ke Authorized domains Firebase Authentication.

## Batasan keamanan (baca)
- Firebase web config di HTML bukan pengganti Firestore Rules. Hak akses harus ditegakkan di Rules, termasuk profil, tiket, dan balasan.
- Jangan pernah menyimpan password di HTML atau membagikannya. Buat dan aktifkan akun teknisi hanya melalui administrator Firebase.
- Tautan berbagi file harus mengizinkan penerima yang dituju untuk melihatnya. Jangan masukkan data rahasia pelanggan ke tiket atau lampiran publik.
