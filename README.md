# Student Dashboard API

## Deskripsi

Student Dashboard API merupakan API backend yang dirancang untuk mengelola data siswa dan informasi dashboard. Proyek ini menggunakan Node-RED untuk membangun API dan Directus sebagai sistem manajemen data yang terhubung dengan PostgreSQL.

API ini menyediakan endpoint untuk melakukan autentikasi administrator, mengambil statistik dashboard, mengelola data siswa, mengelola pengaturan dashboard, serta mengubah password administrator.

## Tujuan

- Menyediakan API untuk pengelolaan data siswa.
- Menampilkan statistik siswa pada dashboard.
- Mendukung operasi CRUD pada data siswa.
- Mengelola pengaturan dashboard.
- Mengintegrasikan Node-RED dengan Directus dan PostgreSQL.
- Menyediakan autentikasi administrator melalui Directus.
- Menyediakan fitur perubahan password administrator.

## Teknologi yang Digunakan

| Teknologi | Deskripsi |
|---|---|
| Node-RED | Pengembangan API backend |
| Directus | Sistem manajemen data dan autentikasi |
| PostgreSQL | Database |
| Postman | Pengujian API |
| HTTP | Komunikasi API |

## Fitur

### 1. Login Administrator

Melakukan autentikasi administrator menggunakan email dan password melalui Directus.

### 2. Dashboard Overview

- Menampilkan sapaan administrator berdasarkan nama admin dan pengaturan sekolah.
- Menampilkan informasi tahun ajaran dan semester.
- Menampilkan empat kartu statistik: Total Siswa, Siswa Perempuan, Siswa Laki-laki, dan Total Kelas.
- Menampilkan cuplikan 5 siswa teratas berdasarkan urutan data siswa.
- Menampilkan daftar siswa dengan status Tidak Aktif.

### 3. Manajemen Siswa

- Mendapatkan semua data siswa.
- Menambahkan data siswa.
- Memperbarui data siswa.
- Menghapus data siswa.

### 4. Pengaturan Dashboard

- Mendapatkan pengaturan dashboard.
- Memperbarui pengaturan dashboard.

### 5. Change Password Administrator

- Memverifikasi password lama administrator.
- Memvalidasi password baru dan konfirmasi password.
- Memperbarui password akun administrator yang sedang diautentikasi.
- Mengirimkan respons berhasil atau gagal setelah proses perubahan password.

## Endpoint API

**Base URL:**

`http://localhost:1880/gesya/dashboard`

| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/login` | Melakukan autentikasi administrator |
| GET | `/overview` | Mendapatkan ringkasan informasi dashboard |
| GET | `/students` | Mendapatkan semua data siswa |
| POST | `/students` | Menambahkan data siswa baru |
| PATCH | `/students/:id` | Memperbarui data siswa |
| DELETE | `/students/:id` | Menghapus data siswa |
| GET | `/settings` | Mendapatkan pengaturan dashboard |
| PATCH | `/settings` | Memperbarui pengaturan dashboard |
| PATCH | `/change-password` | Mengubah password administrator |

### Detail Endpoint Change Password

**Method:** PATCH

**Endpoint:** `/change-password`

**Headers:**

`Authorization: Bearer <access_token>`

`Content-Type: application/json`

**Request Body:**

```json
{
  "oldPassword": "password_lama",
  "newPassword": "password_baru",
  "confirmPassword": "password_baru"
}
```

**Validasi:**

- Semua field password wajib diisi.
- Password lama harus sesuai.
- Password baru dan konfirmasi password harus sama.
- Permintaan harus menggunakan token autentikasi yang valid.

**Contoh Response Berhasil:**

```json
{
  "success": true,
  "message": "Password admin berhasil diperbarui"
}
```

## Data Siswa

Data siswa memiliki beberapa field berikut:

| Field | Deskripsi |
|---|---|
| id | ID siswa |
| nis | Nomor Induk Siswa |
| name | Nama siswa |
| class | Kelas siswa |
| gender | Jenis kelamin siswa |
| status | Status siswa |

## Data Pengaturan

Pengaturan dashboard memiliki beberapa field berikut:

| Field | Deskripsi |
|---|---|
| school_name | Nama sekolah |
| admin_name | Nama administrator |
| email | Email administrator |
| academic_year | Tahun ajaran |
| semester | Semester akademik |

## Alur Sistem

```text
Client / Postman
       |
       v
    Node-RED
       |
       v
   HTTP Request
       |
       v
    Directus
       |
       v
  PostgreSQL
```

Node-RED menerima permintaan API dari client, memproses data, dan berkomunikasi dengan Directus. Directus mengelola data yang tersimpan di PostgreSQL.

Pada proses login, Node-RED meneruskan permintaan autentikasi ke Directus dan mengembalikan hasil autentikasi kepada client.

Pada proses Dashboard Overview, Node-RED mengambil data siswa dari koleksi `students` dan informasi pengaturan dari koleksi `app_settings`. Kedua data tersebut diolah untuk menghasilkan informasi sapaan administrator, statistik siswa, 5 siswa teratas, dan daftar siswa tidak aktif.

Pada proses Change Password, Node-RED memverifikasi identitas administrator dan password lama sebelum meneruskan permintaan perubahan password ke Directus.

## Pengujian API

Endpoint API telah diuji menggunakan Postman.

| Endpoint | Method | Status |
|---|---|---|
| Login Admin | POST | Berhasil |
| Dashboard Overview | GET | Berhasil |
| Get Students | GET | Berhasil |
| Create Student | POST | Berhasil |
| Update Student | PATCH | Berhasil |
| Delete Student | DELETE | Berhasil |
| Get Settings | GET | Berhasil |
| Update Settings | PATCH | Berhasil |
| Change Password | PATCH | Berhasil |

## Instalasi dan Konfigurasi

### 1. Instal Node-RED

Pastikan Node.js dan Node-RED telah terinstal.

Jalankan Node-RED:

```bash
node-red
```

Akses Node-RED melalui:

`http://localhost:1880`

### 2. Jalankan Directus

Pastikan Directus dan PostgreSQL telah berjalan.

Akses Directus melalui:

`http://localhost:8055`

### 3. Konfigurasi Environment Variables

Konfigurasikan environment variables yang diperlukan:

```env
DIRECTUS_URL=http://localhost:8055
DIRECTUS_TOKEN=your_directus_token
```

Simpan token dan kredensial secara aman. Jangan mengunggah nilai token atau password asli ke repository GitHub.

### 4. Import Flow Node-RED

Import konfigurasi flow Node-RED ke dalam Node-RED.

Deploy flow setelah proses import selesai.

### 5. Pengujian API

Gunakan Postman untuk menguji endpoint API.

**Base URL:**

`http://localhost:1880/gesya/dashboard`

## Author

Gesya Putri
