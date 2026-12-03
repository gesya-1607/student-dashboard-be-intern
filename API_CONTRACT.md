# API Contract

Dokumentasi API ini menjelaskan endpoint, request, dan response yang tersedia pada Student Dashboard API.

## Base URL

`http://localhost:1880/gesya/dashboard`

## 1. Login Admin

**Endpoint**

`POST /login`

**Deskripsi**

Melakukan autentikasi administrator menggunakan email dan password melalui Directus.

**Request Body**

```json
{
  "email": "destina.admin@gmail.com",
  "password": "baru123456"
}
```

**Response Berhasil**

```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "access_token": "ACCESS_TOKEN",
    "expires": 900000,
    "refresh_token": "REFRESH_TOKEN"
  }
}
```

**Response Gagal**

```json
{
  "success": false,
  "message": "Email atau password salah"
}
```

## 2. Dashboard Overview

**Endpoint**

`GET /overview`

**Deskripsi**

Mengambil ringkasan informasi dashboard yang meliputi sapaan administrator, informasi sekolah, statistik siswa, 5 siswa teratas, dan daftar siswa tidak aktif.

**Response**

```json
{
  "success": true,
  "data": {
    "greeting": {
      "admin_name": "Gesya Putri",
      "school_name": "SMK Telkom Malang",
      "academic_year": "2026/2027",
      "semester": "ganjil"
    },
    "stats": {
      "total_students": 7,
      "female_students": 4,
      "male_students": 3,
      "total_classes": 4
    },
    "top_students": [
      {
        "id": 1,
        "nis": "2022001",
        "name": "Andi Pratama",
        "class": "XII RPL 1",
        "gender": "male",
        "status": "active"
      },
      {
        "id": 2,
        "nis": "2022002",
        "name": "Siti Aulia",
        "class": "XII RPL 1",
        "gender": "female",
        "status": "active"
      },
      {
        "id": 3,
        "nis": "2022005",
        "name": "Rizky Pratama",
        "class": "XI RPL 2",
        "gender": "male",
        "status": "inactive"
      },
      {
        "id": 4,
        "nis": "24251018",
        "name": "Putri padang",
        "class": "XII RPL 1",
        "gender": "female",
        "status": "active"
      },
      {
        "id": 5,
        "nis": "24251019",
        "name": "apriia putri",
        "class": "XII RPL 1",
        "gender": "female",
        "status": "active"
      }
    ],
    "inactive_students": [
      {
        "id": 3,
        "nis": "2022005",
        "name": "Rizky Pratama",
        "class": "XI RPL 2",
        "gender": "male",
        "status": "inactive"
      }
    ]
  }
}
```

**Field Response**

| Field | Tipe Data | Deskripsi |
|---|---|---|
| success | Boolean | Status keberhasilan request |
| data | Object | Data utama dashboard |
| greeting | Object | Informasi sapaan administrator |
| admin_name | String | Nama administrator |
| school_name | String | Nama sekolah |
| academic_year | String | Tahun ajaran |
| semester | String | Semester akademik |
| stats | Object | Statistik siswa |
| total_students | Number | Jumlah seluruh siswa |
| female_students | Number | Jumlah siswa perempuan |
| male_students | Number | Jumlah siswa laki-laki |
| total_classes | Number | Jumlah kelas unik |
| top_students | Array | Maksimal 5 data siswa pertama |
| inactive_students | Array | Daftar siswa dengan status tidak aktif |

## 3. Get All Students

**Endpoint**

`GET /students`

**Deskripsi**

Mengambil seluruh data siswa yang tersimpan dalam sistem.

**Response**

```json
{
  "success": true,
  "total": 7,
  "data": [
    {
      "id": 1,
      "date_created": "2026-11-23T09:09:24.769Z",
      "date_updated": null,
      "nis": "2022001",
      "name": "Andi Pratama",
      "class": "XII RPL 1",
      "gender": "male",
      "status": "active"
    }
  ]
}
```

**Field Response**

| Field | Tipe Data | Deskripsi |
|---|---|---|
| success | Boolean | Status keberhasilan request |
| total | Number | Jumlah data siswa |
| data | Array | Daftar data siswa |
| id | Number | ID siswa |
| date_created | String | Tanggal data dibuat |
| date_updated | String / Null | Tanggal data diperbarui |
| nis | String | Nomor Induk Siswa |
| name | String | Nama siswa |
| class | String | Kelas siswa |
| gender | String | Jenis kelamin |
| status | String | Status siswa |

## 4. Create Student

**Endpoint**

`POST /students`

**Deskripsi**

Menambahkan data siswa baru ke dalam sistem.

**Request Body**

```json
{
  "nis": "TEST001",
  "name": "Testing Student",
  "class": "XII RPL 1",
  "gender": "male",
  "status": "active"
}
```

**Response**

```json
{
  "success": true,
  "message": "Data siswa berhasil ditambahkan",
  "data": {
    "id": 8,
    "nis": "TEST001",
    "nama": "Testing Student",
    "kelas": "XII RPL 1",
    "jenis_kelamin": "Laki-laki",
    "status": "Aktif"
  }
}
```

## 5. Update Student

**Endpoint**

`PATCH /students/:id`

**Deskripsi**

Memperbarui data siswa berdasarkan ID siswa.

**Request Body**

```json
{
  "name": "Testing Student Updated",
  "class": "XII RPL 2",
  "gender": "male",
  "status": "active"
}
```

**Response**

```json
{
  "success": true,
  "message": "Data siswa berhasil diperbarui",
  "data": {
    "id": 8,
    "nis": "TEST001",
    "nama": "Testing Student Updated",
    "kelas": "XII RPL 2",
    "jenis_kelamin": "Laki-laki",
    "status": "Aktif"
  }
}
```

## 6. Delete Student

**Endpoint**

`DELETE /students/:id`

**Deskripsi**

Menghapus data siswa berdasarkan ID siswa.

**Response**

```json
{
  "success": true,
  "message": "Data siswa berhasil dihapus"
}
```

## 7. Get Settings

**Endpoint**

`GET /settings`

**Deskripsi**

Mengambil data pengaturan dashboard yang tersimpan pada Directus, meliputi informasi sekolah dan administrator.

**Response**

```json
{
  "success": true,
  "message": "Pengaturan berhasil diambil",
  "data": {
    "school_name": "SMK Telkom Malang",
    "admin_name": "Destina Amelia",
    "nip": "0985467908172583",
    "jabatan": "Kepala Sekolah",
    "telepon": "081234567890",
    "npsn": "12345678",
    "email": "admin@smktelkommalang.sch.id",
    "emailSekolah": "info@smktelkommalang.sch.id",
    "teleponSekolah": "082345678901",
    "academic_year": "2026/2027",
    "semester": "ganjil"
  }
}
```

**Field Response**

| Field | Tipe Data | Deskripsi |
|---|---|---|
| success | Boolean | Status keberhasilan request |
| message | String | Pesan hasil request |
| data | Object | Data pengaturan dashboard |
| school_name | String | Nama sekolah |
| admin_name | String | Nama administrator |
| nip | String | Nomor Induk Pegawai |
| jabatan | String | Jabatan administrator |
| telepon | String | Nomor telepon administrator |
| npsn | String | Nomor Pokok Sekolah Nasional |
| email | String | Email administrator |
| emailSekolah | String | Email sekolah |
| teleponSekolah | String | Nomor telepon sekolah |
| academic_year | String | Tahun ajaran |
| semester | String | Semester akademik |

## 8. Update Settings

**Endpoint**

`PATCH /settings`

**Deskripsi**

Memperbarui pengaturan dashboard, meliputi informasi sekolah, informasi administrator, tahun ajaran, dan semester.

**Request Body**

```json
{
  "school_name": "SMK Telkom Malang",
  "admin_name": "Destina Amelia",
  "nip": "0985467908172583",
  "jabatan": "Kepala Sekolah",
  "telepon": "081234567890",
  "npsn": "12345678",
  "email": "admin@smktelkommalang.sch.id",
  "emailSekolah": "info@smktelkommalang.sch.id",
  "teleponSekolah": "082345678901",
  "academic_year": "2026/2027",
  "semester": "ganjil"
}
```

**Response**

```json
{
  "success": true,
  "message": "Settings berhasil diperbarui",
  "data": {
    "id": 1,
    "school_name": "SMK Telkom Malang",
    "admin_name": "Destina Amelia",
    "nip": "0985467908172583",
    "jabatan": "Kepala Sekolah",
    "telepon": "081234567890",
    "npsn": "12345678",
    "email": "admin@smktelkommalang.sch.id",
    "emailSekolah": "info@smktelkommalang.sch.id",
    "teleponSekolah": "082345678901",
    "academic_year": "2026/2027",
    "semester": "ganjil"
  }
}
```

**Field Response**

| Field | Tipe Data | Deskripsi |
|---|---|---|
| success | Boolean | Status keberhasilan request |
| message | String | Pesan hasil request |
| data | Object | Data pengaturan dashboard |
| id | Number | ID pengaturan |
| school_name | String | Nama sekolah |
| admin_name | String | Nama administrator |
| nip | String | Nomor Induk Pegawai |
| jabatan | String | Jabatan administrator |
| telepon | String | Nomor telepon administrator |
| npsn | String | Nomor Pokok Sekolah Nasional |
| email | String | Email administrator |
| emailSekolah | String | Email sekolah |
| teleponSekolah | String | Nomor telepon sekolah |
| academic_year | String | Tahun ajaran |
| semester | String | Semester akademik |

## 9. Change Password Admin

**Endpoint**

`PATCH /change-password`

**Deskripsi**

Mengubah password administrator melalui proses verifikasi password lama dan validasi password baru. Proses perubahan password dilakukan melalui Directus.

**Headers**

| Key | Value |
|---|---|
| Authorization | Bearer ACCESS_TOKEN |
| Content-Type | application/json |

**Request Body**

```json
{
  "oldPassword": "PASSWORD_LAMA",
  "newPassword": "PASSWORD_BARU",
  "confirmPassword": "PASSWORD_BARU"
}
```

**Field Request**

| Field | Tipe Data | Deskripsi |
|---|---|---|
| oldPassword | String | Password administrator saat ini |
| newPassword | String | Password baru yang ingin digunakan |
| confirmPassword | String | Konfirmasi password baru |

**Validasi**

- Semua field password wajib diisi.
- Password lama harus sesuai dengan akun administrator.
- Password baru dan konfirmasi password harus sama.
- Request harus menggunakan access token yang valid.

**Response Berhasil**

```json
{
  "success": true,
  "message": "Password admin berhasil diperbarui"
}
```

**Response Gagal**

Contoh password lama tidak sesuai:

```json
{
  "success": false,
  "message": "Password lama tidak sesuai"
}
```

Contoh token tidak valid:

```json
{
  "errors": [
    {
      "message": "Token expired.",
      "extensions": {
        "code": "TOKEN_EXPIRED"
      }
    }
  ]
}
```

## Status Response

| Status | Deskripsi |
|---|---|
| success: true | Request berhasil diproses |
| success: false | Request gagal diproses |

## Catatan

- API menggunakan HTTP untuk komunikasi antara client dan backend.
- Backend API dibangun menggunakan Node-RED.
- Directus digunakan sebagai sistem manajemen data dan autentikasi.
- PostgreSQL digunakan sebagai database.
- API diuji menggunakan Postman.
