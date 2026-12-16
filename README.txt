ED SOAP BUILDER — APLIKASI (PWA) UNTUK ANDROID & WINDOWS
=========================================================

Isi paket
- index.html            : aplikasi
- manifest.webmanifest  : nama, ikon, dan warna aplikasi
- sw.js                 : service worker supaya aplikasi bisa dibuka offline
- 5 berkas ikon .png    : icon-192, icon-512, icon-maskable-512, apple-touch-icon, favicon-32

Kode tidak berisi data pasien. Riwayat SOAP hanya tersimpan di perangkat masing-masing.


1. UNGGAH KE GITHUB PAGES (sekali saja, sama seperti Kas Bulanan)
----------------------------------------------------------------
1) Masuk ke github.com dengan akun bruceedbert10.
2) Buat repository baru, misalnya bernama "soap" (Public).
3) Klik "Add file" > "Upload files", lalu seret SEMUA isi paket ini
   (index.html, manifest.webmanifest, sw.js, README.txt, dan kelima berkas .png).
   Klik "Commit changes".
4) Buka Settings > Pages. Di "Build and deployment", pilih:
   Source: Deploy from a branch | Branch: main | Folder: / (root) > Save.
5) Tunggu 1–2 menit. Alamat aplikasi:
   https://bruceedbert10.github.io/soap/


2. PASANG DI ANDROID
--------------------
1) Buka alamat di atas dengan Chrome.
2) Ketuk tombol "Pasang aplikasi" di kepala halaman, atau menu titik tiga >
   "Instal aplikasi" / "Tambahkan ke layar utama".
3) Ikon "SOAP IGD" muncul di layar utama dan terbuka seperti aplikasi biasa.


3. PASANG DI WINDOWS
--------------------
1) Buka alamat di atas dengan Chrome atau Microsoft Edge.
2) Klik tombol "Pasang aplikasi" di kepala halaman, atau ikon pasang di ujung
   kanan kolom alamat (Edge: menu ... > Aplikasi > Instal situs ini sebagai aplikasi).
3) Aplikasi muncul di Start menu, bisa disematkan ke taskbar, dan terbuka di
   jendela sendiri.


4. CATATAN PENTING
------------------
- Setelah dibuka sekali dengan internet, aplikasi bisa dipakai OFFLINE.
- Riwayat SOAP tersimpan terpisah di tiap perangkat. Untuk memindahkan:
  Riwayat > Cadangan & pindah perangkat > Salin cadangan, lalu tempel di
  perangkat lain > Pulihkan dari cadangan.
- Riwayat di versi artifact Claude dan berkas offline lama TIDAK otomatis ikut.
  Pindahkan dengan cara cadangan di atas.
- Tombol "Bagikan ke Keep" membuka menu bagikan Android/Windows.
- Menghapus data situs/browser akan menghapus riwayat. Rutin salin cadangan.


5. MEMPERBARUI APLIKASI
-----------------------
1) Ganti index.html di repository dengan versi baru.
2) Di sw.js, ubah baris  const CACHE='edsoap-v13';  menjadi 'edsoap-v14'
   (naikkan angkanya setiap kali memperbarui).
3) Commit. Aplikasi di perangkat akan memakai versi baru setelah dibuka
   ulang 1–2 kali dengan internet.
