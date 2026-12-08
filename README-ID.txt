KIRONIME — PAKET CLOUDFLARE PAGES

ISI PAKET
- index.html: website Kironime dan fitur episode/offline.
- sw.js: cache app-shell agar halaman dapat dibuka kembali secara offline setelah kunjungan pertama.
- manifest.webmanifest: metadata instalasi PWA.
- _headers: header keamanan dasar Cloudflare Pages.

CARA MENERBITKAN
1. Buat/login akun Cloudflare dengan bantuan orang tua/wali bila diperlukan.
2. Buka Workers & Pages > Create > Pages > Upload assets (Direct Upload).
3. Buat project dengan nama kironime jika nama itu masih tersedia.
4. Unggah isi folder ini (bukan folder luarnya) dan deploy.
5. Cloudflare akan memberi alamat project.pages.dev. Alamat kironime.pages.dev hanya didapat jika nama project kironime tersedia.

FITUR YANG SUDAH ADA
- Daftar anime dan jumlah episode otomatis dari AniList untuk judul yang ada di koleksi.
- Tautan pencarian ke platform streaming resmi.
- Tautan embed Bilibili yang dimasukkan sendiri oleh pengguna.
- Penyimpanan video offline pada perangkat/browser melalui IndexedDB.
- Pemutaran file lokal dan opsi hapus otomatis setelah video selesai diputar.
- Cache halaman utama agar website dapat dibuka lagi saat offline setelah pernah dibuka online.

BATASAN PENTING
- Ini belum mengimpor/mengunduh video otomatis dari banyak situs streaming. Situs streaming umumnya tidak menyediakan URL file langsung; beberapa memblokir unduhan lintas situs (CORS), dan sebagian video dilindungi DRM atau hanya boleh ditonton di aplikasinya.
- Unduh hanya file video yang kamu miliki atau yang secara jelas mengizinkan pengunduhan. Jangan mencoba melewati login, DRM, paywall, iklan, atau pembatasan platform.
- Untuk URL unduhan, masukkan URL file MP4/WebM langsung yang mengizinkan CORS. Jika gagal, gunakan pemilih file untuk menyimpan file video yang sudah kamu miliki.
- File disimpan pada perangkat/browser masing-masing, bukan server Kironime. Browser dapat membatasi atau menghapus data situs saat ruang penyimpanan menipis atau data situs dibersihkan. Jangan anggap ini arsip permanen.
- Penghapusan otomatis berjalan setelah video lokal mencapai event selesai (ended). Video streaming iframe tidak dapat dipantau atau dihapus oleh Kironime.
- Target 720p dan ukuran 25 MB/60 MB belum dipaksakan oleh paket ini. Kompresi/transcoding memerlukan pipeline FFmpeg/server terpisah dan kualitas/ukuran bergantung durasi serta sumber.
- Fitur Google sign-in pada file ini masih berupa uji antarmuka; autentikasi produksi membutuhkan konfigurasi OAuth dan backend yang aman.

PENGUJIAN
- JavaScript diperiksa dengan node --check.
- Belum diuji pada domain Cloudflare yang sudah diterbitkan atau dengan video sumber nyata.
