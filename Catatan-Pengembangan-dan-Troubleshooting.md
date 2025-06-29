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