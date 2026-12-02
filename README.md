# SkinOnty — Sistem Pakar Identifikasi Tipe Kulit Wajah

Aplikasi berbasis web untuk mengidentifikasi tipe kulit wajah (Normal, Kering, Berminyak, Kombinasi, dan Sensitif) berdasarkan gejala menggunakan metode **Certainty Factor**.

## Anggota Kelompok & Pembagian Branch
- **Aryo Budi Pratama (202343501988)** — `feature/analisis-cf` (Analisis Gejala, Mesin Inferensi Certainty Factor, Hasil & Riwayat Analisis)
- **Prayoga Saputra Ramadani (202343501934)** — `feature/auth-profil` (Registrasi, Login, Lupa Password, Profil, Pengaturan & Notifikasi)
- **Mohammad Rafif Muzzaky (202343501930)** — `feature/dashboard-informasi` (Dashboard, Informasi Tipe Kulit, Panduan Perawatan, Pakar Dokter & Pusat Bantuan)

## Referensi Desain UI/UX
- [Desain Figma SkinOnty](https://www.figma.com/design/sX3pDHFcuBUjQFpV2ihWpt/Untitled?node-id=0-1&t=r5lz0hnUCkernaKL-1)

## Cara Menjalankan Proyek (Lokal)
1. Clone repository: `git clone https://github.com/Aryobudipratama/skinonty-web.git`
2. Pindahkan folder proyek ke direktori web server lokal (`htdocs` pada XAMPP atau `www` pada Laragon).
3. Buat database baru bernama `db_skinonty` di phpMyAdmin, lalu impor file `database/skinonty.sql`.
4. Sesuaikan pengaturan koneksi database pada folder `config/`.
5. Buka browser dan akses `http://localhost/skinonty-web`.
