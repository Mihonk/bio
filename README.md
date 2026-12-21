# Portofolio

Isi paket:
- `index.html`   : halaman website
- `images/`      : semua gambar (foto, ikon software, karya)
- `videos/`      : (buat sendiri) tempat file video .mp4 jika tidak memakai YouTube
- `portofolio-data.xlsx` : data yang bisa dikelola dari spreadsheet

Website berjalan dengan data bawaan walau spreadsheet belum dihubungkan.

## A. Hubungkan ke Google Sheets (sekali saja, ±5 menit)

1. Buka drive.google.com, klik Baru > Unggah file, pilih `portofolio-data.xlsx`.
2. Buka file itu. Jika terbuka sebagai Excel, klik File > Simpan sebagai Google Sheets.
3. Klik Bagikan > Akses umum > "Siapa saja yang memiliki link" > Peran: Pelihat.
4. Salin ID dari alamat sheet. ID adalah teks panjang di antara `/d/` dan `/edit`:
   `https://docs.google.com/spreadsheets/d/INI_ID_NYA/edit`
5. Buka `index.html` dengan Notepad, cari `SHEET_ID: "1Pvb3B9SV7pL2GZkJfddOzuVALtFUFL9BUpM1pUcawww"`, tempel ID di dalam tanda kutip. Simpan.

Setelah itu cukup edit spreadsheet. Muat ulang website, perubahan langsung tampil.
Jika spreadsheet gagal dimuat (internet/izin), website otomatis memakai data tersimpan terakhir atau data bawaan.

Perhatian: sheet yang dibagikan lewat link bisa dibaca siapa saja yang tahu linknya. Jangan isi data pribadi yang tidak ingin dipublikasikan.

## B. Ganti gambar karya dengan versi resolusi asli

Gambar bawaan berukuran kecil (124 sampai 220 px), jadi tampil buram. Ganti dengan file asli:
1. Ekspor karya dari Canva/CorelDRAW: sisi terpanjang sekitar 1200 px, format JPG kualitas 80 (atau WebP).
2. Simpan ke folder `images/` dengan nama file yang sama (misal `sprite.jpg`), atau pakai nama baru lalu tulis nama itu di kolom `gambar` di tab Proyek.
3. Karya baru: tambah satu baris di tab Proyek.

## B2. Tambah karya video

Isi tab **Video** di spreadsheet (satu baris per video). Bagian "Karya video" muncul otomatis setelah ada baris dengan `tampil` = ya.
- Link YouTube: tempel link biasa, link youtu.be, atau link Shorts di kolom `sumber`. Video Unlisted juga bisa.
- Upload sendiri: simpan file `.mp4` di folder `videos/`, tulis nama filenya (misal `promo.mp4`) di kolom `sumber`. Isi `poster` dengan gambar sampul agar tampil rapi. Untuk video di atas ±50 MB, YouTube lebih disarankan.
- Link Google Drive: pakai link berbagi (Siapa saja yang memiliki link).
- Video vertikal (Reels/Shorts): isi kolom `rasio` dengan 9:16.

Catatan: video YouTube tidak bisa diputar jika `index.html` dibuka langsung dari folder (alamat `file://`). Uji lewat server lokal (`python -m http.server 8000`) atau setelah website online.

## B3. Ikon software

Boleh JPG, PNG, SVG, atau WEBP. Pada tab Software kolom `bentuk`: bulat, kotak (dipotong), atau asli (tidak dipotong, cocok untuk logo transparan).

## C. Publikasikan (gratis)

- Netlify Drop: buka app.netlify.com/drop, seret folder ini. Selesai.
- GitHub Pages: unggah folder ke repository, aktifkan Settings > Pages.

Setelah website online, buka `index.html` dan aktifkan baris `og:image` (ada komentar petunjuk di bagian atas) agar link yang dibagikan menampilkan gambar.

## D. Jika ada masalah

- Data tidak berubah: pastikan akses berbagi sudah "Siapa saja yang memiliki link", nama tab tidak diubah, lalu muat ulang dengan Ctrl+F5.
- Gambar tidak muncul: cek nama file di spreadsheet sama persis dengan file di `images/` (huruf besar/kecil berpengaruh).
- Buka tab Console di browser (F12) untuk melihat pesan `[Portofolio]` yang menjelaskan tab mana yang gagal dimuat.
