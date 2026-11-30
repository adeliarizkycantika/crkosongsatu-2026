
<!-- ================================================== -->
<!--                      HEADER                        -->
<!-- ================================================== -->

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:211B35,50:71539D,100:B49AD8&height=240&section=header&text=CR001&fontSize=52&fontColor=FFFFFF&fontAlignY=35&desc=Web%20Programming%20Practicum&descSize=20&descAlignY=55" alt="CR001 Banner"/>
</p>

<h2 align="center">Web Programming Practicum 2026</h2>

<p align="center">
  Web Development • Admin Panel • Database Management • Academic Learning
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Filament-v3-F59E0B?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/MariaDB-10.11-003545?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Academic%20Practicum-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Course-Web%20Programming-9575CD?style=flat-square"/>
  <img src="https://img.shields.io/badge/Semester-4-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Year-2026-9575CD?style=flat-square"/>
  <img src="https://img.shields.io/badge/Environment-Local%20.test-71539D?style=flat-square"/>
</p>

<p align="center">
  <a href="#tentang-repository">Tentang Repository</a> •
  <a href="#materi-praktikum">Materi Praktikum</a> •
  <a href="#modul-aplikasi">Modul Aplikasi</a> •
  <a href="#database-management">Database</a> •
  <a href="#arsitektur-sistem">Arsitektur</a> •
  <a href="#teknologi-dan-tools">Teknologi</a>
</p>

---

<!-- ================================================== -->
<!--                  ABOUT REPOSITORY                  -->
<!-- ================================================== -->

## Tentang Repository

**CRKosongSatu — Web Programming Practicum 2026** merupakan repository hasil pembelajaran dan praktikum mata kuliah Pemrograman Web pada semester 4 program studi Teknik Informatika, Universitas Esa Unggul.

Repository ini mendokumentasikan proses pembelajaran pengembangan aplikasi berbasis web menggunakan Laravel dan Filament, dengan fokus pada pengembangan panel administrasi, pengelolaan data akademik, operasi CRUD, perancangan database, serta pembagian hak akses pengguna.

Ruang lingkup praktikum mencakup pengelolaan data siswa, orang tua, mata pelajaran, jadwal pelajaran, dan akun pengguna.

Lingkungan pengembangan lokal menggunakan Docker Compose, PHP-FPM, Nginx, dan MariaDB. Pada konfigurasi pengembangan lokal juga tersedia layanan PostgreSQL dan Metabase sebagai komponen tambahan.

| Informasi | Keterangan |
| :--- | :--- |
| Nama Repository | CRKosongSatu |
| Kategori | Academic Practicum |
| Mata Kuliah | Pemrograman Web |
| Semester | 4 |
| Tahun | 2026 |
| Program Studi | Teknik Informatika |
| Universitas | Universitas Esa Unggul |
| Fokus Pembelajaran | Web Development dan Database Management |
| Framework | Laravel 12 |
| Admin Panel | Filament 3 |
| Environment | Local Development |
| Local Domain | `https://crkosongsatu.test` |
| Status | Pembelajaran dan Praktikum |

> Repository ini merupakan dokumentasi hasil pembelajaran akademik, bukan aplikasi produksi. Keberadaan source code tidak berarti seluruh fitur telah selesai diuji atau siap digunakan.

---

<!-- ================================================== -->
<!--                  LEARNING OBJECTIVES               -->
<!-- ================================================== -->

## Tujuan Pembelajaran

- Memahami struktur dan konsep dasar framework Laravel.
- Mempelajari pengembangan admin panel menggunakan Filament.
- Memahami operasi Create, Read, Update, dan Delete (CRUD).
- Mempelajari penggunaan Model, Controller, Migration, dan Seeder.
- Memahami perancangan database relasional.
- Mempelajari konsep Role, Permission, dan Policy.
- Memahami routing pada aplikasi web.
- Mempelajari struktur Blade Template.
- Mempelajari konfigurasi Docker Compose dan Nginx.
- Mengenal lingkungan database tambahan dan tools analitik.
- Mengelola source code menggunakan Git dan GitHub.

---

<!-- ================================================== -->
<!--                    PRACTICUM CONTENT               -->
<!-- ================================================== -->

## Materi Praktikum

| Materi | Fokus Pembelajaran |
| :--- | :--- |
| Laravel Framework | Struktur aplikasi dan pengembangan backend. |
| Filament Admin Panel | Resource, form, table, dan halaman pengelolaan data. |
| CRUD Operations | Menambah, menampilkan, mengubah, dan menghapus data. |
| Model | Representasi data dan tabel database. |
| Controller | Pengelolaan request dan logika aplikasi. |
| Database Migration | Pendefinisian struktur tabel database. |
| Database Seeder | Pengisian data awal untuk kebutuhan pengembangan. |
| Role dan Permission | Pembagian hak akses pengguna. |
| Authorization Policy | Pengaturan izin terhadap resource aplikasi. |
| Activity Log | Pencatatan aktivitas pengguna. |
| Web Routing | Pengaturan jalur akses halaman web. |
| API Routing | Pengenalan struktur routing API. |
| Blade Template | Struktur tampilan aplikasi Laravel. |
| Docker Compose | Konfigurasi lingkungan pengembangan. |
| Nginx | Konfigurasi web server dan domain lokal. |
| PostgreSQL dan Metabase | Pengenalan layanan database dan analitik tambahan. |

---

<!-- ================================================== -->
<!--                    APPLICATION MODULES             -->
<!-- ================================================== -->

## Modul Aplikasi

Praktikum menggunakan konteks pengelolaan data administrasi akademik sebagai bahan pembelajaran pengembangan aplikasi berbasis web.

### 01 — Manajemen Siswa

<p>
  <img src="https://img.shields.io/badge/Module-Student%20Management-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Concept-CRUD-9575CD?style=flat-square"/>
</p>

Modul pembelajaran pengelolaan data siswa melalui Filament Resource.

| Komponen | File |
| :--- | :--- |
| Model | `Student.php` |
| Controller | `StudentController.php` |
| Resource | `StudentResource.php` |
| Seeder | `StudentSeeder.php` |
| Policy | `StudentPolicy.php` |

Halaman Resource yang tersedia:

- ListStudents
- CreateStudent
- EditStudent

**Fokus:** Student Data Management dan CRUD Operations.

---

### 02 — Manajemen Orang Tua

<p>
  <img src="https://img.shields.io/badge/Module-Parent%20Management-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Concept-CRUD-9575CD?style=flat-square"/>
</p>

Modul pembelajaran pengelolaan informasi orang tua atau wali siswa.

| Komponen | File |
| :--- | :--- |
| Model | `Ortu.php` |
| Controller | `OrtuController.php` |
| Resource | `OrtuResource.php` |
| Seeder | `OrtuSeeder.php` |
| Policy | `OrtuPolicy.php` |

Halaman Resource yang tersedia:

- ListOrtus
- CreateOrtu
- EditOrtu

**Fokus:** Parent Data Management.

---

### 03 — Manajemen Mata Pelajaran

<p>
  <img src="https://img.shields.io/badge/Module-Subject%20Management-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Concept-Academic%20Data-9575CD?style=flat-square"/>
</p>

Modul pembelajaran pengelolaan data mata pelajaran.

| Komponen | File |
| :--- | :--- |
| Model | `Subject.php` |
| Controller | `SubjectController.php` |
| Resource | `SubjectResource.php` |
| Seeder | `SubjectSeeder.php` |
| Policy | `SubjectPolicy.php` |

Halaman Resource yang tersedia:

- ListSubjects
- CreateSubject
- EditSubject

**Fokus:** Subject Management dan Academic Data Processing.

---

### 04 — Manajemen Jadwal

<p>
  <img src="https://img.shields.io/badge/Module-Schedule%20Management-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Concept-Academic%20Scheduling-9575CD?style=flat-square"/>
</p>

Modul pembelajaran pengelolaan data jadwal pelajaran melalui panel administrasi.

| Komponen | File |
| :--- | :--- |
| Model | `Schedule.php` |
| Controller | `ScheduleController.php` |
| Resource | `ScheduleResource.php` |
| Seeder | `ScheduleSeeder.php` |
| Policy | `SchedulePolicy.php` |

Halaman Resource yang tersedia:

- ListSchedules
- CreateSchedule
- EditSchedule

**Fokus:** Schedule Management dan CRUD Operations.

---

### 05 — Manajemen Pengguna

<p>
  <img src="https://img.shields.io/badge/Module-User%20Management-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Concept-Access%20Control-9575CD?style=flat-square"/>
</p>

Modul pembelajaran pengelolaan akun pengguna dan pembagian hak akses aplikasi.

| Komponen | File |
| :--- | :--- |
| Model | `User.php` |
| Resource | `UserResource.php` |
| Seeder | `UserSeeder.php` |
| Role Seeder | `RoleSeeder.php` |
| User Policy | `UserPolicy.php` |
| Role Policy | `RolePolicy.php` |

Halaman Resource yang tersedia:

- ListUsers
- CreateUser
- EditUser

**Fokus:** User Management dan Authorization.

---

### Komponen Tambahan

| Komponen | Fokus Pembelajaran |
| :--- | :--- |
| `AdminPanelProvider.php` | Konfigurasi panel administrasi Filament. |
| `EditProfile.php` | Pengelolaan profil pengguna. |
| `LatestAccessLogs.php` | Widget informasi aktivitas akses. |
| `ActivityPolicy.php` | Pengaturan izin terkait aktivitas pengguna. |
| `ParentsController.php` | Komponen controller terkait data orang tua. |

Daftar modul disusun berdasarkan struktur source code yang teridentifikasi. Ketersediaan setiap fungsi saat aplikasi dijalankan perlu diverifikasi melalui pengujian.

---

<!-- ================================================== -->
<!--                    CRUD WORKFLOW                   -->
<!-- ================================================== -->

## Konsep CRUD

Operasi CRUD merupakan salah satu fokus utama dalam praktikum pengelolaan data menggunakan Laravel dan Filament.

```mermaid
flowchart TD
    A[Administrator] --> B[Filament Admin Panel]
    B --> C{CRUD Resource}
    C --> D[Create]
    C --> E[Read]
    C --> F[Update]
    C --> G[Delete]
    D --> H[Laravel Model]
    E --> H
    F --> H
    G --> H
    H --> I[(MariaDB)]

    classDef user fill:#211B35,color:#ffffff,stroke:#211B35
    classDef system fill:#71539D,color:#ffffff,stroke:#71539D
    classDef process fill:#9575CD,color:#ffffff,stroke:#9575CD
    classDef database fill:#D8C4EF,color:#211B35,stroke:#71539D

    class A user
    class B,C,H system
    class D,E,F,G process
    class I database
```

| Operasi | Keterangan |
| :--- | :--- |
| Create | Menambahkan data baru. |
| Read | Menampilkan dan membaca data. |
| Update | Memperbarui data yang telah tersedia. |
| Delete | Menghapus data sesuai aturan dan hak akses. |

Diagram tersebut menggambarkan konsep umum CRUD yang dipelajari, bukan hasil pengujian seluruh operasi aplikasi.

---

<!-- ================================================== -->
<!--                    DATABASE MANAGEMENT             -->
<!-- ================================================== -->

## Database Management

### Database Utama — MariaDB

<p>
  <img src="https://img.shields.io/badge/MariaDB-10.11-003545?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Database-Relational-71539D?style=for-the-badge"/>
</p>

MariaDB merupakan database utama yang digunakan pada konfigurasi aplikasi Laravel di lingkungan pengembangan lokal.

### Database Migration

Migration digunakan untuk mendefinisikan struktur tabel database melalui source code Laravel.

| Tabel atau Kelompok Tabel | Fokus Pengelolaan |
| :--- | :--- |
| `users` | Data akun pengguna. |
| `students` | Data siswa. |
| `ortus` | Data orang tua atau wali. |
| `subjects` | Data mata pelajaran. |
| `schedules` | Data jadwal pelajaran. |
| Permission Tables | Role dan permission pengguna. |
| `activity_log` | Pencatatan aktivitas aplikasi. |
| Cache Tables | Pengelolaan cache aplikasi. |
| Jobs Tables | Pengelolaan antrean pekerjaan aplikasi. |

### Database Seeder

Seeder digunakan untuk menyiapkan data awal yang mendukung proses pembelajaran dan pengembangan aplikasi.

```text
database/seeders/
├── DatabaseSeeder.php
├── UserSeeder.php
├── RoleSeeder.php
├── StudentSeeder.php
├── OrtuSeeder.php
├── SubjectSeeder.php
└── ScheduleSeeder.php
```

---

### Database Tambahan — PostgreSQL

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
</p>

Konfigurasi Docker Compose pada lingkungan pengembangan lokal juga menyediakan layanan PostgreSQL 15.

PostgreSQL merupakan komponen database tambahan yang dapat digunakan sebagai bagian dari pembelajaran sistem basis data.

| Komponen | Keterangan |
| :--- | :--- |
| Database Engine | PostgreSQL |
| Versi Konfigurasi | 15 |
| Container | `sbdt_postgres` |
| Environment | Local Development |

Koneksi dan penggunaan PostgreSQL oleh aplikasi Laravel belum diverifikasi. Konfigurasi utama Laravel menggunakan MariaDB.

---

<!-- ================================================== -->
<!--                   BUSINESS INTELLIGENCE            -->
<!-- ================================================== -->

## Business Intelligence Environment

<p>
  <img src="https://img.shields.io/badge/Metabase-Business%20Intelligence-509EE3?style=for-the-badge&logo=metabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/Data%20Analytics-Learning-71539D?style=flat-square"/>
</p>

Metabase tersedia sebagai layanan tambahan dalam konfigurasi Docker Compose pada lingkungan pengembangan lokal.

Metabase merupakan tools Business Intelligence yang dapat digunakan untuk eksplorasi, visualisasi, dan analisis data.

### Potensi Ruang Lingkup Pembelajaran

- Pengenalan Business Intelligence.
- Pengenalan koneksi database.
- Eksplorasi data.
- Visualisasi data.
- Penyusunan dashboard analitik.
- Pengenalan query SQL untuk analisis.

| Komponen | Keterangan |
| :--- | :--- |
| Tools | Metabase |
| Container | `sbdt_metabase` |
| Environment | Docker Compose |
| Kategori | Business Intelligence dan Data Analytics |

> Bagian ini mendokumentasikan ketersediaan layanan Metabase dalam konfigurasi lokal. Dashboard, visualisasi, dan integrasi analitik belum diverifikasi sebagai hasil praktikum yang telah selesai.

---

<!-- ================================================== -->
<!--                      ACCESS CONTROL                -->
<!-- ================================================== -->

## Role dan Authorization

Praktikum juga mencakup struktur pembagian hak akses pengguna melalui Role, Permission, dan Policy.

Beberapa file Policy yang teridentifikasi pada source code lokal:

```text
app/Policies/
├── ActivityPolicy.php
├── OrtuPolicy.php
├── RolePolicy.php
├── SchedulePolicy.php
├── StudentPolicy.php
├── SubjectPolicy.php
└── UserPolicy.php
```

### Konsep yang Dipelajari

| Komponen | Keterangan |
| :--- | :--- |
| Authentication | Proses identifikasi pengguna. |
| Role | Pengelompokan pengguna berdasarkan peran. |
| Permission | Penentuan izin pengguna terhadap fungsi tertentu. |
| Policy | Pengaturan otorisasi terhadap resource aplikasi. |
| Activity Log | Pencatatan aktivitas sebagai bagian dari pengawasan sistem. |

Konfigurasi dan efektivitas hak akses perlu diperiksa lebih lanjut melalui pengujian aplikasi.

---

<!-- ================================================== -->
<!--                      WEB ROUTING                   -->
<!-- ================================================== -->

## Routing dan Blade Template

### Laravel Routes

```text
routes/
├── web.php
├── api.php
└── console.php
```

| File | Fokus Pembelajaran |
| :--- | :--- |
| `web.php` | Pengaturan routing halaman web. |
| `api.php` | Pengaturan struktur routing API. |
| `console.php` | Pengaturan perintah berbasis console. |

### Blade Template

Blade merupakan template engine Laravel yang digunakan untuk menyusun tampilan aplikasi berbasis web.

File tampilan yang teridentifikasi pada kondisi source code lokal:

```text
resources/views/
└── welcome.blade.php
```

Riwayat pengembangan juga menunjukkan adanya latihan komponen frontend, layout halaman, Bootstrap, CSS, dan JavaScript.

Sebagian komponen frontend mengalami perubahan selama proses praktikum dan tidak seluruhnya tersedia pada kondisi lokal saat ini.

---

<!-- ================================================== -->
<!--                    SYSTEM ARCHITECTURE             -->
<!-- ================================================== -->

## Arsitektur Sistem

Lingkungan pengembangan CRKosongSatu menggunakan Docker Compose untuk mengelola layanan aplikasi web, database, dan layanan tambahan.

```mermaid
flowchart TD
    A[Web Browser] -->|HTTPS crkosongsatu.test| B[Nginx]

    subgraph CORE["Web Application Environment"]
        B --> C[PHP 8.3-FPM]
        C --> D[Laravel 12]
        D --> E[Filament Admin Panel]
        D --> F[(MariaDB 10.11)]
    end

    subgraph ADDITIONAL["Additional Local Services"]
        G[(PostgreSQL 15)]
        H[Metabase]
    end

    classDef client fill:#211B35,color:#ffffff,stroke:#211B35
    classDef server fill:#71539D,color:#ffffff,stroke:#71539D
    classDef app fill:#9575CD,color:#ffffff,stroke:#9575CD
    classDef db fill:#D8C4EF,color:#211B35,stroke:#71539D

    class A client
    class B,C server
    class D,E,H app
    class F,G db
```

Diagram tersebut menggambarkan arsitektur konseptual berdasarkan konfigurasi lokal. Hubungan PostgreSQL dan Metabase dengan aplikasi utama belum diverifikasi.

### Docker Containers

| Container | Teknologi | Fungsi |
| :--- | :--- | :--- |
| `crkosongsatu_php` | PHP 8.3-FPM | Menjalankan aplikasi Laravel. |
| `crkosongsatu_nginx` | Nginx | Web server aplikasi. |
| `crkosongsatu_db` | MariaDB 10.11 | Database utama aplikasi. |
| `sbdt_postgres` | PostgreSQL 15 | Layanan database tambahan. |
| `sbdt_metabase` | Metabase | Layanan Business Intelligence tambahan. |

Daftar tersebut berdasarkan konfigurasi Docker Compose lokal dan tidak menunjukkan bahwa semua container sedang berjalan.

---

<!-- ================================================== -->
<!--                  LOCAL DEVELOPMENT                 -->
<!-- ================================================== -->

## Local Development Environment

<p>
  <img src="https://img.shields.io/badge/Environment-Local%20Development-71539D?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Domain-crkosongsatu.test-9575CD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Protocol-HTTPS-71539D?style=for-the-badge"/>
</p>

Repository ini digunakan dalam lingkungan pengembangan lokal dengan konfigurasi custom local domain.

| Komponen | Konfigurasi |
| :--- | :--- |
| APP_ENV | local |
| APP_URL | `https://crkosongsatu.test` |
| ASSET_URL | `https://crkosongsatu.test` |
| Nginx Server Name | `crkosongsatu.test` |
| Database Connection | mariadb |
| Application Runtime | PHP-FPM |
| Containerization | Docker Compose |
| Public Live Demo | Tidak tersedia |

### Local Application Access

```text
https://crkosongsatu.test
```

Domain tersebut merupakan alamat lokal untuk kebutuhan pembelajaran dan pengembangan aplikasi.

Alamat ini bukan website publik. Akses membutuhkan konfigurasi domain lokal, sertifikat HTTPS, dependencies aplikasi, dan layanan Docker yang sesuai.

---

<!-- ================================================== -->
<!--                     PROJECT STRUCTURE              -->
<!-- ================================================== -->

## Struktur Project

```text
crkosongsatu/
│
├── db/
│   └── conf.d/
│
├── nginx/
│   └── default.conf
│
├── php/
│   └── Dockerfile
│
├── src/
│   ├── app/
│   │   ├── Models/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   ├── Filament/
│   │   │   ├── Admin/
│   │   │   │   ├── Resources/
│   │   │   │   └── Widgets/
│   │   │   └── Pages/
│   │   ├── Policies/
│   │   └── Providers/
│   │
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   │
│   ├── resources/
│   │   └── views/
│   │
│   ├── routes/
│   └── composer.json
│
├── .gitignore
└── docker-compose.yml
```

### Keterangan Struktur

| Folder atau File | Fungsi |
| :--- | :--- |
| `app/Models` | Representasi data aplikasi. |
| `app/Http/Controllers` | Pengelolaan request dan logika aplikasi. |
| `app/Filament` | Resource, widget, dan halaman panel administrasi. |
| `app/Policies` | Pengaturan otorisasi pengguna. |
| `app/Providers` | Konfigurasi service dan panel aplikasi. |
| `database/migrations` | Pendefinisian struktur database. |
| `database/seeders` | Pengisian data awal. |
| `resources/views` | Tampilan aplikasi menggunakan Blade. |
| `routes` | Pengaturan routing aplikasi. |
| `docker-compose.yml` | Konfigurasi layanan Docker. |

Struktur tersebut merupakan ringkasan folder utama yang relevan untuk pembelajaran. File runtime database dan konfigurasi sensitif tidak dirinci.

<p>
  <a href="./src/app">
    <img src="https://img.shields.io/badge/Source%20Code-Application-71539D?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="./src/app/Filament">
    <img src="https://img.shields.io/badge/Filament-Resources-9575CD?style=for-the-badge"/>
  </a>
  <a href="./src/database/migrations">
    <img src="https://img.shields.io/badge/Database-Migrations-71539D?style=for-the-badge"/>
  </a>
</p>

---

<!-- ================================================== -->
<!--                    TECHNOLOGY STACK                -->
<!-- ================================================== -->

## Teknologi dan Tools

### Bahasa Pemrograman dan Framework

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel"/>
</p>

<p>
  <img src="https://img.shields.io/badge/PHP-8.3-71539D?style=flat-square&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/Laravel-12-9575CD?style=flat-square&logo=laravel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Filament-v3-F59E0B?style=flat-square"/>
</p>

### Frontend Development

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js,bootstrap"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Blade-Template%20Engine-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Frontend-Learning-9575CD?style=flat-square"/>
</p>

### Database dan Data Analytics

<p>
  <img src="https://skillicons.dev/icons?i=postgres"/>
</p>

<p>
  <img src="https://img.shields.io/badge/MariaDB-10.11-003545?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Metabase-509EE3?style=for-the-badge&logo=metabase&logoColor=white"/>
</p>

<p>
  <img src="https://img.shields.io/badge/SQL-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Database%20Management-9575CD?style=flat-square"/>
  <img src="https://img.shields.io/badge/Business%20Intelligence-71539D?style=flat-square"/>
</p>

### Server dan Containerization

<p>
  <img src="https://skillicons.dev/icons?i=docker,nginx"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Docker-71539D?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker%20Compose-9575CD?style=flat-square"/>
  <img src="https://img.shields.io/badge/Nginx-71539D?style=flat-square&logo=nginx&logoColor=white"/>
  <img src="https://img.shields.io/badge/HTTPS-9575CD?style=flat-square"/>
</p>

### Development Tools

<p>
  <img src="https://skillicons.dev/icons?i=vscode,git,github"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Git-71539D?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-9575CD?style=flat-square&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/macOS-71539D?style=flat-square&logo=apple&logoColor=white"/>
</p>

### Technology Requirements

| Teknologi | Versi atau Persyaratan |
| :--- | :--- |
| PHP Requirement | ^8.2 |
| PHP Docker Runtime | 8.3-FPM |
| Laravel | ^12.0 |
| Filament | ^3.3 |
| MariaDB | 10.11 |
| PostgreSQL | 15 |
| Metabase | latest (image tag pada konfigurasi lokal) |
| Nginx | Web Server |

---

<!-- ================================================== -->
<!--                  LEARNING OUTCOMES                 -->
<!-- ================================================== -->

## Kompetensi yang Dikembangkan

| Bidang | Fokus Pembelajaran |
| :--- | :--- |
| Web Development | Pengembangan aplikasi berbasis web. |
| Backend Development | Struktur backend menggunakan Laravel. |
| Admin Panel Development | Pengembangan Resource menggunakan Filament. |
| CRUD Operations | Pengelolaan data aplikasi. |
| Database Management | Migration, Seeder, dan database relasional. |
| Authorization | Role, Permission, dan Policy. |
| Frontend Development | Blade Template, HTML, CSS, dan JavaScript. |
| API Learning | Pengenalan struktur routing API. |
| Business Intelligence | Pengenalan lingkungan tools analitik. |
| Containerization | Pengelolaan layanan menggunakan Docker Compose. |
| Web Server | Konfigurasi Nginx dan domain lokal. |
| Version Control | Pengelolaan source code menggunakan Git dan GitHub. |

---

<!-- ================================================== -->
<!--                  GETTING STARTED                   -->
<!-- ================================================== -->

## Panduan Mempelajari Repository

Untuk mempelajari repository ini, beberapa bagian source code yang dapat diperiksa antara lain:

### 1. Application Models

```text
src/app/Models/
```

### 2. Filament Resources

```text
src/app/Filament/Admin/Resources/
```

### 3. Database Migration dan Seeder

```text
src/database/migrations/
src/database/seeders/
```

### 4. Authorization Policies

```text
src/app/Policies/
```

### 5. Laravel Routing

```text
src/routes/
```

### 6. Environment Configuration

```text
src/composer.json
docker-compose.yml
php/Dockerfile
nginx/default.conf
```

> Prosedur instalasi ulang aplikasi belum diverifikasi secara menyeluruh. Gunakan lingkungan database baru, konfigurasi lokal, dan kredensial milik sendiri. File runtime database, private key, password, dan konfigurasi sensitif tidak seharusnya disertakan dalam repository publik.

---

<!-- ================================================== -->
<!--                     PROJECT STATUS                 -->
<!-- ================================================== -->

## Status Repository

<p>
  <img src="https://img.shields.io/badge/Status-Academic%20Practicum-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Purpose-Learning-9575CD?style=flat-square"/>
</p>

Repository ini merupakan dokumentasi pembelajaran Pemrograman Web semester 4 tahun 2026.

Fokus utama praktikum adalah memahami struktur aplikasi Laravel, pengembangan panel administrasi, pengelolaan database, dan lingkungan pengembangan berbasis Docker.

Dokumentasi disusun berdasarkan struktur source code dan konfigurasi pengembangan yang teridentifikasi. Sebagian konfigurasi dan perubahan lokal belum tentu sama dengan versi yang tersedia di GitHub.

Repository ini tidak ditujukan sebagai aplikasi produksi dan tidak mengklaim bahwa seluruh fitur telah selesai diuji.

---

<!-- ================================================== -->
<!--                      SCREENSHOTS                   -->
<!-- ================================================== -->

<!--

Bagian dokumentasi tampilan dapat ditambahkan
apabila screenshot praktikum tersedia.

## Tampilan Praktikum

- Admin Panel
- Student Management
- Parent Management
- Subject Management
- Schedule Management
- User Management

Gunakan screenshot fitur yang telah diverifikasi
dan samarkan seluruh informasi pribadi pengguna.

-->

<!-- ================================================== -->
<!--                       AUTHOR                       -->
<!-- ================================================== -->

## Author

**Adelia Rizky Cantika**

Mahasiswa S1 Teknik Informatika  
Universitas Esa Unggul

**Academic Information**

| Informasi | Keterangan |
| :--- | :--- |
| Mata Kuliah | Pemrograman Web |
| Semester | 4 |
| Tahun | 2026 |
| Kategori | Academic Practicum |

<p>
  <a href="https://github.com/adeliarizkycantika">
    <img src="https://img.shields.io/badge/GitHub-211B35?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://orcid.org/0009-0006-9358-3920">
    <img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/>
  </a>
</p>

---

<!-- ================================================== -->
<!--                       FOOTER                       -->
<!-- ================================================== -->

<p align="center">
  <i>
    Dokumentasi proses pembelajaran, eksplorasi teknologi,
    dan pengembangan kompetensi dalam pemrograman web.
  </i>
</p>

<p align="center">
  <strong>
    Keep Learning • Keep Building • Keep Growing
  </strong>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:211B35,50:71539D,100:B49AD8&height=110&section=footer" alt="Footer"/>
</p>
