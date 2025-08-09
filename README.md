# 📝 Pengaduan Masyarakat  

**Pengaduan Masyarakat** adalah aplikasi berbasis web yang dirancang untuk menerima, mengelola, dan menindaklanjuti laporan dari masyarakat secara online.  
Tujuannya adalah mempermudah proses pelaporan, mempercepat penanganan masalah, dan meningkatkan transparansi antara masyarakat dan pihak berwenang.  

**Pengguna Utama:**
- **Masyarakat** → Mengirimkan laporan pengaduan beserta detail dan bukti pendukung.
- **Petugas/Admin** → Memverifikasi, memproses, dan memberikan respon terhadap laporan.

## ✨  Fitur Utama

- ✅ **Autentikasi Pengguna**
  - 🔑 Login & Logout
  - 🆕 Registrasi Akun
  - 👤 Melihat Profil Pengguna

- 📝 **Pengelolaan Laporan (Ticket)**
  - ➕ Membuat Laporan Pengaduan 
  - 📄 Melihat Semua Laporan 
  - 🔍 Melihat Detail Laporan berdasarkan Kode 
  - 💬 Menambahkan Balasan/Tanggapan pada Laporan 

- 📊 **Dashboard Statistik**
  - 📈 Menampilkan data ringkasan & statistik laporan

![Demo](src/img/dashboard.png)

## 🛠 Instalasi

### 1. Clone Repository
```bash
git clone git@github.com:BramaAntoro/public-complaint.git
```

### 2. Buka folder  
```bash
cd pengaduan-masyarakat
```

### 3. Instalasi Back-end (Laravel)
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```
- Atur konfigurasi database di file .env (seperti DB_DATABASE dll)
- Pastikan MySQL sudah berjalan.

Jalankan migrasi & seeder (untuk membuat akun admin default):
```bash
php artisan migrate --seed --class=DatabaseSeeder
```

jalankan server laravel
```bash
php artisan serve
```

### 4. Instalasi Front-end (React.js)
```bash
cd frontend
npm install
```

Jalankan aplikasi React:
```bash
npm start
```

## 📖 Cara Penggunaan

Berikut langkah singkat untuk menggunakan aplikasi **Pengaduan Masyarakat**:

### 1. Login / Registrasi
- Buka halaman login di aplikasi.
- Masukkan email & password (gunakan akun admin dari seeder atau daftar akun baru).
- Jika berhasil, Anda akan diarahkan ke dashboard.

### 2️. Membuat Laporan
- Login sebagai user/masyarakat
- Pilih menu **Pengaduan** pada bagian sidebar
- Pilih menu **Buat Pengaduan**.
- Isi formulir pengaduan:
  - Judul laporan
  - Deskripsi permasalahan
  - Prioritas
  - Upload bukti 
- Klik **Kirim Pengaduan**.

### 3️. Melihat Laporan
- Gunakan menu **Pengaduan** pada bagian sidebar untuk melihat semua laporan yang sudah dibuat.

### 4️. Menanggapi Laporan
- Klik **Jawab** membuka laporan tertentu.
- Klik tombil **Kirim Balasan & Update Status** untuk memberikan tanggapan atau update status.

### 5️. Melihat Statistik
- Buka **Dashboard** untuk melihat ringkasan jumlah laporan, status, dan grafik perkembangan.

## 🧩 Tech Stack / Teknologi yang Digunakan

### 💻 Front-end
- **JavaScript** – Bahasa pemrograman utama untuk logika front-end.
- **React.js** – Library JavaScript untuk membangun antarmuka pengguna yang interaktif.
- **Tailwind** – Styling dan layout responsif.

### 🖥 Back-end
- **PHP** – Bahasa pemrograman untuk pengembangan back-end.
- **Laravel** – Framework PHP untuk membangun API dan logika server.


### 🗄 Database
- **MySQL** – Sistem manajemen basis data relasional untuk menyimpan data pengaduan, pengguna, dan statistik.

## 👤 Kontak & Credits

**Dibuat oleh:**  
Brama Antoro  
📧 Email: brama4751antoro@gmail.com  
📷 Instagram: [@bramaantoro](https://www.instagram.com/bramaantoro/)  
💼 LinkedIn: [Brama Antoro](https://www.linkedin.com/in/brama-antoro-11b11a29a/)