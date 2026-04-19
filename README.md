# Proyek CRUD Karyawan - Laravel 10

Proyek ini adalah aplikasi manajemen data karyawan sederhana yang dibangun menggunakan Laravel 10. Aplikasi ini menyediakan fitur CRUD (Create, Read, Update, Delete) untuk mengelola data karyawan.



## Daftar Isi

1. [Persyaratan Sistem](#persyaratan-sistem)
2. [Instalasi](#instalasi)
3. [Struktur Proyek](#struktur-proyek)
4. [Fitur](#fitur)
5. [Panduan Penggunaan](#panduan-penggunaan)
6. [Route](#route)
7. [Teknologi yang Digunakan](#teknologi-yang-digunakan)

---

## Persyaratan Sistem

Sebelum menjalankan proyek ini, pastikan sistem Anda memenuhi persyaratan berikut:

- **PHP** >= 8.1
- **Composer** (Dependency Manager untuk PHP)
- **Web Server** (Apache/Nginx) atau gunakan Laravel Valet/Laragon
- **Database** (MySQL/MariaDB/SQLite)
- **Node.js** & **NPM** (untuk asset compilation)

---

## Instalasi

Ikuti langkah-langkah berikut untuk mengatur proyek di komputer Anda:

### 1. Clone atau Download Proyek
```bash
git clone <repository-url>
cd crud5
```

### 2. Install Dependencies
```bash
composer install
```

### 3. Konfigurasi Environment
Salin file `.env.example` menjadi `.env`:
```bash
cp .env.example .env
```

### 4. Generate Application Key
```bash
php artisan key:generate
```

### 5. Konfigurasi Database
Buka file `.env` dan sesuaikan pengaturan database:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=crud5
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Buat Database
Buat database baru dengan nama `crud5` di MySQL:
```sql
CREATE DATABASE crud5;
```

### 7. Jalankan Migration
```bash
php artisan migrate
```

### 8. Jalankan Server
```bash
php artisan serve
```

Aplikasi akan tersedia di `http://127.0.0.1:8000`

---

## Struktur Proyek

Struktur direktori utama proyek ini:

```
crud5/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── KaryawanController.php    # Controller untuk CRUD karyawan
│   └── Models/
│       └── karyawan.php                   # Model Eloquent untuk tabel karyawans
├── database/
│   └── migrations/
│       └── 2026_04_19_063756_create_karyawans_table.php  # Migration tabel karyawan
├── resources/
│   └── views/
│       └── karyawan/
│           ├── index.blade.php            # Halaman daftar karyawan
│           ├── create.blade.php           # Halaman tambah karyawan
│           └── edit.blade.php             # Halaman edit karyawan
├── routes/
│   └── web.php                            # Definisi route aplikasi
└── composer.json                          # Dependency PHP
```

---

## Fitur

Proyek ini menyediakan fitur-fitur berikut:

| Fitur | Deskripsi |
|-------|-----------|
| **Tambah Karyawan** | Form untuk menambahkan data karyawan baru |
| **Lihat Daftar** | Menampilkan semua data karyawan dalam tabel |
| **Edit Karyawan** | Form untuk memperbarui data karyawan yang ada |
| **Hapus Karyawan** | Menghapus data karyawan dengan konfirmasi |
| **Validasi Form** | Validasi input untuk nama, email, dan alamat |

---

## Panduan Penggunaan

### 1. Menambahkan Karyawan
1. Buka halaman utama (`/karyawan`)
2. Klik tombol **"Tambah Karyawan"**
3. Isi formulir dengan data karyawan:
   - Nama (wajib)
   - Email (wajib, format email)
   - Alamat (wajib)
   - Nomor Telepon (wajib)
4. Klik tombol **"Simpan"**
5. Anda akan diarahkan kembali ke halaman daftar dengan pesan sukses

### 2. Mengedit Karyawan
1. Pada tabel daftar karyawan, klik tombol **"Edit"** pada baris yang ingin diubah
2. Ubah data yang diperlukan pada formulir
3. Klik tombol **"Update"**
4. Anda akan diarahkan kembali ke halaman daftar dengan pesan sukses

### 3. Menghapus Karyawan
1. Pada tabel daftar karyawan, klik tombol **"Hapus"** pada baris yang ingin dihapus
2. Data karyawan akan dihapus dan Anda akan diarahkan kembali ke halaman daftar

---

## Route

Berikut adalah daftar route yang tersedia di aplikasi ini:

| Method | URI | Nama Route | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/karyawan` | `karyawan.index` | Menampilkan daftar karyawan |
| GET | `/karyawan/create` | `karyawan.create` | Menampilkan form tambah karyawan |
| POST | `/karyawan/store` | `karyawan.store` | Menyimpan data karyawan baru |
| GET | `/karyawan/{id}/edit` | `karyawan.edit` | Menampilkan form edit karyawan |
| PUT | `/karyawan/{id}` | `karyawan.update` | Memperbarui data karyawan |
| DELETE | `/karyawan/{id}` | `karyawan.destroy` | Menghapus data karyawan |

---

## Teknologi yang Digunakan

- **Framework**: Laravel 10
- **PHP**: >= 8.1
- **Database**: MySQL/MariaDB
- **Frontend**: Bootstrap 5.3
- **Template Engine**: Blade Template
- **Web Server**: Built-in PHP Server / Laragon

---

## Catatan

- Proyek ini menggunakan Laravel 10 dengan PHP 8.1+
- Validasi form dilakukan di controller menggunakan Laravel Validation
- CSRF Protection aktif untuk semua form (menggunakan `@csrf` directive)
- Model menggunakan `$fillable` untuk mass assignment yang aman

---

## Lisensi

Proyek ini adalah open-sourced software yang dilisensikan di bawah [MIT license](https://opensource.org/licenses/MIT).
