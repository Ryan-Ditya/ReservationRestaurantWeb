# 🧾 **GitHub Issue Board — Project CRUD Restoran (Node.js + EJS + MySQL)**

---

## 🚀 **Milestone 1: Setup & Persiapan Proyek**

### 🎯 Tujuan
Menyiapkan seluruh environment dan dasar aplikasi agar bisa berjalan di localhost dan siap dikembangkan.

### 🧩 Issues
- [ ] Inisialisasi project Node.js (`npm init`, install `express`, `ejs`, `sequelize`, `mysql2`, `express-session`)
- [ ] Setup struktur folder utama (`controllers`, `routes`, `views`, `models`, `public`)
- [ ] Konfigurasi server utama di `server.js`
- [ ] Setup `express-ejs-layouts` untuk tampilan
- [ ] Konfigurasi koneksi database MySQL
- [ ] Import file `resto-crud.sql` untuk membuat tabel (`users`, `menus`, `mejas`, `reservasimejas`)
- [ ] Uji koneksi database ke server Express
- [ ] Menjalankan aplikasi di `http://localhost:3000`

---

## 🔐 **Milestone 2: Fitur Autentikasi & Otorisasi**

### 🎯 Tujuan
Membuat sistem login, session, dan pembatasan akses berdasarkan role (user/admin).

### 🧩 Issues
- [ ] Membuat halaman login (`login.ejs`)
- [ ] Membuat `authController.js` untuk:
  - [ ] `loginPage()` → render halaman login
  - [ ] `loginCheck()` → validasi data user dari DB
  - [ ] `logout()` → hapus session
- [ ] Implementasi `express-session` untuk menyimpan data login
- [ ] Middleware `isLoggedIn` untuk proteksi halaman user
- [ ] Middleware `isAdmin` untuk proteksi halaman admin
- [ ] Redirect otomatis:
  - [ ] Jika belum login → ke `/login`
  - [ ] Jika admin → ke `/dashboard-admin`
  - [ ] Jika user biasa → ke `/dashboard`

---

## 👤 **Milestone 3: Dashboard User**

### 🎯 Tujuan
Memberikan tampilan utama bagi pengguna untuk melihat daftar meja, menu, dan melakukan pemesanan.

### 🧩 Issues
- [ ] Halaman dashboard user (`/dashboard`)
- [ ] Menampilkan semua meja (`/list-meja`)
- [ ] Menampilkan semua menu restoran (`/list-menu`)
- [ ] Tampilkan status meja (tersedia / sudah dipesan)
- [ ] Tombol “Pesan Meja” (`/pesan-meja/:id`)
- [ ] Formulir pemesanan meja (tanggal, waktu, durasi)
- [ ] Simpan data pesanan ke tabel `reservasimejas`
- [ ] Endpoint API:
  - [ ] `POST /api/pesan-meja` → Tambah reservasi
  - [ ] `DELETE /api/pesan-meja/:id` → Hapus reservasi
- [ ] Pesan alert sukses/gagal menggunakan `axios`

---

## 🧑‍💼 **Milestone 4: Dashboard Admin**

### 🎯 Tujuan
Admin dapat mengelola data menu dan mengakses halaman khusus dengan otorisasi tertentu.

### 🧩 Issues
- [ ] Halaman dashboard admin (`/dashboard-admin`)
- [ ] Menampilkan daftar menu (`/kelola-menu`)
- [ ] Tambah menu baru (via modal)
- [ ] Edit menu (via halaman `/menu/:id`)
- [ ] Hapus menu
- [ ] Endpoint API:
  - [ ] `GET /menu/:id` → Ambil data menu tertentu
  - [ ] `POST /api/menu` → Tambah menu
  - [ ] `PUT /api/menu/:id` → Update menu
  - [ ] `DELETE /api/menu/:id` → Hapus menu
- [ ] Validasi input sebelum simpan ke database
- [ ] Notifikasi “Berhasil menyimpan / menghapus / mengupdate data”

---

## 💾 **Milestone 5: Database Management**

### 🎯 Tujuan
Menjamin bahwa database berfungsi baik, memiliki relasi, serta data awal siap digunakan.

### 🧩 Issues
- [ ] Pembuatan database `resto-crud`
- [ ] Membuat tabel:
  - [ ] `users` → data akun user & admin
  - [ ] `menus` → data menu makanan dan minuman
  - [ ] `mejas` → daftar meja dan kapasitas
  - [ ] `reservasimejas` → data pemesanan meja
- [ ] Menentukan relasi:
  - [ ] `reservasimejas.user_id` → `users.id`
  - [ ] `reservasimejas.meja_id` → `mejas.id`
- [ ] Menambahkan data awal (seeder):
  - [ ] Beberapa user & admin
  - [ ] Daftar menu contoh
  - [ ] Daftar meja contoh
- [ ] Pengujian CRUD langsung pada database
- [ ] Pastikan integritas data (foreign key berjalan)

---

## 🎨 **Milestone 6: Frontend (Tampilan EJS)**

### 🎯 Tujuan
Menyediakan tampilan interaktif dan responsif menggunakan EJS + Bootstrap.

### 🧩 Issues
- [ ] Gunakan `express-ejs-layouts` untuk layout utama
- [ ] Membuat template:
  - [ ] `layout.ejs`
  - [ ] `login.ejs`
  - [ ] `dashboard.ejs`
  - [ ] `list-meja.ejs`
  - [ ] `list-menu.ejs`
  - [ ] `kelola-menu.ejs`
  - [ ] `edit-menu.ejs`
- [ ] Gunakan Bootstrap untuk desain responsif
- [ ] Tambahkan modal form untuk tambah menu
- [ ] Integrasi dengan `axios` untuk CRUD tanpa reload
- [ ] Gunakan alert / toast untuk notifikasi
- [ ] Optimasi tampilan agar konsisten (navbar, warna tema, font)

---

## 🧰 **Milestone 7: Deployment & Dokumentasi**

### 🎯 Tujuan
Menjalankan aplikasi di container (Docker) dan membuat dokumentasi yang lengkap.

### 🧩 Issues
- [ ] Buat file `Dockerfile` untuk aplikasi Express
- [ ] Buat `docker-compose.yml` berisi:
  - [ ] Service `app` (Node.js)
  - [ ] Service `db` (MySQL)
- [ ] Test koneksi antar-container
- [ ] Jalankan aplikasi di `http://localhost:3000`
- [ ] Buat file `README.md` berisi:
  - [ ] Deskripsi singkat aplikasi
  - [ ] Langkah menjalankan proyek
  - [ ] Struktur database
  - [ ] Screenshot tampilan CRUD
- [ ] Dokumentasi pengujian API (Postman / cURL)
- [ ] Tambahkan link video demo (jika ada)
- [ ] Upload semua file ke GitHub repository

---

## ⚙️ **Milestone 8: Pengembangan Lanjutan (Opsional)**

> Untuk pengembangan versi berikutnya, bisa dibuat issue tambahan berikut:

- [ ] Upload gambar menu (menambah kolom `foto_menu`)
- [ ] Fitur pencarian menu (berdasarkan nama atau jenis)
- [ ] Pagination & sorting daftar menu
- [ ] Export data pemesanan ke PDF
- [ ] Statistik pemesanan pada dashboard admin
- [ ] Deployment ke cloud (Render / Railway / Vercel)

---

