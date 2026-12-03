# Student Dashboard API

## Deskripsi

Student Dashboard API merupakan API backend yang dirancang untuk mengelola data siswa dan informasi dashboard. Proyek ini menggunakan Node-RED untuk membangun API, Directus sebagai sistem manajemen data dan autentikasi, serta PostgreSQL sebagai database.

API ini menyediakan endpoint untuk autentikasi administrator, mengambil statistik dashboard, mengelola data siswa, mengelola pengaturan dashboard, dan mengubah password administrator.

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

Melakukan autentikasi administrator menggunakan email dan password melalui Directus. Jika login berhasil, API mengembalikan access token dan informasi masa berlaku token.

### 2. Dashboard Overview

- Menampilkan sapaan administrator berdasarkan nama admin dan pengaturan sekolah.
- Menampilkan informasi tahun ajaran dan semester.
- Menampilkan statistik siswa, meliputi total siswa, siswa perempuan, siswa laki-laki, dan total kelas.
- Menampilkan cuplikan 5 siswa teratas berdasarkan urutan data siswa.
- Menampilkan daftar siswa dengan status tidak aktif.

### 3. Manajemen Siswa

- Mendapatkan semua data siswa.
- Menambahkan data siswa baru.
- Memperbarui data siswa.
- Menghapus data siswa.

### 4. Pengaturan Dashboard

- Mendapatkan informasi pengaturan dashboard.
- Memperbarui informasi pengaturan dashboard.
- Mengelola informasi administrator dan identitas sekolah.

### 5. Change Password Administrator

- Memverifikasi password lama administrator.
- Memvalidasi password baru dan konfirmasi password.
- Memperbarui password akun administrator yang sedang diautentikasi.
- Mengirimkan respons berhasil atau gagal setelah proses perubahan password.

## Endpoint API

**Base URL:**

```text
http://localhost:1880/gesya/dashboard
```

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

**Method:** `PATCH`

**Endpoint:** `/change-password`

**Headers:**

```text
Authorization: Bearer <access_token>
Content-Type: application/json
```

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
- Password lama harus sesuai dengan password administrator.
- Password baru dan konfirmasi password harus sama.
- Permintaan harus menggunakan token autentikasi yang valid.

**Contoh Response Berhasil:**

```json
{
  "success": true,
  "message": "Password admin berhasil diperbarui"
}
```

## Struktur Data

### 1. Data Siswa

Data siswa disimpan dalam koleksi `students`.

| Field | Deskripsi |
|---|---|
| id | ID siswa |
| nis | Nomor Induk Siswa |
| name | Nama siswa |
| class | Kelas siswa |
| gender | Jenis kelamin siswa |
| status | Status siswa |

### 2. Data Pengaturan

Data pengaturan dashboard disimpan dalam koleksi `app_settings`.

| Field | Deskripsi |
|---|---|
| school_name | Nama sekolah |
| admin_name | Nama administrator |
| nip | Nomor Induk Pegawai |
| jabatan | Jabatan administrator |
| telepon | Nomor telepon administrator |
| npsn | Nomor Pokok Sekolah Nasional |
| email | Email administrator |
| emailSekolah | Email sekolah |
| teleponSekolah | Nomor telepon sekolah |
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

**Alur Login**

Node-RED menerima email dan password dari client, kemudian meneruskan permintaan autentikasi ke Directus. Jika autentikasi berhasil, Directus mengembalikan token yang diteruskan kepada client.

**Alur Dashboard Overview**

Node-RED mengambil data siswa dari koleksi `students` dan informasi pengaturan dari koleksi `app_settings`. Data tersebut kemudian diolah untuk menghasilkan informasi dashboard.

**Alur Manajemen Siswa**

Client mengirimkan permintaan untuk mengambil, menambahkan, memperbarui, atau menghapus data siswa. Node-RED memproses permintaan tersebut dan meneruskannya ke Directus.

**Alur Pengaturan Dashboard**

Node-RED mengambil atau memperbarui informasi pengaturan yang tersimpan pada koleksi `app_settings`.

**Alur Change Password**

Node-RED mengambil identitas administrator berdasarkan token autentikasi, memverifikasi password lama melalui Directus, kemudian meneruskan permintaan perubahan password menggunakan kredensial server yang telah dikonfigurasi.

## Pengujian API

Pengujian endpoint dilakukan menggunakan Postman untuk memastikan setiap fitur dapat berjalan sesuai fungsinya.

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

### 1. Persiapan Node.js dan Node-RED

Pastikan Node.js dan Node-RED sudah terinstal.

Jalankan Node-RED melalui terminal:

```bash
node-red
```

Buka Node-RED melalui browser:

```text
http://localhost:1880
```

### 2. Menjalankan Directus dan PostgreSQL

Pastikan Directus dan PostgreSQL sudah berjalan.

Akses Directus melalui browser:

```text
http://localhost:8055
```

### 3. Konfigurasi Environment Variables

Konfigurasikan environment variables yang diperlukan pada Node-RED:

```env
DIRECTUS_URL=http://localhost:8055
DIRECTUS_TOKEN=your_directus_token
```

Keterangan:

- `DIRECTUS_URL` digunakan untuk menghubungkan Node-RED dengan Directus.
- `DIRECTUS_TOKEN` digunakan untuk autentikasi server saat menjalankan operasi yang membutuhkan hak akses administrator.

**Catatan keamanan:**

- Jangan membagikan token atau password kepada orang lain.
- Jangan mengunggah token asli ke repository GitHub.
- Simpan kredensial di environment variables dan jangan menuliskannya langsung di dalam kode.

### 4. Import Flow Node-RED

1. Buka Node-RED.
2. Pilih menu Import.
3. Masukkan file flow Node-RED.
4. Periksa konfigurasi node dan environment variables.
5. Klik Deploy untuk menjalankan flow.

### 5. Pengujian API

Gunakan Postman untuk menguji endpoint API.

Base URL:

```text
http://localhost:1880/gesya/dashboard
```

Pastikan Node-RED dan Directus sudah berjalan sebelum melakukan pengujian.

## Author

**Gesya Putri**
