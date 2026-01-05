# Aplikasi Todo List – Back-End Web Development

## 📋 Gambaran Umum

Aplikasi Todo List adalah aplikasi web sederhana yang digunakan untuk mengelola daftar tugas pribadi. Aplikasi ini memiliki sistem login pengguna dan fitur untuk menambah, melihat, mengubah, serta menghapus tugas (CRUD).

## 👥 Anggota Tim

| Nama    | NIM       | Username GitHub   | Peran                |
| ------- | --------- | ----------------- | -------------------- |
| Harirs  | 240030058 |     Dhuarr        | Full-Stack Developer |
| Yoga    | 240030153 |    gusyoga3003    | Full-Stack Developer |
| Dimas   | 240030085 | anandhitadimas-oss| UI/UX designer       |

## 🛠️ Lingkungan Pengembangan

Aplikasi ini dikembangkan dengan teknologi berikut:

* *Server:* XAMPP (Apache, PHP 8.2, MySQL)
* *Database:* MySQL
* *Backend:* PHP Native
* *Frontend:* HTML, CSS, JavaScript, Bootstrap 5
* *Tools Pendukung:* VS Code, phpMyAdmin, Git

## 🚀 Fitur Aplikasi

### 1. Sistem Autentikasi

* Registrasi akun pengguna
* Login dan logout
* Password disimpan secara aman menggunakan password_hash()
* Session pengguna dengan batas waktu 30 menit

### 2. Manajemen Tugas (CRUD)

* *Tambah Tugas:* Pengguna dapat menambahkan tugas baru
* *Lihat Tugas:* Menampilkan semua tugas milik pengguna
* *Edit Tugas:* Mengubah judul, deskripsi, tanggal, dan status tugas
* *Hapus Tugas:* Menghapus tugas yang tidak diperlukan

### 3. Manajemen Session

* Session otomatis berakhir setelah 30 menit tidak aktif
* Pengelolaan session yang aman

## 📁 Struktur Folder


todo-app/
├── config/database.php
├── includes/
├── index.php
├── register.php
├── login.php
├── logout.php
├── dashboard.php
├── add-task.php
├── tasks.php
├── edit-task.php
└── README.md


## 🗃️ Struktur Database

Aplikasi menggunakan dua tabel utama, yaitu users dan tasks.

sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tasks (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    due_date DATE,
    status ENUM('pending', 'completed') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);


## 📦 Cara Instalasi

1. Install XAMPP di komputer
2. Letakkan folder project di dalam folder htdocs
3. Buat database dengan nama todo_app melalui phpMyAdmin
4. Jalankan query SQL untuk membuat tabel
5. Buka aplikasi melalui browser dengan alamat:
   http://localhost/todo-app

## 🔒 Keamanan Aplikasi

* Password disimpan dalam bentuk hash
* Menggunakan prepared statement untuk mencegah SQL Injection
* Menggunakan htmlspecialchars() untuk mencegah XSS
* Session memiliki batas waktu 30 menit

## 📊 Pengujian

* Pengujian manual untuk semua fitur CRUD
* Pengujian keamanan (SQL Injection dan XSS)
* Pengujian alur penggunaan aplikasi oleh user