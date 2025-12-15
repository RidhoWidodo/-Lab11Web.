# Lab11Web.
 - ***Nama    : Muhammaad Ridho Hafiedz***
 - ***Nim     : 312410195***
 - ***Matkul  : Pemrograman Web***
 - ***Dosen   : Agung Nugroho, M.Kom***

# 1. Persiapan Database
```sql
CREATE TABLE users (...)
```
 - Membuat tabel `users` untuk menyimpan data pengguna
 - Field penting: `username,` password (di-hash), `nama`
 - Password dienkripsi menggunakan `password_hash()` untuk keamanan

# 2. Update Routing (index.php)
```php
session_start();
$public_pages = ['home', 'user'];
if (!in_array($mod, $public_pages)) {
    if (!isset($_SESSION['is_login'])) {
        header('Location: user/login');
        exit();
    }
}
```
**Fungsi:**
- `session_start()`: Memulai session PHP
- Access Control: Mengecek apakah halaman yang diakses publik atau privat
- Redirect: Jika belum login dan mengakses halaman privat, diarahkan ke login
- White-list approach: Hanya `home` dan `user` yang bisa diakses tanpa login

# 3. Modul Login (module/user/login.php)
Proses Autentikasi:

 - Validasi Session: Cek jika sudah login, redirect ke home
 - Ambil Input: username dan password dari form
 - Query Database: Cari user berdasarkan username
 - Verifikasi Password:
```php
password_verify($password, $data['password'])
```
 - Set Session: Jika sukses, simpan data user di session
 - Redirect: Ke halaman artikel

**Keamanan:**

  - Menggunakan password_verify() untuk membandingkan password input dengan hash di database
  - Query menggunakan parameterized statement (harusnya) untuk mencegah SQL injection

# 4. Modul Logout (module/user/logout.php)
```sql
session_destroy();
```
 - Menghapus semua data session
 - Mengarahkan kembali ke halaman login

# 5. Dynamic Navigation (template/header.php)
```php
<?php if (isset($_SESSION['is_login'])): ?>
    <!-- Menu untuk user login -->
<?php else: ?>
    <!-- Menu untuk user belum login -->
<?php endif; ?>
```
**Fitur:**

 - Conditional Rendering: Menu berubah berdasarkan status login
 - Personalization: Menampilkan nama user di menu logout

**Flow Kerja Sistem**
1. User belum login → Hanya bisa akses home dan login
2. User akses halaman privat → Otomatis redirect ke login
3. Submit form login → Sistem verifikasi credentials
4. Login sukses →
 - Session dibuat
 - User bisa akses semua halaman
 - Menu berubah
 - Logout → Session dihapus, kembali ke state #1

# Keamanan yang Diimplementasikan
1. Password Hashing: Password disimpan dalam bentuk hash
2. Session-based Authentication: State login disimpan server-side
3. Access Control: Middleware-style protection di index.php
4. CSRF Protection: (Tidak diimplementasikan, tetapi penting untuk production)
