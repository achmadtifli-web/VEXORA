# LIMMS 🔬📦

**Laboratory Inventory and Maintenance Management System**  
*Tugas Mata Kuliah Rekayasa Perangkat Lunak (RPL) — Universitas Hasanuddin*

LIMMS adalah sistem informasi manajemen inventaris dan pemeliharaan peralatan laboratorium berbasis web. Aplikasi ini mengintegrasikan registrasi aset, kategorisasi & pelacakan lokasi, alur peminjaman dan pengembalian per item berbasis transaksi database, penjadwalan pemeliharaan berkala, pelaporan kerusakan, notifikasi jadwal, serta dashboard dan laporan aset dalam satu sistem terpadu.

---

## 📑 Daftar Isi

- [👥 Tim Pengembang](#-tim-pengembang)
- [✨ Core Features & Technical Implementation](#-core-features--technical-implementation)
- [📐 System Architecture](#-system-architecture)
- [🗄️ Database Schema](#%EF%B8%8F-database-schema)
- [📂 Struktur Direktori](#-struktur-direktori)
- [🌐 REST API Endpoints](#-rest-api-endpoints)
- [🚀 Panduan Instalasi Lokal](#-panduan-instalasi-lokal)
- [🧪 Testing & Deployment](#-testing--deployment)

---

## 👥 Tim Pengembang

Proyek ini dirancang dan dikembangkan untuk mata kuliah **Rekayasa Perangkat Lunak (RPL)** oleh:

| Nama | NIM |
| :--- | :--- |
| **Achmad Tifli** | `H071251075` |
| **Afdhol As Syamardi** | `H071251049` |
| **Muh. Alif Syamsir** | `H071251047` |
| **Muhammad Rayyan Izdihar** | `H071251089` |

---

## ✨ Core Features & Technical Implementation

### 1. 📦 Manajemen Inventaris, Kategori & Lokasi Aset
- **Registrasi & Pelacakan Aset**: Pencatatan aset laboratorium lengkap dengan kode aset unik, kategori, lokasi ruangan, tanggal perolehan, dan kondisi fisik (`good`, `needs_attention`, `damaged`).
- **Live Search & Filter**: Pencarian real-time berdasarkan kode atau nama aset (dengan debounce) serta filter kategori, lokasi, kondisi, dan status ketersediaan.
- **Referensi Terpusat**: Pengelolaan data kategori dan lokasi ruangan oleh Administrator/Laboran.

### 2. 🔄 Peminjaman & Pengembalian Berbasis Transaksi
- **Peminjaman Multi-Aset**: Peminjam dapat mengajukan peminjaman beberapa aset sekaligus dalam satu transaksi dengan validasi tanggal pinjam dan rencana kembali.
- **Transisi Status & Penguncian**: Laboran/Administrator dapat menyetujui (`approve`), menolak (`reject`), atau menyerahkan (`handover`) aset, sementara Peminjam dapat membatalkan (`cancel`) pengajuannya. Aset yang sedang dipinjam terkunci sehingga tidak dapat dipinjam ganda.
- **Pengembalian Per Item**: Pencatatan pengembalian dilakukan per item oleh Laboran/Administrator beserta pemeriksaan kondisi aset setelah kembali, yang otomatis memperbarui status aset.

### 3. 🛠️ Penjadwalan Pemeliharaan, Kerusakan & Notifikasi
- **Jadwal Pemeliharaan**: Penjadwalan perawatan rutin aset beserta pemantauan status pelaksanaan.
- **Pelaporan Kerusakan**: Pelaporan kendala/kerusakan peralatan oleh pengguna dan pemantauan status penanganannya hingga selesai.
- **Notifikasi Jadwal**: Pengingat jadwal pemeliharaan in-app yang terhubung ke jadwal valid di database.

### 4. 📊 Dashboard, Laporan & Manajemen Peran
- **Dashboard Real-Time**: Ringkasan jumlah total aset, aset tersedia, sedang dipinjam, peminjaman terlambat, serta grafik kondisi dan kategori aset.
- **Laporan Aset**: Rekapitulasi inventaris, peminjaman, pemeliharaan, dan kerusakan yang siap diekspor/dicetak.
- **Autentikasi & RBAC**: Sistem login, registrasi akun publik (`/daftar` sebagai `peminjam`), halaman **Profil** untuk semua peran, serta manajemen pengguna khusus `administrator` menggunakan password hashing `bcryptjs` dan cookie sesi HTTP-only.

---

## 📐 System Architecture

Aplikasi dibangun menggunakan arsitektur **Fullstack Monolith** berbasis **Next.js 16 (App Router & Turbopack)** dengan **React 19**, **Tailwind CSS v4**, dan **PostgreSQL** (`pg` connection pool + transaksi SQL eksplisit melalui `withTransaction`):

- **Server Components**: Merender halaman secara dinamis (`force-dynamic`), membaca sesi pengguna dari cookie, dan melakukan query langsung ke PostgreSQL.
- **Client Components**: Menangani interaktivitas form, live search, modal/drawer, dan notifikasi toast.
- **Route Handlers (`/api/*`)**: Menyediakan REST API dengan validasi peran (`requireApiUser`) dan respons JSON terstruktur.

---

## 🗄️ Database Schema

Skema basis data PostgreSQL didefinisikan pada `db/schema.sql` dengan 10 tabel utama yang saling berelasi:

- `users` — Data pengguna, kredensial (`password_hash`), peran (`administrator`, `laboran`, `peminjam`), dan status aktif.
- `categories` — Referensi kategori peralatan laboratorium.
- `locations` — Referensi lokasi/ruangan laboratorium.
- `assets` — Data inventaris aset, kode unik, kondisi fisik, dan status ketersediaan.
- `loans` — Header transaksi peminjaman, peminjam, tanggal pinjam, rencana kembali, dan status persetujuan.
- `loan_items` — Detail item aset pada setiap transaksi peminjaman.
- `return_records` — Catatan pengembalian per item beserta kondisi aset setelah kembali.
- `maintenance_schedules` — Jadwal pemeliharaan berkala untuk masing-masing aset.
- `damage_reports` — Laporan kerusakan peralatan dan status penanganannya.
- `notifications` — Notifikasi jadwal pemeliharaan dan aktivitas sistem untuk pengguna.

---

## 📂 Struktur Direktori

```text
VEXORA/
├── db/
│   ├── schema.sql                # Skema tabel PostgreSQL
│   ├── seed.js / seed.mjs        # Data contoh awal (user, kategori, lokasi, aset)
├── public/
│   └── images/                   # Aset gambar statis
├── src/
│   ├── app/
│   │   ├── (aplikasi)/           # Halaman terproteksi dengan sidebar (AppShell)
│   │   │   ├── aset/             # Daftar, detail, tambah, dan ubah aset
│   │   │   ├── dashboard/        # Dashboard ringkasan inventaris
│   │   │   ├── kerusakan/        # Pelaporan kerusakan
│   │   │   ├── laporan/          # Laporan aset & ekspor
│   │   │   ├── notifikasi/       # Pusat notifikasi
│   │   │   ├── pemeliharaan/     # Penjadwalan pemeliharaan
│   │   │   ├── peminjaman/       # Daftar, pengajuan, dan detail peminjaman
│   │   │   ├── pengembalian/     # Pencatatan pengembalian per item
│   │   │   ├── pengguna/         # Manajemen pengguna (Administrator)
│   │   │   ├── profil/           # Pengaturan profil & kata sandi (semua peran)
│   │   │   └── referensi/        # Manajemen kategori & lokasi
│   │   ├── (publik)/             # Halaman publik (Landing, Masuk, Daftar)
│   │   └── api/                  # REST API Route Handlers
│   ├── components/
│   │   ├── app/                  # Komponen fitur aplikasi (AppShell, Forms, Clients)
│   │   ├── landing/              # Komponen & data statis landing page
│   │   └── ui/                   # Komponen UI dasar (Button, Input, Badge, Card, dll)
│   └── lib/                      # Utilitas auth, koneksi DB, format, dan status
├── .env.example                  # Contoh konfigurasi environment
└── package.json
```

---

## 🌐 REST API Endpoints

Semua endpoint di bawah `/api/*` (kecuali `/api/auth/login` dan `/api/auth/register`) dilindungi oleh cookie sesi terautentikasi:

| Endpoint | Method | Deskripsi |
| :--- | :--- | :--- |
| `/api/auth/login` | `POST` | Autentikasi pengguna dan pembuatan cookie sesi |
| `/api/auth/register` | `POST` | Registrasi akun baru publik (peran `peminjam`) |
| `/api/auth/logout` | `POST` | Menghapus cookie sesi pengguna |
| `/api/auth/me` | `GET` | Mengambil data pengguna yang sedang login |
| `/api/profile` | `PATCH` | Memperbarui nama dan kata sandi akun sendiri |
| `/api/users` & `/api/users/[id]` | `POST`, `PATCH`, `DELETE` | Manajemen akun pengguna (khusus `administrator`) |
| `/api/assets` & `/api/assets/[id]` | `GET`, `POST`, `PATCH`, `DELETE` | CRUD data aset laboratorium |
| `/api/categories` & `/api/locations` | `GET`, `POST`, `PATCH`, `DELETE` | CRUD referensi kategori dan lokasi |
| `/api/loans` & `/api/loans/[id]/transition` | `GET`, `POST` | Pengajuan peminjaman & transisi status (`approve`, `reject`, `handover`, `cancel`) |
| `/api/returns` | `POST` | Mencatat pengembalian per item & memperbarui kondisi aset |
| `/api/maintenance` & `/api/maintenance/[id]` | `GET`, `POST`, `PATCH`, `DELETE` | Manajemen jadwal pemeliharaan |
| `/api/damage-reports` & `/api/damage-reports/[id]` | `GET`, `POST`, `PATCH` | Pelaporan dan penanganan kerusakan aset |
| `/api/notifications` | `GET`, `PATCH` | Mengambil dan menandai notifikasi telah dibaca |

---

## 🚀 Panduan Instalasi Lokal

### Prasyarat
- **Node.js** (v18+)
- **PostgreSQL** (lokal atau cloud seperti Neon / Supabase)

### 1. Kloning Repositori
```bash
git clone https://github.com/Rayyan-izdihar/VEXORA.git
cd VEXORA
```

### 2. Instalasi Dependensi & Konfigurasi Environment
```bash
npm install
cp .env.example .env.local
```
Sesuaikan nilai `DATABASE_URL` dan `AUTH_SECRET` pada file `.env.local`:
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/limms"
AUTH_SECRET="ganti-dengan-string-acak-yang-panjang-untuk-produksi"
```

### 3. Inisialisasi Database & Seed Data
Jalankan skema SQL ke database PostgreSQL Anda, lalu jalankan script seed:
```bash
psql -U postgres -d limms -f db/schema.sql
node db/seed.mjs
```

### 4. Menjalankan Server Development
```bash
npm run dev
```
Buka browser di [http://localhost:3000](http://localhost:3000).

---

## 🧪 Testing & Deployment

- **Linting**: Menjalankan pemeriksaan ESLint untuk memastikan kualitas dan konsistensi kode:
  ```bash
  npm run lint
  ```
- **Production Build & Start**:
  ```bash
  npm run build
  npm run start
  ```

---

Didesain dan dikembangkan untuk mata kuliah **Rekayasa Perangkat Lunak (RPL)** — Universitas Hasanuddin © 2026.
