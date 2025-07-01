# 25 Juni 2025

# 26 Juni 2025

# 27 Juni 2025

# 28 Juni 2025

# 29 Juni 2025

# 30 Juni 2025

# 1 Juli 2025

Log Pengembangan dan Troubleshooting dApp E-Voting (1 Juli 2025)
Tanggal Pembahasan: 1 Juli 2025

Topik Permasalahan:
Kegagalan API active-session-info Akibat Kolom Tidak Ditemukan.

Analisis Penyebab:
Setelah berhasil memperbaiki error Container is not defined di AdminPanel, muncul error baru dari sisi server. Log menunjukkan GET /api/public/active-session-info 500 dengan pesan dari PostgreSQL: column "is_active" does not exist]. Ini membuktikan bahwa logika aplikasi telah diperbarui untuk mencari sesi aktif, tetapi skema database di server belum diperbarui untuk menyertakan kolom is_active tersebut.

Penyelesaian:
Masalah ini diselesaikan dengan membuat dan menjalankan file migrasi Knex baru (add_is_active_to_sessions.js) yang secara spesifik menambahkan kolom is_active dengan tipe boolean dan nilai default false ke dalam tabel sesi_pemilihan. Setelah menjalankan npx knex migrate:latest, skema database menjadi sinkron dengan logika API, dan error 500 teratasi.

Tanggal Pembahasan: 1 Juli 2025

Topik Permasalahan:
Inkonsistensi Status Migrasi Knex.

Masalah:
Saat mencoba menjalankan migrasi baru (add_is_active_to_sessions.js), Knex melaporkan migration failed with error: ... column "is_active" of relation "sesi_pemilihan" already exists. Namun, saat mencoba migrate:down, ia melaporkan column "is_active" of relation "sesi_pemilihan" does not exist. Ini menunjukkan adanya inkonsistensi antara catatan migrasi Knex dengan kondisi database yang sebenarnya.

Penyelesaian:
Ini diatasi dengan memperbaiki catatan migrasi secara manual.

Hapus Catatan Gagal: Menjalankan DELETE FROM knex_migrations WHERE name = '..._add_is_active_to_sessions.js'; di psql untuk menghapus catatan yang "tersangkut".

Jalankan Ulang Migrasi: Menjalankan kembali npx knex migrate:latest. Namun, ini kembali memunculkan error "already exists".

Solusi Final (Berhasil): Disimpulkan bahwa kolom memang sudah ada, tetapi catatannya yang hilang. Solusinya adalah dengan menambahkan catatan migrasi secara manual ke dalam tabel knex_migrations menggunakan perintah INSERT INTO knex_migrations (...) VALUES (...). Setelah ini, menjalankan npx knex migrate:latest menghasilkan pesan "Already up to date", menandakan database dan catatan Knex telah sinkron sepenuhnya.

Tanggal Pembahasan: 1 Juli 2025

Topik Permasalahan:
Kegagalan API create-session Akibat Pelanggaran Not-Null Constraint.

Masalah:
Saat mencoba membuat sesi baru dari AdminPanel, API /api/admin/sessions gagal dengan error null value in column "id" of relation "sesi_pemilihan" violates not-null constraint.

Analisis Penyebab:
Masalah ini terjadi setelah kita mengubah skema tabel sesi_pemilihan agar kolom id tidak lagi auto-increment (untuk sinkronisasi dengan smart contract). Namun, kode di dalam API create-session belum diperbarui untuk menyediakan nilai id secara manual saat melakukan INSERT ke database.

Penyelesaian:
Logika di dalam fungsi POST pada client/src/app/api/admin/sessions/route.js diperbaiki. Alurnya diubah menjadi:

Memanggil fungsi mulaiSesiBaru() di smart contract terlebih dahulu.

Mengambil ID sesi yang baru saja dibuat dari smart contract (totalSesi).

Menggunakan ID on-chain tersebut secara eksplisit saat melakukan INSERT ke database, sehingga menyelesaikan masalah not-null constraint.

Tanggal Pembahasan: 1 Juli 2025

Topik Permasalahan:
Kegagalan API add-candidate Akibat Nama Kolom Tidak Sesuai.

Masalah:
Saat mencoba menambahkan kandidat dari AdminPanel, API /api/admin/add-candidate gagal dengan error column "nama" of relation "kandidat" does not exist.

Analisis Penyebab:
Terjadi ketidakcocokan antara kode API dan skema database. API mencoba memasukkan data ke kolom bernama nama, sementara di dalam skema database yang telah kita buat (berdasarkan Tabel-Database.txt), kolom tersebut seharusnya bernama nama_kandidat.

Penyelesaian:
Solusinya adalah dengan memperbaiki satu baris di dalam file client/src/app/api/admin/add-candidate/route.js. Perintah db('kandidat').insert(...) diubah agar menggunakan nama kolom yang benar: { ..., nama_kandidat: candidateName }.

Tanggal Pembahasan: 1 Juli 2025

Topik Permasalahan:
Alur Pengguna Lama Rusak: Terblokir di Halaman Orientasi.

Masalah:
Pengguna yang sudah pernah mendaftar dan menautkan wallet akan mengalami error 409 (Conflict) saat mencoba menyelesaikan halaman orientasi, karena API link-wallet menolak data duplikat. Ini membuat mereka tidak bisa masuk ke portal voting.

Penyelesaian:
Alur orientasi dibuat lebih cerdas.

API /api/check-registration dibuat untuk memeriksa apakah seorang NIM sudah terdaftar di sesi aktif.

OnboardingPage.js disempurnakan dengan useEffect untuk memanggil API tersebut.

Jika pengguna terdeteksi sudah terdaftar, UI akan menampilkan status "Registrasi Selesai" dan menonaktifkan tombol registrasi ulang, mencegah terjadinya error 409 dan memungkinkan pengguna untuk langsung menunggu otorisasi admin.


(25 Juni 2025, Perbandingan Proposal, Revisi Kerangka Kerja Penelitian, Perbandingan proposal awal dan revisi)

Topik Permasalahan: Proposal penelitian awal untuk dApp E-Voting dianggap terlalu umum, kurang spesifik secara teknis, dan tidak mengatasi masalah inti dalam konteks pemilihan mahasiswa (PEMIRA), yaitu krisis kepercayaan dan hambatan partisipasi.

Analisis Penyebab: Proposal awal tidak memiliki detail teknis yang mendalam. Arsitektur konseptual, proses registrasi manual, privasi pemilih lemah (menautkan NIM ke wallet), tidak ada solusi skalabilitas, dan metodologi pengujian yang dangkal.

Penyelesaian: Melakukan revisi total pada kerangka kerja. Solusi yang diajukan adalah arsitektur multi-lapis modern, penggunaan identitas terdesentralisasi (DID/VC) untuk registrasi anti-Serangan Sybil, implementasi Zero-Knowledge Proofs (zk-SNARKs) untuk anonimitas suara, dan rekomendasi penggunaan Layer-2 (Arbitrum) untuk skalabilitas dan efisiensi biaya. Laporan perbandingan dibuat untuk menyoroti peningkatan ini.

(27 Juni 2025, Analisis Kegagalan Proyek, "Neraka Dependensi" pada Frontend)

Topik Permasalahan: Proyek frontend (evote-frontend) mengalami serangkaian kegagalan build yang terus-menerus dan tidak dapat diselesaikan, seperti error ERESOLVE, react-scripts not found, dan Buffer not defined, meskipun kode komponen secara logika sudah benar.

Analisis Penyebab: Analisis mendalam menyimpulkan masalah utamanya adalah "Neraka Dependensi" (Dependency Hell). Ini disebabkan oleh konflik fundamental antara versi paket-paket utama:

Konflik React: Proyek Next.js baru menginstal React v19, sementara dependensi kunci (@web3auth/modal) secara spesifik membutuhkan React v18.

Konflik Alat Build: Upaya untuk menggunakan create-react-app versi lama demi mendapatkan polyfill Buffer bertabrakan dengan kebutuhan paket lain akan versi TypeScript yang lebih baru.

Lingkungan Tidak Stabil: Konflik ini menyebabkan npm gagal membangun pohon dependensi yang valid, sehingga paket-paket penting tidak terinstal dengan benar.

Penyelesaian: Menghentikan upaya "menambal" dan mengadopsi strategi "membangun ulang di atas fondasi yang stabil". Rencana aksi final dibuat: menghapus total direktori evote-frontend, lalu membuat ulang proyek Next.js dengan mendefinisikan secara manual versi paket yang terbukti kompatibel dalam package.json (React 18.2.0, Next 14.2.5, Web3Auth ^8.6.2) untuk memastikan lingkungan build yang bersih dan stabil.

(30 Juni 2025, Analisis Ketidaksinkronan Pembahasan, Refleksi Proses Kolaborasi)

Topik Permasalahan: Terjadi beberapa kali ketidaksinkronan dalam pembahasan, di mana solusi yang diberikan tidak sesuai dengan kemajuan terakhir yang telah dicapai, menyebabkan kebingungan dan pengerjaan ulang.

Analisis Penyebab:

Kompleksitas Proyek & Efek Domino: Perbaikan di satu area (misalnya, konfigurasi next.config.js) secara tidak terduga menyebabkan masalah di area lain (koneksi database), membuat fokus beralih dan melupakan gambaran besar.

Keterbatasan "Memori" Kontekstual: Setelah melalui banyak iterasi troubleshooting, fokus terkadang "reset" ke solusi yang lebih sederhana dari sesi sebelumnya, melupakan versi final yang lebih kompleks yang telah disetujui.

Asumsi vs. Klarifikasi: Membuat asumsi tentang penyebab masalah tanpa meminta klarifikasi atau hipotesis dari pengguna (yang memiliki konteks pengujian langsung) menyebabkan solusi yang kurang tepat.

Penyelesaian: Menetapkan komitmen untuk proses kolaborasi yang lebih baik:

Selalu merujuk pada versi kode dan alur terakhir yang disetujui sebagai "sumber kebenaran".

Selalu memberikan isi file kode secara utuh untuk menghindari ambiguitas.

Untuk perubahan besar, menjabarkan rencana terlebih dahulu dan meminta persetujuan sebelum memberikan kode.


26 Juni 2025
Topik Permasalahan:
Inisialisasi Proyek, Pemilihan Arsitektur, dan Kegagalan Awal Integrasi Web3Auth.

Masalah:

Tahap awal difokuskan pada penyiapan infrastruktur di GCP dan pendefinisian arsitektur proyek. Keputusan awal adalah mengadopsi arsitektur modern yang memisahkan tiga komponen: evote-smart-contract (Truffle), evote-server (Node.js/Express untuk otentikasi), dan evote-frontend (Next.js).

Upaya pertama adalah mengimplementasikan skenario paling canggih: login kustom (NIM + PIC) menggunakan Web3Auth untuk menciptakan UX yang ramah bagi pemula.

Kegagalan Kritis Pertama: Saat mencoba menginstal paket @web3auth/modal ke dalam proyek Next.js yang baru dibuat (npx create-next-app@latest), proses npm install langsung gagal dengan error ERESOLVE: Conflicting Peer Dependency.

Analisis Penyebab:

Akar masalahnya adalah konflik versi mayor. create-next-app terbaru menginstal React v19, sementara library @web3auth secara spesifik membutuhkan React v18. npm tidak dapat memenuhi kedua permintaan yang saling bertentangan ini, menyebabkan kebuntuan.

Penyelesaian/Solusi:

Upaya awal adalah men-downgrade React ke v18 secara manual di package.json.

Langkah ini berhasil mengatasi ERESOLVE pada React, namun memicu serangkaian error baru selama proses build, yaitu Buffer is not defined dan process is not defined. Ini terjadi karena Next.js v14+ tidak lagi secara otomatis menyediakan polyfill untuk modul-modul inti Node.js.

Pendekatan "tambal sulam" dengan menambahkan polyfill secara manual melalui next.config.js kembali menimbulkan konflik lain di dalam dependensi webpack. Hari pertama ditutup dengan kesimpulan bahwa pendekatan ini tidak efektif.

27 Juni 2025
Topik Permasalahan:
"Neraka Dependensi" (Dependency Hell) dan Pivot Strategis ke Arsitektur MetaMask-Only.

Masalah:

Melanjutkan upaya perbaikan dari hari sebelumnya, berbagai kombinasi paket dan konfigurasi dicoba, termasuk menggunakan react-app-rewired dan bahkan menurunkan versi react-scripts.

Setiap solusi memunculkan error baru yang berbeda, seperti Cannot find module 'ajv/dist/compile/codegen', Attempted import error: 'OpenLoginAdapter' is not exported, dan WalletInitializationError: privateKeyProvider is required.

Ini adalah bukti konklusif bahwa proyek telah memasuki fase "neraka dependensi", di mana pohon dependensi menjadi sangat tidak stabil dan tidak dapat diprediksi.

Analisis Penyebab:

Masalah utamanya bukan pada satu baris kode, melainkan pada ketidakcocokan fundamental di seluruh ekosistem antara toolchain frontend yang sangat modern dengan library Web3Auth yang memiliki dependensi yang lebih tua dan kaku. Setiap upaya perbaikan hanya mengungkap ketidakstabilan di bagian lain.

Penyelesaian/Solusi (Pivot Strategis):

Keputusan Kritis: Mengambil keputusan untuk meninggalkan sepenuhnya implementasi Web3Auth untuk prototipe ini karena risiko dan kompleksitas teknisnya terlalu tinggi untuk lingkup proyek Tugas Akhir.

Arsitektur Baru: Beralih ke arsitektur Pola 1 ("Klasik & Stabil") yang hanya menggunakan MetaMask. Ini secara drastis menyederhanakan tumpukan teknologi dan menghilangkan semua sumber konflik dependensi.

Fokus Baru: Tujuan diubah dari "login tanpa wallet" menjadi "menciptakan pengalaman login yang superior dengan wallet". Skenario "Connect Wallet sebagai Proses Login" dirancang, lengkap dengan alur onboarding yang jelas untuk pengguna baru.

28 Juni 2025
Topik Permasalahan:
Implementasi Arsitektur Final dan Sinkronisasi Deployment.

Masalah:

Setelah arsitektur baru diputuskan, implementasi dimulai dengan membangun ulang evote-frontend menggunakan Next.js dan fondasi yang bersih.

Tantangan baru muncul saat pengujian: aplikasi menampilkan pesan Smart contract tidak ditemukan... meskipun MetaMask menunjukkan saldo ETH yang benar.

Masalah kedua yang teridentifikasi adalah akun Ganache yang selalu berubah setiap kali VM restart, yang membuat pengujian menjadi tidak efisien.

Analisis Penyebab:

"Stale Deployment" / "Peta Kedaluwarsa": Error "Smart contract tidak ditemukan" terjadi karena frontend masih menggunakan file Election.json dari sesi deployment Ganache yang lama. Setiap kali Ganache di-restart, ia menciptakan blockchain baru yang kosong, membuat alamat kontrak yang lama menjadi tidak valid.

Akun Tidak Deterministik: Ditemukan bahwa flag --db pada Ganache hanya menyimpan state blockchain, bukan akun. Secara default, Ganache selalu membuat set akun acak yang baru setiap kali dimulai.

Penyelesaian/Solusi (Praktik Terbaik Deployment):

Akun Deterministik: File layanan ganache.service di systemd diperbarui. Path absolut ke ganache (/usr/local/bin/ganache) digunakan pada baris ExecStart= untuk memperbaiki error Failed to locate executable. Flag --mnemonic "candy maple..." ditambahkan ke perintah ExecStart=. Ini memaksa Ganache untuk selalu menghasilkan set 10 akun yang sama persis setiap kali dimulai. Pengguna (developer) cukup mengimpor frasa ini sekali ke MetaMask.

Prosedur Sinkronisasi: Sebuah alur kerja standar ditetapkan. Setiap kali memulai sesi pengembangan baru (atau setelah Ganache restart), developer wajib menjalankan urutan berikut:

truffle migrate --reset di evote-smart-contract.

cp build/contracts/Election.json ../evote-client/src/contracts/.

Restart server frontend (npm run dev) untuk memastikan ia memuat ABI yang baru.

Hasil: Setelah mengikuti prosedur ini, semua error koneksi dan sinkronisasi berhasil diatasi. Aplikasi berhasil terhubung, mengidentifikasi peran admin, dan menampilkan dashboard yang sesuai, menandakan prototipe telah berfungsi penuh.


(2 Juli 2025, Masalah Koneksi SSH di VS Code, Permission Denied (publickey))

Topik Permasalahan:
Pengguna tidak dapat terhubung ke server remote (evote-prototype.us-central1-a.awesome-aspect-464008-h0) menggunakan ekstensi Remote-SSH di Visual Studio Code. Log menunjukkan eror yang jelas: egipatabuga@35.226.150.158: Permission denied (publickey).

Analisis Penyebab:
Eror ini secara spesifik menunjukkan bahwa server SSH menolak upaya koneksi karena kegagalan otentikasi kunci publik. Server dikonfigurasi untuk hanya menerima koneksi yang diautentikasi dengan pasangan kunci SSH, bukan dengan kata sandi. Kegagalan terjadi karena kunci publik (.pub) yang sesuai dengan kunci privat yang digunakan oleh klien (komputer pengguna) tidak ditemukan di dalam file ~/.ssh/authorized_keys pada akun pengguna egipatabuga di server. Penyebabnya bisa karena kunci belum dibuat, kunci publik belum disalin ke server, atau VS Code tidak dikonfigurasi untuk menggunakan file kunci privat yang benar.

Penyelesaian:
Solusi dilakukan melalui serangkaian langkah terstruktur menggunakan PowerShell di Windows:

Membuat Kunci SSH: Pengguna diminta untuk memeriksa keberadaan kunci SSH di ~/.ssh/. Jika tidak ada, pengguna dipandu untuk membuat pasangan kunci RSA 4096-bit baru dengan perintah ssh-keygen -t rsa -b 4096.

Menyalin Kunci Publik: Kunci publik yang baru dibuat (id_rsa.pub) kemudian ditampilkan isinya menggunakan Get-Content ~/.ssh/id_rsa.pub dan disalin ke clipboard.

Menambahkan Kunci ke Server: Pengguna harus masuk ke server (melalui konsol GCP atau metode lain) dan menempelkan kunci publik yang telah disalin ke dalam file ~/.ssh/authorized_keys.

Memperbaiki Hak Akses Server: Untuk memastikan keamanan dan fungsi, hak akses pada direktori dan file di server diatur dengan benar menggunakan chmod 700 ~/.ssh dan chmod 600 ~/.ssh/authorized_keys.

Konfigurasi VS Code: Membuat atau mengubah file ~/.ssh/config di komputer lokal untuk menyederhanakan koneksi. Sebuah host alias dibuat yang mendefinisikan HostName (IP server), User (nama pengguna), dan yang terpenting, IdentityFile (path menuju kunci privat id_rsa).

Menghubungkan Kembali: Setelah konfigurasi disimpan, pengguna dapat dengan mudah terhubung dari VS Code dengan memilih alias host yang baru dibuat dari menu "Remote-SSH: Connect to Host...".




Topik 1
Tanggal Pembahasan: 2025-06-25

Topik Permasalahan: Gagal koneksi SSH dari VS Code Remote-SSH ke VM GCP dengan error "Connection timed out".

Analisis Penyebab:

Paling Umum: Aturan firewall di GCP memblokir port 22 (SSH).

VM mungkin belum berjalan.

Alamat IP eksternal VM mungkin tidak sesuai atau telah berubah.

Firewall lokal di komputer pengguna memblokir koneksi keluar.

Penyelesaian: Memastikan VM berjalan di GCP Console, memeriksa dan membuat/mengubah aturan firewall di GCP untuk mengizinkan tcp:22 dari 0.0.0.0/0 atau IP spesifik, memverifikasi alamat IP eksternal VM, dan mencoba koneksi SSH dari terminal lokal untuk mengisolasi masalah.

Topik 2
Tanggal Pembahasan: 2025-06-26

Topik Permasalahan: Mengubah hak akses folder dari root ke user di VM Debian GCP.

Analisis Penyebab: Folder dimiliki oleh root secara default atau setelah proses instalasi/eksekusi tertentu, sehingga pengguna non-root tidak memiliki izin untuk memodifikasi atau mengaksesnya secara penuh.

Penyelesaian: Menggunakan perintah sudo chown -R user:user /path/to/folder untuk mengubah kepemilikan folder dan isinya ke pengguna yang diinginkan. Opsional, menggunakan sudo chmod -R 755 /path/to/folder untuk mengatur izin baca, tulis, dan eksekusi yang sesuai.

Topik 3
Tanggal Pembahasan: 2025-06-26

Topik Permasalahan: Penjelasan spesifik setiap direktori file beserta coding dan penjelasan program untuk proyek website vote berbasis blockchain.

Analisis Penyebab: Kebutuhan akan pemahaman mendalam tentang struktur proyek, fungsi smart contract, dan interaksi frontend.

Penyelesaian: Memberikan penjelasan detail tentang struktur direktori proyek (Backend: contracts/Election.sol, migrations/1_deploy_contracts.js, truffle-config.js; Frontend: client/src/web3.js, client/src/App.js, client/src/components/AdminPanel.js, client/src/components/VoterPanel.js), beserta contoh kode dan penjelasannya untuk setiap file.

Topik 4
Tanggal Pembahasan: 2025-06-27

Topik Permasalahan: Konfigurasi Git di VS Code dengan GitHub jika repositori sudah ada isi.

Analisis Penyebab: Kebutuhan untuk mengintegrasikan alur kerja Git (kloning, commit, push, pull) langsung dari VS Code saat bekerja dengan repositori yang sudah ada.

Penyelesaian: Memberikan langkah-langkah untuk mengkloning repositori dari GitHub ke VM, membuka proyek di VS Code melalui Remote-SSH, dan menggunakan fitur Source Control VS Code untuk melakukan operasi Git.

Topik 5
Tanggal Pembahasan: 2025-06-27

Topik Permasalahan: Cara melakukan audit keamanan untuk website vote berbasis blockchain.

Analisis Penyebab: Kebutuhan untuk memastikan keamanan smart contract, aplikasi web (frontend), dan interaksi keduanya dalam konteks sistem pemungutan suara.

Penyelesaian: Memberikan panduan audit yang mencakup audit smart contract (praktik terbaik, alat otomatis seperti Slither, Echidna, Mythril), audit aplikasi web (Next.js), dan audit khusus untuk sistem pemilihan umum (verifikasi universal, privasi suara, auditabilitas, kontrol akses, integritas node).

Topik 6
Tanggal Pembahasan: 2025-06-28

Topik Permasalahan: Struktur direktori proyek website vote berbasis blockchain yang direkomendasikan dengan pendekatan Next.js app/ directory.

Analisis Penyebab: Kebutuhan untuk struktur proyek yang bersih, skalabel, dan memanfaatkan fitur Next.js App Router (Server Components vs. Client Components).

Penyelesaian: Memberikan struktur direktori yang direkomendasikan (client/src/app, components, contexts, hooks, lib, contracts) dengan penjelasan detail mengenai tujuan dan alasan di balik setiap folder, serta bagaimana memisahkan Server Components dan Client Components.

Topika 7
Tanggal Pembahasan: 2025-07-01

Topik Permasalahan: Konfirmasi apakah file .sol ditulis dengan bahasa Dart.

Analisis Penyebab: Kesalahpahaman mengenai ekstensi file .sol dan hubungannya dengan bahasa pemrograman.

Penyelesaian: Penjelasan bahwa file .sol ditulis dengan bahasa Solidity, bukan Dart. Solidity digunakan untuk smart contract di blockchain (misalnya Ethereum), sedangkan Dart digunakan untuk pengembangan aplikasi dengan Flutter.

Topik 8
Tanggal Pembahasan: 2025-07-01

Topik Permasalahan: VS Code tidak mendeteksi Solidity.

Analisis Penyebab: Ekstensi (extension) Solidity belum terinstal atau tidak terkonfigurasi dengan benar di VS Code.

Penyelesaian: Menginstal ekstensi "Solidity" oleh Juan Blanco dari VS Code Extensions Marketplace. Disarankan juga untuk menginstal ekstensi tambahan seperti "Hardhat for Visual Studio Code" dan mengintegrasikan Prettier dengan prettier-plugin-solidity untuk formatting kode.


(1 Juli 2025, Konfigurasi Domain Utama dan Subdomain di GCP)

Topik Permasalahan: Pengaturan domain utama dan subdomain yang mengarah ke dua VM berbeda di GCP, dengan domain dari IDCloudHost.

Analisis Penyebab: Membutuhkan alokasi IP statis untuk VM, konfigurasi DNS A Record dan CNAME Record yang tepat di IDCloudHost, serta penyesuaian konfigurasi web server (Nginx/Apache) pada masing-masing VM. Firewall GCP juga harus mengizinkan lalu lintas web.

Penyelesaian:

Mempromosikan IP Efemeral VM menjadi IP Statis di GCP (VPC network > IP addresses).

Menambahkan Record A (untuk domain utama dan subdomain) serta Record CNAME (untuk www) di panel DNS IDCloudHost, mengarahkan ke IP statis VM yang sesuai.

Mengkonfigurasi virtual host (Apache) atau server block (Nginx) pada setiap VM untuk merespons domain/subdomain yang benar.

Memastikan aturan firewall di GCP mengizinkan lalu lintas HTTP (port 80) dan HTTPS (port 443).

(1 Juli 2025, Implementasi DNS Management di VM Sendiri)

Topik Permasalahan: Kemungkinan menjalankan server DNS kustom di dalam VM.

Analisis Penyebab: Secara teknis dimungkinkan dengan menginstal perangkat lunak server DNS seperti BIND, namun ini menambah kompleksitas administrasi sistem.

Penyelesaian: Dijelaskan alur kerja umum: instal BIND, konfigurasikan zone files untuk domain, dan ubah nameserver domain di penyedia (IDCloudHost) untuk menunjuk ke IP VM sebagai nameserver. Ditekankan bahwa ini membutuhkan pengetahuan teknis lebih dan bahwa DNS hosting provider umumnya lebih mudah dikelola.

(1 Juli 2025, Instalasi Ganache CLI di VM)

Topik Permasalahan: Prosedur instalasi Ganache di lingkungan VM (tanpa GUI).

Analisis Penyebab: Ganache GUI tidak cocok untuk VM tanpa antarmuka grafis; Ganache CLI adalah pilihan yang tepat karena merupakan aplikasi command-line. Ganache CLI adalah paket npm, sehingga memerlukan Node.js dan npm sebagai prasyarat. Secara default, Ganache CLI hanya mendengarkan koneksi di localhost.

Penyelesaian:

Menginstal Node.js dan npm di VM menggunakan repositori NodeSource (curl ... | sudo -E bash -, diikuti sudo apt-get install -y nodejs).

Menginstal Ganache CLI secara global: sudo npm install -g ganache.

Menjalankan Ganache CLI dengan opsi --host 0.0.0.0 agar dapat diakses dari IP publik VM: ganache --host 0.0.0.0.

Membuka port 8545 di aturan firewall GCP untuk mengizinkan koneksi RPC masuk.

(1 Juli 2025, Memverifikasi Output Ganache CLI yang Berjalan)

Topik Permasalahan: Memahami informasi yang ditampilkan oleh Ganache CLI saat berhasil berjalan.

Analisis Penyebab: Pengguna perlu mengonfirmasi bahwa Ganache telah memulai blockchain pribadinya dengan benar dan siap untuk berinteraksi.

Penyelesaian: Menjelaskan elemen-elemen kunci dari output Ganache: versi, daftar 10 akun yang tersedia (masing-masing 1000 ETH), kunci privat yang sesuai, mnemonic, Gas Price, Block Gas Limit, Chain ID (default 1337), dan yang terpenting, baris RPC Listening on 0.0.0.0:8545 yang menandakan Ganache mendengarkan koneksi eksternal.

(1 Juli 2025, Verifikasi Output Truffle Migrate yang Sukses)

Topik Permasalahan: Menginterpretasikan log dari truffle migrate setelah deployment kontrak berhasil.

Analisis Penyebab: Pengguna berhasil menjalankan truffle migrate dan ingin memahami detail deployment.

Penyelesaian: Menjelaskan setiap detail penting dalam log: konfirmasi kompilasi, nama jaringan (development), Network ID, transaction hash dari deployment, contract address (alamat kontrak yang di-deploy di blockchain), nomor blok, akun yang digunakan untuk deployment, saldo sisa akun, gas yang digunakan, harga gas, dan total biaya deployment.

(1 Juli 2025, Kebutuhan MetaMask dalam Pengembangan DApp)

Topik Permasalahan: Apakah ekstensi browser MetaMask diperlukan dalam siklus pengembangan DApp dengan Ganache dan Truffle.

Analisis Penyebab: MetaMask berfungsi sebagai interface dompet yang menyuntikkan objek window.ethereum ke browser, memungkinkan frontend DApp berinteraksi dengan blockchain dan mengelola identitas (akun) pengguna.

Penyelesaian: Dijelaskan peran penting MetaMask sebagai jembatan antara frontend DApp dan blockchain Ganache. Diberikan panduan untuk mengkonfigurasi MetaMask: menginstal ekstensi, menambahkan jaringan kustom baru (dengan RPC URL VM dan Chain ID Ganache), dan mengimpor akun uji coba dari Ganache menggunakan kunci privat.

(1 Juli 2025, Pemecahan Masalah Koneksi MetaMask ke Ganache)

Topik Permasalahan: MetaMask tidak dapat terhubung ke Ganache yang berjalan di VM.

Analisis Penyebab: Ini adalah masalah konektivitas umum. Penyebab utama meliputi: Ganache tidak mendengarkan pada alamat yang dapat diakses eksternal (tidak menggunakan --host 0.0.0.0), port 8545 diblokir oleh firewall GCP atau firewall lokal VM (misalnya UFW), atau kesalahan konfigurasi RPC URL/Chain ID di MetaMask.

Skenario-skenario Kegagalan yang Dicoba:

Skenario Gagal 1: Ganache dijalankan tanpa --host 0.0.0.0. Hasilnya, Ganache hanya dapat diakses dari dalam VM.

Skenario Gagal 2: Firewall GCP tidak memiliki aturan untuk port 8545. Hasilnya, koneksi dari luar VM diblokir.

Skenario Gagal 3: RPC URL di MetaMask salah (misalnya, masih localhost). Hasilnya, MetaMask mencoba terhubung ke alamat yang salah.

Penyelesaian:

Verifikasi Ganache berjalan dengan ganache --host 0.0.0.0.

Pastikan port 8545 terbuka di aturan firewall GCP (VPC network > Firewall).

Cek dan koreksi RPC URL (http://[IP_PUBLIK_VM_ANDA]:8545) dan Chain ID di konfigurasi jaringan kustom MetaMask.

Gunakan curl dari komputer lokal (curl -X POST ... http://[IP_PUBLIK_VM_ANDA]:8545) sebagai alat diagnostik untuk menguji konektivitas RPC secara langsung.

(1 Juli 2025, Error Berulang: Deployment Gagal karena Dana Tidak Cukup (insufficient funds))

Topik Permasalahan: Masalah insufficient funds terus muncul meskipun telah dilakukan truffle migrate --reset sebelumnya.

Analisis Penyebab: Ini mengindikasikan bahwa Truffle masih gagal terhubung ke sesi Ganache yang aktif dengan akun berdana. Kemungkinan besar disebabkan oleh beberapa proses Ganache yang berjalan (satu aktif, yang lain mengunci atau membuat Truffle terhubung ke blockchain yang salah/kosong), atau file lock yang persisten.

Skenario-skenario Kegagalan yang Dicoba:

Skenario Gagal 1: Menjalankan truffle migrate --reset saat ada dua proses Ganache yang berjalan atau satu proses Ganache yang crash dan meninggalkan file lock. Hasilnya, Truffle terhubung ke instance Ganache yang salah atau tidak berdana.

Penyelesaian:

Hentikan Semua Proses Ganache: Lakukan pembersihan total. Gunakan ps aux | grep ganache untuk mengidentifikasi dan kill [PID] untuk menghentikan setiap proses Ganache, termasuk sesi tmux jika Ganache dijalankan di dalamnya.

Hapus File Lock Secara Paksa: sudo rm -f /srv/evote-backend/ganache-db/LOCK untuk membersihkan mutex yang tertinggal dari proses yang crash.

Bersihkan Artefak Truffle: rm -rf build/ untuk memastikan Truffle mengkompilasi dan membuat ulang artifacts dari awal.

Mulai Ulang Ganache di Sesi tmux yang Baru: tmux new-session -s ganache_live diikuti ganache --host 0.0.0.0 di dalam sesi tmux. Verifikasi bahwa daftar akun dengan 1000 ETH muncul di log. Setelah itu, detach (Ctrl + B, D).

Jalankan truffle migrate --reset: Dari terminal utama (di luar sesi tmux), jalankan kembali perintah ini. Truffle sekarang akan terhubung ke Ganache yang baru dan bersih, menggunakan akun yang berdana.

(1 Juli 2025, Konfigurasi Automasi Ganache dengan Systemd)

Topik Permasalahan: Bagaimana mengkonfigurasi Ganache agar secara otomatis memulai saat VM dihidupkan ulang atau di-restart.

Analisis Penyebab: Kebutuhan untuk stabilitas lingkungan pengembangan dan menghindari human error dalam menjalankan Ganache secara manual setiap kali VM dinyalakan. Systemd adalah pengelola layanan standar di Linux.

Penyelesaian:

Membuat File Service Systemd: sudo nano /etc/systemd/system/ganache.service.

Mengisi File Service: Menyediakan kode konfigurasi ([Unit], [Service], [Install]) yang mendefinisikan cara Ganache berjalan, termasuk ExecStart (perintah awal), User dan Group (pengguna yang menjalankan), WorkingDirectory, dan Restart=always (untuk auto-restart jika crash).

Mengaktifkan dan Memuat Ulang Systemd: sudo systemctl daemon-reload (memuat ulang konfigurasi) dan sudo systemctl enable ganache.service (mengaktifkan service saat boot).

Memulai Service: sudo systemctl start ganache.service (memulai service tanpa reboot).

Verifikasi Status: sudo systemctl status ganache.service untuk memastikan Active: active (running).

(1 Juli 2025, Melihat Proses Latar Belakang Ganache (Systemd))

Topik Permasalahan: Bagaimana memeriksa status dan melihat log Ganache setelah diotomatisasi dengan Systemd (berjalan di latar belakang).

Analisis Penyebab: Proses background tidak mencetak output ke terminal SSH secara langsung.

Penyelesaian:

Melihat Status Umum: sudo systemctl status ganache.service (untuk status active (running)).

Melihat Log Lengkap: sudo journalctl -u ganache.service (untuk semua log layanan, termasuk startup).

Melihat Log Terbaru: sudo journalctl -u ganache.service -e.

Melihat Log Real-time: sudo journalctl -u ganache.service -f.

Mengecek Port Terbuka: ss -tulpn | grep 8545 (memverifikasi Ganache mendengarkan koneksi).

(1 Juli 2025, Melihat Akun dan Private Key di Ganache (Systemd))

Topik Permasalahan: Cara melihat daftar akun dan kunci privat setelah Ganache dijalankan oleh Systemd.

Analisis Penyebab: Informasi ini dicetak saat Ganache startup dan kemudian disimpan di log Systemd.

Penyelesaian: Menggunakan sudo journalctl -u ganache.service dan menggulir atau mencari bagian "Available Accounts" dan "Private Keys" di log awal startup layanan.

(1 Juli 2025, Mengedit File di VS Code via Remote - SSH)

Topik Permasalahan: Bagaimana membuka dan mengedit file sistem (seperti ganache.service) di VS Code saat terhubung ke VM via SSH, bukan menggunakan editor terminal seperti Nano.

Analisis Penyebab: Membutuhkan fungsionalitas VS Code Remote - SSH untuk berinteraksi dengan sistem file remote.

Penyelesaian:

Instal Ekstensi: Pastikan ekstensi Remote - SSH terinstal di VS Code lokal.

Hubungkan ke Host: Gunakan Ctrl + Shift + P -> Remote-SSH: Connect to Host... untuk terhubung ke VM.

Buka File: Gunakan Ctrl + Shift + P -> Remote-SSH: Open File on SSH Host... dan masukkan path lengkap file (/etc/systemd/system/ganache.service). VS Code akan meminta password sudo untuk akses root.

(1 Juli 2025, Navigasi Direktori Bash)

Topik Permasalahan: Perintah dasar untuk berpindah antar direktori di terminal Bash.

Analisis Penyebab: Kebutuhan dasar dalam navigasi sistem file.

Penyelesaian: Menggunakan perintah cd:

cd [nama_direktori] (masuk sub-direktori).

cd .. (naik satu level ke direktori induk).

cd atau cd ~ (kembali ke direktori home).

cd /path/to/directory (path absolut).

Pentingnya menggunakan tombol Tab untuk autocompletion path.

(1 Juli 2025, Cara Paste di Nano)

Topik Permasalahan: Metode untuk menempelkan teks ke editor Nano.

Analisis Penyebab: Metode paste bervariasi tergantung lingkungan terminal.

Penyelesaian:

Klik Kanan Mouse: Cara paling universal di sebagian besar terminal modern.

Ctrl + Shift + V: Umum di terminal modern seperti VS Code Terminal, Windows Terminal, GNOME Terminal.

Ctrl + U (Internal Nano): Hanya untuk menempelkan teks yang sebelumnya dipotong/disalin dari dalam Nano itu sendiri.

(1 Juli 2025, Mengecek Koneksi Truffle dengan Ganache (Lanjutan))

Topik Permasalahan: Verifikasi apakah Truffle terhubung ke Ganache setelah melihat web3 objek menunjukkan connected: false.

Analisis Penyebab: Meskipun objek web3 ada, koneksi RPC yang sebenarnya belum terjalin atau terputus.

Penyelesaian:

Pastikan Ganache Benar-benar Berjalan: Verifikasi dengan ps aux | grep ganache atau sudo systemctl status ganache.service.

Masuk ke Truffle Console: truffle console.

Uji Koneksi Aktif: Di dalam console, jalankan web3.eth.net.isListening().then(result => console.log(result));. Jika hasilnya true, koneksi berhasil.

Ambil Akun: web3.eth.getAccounts().then(accounts => console.log(accounts)); untuk mengkonfirmasi akses ke akun Ganache.

(1 Juli 2025, Konfigurasi Jumlah Akun Uji Coba Ganache)

Topik Permasalahan: Bagaimana Ganache dapat menyediakan lebih dari 10 akun uji coba dan apa batasnya.

Analisis Penyebab: Pengguna memerlukan lebih banyak akun untuk skenario pengujian yang kompleks. Default Ganache adalah 10 akun.

Penyelesaian:

Mengatur Jumlah Akun: Gunakan opsi --accounts [jumlah] atau -a [jumlah] saat memulai Ganache CLI (misalnya, ganache --accounts 100).

Mengatur Saldo Awal: Gunakan --defaultBalanceEther [nilai_ETH] untuk menyesuaikan saldo awal.

Batas Akun: Tidak ada batas hard yang didokumentasikan, tetapi keterbatasan sumber daya VM akan menjadi faktor pembatas.

(1 Juli 2025, Konfigurasi Git di VS Code dengan Repositori GitHub yang Sudah Ada)

Topik Permasalahan: Bagaimana mengkonfigurasi Git di VS Code dengan repositori GitHub yang sudah ada isinya.

Analisis Penyebab: Membutuhkan cloning repositori dari GitHub ke VM dan kemudian membuka folder tersebut di VS Code menggunakan Remote - SSH.

Penyelesaian:

Kloning Repositori di VM: Dapatkan URL HTTPS dari GitHub, lalu gunakan git clone [URL] di terminal VM. Lakukan autentikasi dengan Personal Access Token (PAT).

Buka Folder di VS Code: Dari VS Code lokal, gunakan Remote-SSH: Open Folder on SSH Host... dan pilih folder yang baru dikloning.

Manajemen Git di VS Code: VS Code akan otomatis mendeteksi repositori. Gunakan Source Control panel untuk pull, push, commit, dan melihat branch.

(1 Juli 2025, git push dari Direktori Berbeda)

Topik Permasalahan: Memahami bagaimana git push bekerja jika dilakukan dari direktori yang berbeda dari biasanya.

Analisis Penyebab: Git akan berhasil melakukan push selama Anda berada di dalam direktori yang merupakan bagian dari repositori Git (.git folder ada di direktori saat ini atau di salah satu direktori induknya). Masalah muncul jika Anda keluar dari repositori atau jika ada repositori Git bersarang.

Penyelesaian:

Pastikan di dalam repositori: Selalu jalankan git status untuk memverifikasi Anda berada di repositori yang benar.

Atasi Submodul (jika ada): Jika sub-direktori memiliki .git (repositori bersarang), harus dihapus (rm -rf .git) agar kontennya dapat dilacak oleh repositori induk.

(1 Juli 2025, Membuat Branch Baru di Git)

Topik Permasalahan: Cara membuat branch baru di Git.

Analisis Penyebab: Kebutuhan dasar untuk fitur atau perbaikan terpisah dalam alur kerja Git.

Penyelesaian:

Membuat saja (tanpa pindah): git branch [nama_branch_baru].

Membuat dan Pindah (disarankan): git checkout -b [nama_branch_baru] atau git switch -c [nama_branch_baru] (untuk Git versi baru).

(1 Juli 2025, Mengatasi Error fatal: a branch named 'nextjs' already exists)

Topik Permasalahan: Error saat mencoba membuat branch yang namanya sudah ada.

Analisis Penyebab: Perintah git checkout -b hanya untuk membuat branch baru. Jika branch sudah ada, perintah ini akan gagal.

Penyelesaian:

Pindah ke branch yang sudah ada: git checkout nextjs atau git switch nextjs.

Hapus dan Buat Ulang (jika perlu): git branch -D nextjs (hapus paksa) lalu git checkout -b nextjs.

(1 Juli 2025, Menggabungkan Branch (Git Merge))

Topik Permasalahan: Cara menggabungkan perubahan dari satu branch ke branch lain.

Analisis Penyebab: Bagian integral dari alur kerja pengembangan kolaboratif.

Penyelesaian:

Pindah ke branch tujuan: git checkout [branch_tujuan].

Tarik perubahan terbaru: git pull origin [branch_tujuan] (untuk menghindari konflik).

Gabungkan: git merge [branch_yang_digabung].

Resolusi Konflik: Manual edit file, git add [file], git commit.

Squash Merge (opsional): git merge --squash [branch_yang_digabung] untuk membuat satu commit merge.

(1 Juli 2025, Menghapus Branch Git)

Topik Permasalahan: Cara menghapus branch lokal dan remote.

Analisis Penyebab: Untuk menjaga repositori tetap rapi dan relevan.

Penyelesaian:

Lokal Aman: git branch -d [nama_branch_lokal] (hanya jika sudah di-merge).

Lokal Paksa: git branch -D [nama_branch_lokal] (menghapus tanpa peduli status merge).

Remote: git push --delete origin [nama_branch_remote] atau git push origin :[nama_branch_remote].

(1 Juli 2025, Audit Keamanan Website Vote Berbasis Blockchain)

Topik Permasalahan: Panduan untuk melakukan audit keamanan website vote berbasis blockchain.

Analisis Penyebab: Memastikan integritas, privasi, dan keamanan sistem pemungutan suara yang kompleks.

Penyelesaian:

Audit Smart Contract: Tinjauan kode manual, cek kerentanan (Reentrancy, Integer Overflow, Kontrol Akses), penggunaan alat otomatis (Slither, Echidna, Mythril).

Audit Frontend (Next.js): Cek keamanan API, Autentikasi (Web3Auth), Validasi Input, manajemen kunci.

Audit Khusus Sistem Pemilihan: Verifikasi universal, privasi suara, auditabilitas (transaksi di block explorer), kontrol akses pemilih, integritas node.

Indikator Perbedaan Blockchain vs. Non-Blockchain: Menekankan model kepercayaan (terdistribusi vs. terpusat), auditabilitas, imutabilitas, dan resistensi terhadap serangan.

(1 Juli 2025, Program Audit untuk Panel Admin)

Topik Permasalahan: Membuat kode program untuk panel admin yang dapat melakukan audit blockchain secara otomatis.

Analisis Penyebab: Kebutuhan akan tool internal untuk admin dan auditor. Tidak dapat membuat GUI utuh, hanya logika inti dan komponen frontend.

Penyelesaian:

Logika Blockchain (lib/BlockchainAuditor.js): Kode JavaScript menggunakan web3.js untuk berinteraksi dengan smart contract Ganache (mengambil total suara, cek status pemilih, detail transaksi).

Komponen UI (components/AuditPanel.js): Komponen React/Next.js dengan interface dasar untuk memicu fungsi audit dan menampilkan hasilnya.

Instruksi Integrasi: Penjelasan cara menyalin kode, mengkonfigurasi variabel (alamat kontrak, ABI, URL Ganache), dan mengintegrasikannya ke halaman Next.js.

Kesimpulan Komprehensif dan Pembelajaran Kritis
Perjalanan debugging dan troubleshooting ini telah menjadi pengalaman belajar yang sangat intensif dan berharga. Setiap masalah, meskipun terlihat sepele di awal, seringkali memiliki akar yang lebih dalam pada pemahaman fundamental tentang cara kerja blockchain dan alat-alat pengembangannya.

Pembelajaran kunci yang dapat diambil meliputi:

Ganache: Ephemeral by Nature: Kesadaran bahwa Ganache adalah blockchain yang bersifat sementara dan akan mereset setiap kali dinyalakan kembali adalah fondasi untuk mengatasi banyak masalah deployment. Ini menekankan perlunya flag --reset di Truffle.

Konektivitas Jaringan adalah Pondasi: Banyak masalah yang berasal dari kegagalan koneksi antara komponen (MetaMask-Ganache, Truffle-Ganache). Memahami binding address (0.0.0.0), aturan firewall, dan menguji konektivitas dengan alat seperti curl sangatlah penting.

Systemd: Penjaga Lingkungan: Mengotomatiskan Ganache sebagai layanan Systemd adalah game-changer. Ini tidak hanya memastikan blockchain selalu berjalan di latar belakang (bahkan setelah reboot), tetapi juga memberikan kemampuan auto-recovery yang krusial untuk lingkungan pengembangan yang stabil.

Manajemen Git yang Tegas: Perintah Git yang tepat (khususnya dalam menangani branch dan submodul) adalah kunci untuk menjaga integritas dan organisasi kode. Kesalahan sederhana dalam nama branch atau keberadaan .git yang tidak diinginkan dapat menghentikan alur kerja secara total.

Debugging Sistematis: Kemampuan untuk menggunakan alat command-line seperti ps aux, journalctl, truffle console, dan ss untuk mendiagnosis masalah di berbagai lapisan (proses, log sistem, koneksi jaringan, interaksi blockchain) adalah keterampilan yang tak ternilai.

Logika Akun dan Dana: Masalah "dana tidak cukup" yang berulang kali muncul menunjukkan pentingnya memastikan akun yang digunakan Truffle untuk deployment benar-benar memiliki saldo dan terhubung ke blockchain yang valid.


Log Catatan Diskusi Teknis EVote App

(2025-06-28, Pemilihan Database Stabil untuk VM GCP)

Topik Permasalahan: Menentukan database yang stabil dan cocok untuk aplikasi EVote yang akan di-deploy di VM Google Cloud Platform. Pertimbangan antara layanan terkelola (Cloud SQL) vs. self-hosted.

Analisis Penyebab: Kebutuhan akan database yang andal dan mudah dikelola untuk aplikasi produksi, serta pemahaman tentang opsi yang tersedia di GCP.

Penyelesaian: Disarankan menggunakan Cloud SQL for PostgreSQL sebagai pilihan utama karena stabilitas, kemudahan manajemen, keamanan, dan skalabilitas yang ditawarkan oleh GCP. Alternatif self-hosted PostgreSQL di VM juga dibahas dengan tanggung jawab manajemen yang lebih besar.

(2025-06-28, Penempatan Instalasi PostgreSQL di VM dalam Struktur Proyek)

Topik Permasalahan: Menentukan lokasi instalasi PostgreSQL di VM GCP, khususnya apakah harus di dalam direktori proyek /srv/evote-apps atau terpisah.

Analisis Penyebab: Keinginan awal untuk menempatkan database di direktori proyek agar "satu repositori" di GitHub, namun ada kebingungan antara menyimpan skema database di Git dan data database itu sendiri.

Penyelesaian:

Klarifikasi: Data database (yang berjalan) tidak bisa disimpan langsung di Git. Yang disimpan adalah skrip migrasi skema database.

Rekomendasi Utama: Menggunakan Cloud SQL (database terkelola) dan menghubungkan aplikasi ke sana.

Alternatif Self-hosted (disarankan): Menginstal PostgreSQL sebagai layanan sistem di lokasi standar (/var/lib/postgresql) untuk stabilitas dan kemudahan manajemen, dan bukan di dalam direktori proyek.

Alternatif Self-hosted (tidak disarankan, tapi bisa): Menginstal data PostgreSQL secara manual di direktori /srv/evote-apps/pg_data (membawa konsekuensi manajemen manual).

(2025-06-28, Penggunaan Knex.js untuk Migrasi & Integrasi SQL dengan Proyek EVote)

Topik Permasalahan: Mempertimbangkan penggunaan Knex.js dengan PostgreSQL untuk proyek EVote yang akan di-deploy di VM GCP dengan Nginx.

Analisis Penyebab: Kebutuhan untuk mengelola skema database secara terstruktur (migrasi) dan berinteraksi dengan database dari aplikasi Node.js.

Penyelesaian: Knex.js sangat disarankan karena berfungsi sebagai SQL Query Builder yang aman (mencegah SQL Injection) dan sebagai Migration Tool yang andal, memastikan konsistensi skema database antara lingkungan development dan production. Ini akan sangat memudahkan proses deployment dan pengelolaan skema.

(2025-06-28, Perancangan Struktur Direktori Proyek EVote App)

Topik Permasalahan: Merancang struktur direktori yang optimal untuk proyek evote-apps yang melibatkan Next.js (frontend), Truffle (smart contract), dan Knex.js (database). (Awalnya ada sedikit kesalahpahaman tentang penempatan Truffle.)

Analisis Penyebab: Kebutuhan untuk memisahkan logika aplikasi (frontend, smart contract, database migration) dalam satu repositori yang jelas dan terorganisir.

Penyelesaian: Struktur direktori yang disepakati adalah evote-apps/ sebagai root, dengan client/ untuk Next.js, contracts/, migrations/, truffle-config.js di root untuk Truffle, dan direktori database/ terpisah di root untuk Knex.js (database/migrations, database/knexfile.js). File .env juga ditempatkan di root.

(2025-06-28, Klarifikasi Pemisahan Migrasi Truffle vs. Knex.js)

Topik Permasalahan: Memperjelas perbedaan antara direktori migrations milik Truffle dan direktori migrations milik Knex.js.

Analisis Penyebab: Potensi kebingungan karena kedua tool memiliki konsep "migrasi" dan direktori migrations.

Penyelesaian: Ditegaskan bahwa migrations/ di root adalah untuk Truffle (smart contract), sementara database/migrations/ adalah untuk Knex.js (skema PostgreSQL). Keduanya memiliki tujuan, tool, dan lingkungan yang berbeda, sehingga harus terpisah untuk menghindari konflik dan kebingungan.

(2025-06-28, Proses Instalasi PostgreSQL (Self-Hosted Standar))

Topik Permasalahan: Melakukan instalasi PostgreSQL secara standar di VM GCP. (Setelah sebelumnya ada permintaan instalasi di /srv/ yang tidak standar).

Analisis Penyebab: Kebutuhan akan server PostgreSQL yang stabil dan terkelola dengan baik di VM, dengan data di lokasi sistem standar.

Penyelesaian: Instruksi langkah demi langkah untuk instalasi postgresql via apt (sudo apt install postgresql postgresql-contrib). Konfirmasi bahwa data akan berada di /var/lib/postgresql/15/main dan layanan akan dikelola oleh systemctl. Juga instruksi untuk membuat user dan database (evote_admin, evote_db).

(2025-06-28, Verifikasi dan Pembuatan Database PostgreSQL)

Topik Permasalahan: Mengkonfirmasi keberhasilan instalasi PostgreSQL dan pembuatan user/database untuk aplikasi.

Analisis Penyebab: Memastikan semua prerequisite database sudah terpenuhi sebelum melanjutkan ke Knex.js.

Penyelesaian: Konfirmasi keberhasilan pembuatan user evote_admin dan database evote_db melalui shell psql. Database kini siap diakses.

(2025-06-28, Instalasi dan Konfigurasi Awal Knex.js)

Topik Permasalahan: Melanjutkan instalasi Knex.js dan menyiapkan file konfigurasi serta skrip migrasi pertama.

Analisis Penyebab: Menghubungkan aplikasi Node.js dengan database PostgreSQL yang baru diinstal.

Penyelesaian: Instruksi untuk npm install knex pg, pembuatan direktori database/migrations dan database/seeds, penulisan database/knexfile.js yang menunjuk ke localhost dan membaca dari .env, pembuatan file .env di root proyek, dan pembuatan skrip migrasi awal (npx knex ... migrate:make).

(2025-06-28, Error "Cannot find module 'dotenv'" saat Menjalankan Knex.js)

Topik Permasalahan: Terjadi error Cannot find module 'dotenv' saat menjalankan perintah Knex.js CLI.

Analisis Penyebab: Package dotenv (yang digunakan oleh knexfile.js untuk memuat variabel lingkungan) belum terinstal di proyek.

Penyelesaian: Menginstal dotenv sebagai dev dependency: npm install dotenv.

(2025-06-28, Error "client password must be a string" saat Menjalankan Knex.js Migrasi)

Topik Permasalahan: Terjadi error SASL: SCRAM-SERVER-FIRST-MESSAGE: client password must be a string saat Knex.js mencoba terhubung ke database.

Analisis Penyebab: Password $FinalProject25 yang digunakan di file .env mungkin diinterpretasikan salah oleh shell atau Node.js karena adanya karakter khusus $ yang tidak diapit tanda kutip.

Penyelesaian: Mengubah DB_PASSWORD di .env menjadi DB_PASSWORD='$FinalProject25' (dengan tanda kutip tunggal) atau mengubah password menjadi string sederhana sementara untuk debugging.

(2025-07-01, Cara agar Chrome tidak menyimpan cache)

Topik Permasalahan: Pengguna ingin tahu cara mencegah Chrome menyimpan cache, terutama untuk pengembangan web.

Analisis Penyebab: Cache browser seringkali mengganggu saat developer ingin melihat perubahan kode terbaru tanpa hard refresh manual.

Penyelesaian: Dijelaskan beberapa metode: "Disable cache" di DevTools (paling direkomendasikan untuk dev), Hard Reload (Ctrl+F5), Mode Incognito, dan menghapus cache secara manual.

(2025-07-01, Terjemahan "penyempurnaan fitur portal user dan portal admin")

Topik Permasalahan: Pengguna meminta terjemahan frasa "penyempurnaan fitur portal user dan portal admin" ke dalam bahasa Inggris.

Analisis Penyebab: Kebutuhan akan terminologi yang tepat dan profesional untuk komunikasi teknis.

Penyelesaian: Diberikan beberapa opsi terjemahan seperti "Feature Enhancements for User and Admin Portals", "Improving Features of the User and Admin Portals", "User and Admin Portal Feature Refinements", beserta konteks penggunaannya.

(2025-07-01, Menimpa Branch Master dengan Branch Dev di GitHub)

Topik Permasalahan: Pengguna ingin menghapus isi dari branch master dan menggantinya dengan isi dari branch dev di GitHub.

Analisis Penyebab: Kebutuhan untuk overwrite riwayat branch master dengan riwayat branch dev, biasanya jika master sudah tidak relevan atau rusak.

Penyelesaian: Dijelaskan cara menggunakan git push --force origin dev:master atau git checkout master diikuti git reset --hard dev dan git push --force origin master. Peringatan keras tentang penggunaan --force juga ditekankan.


Tanggal Pembahasan: 28 Juni 2025
Topik Permasalahan: Koneksi SSH "Connection Timed Out" pada VS Code Remote-SSH

Analisis Penyebab
Pengguna mengalami masalah "Connection timed out" saat mencoba koneksi SSH ke host 34.134.99.181 (dengan nama host evote-apps.us-central1-a.awesome-aspect-464008-h0) pada port 22 menggunakan VS Code Remote-SSH di Windows. Log yang diberikan menunjukkan bahwa koneksi terhenti karena tidak ada balasan dari server dalam waktu 17 detik. Klien SSH yang digunakan adalah OpenSSH for Windows.

Penyebab umum yang diidentifikasi meliputi:

Firewall Lokal: Firewall di komputer pengguna yang memblokir koneksi keluar SSH.

Firewall Server: Firewall di sisi server (kemungkinan besar Security Group atau aturan VPC Firewall jika ini adalah instance Google Cloud Platform) yang memblokir koneksi masuk pada port 22 dari IP pengguna.

Layanan SSH Tidak Berjalan: Layanan SSH (sshd) di server tidak berjalan atau tidak mendengarkan pada port 22.

Masalah Konektivitas Jaringan: Masalah konektivitas umum antara komputer pengguna dan server.

Alamat IP Salah: Alamat IP server yang salah atau tidak lagi aktif.

Penyelesaian
Disarankan untuk melakukan langkah-langkah berikut untuk mendiagnosis dan menyelesaikan masalah:

Verifikasi Status Server: Pastikan server berjalan dan layanan SSH aktif serta mendengarkan pada port 22.

Periksa Firewall Server: Khususnya jika server berada di Google Cloud Platform, periksa aturan VPC Firewall. Juga periksa firewall internal server (misalnya ufw, iptables).

Periksa Firewall Lokal (di Komputer Pengguna): Coba nonaktifkan sementara firewall lokal untuk pengujian, dan jika berhasil, buat aturan pengecualian.

Uji Konektivitas Jaringan: Lakukan ping ke alamat IP server untuk memeriksa konektivitas dasar.

Coba Jaringan Lain: Jika memungkinkan, coba koneksi dari jaringan internet yang berbeda.

Periksa Konfigurasi SSH Lokal: Pastikan tidak ada kesalahan dalam file konfigurasi SSH Anda (~/.ssh/config).

## 1. Inisialisasi Proyek, Pemilihan Arsitektur, dan Kegagalan Awal Integrasi Web3Auth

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

# 27 Juni 2025

## 1. "Neraka Dependensi" dan Pivot Strategis ke Arsitektur MetaMask-Only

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

# 28 Juni 2025

## 1. Implementasi Arsitektur Final dan Sinkronisasi Deployment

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

# 29 Juni 2024

## 1. Kegagalan Build Awal: Konflik Dependensi Next.js dengan Library Backend.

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

Tanggal: 30 Juni 2024
Judul Masalah:
Inkonsistensi Status Database: Skema Tidak Sinkron dengan Aplikasi.

Masalah:
Setelah berhasil masuk ke AdminPanel, aplikasi mengalami crash saat mencoba memuat data sesi. Log terminal menunjukkan error 500 dari API /api/public/active-session-info dengan pesan dari database: column "is_active" does not exist. Ini terjadi meskipun file migrasi untuk menambahkan kolom tersebut sudah dibuat.

Penyelesaian/Solusi:
Ditemukan adanya inkonsistensi antara catatan migrasi Knex dengan kondisi database yang sebenarnya. Knex mencatat bahwa migrasi penambahan kolom telah dijalankan, padahal kolom tersebut tidak benar-benar ada di tabel.

Langkah Diagnosis: Menjalankan npx knex migrate:down yang gagal karena mencoba menghapus kolom yang tidak ada, lalu menjalankan npx knex migrate:latest yang juga gagal karena mencoba membuat kolom yang sudah ada. Ini membuktikan adanya inkonsistensi.

Solusi Final (Berhasil): Melakukan perbaikan manual pada catatan migrasi. Pertama, catatan migrasi yang "tersangkut" dihapus dari tabel knex_migrations menggunakan perintah DELETE di psql. Setelah itu, catatan yang benar dimasukkan kembali menggunakan perintah INSERT. Ini menyinkronkan catatan Knex dengan struktur database yang sebenarnya, memungkinkan migrate:latest berjalan dengan status "Already up to date" dan menyelesaikan error API.

Tanggal: 30 Juni 2024
Judul Masalah:
Runtime Error: Komponen UI Tidak Terdefinisi.

Masalah:
Setelah masalah API teratasi, halaman /dashboard kembali mengalami crash dengan error Error: Container is not defined dan kemudian Error: Badge is not defined pada iterasi berikutnya.

Penyelesaian/Solusi:
Ini adalah reference error yang sederhana. Saat menyempurnakan AdminPanel.js dengan menambahkan komponen dari React Bootstrap seperti <Container> dan <Badge>, baris untuk mengimpor komponen tersebut di bagian atas file terlewatkan. Solusinya adalah dengan menambahkan nama komponen yang hilang ke dalam baris import dari 'react-bootstrap'. Contoh: import { ..., Container, Badge } from 'react-bootstrap';.

Tanggal: 30 Juni 2024
Judul Masalah:
Kerancuan Alur Logika: Admin Tidak Bisa Login & Pemilih Lama Terblokir.

Masalah:
Meskipun semua komponen berjalan, alur aplikasi secara keseluruhan terasa salah. Tombol "Login dengan Wallet" untuk admin tidak merespons, dan pemilih lama yang mencoba registrasi ulang akan terblokir karena datanya sudah ada di database.

Penyelesaian/Solusi:
Dilakukan desain ulang alur secara menyeluruh pada file-file inti (Web3Provider.js, page.js, RegistrationForm.js).

Web3Provider disederhanakan: Logika "auto-login" dan pemeriksaan peran admin dihapus. Tugasnya kini hanya menghubungkan wallet dan menyediakan state koneksi dasar (account, provider).

RegistrationForm menjadi gerbang utama: Dibuat dua "pintu masuk" yang jelas. Pertama, form untuk pemilih baru dan lama yang memvalidasi NIM/PIC. Kedua, tombol terpisah "Login dengan Wallet" khusus untuk admin.

DashboardPage dibuat lebih "pintar": Tanggung jawab untuk menginisialisasi kontrak dan memeriksa peran pengguna (admin atau bukan) dipindahkan ke halaman ini, yang hanya berjalan setelah koneksi wallet berhasil. Ini memisahkan tanggung jawab dan menyelesaikan masalah race condition dan tombol yang tidak merespons.

## 30 Juni 2024: Penyempurnaan AdminPanel: Transisi dari Manajemen Satu Sesi ke Banyak Sesi.

**Masalah:**
Fungsionalitas AdminPanel perlu ditingkatkan agar admin dapat melihat semua sesi yang pernah dibuat, mengaktifkan salah satunya, dan menghapus sesi yang tidak perlu, tidak hanya terpaku pada sesi terakhir.

**Penyelesaian/Solusi:**
Arsitektur AdminPanel dan API dirombak total.

Database diperbarui: Kolom is_active ditambahkan ke tabel sesi_pemilihan melalui migrasi Knex baru.

API baru dibuat: Dibuat endpoint baru seperti GET /api/admin/sessions (untuk mengambil semua sesi), DELETE /api/admin/sessions/[id] (untuk menghapus), dan PUT /api/admin/sessions/[id] (untuk mengaktifkan).

AdminPanel dirombak: Antarmuka pengguna diubah dari yang sebelumnya hanya menampilkan detail satu sesi menjadi menampilkan tabel manajemen yang berisi semua sesi beserta tombol aksinya ("Aktifkan", "Hapus"). Panel detail (kontrol sesi, kandidat, dll.) sekarang hanya muncul untuk sesi yang ditandai sebagai "Aktif" di dalam tabel tersebut.

