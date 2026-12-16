# Lapor RT

Aplikasi web pelaporan masalah lingkungan tingkat Rukun Tetangga (RT) berbasis **PHP Native (MVC)**, **MySQL/MariaDB**, **HTML/CSS**, dan **Vanilla JavaScript**. Warga dapat membuat laporan lengkap dengan foto bukti dan memantau status penanganannya, sementara pengurus RT dapat meninjau seluruh laporan masuk dan memperbarui statusnya.

---

## Fitur Utama

### Warga

* **Registrasi & Login**: Daftar akun warga baru dan masuk menggunakan username atau email.
* **Buat Laporan**: Kirim laporan dengan judul, kategori, tanggal kejadian, lokasi, keterangan, serta unggah **maksimal 3 foto bukti** (JPG/PNG, maks. 5 MB per foto).
* **Pantau & Hapus Laporan**: Lihat daftar laporan pribadi beserta status terbarunya, dan hapus laporan yang sudah dibuat.
* **Kelola Profil**: Perbarui nama lengkap, email, nomor telepon, dan username.

### Pengurus RT

* **Login Terpisah**: Halaman login khusus pengurus (`login-pengurus`).
* **Daftar & Detail Laporan**: Lihat seluruh laporan dari semua warga beserta foto bukti.
* **Ubah Status Laporan**: Perbarui status laporan (`Menunggu`, `Sedang Diproses`, `Selesai`, `Ditolak`).
* **Kelola Profil**: Perbarui data profil akun pengurus.

### Kategori Laporan Bawaan

1. Lampu jalan rusak
2. Parkir sembarangan
3. Sampah menumpuk
4. Jalan rusak
5. Saluran air tersumbat
6. Lainnya

---

## Teknologi & Arsitektur

* **Backend**: PHP 8+ (PDO MySQL, `finfo` untuk validasi MIME upload)
* **Database**: MySQL / MariaDB
* **Frontend**: HTML5, CSS3, Vanilla JavaScript (`fetch` API)
* **Pola**: MVC (*Model–View–Controller*) dengan **dua jalur akses**:
  1. **HTML + API (`*.html` + `app.js` + `api/index.php`)**: Halaman statis di browser berkomunikasi dengan backend melalui endpoint JSON.
  2. **PHP Server-Side (`index.php` + `app/Views/`)**: Halaman dirender langsung oleh PHP di server.

### Keamanan yang Diterapkan

* Password di-hash menggunakan `password_hash()` dan diverifikasi dengan `password_verify()`.
* Proteksi **CSRF token** pada seluruh form dan request API mutasi (`POST`, `PATCH`, `DELETE`).
* Query database menggunakan **PDO Prepared Statements** untuk mencegah SQL Injection.
* Escaping output HTML (`htmlspecialchars`) untuk mencegah XSS.
* Validasi file upload (ekstensi, MIME type via `finfo`, `getimagesize`, batas 5 MB) dengan nama file acak di `storage/uploads/`.
* Pembatasan akses berbasis peran (`warga` vs `pengurus`) dan kepemilikan data, termasuk saat membuka foto laporan.
* Pembuatan akun pengurus hanya dapat dilakukan melalui CLI lokal (bukan dari browser).

---

## Struktur Proyek

```text
WEB-Lapor-RT-main/
├── api/
│   └── index.php                 # Entry point REST-style API (JSON)
├── app/
│   ├── bootstrap.php             # Inisialisasi session, header keamanan, & autoload file inti
│   ├── helpers.php               # Fungsi pembantu (CSRF, validasi input, sanitasi HTML, status)
│   ├── Controllers/
│   │   ├── ApiController.php     # Handler endpoint API JSON
│   │   ├── AuthController.php    # Logika registrasi, login, logout, dan profil
│   │   └── LaporanController.php # Logika CRUD laporan, upload & penyajian foto, ubah status
│   ├── Models/
│   │   ├── Database.php          # Koneksi PDO ke MySQL/MariaDB
│   │   ├── UserModel.php         # Query tabel users
│   │   └── LaporanModel.php      # Query tabel laporan, kategori, dan foto_laporan
│   └── Views/                    # Template tampilan PHP untuk akses via index.php
├── config/
│   └── database.php              # Konfigurasi koneksi database
├── database/
│   └── lapor_rt.sql              # Skema tabel & data awal kategori laporan
├── storage/
│   └── uploads/                  # Penyimpanan foto bukti laporan yang diunggah
├── tools/
│   └── buat-pengurus.php         # Skrip CLI untuk membuat akun pengurus RT
├── app.js                        # Logika frontend (CSRF, fetch API, render dinamis)
├── index.html                    # Halaman landing utama (versi HTML + JS)
├── index.php                     # Entry point utama (versi PHP Server-Side)
├── *.html                        # Halaman frontend statis untuk warga & pengurus
└── *.css                         # Stylesheet masing-masing halaman
```

---

## Prasyarat

* **PHP 8.0+** (ekstensi `pdo_mysql` dan `fileinfo` aktif — sudah tersedia di XAMPP/Laragon)
* **MySQL** atau **MariaDB**
* Web server **Apache** (XAMPP/Laragon) atau built-in server PHP (`php -S`)

---

## Cara Instalasi & Menjalankan (Lokal / XAMPP)

1. **Clone atau salin proyek** ke folder web server Anda (misalnya `C:\xampp\htdocs\WEB-Lapor-RT-main`).
2. **Buat database**:
   * Buka **phpMyAdmin** (`http://localhost/phpmyadmin`).
   * Buat database baru bernama `lapor_rt`.
   * Import file `database/lapor_rt.sql` ke dalam database `lapor_rt`.
3. **Sesuaikan konfigurasi database** di `config/database.php` jika diperlukan:

   ```php
   return [
       'host' => '127.0.0.1',
       'port' => '3306',
       'name' => 'lapor_rt',
       'username' => 'root',
       'password' => '',
   ];
   ```
4. **Pastikan folder upload dapat ditulis**:
   * Pastikan direktori `storage/uploads/` memiliki izin tulis (*write permission*) untuk web server.
5. **Buat akun Pengurus RT** lewat terminal:

   ```bash
   php tools/buat-pengurus.php
   ```

   Ikuti petunjuk di terminal untuk mengisi nama lengkap, email, nomor telepon, username, dan password (minimal 8 karakter).
6. **Jalankan aplikasi**:
   * Nyalakan **Apache** dan **MySQL** di XAMPP.
   * Buka di browser:
     * Versi HTML + API: `http://localhost/WEB-Lapor-RT-main/index.html`
     * Versi PHP langsung: `http://localhost/WEB-Lapor-RT-main/index.php`

---

## Daftar Endpoint API

Semua endpoint diakses melalui `api/index.php?path=<endpoint>`:

| Method | Path | Deskripsi | Akses |
| :--- | :--- | :--- | :--- |
| `GET` | `csrf` | Mengambil token CSRF aktif | Publik |
| `POST` | `register` | Mendaftarkan akun warga baru | Publik |
| `POST` | `login` | Login warga atau pengurus | Publik |
| `POST` | `logout` | Keluar dari sesi aktif | Login |
| `GET` | `me` | Mengambil data profil pengguna aktif | Login |
| `PATCH` / `POST` | `me` | Memperbarui data profil pengguna aktif | Login |
| `GET` | `kategori` | Mengambil daftar kategori laporan | Login |
| `GET` | `laporan` | Daftar laporan (milik sendiri untuk warga, semua untuk pengurus) | Login |
| `POST` | `laporan` | Membuat laporan baru + upload foto (`multipart/form-data`) | Warga |
| `GET` | `laporan/{id}` | Detail laporan beserta daftar URL foto | Pemilik / Pengurus |
| `DELETE` | `laporan/{id}` | Menghapus laporan beserta file fotonya | Warga (Pemilik) |
| `PATCH` | `laporan/{id}/status` | Mengubah status laporan | Pengurus |