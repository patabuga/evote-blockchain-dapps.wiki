## 29 Juni 2025: Mengatasi Konflik Dependensi NPM

**Masalah:** Saat menjalankan `npm install`, muncul error `ERESOLVE` yang menghentikan instalasi.

**Trial and Error:**
1. Mencoba `npm cache clean --force`.
2. Mencoba menghapus `node_modules` dan `package-lock.json`.

**Solusi Akhir:** Menggunakan perintah `npm install --legacy-peer-deps` berhasil menyelesaikan konflik dan melanjutkan instalasi.

---

## 30 Juni 2025: Gagal Terhubung ke Ganache

**Masalah:** Frontend Next.js tidak bisa mengambil data dari smart contract.

**Trial and Error:**
1. Memeriksa apakah Ganache sudah berjalan.
2. Memastikan MetaMask terhubung ke jaringan `Localhost:8545`.
3. Memeriksa konfigurasi `truffle-config.js` untuk alamat jaringan yang benar.

**Solusi Akhir:** Ganache ternyata belum berjalan. Setelah menjalankannya, koneksi berhasil.




## 26 Juni 2025: Inisialisasi Proyek, Pemilihan Arsitektur, dan Kegagalan Awal Integrasi Web3Auth

**Masalah:**

Tahap awal difokuskan pada penyiapan infrastruktur di GCP dan pendefinisian arsitektur proyek. Keputusan awal adalah mengadopsi arsitektur modern yang memisahkan tiga komponen: evote-smart-contract (Truffle), evote-server (Node.js/Express untuk otentikasi), dan evote-frontend (Next.js).

Upaya pertama adalah mengimplementasikan skenario paling canggih: login kustom (NIM + PIC) menggunakan Web3Auth untuk menciptakan UX yang ramah bagi pemula.

Kegagalan Kritis Pertama: Saat mencoba menginstal paket @web3auth/modal ke dalam proyek Next.js yang baru dibuat (npx create-next-app@latest), proses npm install langsung gagal dengan error ERESOLVE: Conflicting Peer Dependency.

**Analisis Mendalam:**

Akar masalahnya adalah konflik versi mayor. create-next-app terbaru menginstal React v19, sementara library @web3auth secara spesifik membutuhkan React v18. Ini adalah konflik fundamental yang tidak bisa diabaikan.

**Penyelesaian/Solusi yang Dicoba (dan Kegagalan Lanjutan):**

Upaya dilakukan untuk men-downgrade React ke v18 secara manual di package.json.

Langkah ini berhasil mengatasi ERESOLVE pada React, namun memicu serangkaian error baru selama proses build, yaitu Buffer is not defined dan process is not defined.

Ini terjadi karena Next.js v14+ tidak lagi menyediakan polyfill untuk modul inti Node.js. Upaya untuk menambahkan ini secara manual melalui next.config.js dan instalasi paket (buffer, process) kembali menimbulkan konflik lain di dalam dependensi webpack. Hari pertama ditutup dengan kesimpulan bahwa pendekatan "tambal sulam" tidak efektif.

## 27 Juni 2025: "Neraka Dependensi" dan Pivot Strategis ke Arsitektur MetaMask-Only

**Masalah:**

Melanjutkan upaya perbaikan dari hari sebelumnya, berbagai kombinasi paket dan konfigurasi dicoba, termasuk menggunakan react-app-rewired dan bahkan menurunkan versi react-scripts (dalam percobaan dengan create-react-app).

Setiap solusi memunculkan error baru, seperti Cannot find module 'ajv/dist/compile/codegen' atau Attempted import error: 'OpenLoginAdapter' is not exported.

Ini adalah bukti konklusif bahwa proyek telah memasuki fase "neraka dependensi" (dependency hell), di mana pohon dependensi menjadi sangat tidak stabil dan tidak dapat diprediksi.

**Analisis Mendalam:**

Disimpulkan bahwa masalah utamanya bukan pada satu baris kode, melainkan pada ketidakcocokan fundamental di seluruh ekosistem antara toolchain frontend yang sangat modern dengan library Web3Auth yang memiliki dependensi yang lebih tua dan kaku.

Risiko untuk terus terjebak dalam masalah infrastruktur ini dinilai terlalu tinggi untuk lingkup dan waktu pengerjaan Tugas Akhir.

**Penyelesaian/Solusi (Pivot Strategis):**

1. Keputusan Kritis: Mengambil keputusan untuk meninggalkan sepenuhnya implementasi Web3Auth untuk prototipe ini.

2. Arsitektur Baru: Beralih ke arsitektur Pola 1 ("Klasik & Stabil") yang hanya menggunakan MetaMask. Ini secara drastis menyederhanakan tumpukan teknologi dan menghilangkan semua sumber konflik dependensi.

3. Fokus Baru: Tujuan diubah dari "login tanpa wallet" menjadi "menciptakan pengalaman login yang superior dengan wallet". Skenario "Connect Wallet sebagai Login" dirancang, lengkap dengan alur onboarding yang jelas untuk pengguna baru.

## 28 Juni 2025: Implementasi Arsitektur Final dan Sinkronisasi Deployment

**Masalah:**

Setelah arsitektur baru diputuskan, langkah selanjutnya adalah implementasi. Proyek evote-client dibangun ulang dari awal dengan Next.js dan package.json yang bersih dan minimalis.

Tantangan baru muncul: sinkronisasi antara frontend dan Ganache. Setelah berhasil login, aplikasi menampilkan error Smart contract tidak ditemukan....

**Analisis Mendalam:**

Masalah ini diidentifikasi sebagai "Stale Deployment" atau "Peta Kedaluwarsa". Frontend masih menggunakan file Election.json dari sesi deployment Ganache yang lama. Setiap kali Ganache di-restart (terutama sebagai layanan systemd), ia menciptakan blockchain baru yang kosong, membuat alamat kontrak yang lama menjadi tidak valid.

Masalah kedua adalah akun Ganache yang selalu berubah setiap restart, membuat pengujian menjadi tidak efisien.

**Penyelesaian/Solusi (Praktik Terbaik Deployment):**

1. Akun Deterministik: File layanan ganache.service di systemd diperbarui dengan menambahkan flag --mnemonic "candy maple...". Ini memastikan Ganache selalu menghasilkan 10 akun yang sama persis setiap kali dimulai. Pengguna (developer) cukup mengimpor frasa ini sekali ke MetaMask.

2. Prosedur Sinkronisasi: Sebuah alur kerja standar ditetapkan. Setiap kali memulai sesi pengembangan baru, developer harus menjalankan urutan berikut:
```bash
truffle migrate --reset di evote-smart-contract.

cp build/contracts/Election.json ../evote-client/src/contracts/.
```

3. Restart server frontend (npm run dev) untuk memastikan ia memuat ABI yang baru.

**Hasil:**

Setelah mengikuti prosedur ini, error "Smart contract tidak ditemukan" berhasil diatasi. Aplikasi berhasil terhubung, mengidentifikasi peran admin, dan menampilkan dashboard yang sesuai.

## 29 Juni 2024: Kegagalan Build Awal: Konflik Dependensi Next.js dengan Library Backend.

**Masalah:**
Setelah menambahkan library untuk interaksi database (knex dan pg) ke dalam proyek Next.js, proses development (npm run dev) gagal total. Terminal menunjukkan serangkaian error Module not found yang berbeda-beda, dimulai dari Can't resolve 'process/browser', kemudian berlanjut ke oracledb, dan pg-query-stream.

**Penyelesaian/Solusi:**
Masalah ini disebabkan oleh cara kerja Webpack 5+ di Next.js yang tidak lagi secara otomatis menyertakan polyfill (tambalan) untuk modul-modul inti Node.js. Karena knex adalah library backend murni, ia memiliki dependensi yang tidak ramah-browser.

1. Percobaan Gagal: Upaya awal menggunakan ProvidePlugin dan alias di webpack.config.js untuk "memaksa" Webpack menyediakan modul process terbukti tidak cukup dan menyebabkan error lanjutan.

2. Solusi Final (Berhasil): Solusi yang benar adalah dengan memberitahu Next.js untuk tidak membundel library backend tersebut saat membangun kode sisi server. Ini dicapai dengan menambahkan konfigurasi berikut pada file client/next.config.js:
```bash
JavaScript

/** @type {import('next').NextConfig} */
const nextConfig = {
  serverExternalPackages: ['knex', 'pg'],
};

module.exports = nextConfig;
```
Langkah ini secara efektif menyelesaikan semua error Module not found yang berkaitan dengan knex dan dependensinya.

## 29 Juni 2024: Kegagalan Koneksi Database Saat Runtime API.

**Masalah:**
Meskipun proses build sudah berhasil, saat frontend memanggil API (misalnya /api/register), server Next.js mengalami crash dengan error Error: SASL: SCRAM-SERVER-FIRST-MESSAGE: client password must be a string. Ini mengindikasikan bahwa process.env.PGPASSWORD nilainya adalah undefined saat API dieksekusi, meskipun sudah didefinisikan di file .env.local.

**Penyelesaian/Solusi:**
Masalah ini terbukti sangat persisten karena adanya konflik antara cara Next.js mengelola environment variables dengan upaya kita untuk memuatnya secara manual.

1. Percobaan Gagal: Beberapa pendekatan, termasuk dotenv di lib/db.js dan preloading di package.json, gagal menyelesaikan masalah ini secara konsisten.

2. Langkah Diagnosis: Kita melakukan hardcoding password di dalam lib/db.js untuk sementara. Langkah ini berhasil, yang membuktikan bahwa kredensial dan koneksi database sudah benar, dan masalahnya murni pada bagaimana variabel lingkungan dibaca.

3. Solusi Final (Berhasil): Setelah memastikan next.config.js sudah benar dengan serverExternalPackages, kita kembali ke pendekatan standar. Kita membersihkan lib/db.js dari semua pemanggilan dotenv manual dan membiarkan Next.js yang menangani pemuatan .env.local. Kesalahan terakhir yang ditemukan adalah adanya tanda kutip (') di sekitar nilai password di file .env.local. Setelah tanda kutip tersebut dihapus, Next.js berhasil memuat variabel dengan benar, dan error koneksi teratasi.

## 30 Juni 2024: Kegagalan Koneksi Database Saat Runtime API.

**Masalah:**

Meskipun build berhasil, pemanggilan API registrasi gagal dengan error SASL: SCRAM-SERVER-FIRST-MESSAGE: client password must be a string. Ini menandakan process.env.PGPASSWORD nilainya undefined saat API dieksekusi.

**Penyelesaian/Solusi:**

Setelah berbagai upaya gagal, ditemukan bahwa penyebabnya adalah kesalahan kecil di file .env.local. Terdapat tanda kutip tunggal (') di sekitar nilai password. Setelah tanda kutip tersebut dihapus, Next.js berhasil memuat variabel lingkungan dengan benar dan koneksi database berhasil.

## 30 Juni 2024: Kegagalan Penambahan Jaringan MetaMask (Kebijakan HTTPS).

**Masalah:**

Pada halaman orientasi, menekan tombol "Tambah Jaringan" memicu error dari MetaMask: Expected an array with at least one valid string HTTPS url 'rpcUrls'. MetaMask menolak penambahan jaringan http:// secara programatik karena alasan keamanan.

**Penyelesaian/Solusi:**

Alur aplikasi diubah. Daripada mencoba menambahkan jaringan secara paksa, pengguna kini diinstruksikan untuk menambahkan jaringan Ganache secara manual ke MetaMask sekali saja. Komponen OnboardingPage.js kemudian disempurnakan untuk secara otomatis mendeteksi jika pengguna sudah berada di jaringan yang benar (Chain ID 1337) dan melanjutkan alur.

## 30 Juni 2024: Alur Login Tidak Jelas dan Menyebabkan Stuck.

**Masalah:**

Admin tidak bisa login karena aplikasi secara otomatis mencoba mengarahkan semua pengguna ke dashboard, menyebabkan race condition dan aplikasi macet di layar "Memuat...". Alur untuk pemilih lama juga menyebabkan error "sudah terdaftar".

**Penyelesaian/Solusi:**

Desain ulang alur login secara total. RegistrationForm.js diubah untuk memiliki dua "pintu masuk" yang jelas: (1) Form validasi NIM/PIC untuk pemilih, yang mengarahkan ke halaman orientasi. (2) Tombol "Login dengan Wallet" khusus untuk admin dan pemilih lama, yang langsung mengarahkan ke dashboard. Ini memisahkan alur dengan bersih.

## 30 Juni 2024: Ketidaksesuaian Network ID Antara Truffle dan Ganache.

**Masalah:**

Aplikasi menampilkan error "Kontrak tidak ter-deploy di jaringan yang terdeteksi". Log truffle migrate menunjukkan Network id yang acak, sementara frontend mengharapkan ID 1337.

**Penyelesaian/Solusi:**

Layanan systemd untuk Ganache di server VM diedit. Flag --networkId 1337 ditambahkan secara eksplisit ke dalam perintah ExecStart. Setelah itu, dilakukan truffle migrate --reset untuk men-deploy ulang kontrak ke jaringan dengan ID yang tetap, menyinkronkan frontend, backend, dan blockchain.

## 30 Juni 2024: Aksi di Portal Admin Tidak Berfungsi.

**Masalah:**

Setelah berhasil login sebagai admin, tombol-tombol di AdminPanel (seperti "Buka Pendaftaran" atau "Tambah Kandidat") tidak dapat diklik atau tidak memberikan respons apa pun.

**Penyelesaian/Solusi:**

Masalah ini disebabkan oleh error JavaScript di dalam komponen yang membuatnya gagal memuat data awal dari smart contract. AdminPanel diperbaiki dengan memastikan semua handler fungsi (handleCreateSession, dll.) terdefinisi, dan logika disabled pada tombol disinkronkan dengan state sessionStatus yang berhasil dimuat.

## 30 Juni 2024: Penyempurnaan Fitur Admin Panel.

**Masalah:**

Fungsionalitas AdminPanel perlu disempurnakan agar bisa digunakan kembali, termasuk kemampuan untuk memilih sesi, dan menampilkan hasil akhir setelah pemilu selesai.

**Penyelesaian/Solusi:**

AdminPanel.js dirombak untuk menyertakan fitur dropdown pemilih sesi. Fungsi pengambilan data diperbarui untuk memuat detail (kandidat, pemilih) berdasarkan sesi yang dipilih. Ditambahkan juga panel "Hasil Akhir Pemilihan" yang hanya akan ditampilkan jika status sesi adalah "Selesai", lengkap dengan ProgressBar untuk visualisasi perolehan suara.


