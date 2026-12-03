# Instalasi SMART MADIN dari GitHub

Panduan ini untuk memasang aplikasi di komputer Anda langsung dari repository GitHub:

**`https://github.com/sunarno85/smart-madin.git`** (private repository).

## 1. Prasyarat

Pasang dulu:

| Kebutuhan | Versi disarankan | Catatan |
|---|---|---|
| Node.js | 20 LTS | https://nodejs.org (pilih LTS). npm sudah termasuk. |
| Git | terbaru | https://git-scm.com/download/win |
| PostgreSQL | 14 ke atas | https://www.postgresql.org/download/windows/ |
| Akun GitHub | `sunarno85` | Diperlukan karena repo bersifat **private**. |

Saat install PostgreSQL, simpan password user `postgres`. Kita akan membuat user + database khusus aplikasi.

> Karena repo private, `git clone` akan meminta login GitHub. Gunakan Git Credential Manager saat diminta, atau Personal Access Token (PAT) sebagai password. PAT perlu scope `repo`.

> **Launcher tersedia:** `install.cmd` memasang semua dependency npm dan menyiapkan database. `run.cmd` mengecek dependency lalu menjalankan aplikasi. Keduanya otomatis menginstall ulang dependency bila `node_modules` belum ada atau `package-lock.json` berubah.

## 2. Clone repository

Buka **PowerShell** / **Git Bash**, lalu:

```bash
cd $HOME
git clone https://github.com/sunarno85/smart-madin.git
cd smart-madin
```

Jika diminta kredensial GitHub:

- Username: `sunarno85`
- Password: PAT GitHub Anda (bukan password akun)

## 2a. Cara tercepat: installer + launcher (Windows)

Dari folder `smart-madin`:

```powershell
.\install.cmd
```

`install.cmd` akan otomatis:

1. Memeriksa Node.js/npm (minimal Node 18, disarankan 20 LTS).
2. Membuat `.env` dari `.env.example` bila belum ada.
3. Menjalankan `npm install` untuk **semua dependency** workspace API + web.
4. Menjalankan `prisma generate` dan `prisma migrate deploy`.
5. Menjalankan `seed` dan `sync:permissions`.
6. Menanyakan apakah ingin mengimpor `Aplikasi Data Madin.xlsx`.

Lalu jalankan:

```powershell
.\run.cmd
```

`run.cmd` akan mengecek Node.js, `.env`, dependency npm, Prisma Client, dan koneksi PostgreSQL. Jika dependency belum ada, ia menjalankan `npm install`/`prisma generate` otomatis sebelum start.

Opsi launcher:

```powershell
.\run.cmd -CheckOnly        # hanya cek kesiapan, tidak menjalankan aplikasi
.\run.cmd -Mode Start       # build production lalu jalankan API + web preview
```

Alternatif lewat npm:

```bash
npm run install:full
npm run launch
```

> PostgreSQL tetap perlu terpasang dan berjalan sebelum `install.cmd` dijalankan. Launcher tidak menginstall PostgreSQL secara otomatis karena memerlukan hak administrator; panduannya ada di langkah berikutnya.

## 3. Instalasi database server + siapkan PostgreSQL

SMART MADIN menggunakan **PostgreSQL 14+ sebagai database server**. Prisma ORM (`apps/api` + `prisma/schema.prisma`) terhubung ke database ini melalui `DATABASE_URL`; tidak perlu MongoDB, MySQL, SQL Server, atau database tambahan lain.

### 3a. Install PostgreSQL server di Windows (native)

1. Unduh installer **PostgreSQL for Windows** versi 16 (atau minimal 14) dari https://www.postgresql.org/download/windows/. Pilih file `.exe`, bukan hanya pgAdmin.
2. Jalankan installer sebagai Administrator dan pastikan komponen **PostgreSQL Server** dipilih. `pgAdmin` dan Command Line Tools direkomendasikan; Stack Builder boleh dilewati.
3. Pilih folder data default, atau folder kosong yang bisa ditulisi Windows service. **Jangan pakai folder repo SMART MADIN.**
4. Simpan password user `postgres` di password manager. Gunakan password kuat; jangan commit password ini ke Git.
5. Pertahankan port `5432`, kecuali sudah dipakai aplikasi lain. Kalau port diganti, ubah `DATABASE_URL`.
6. Biarkan Windows service **postgresql-x64-16** (nama bisa beda sesuai versi) berjalan. Cek di **Services.msc** → `postgresql-x64-16`, atau jalankan sebagai Administrator:

```powershell
net start postgresql-x64-16
```

Untuk mengecek server siap:

```powershell
"C:\Program Files\PostgreSQL\16\bin\pg_isready.exe" -h localhost -p 5432
```

Sesuaikan `16` dengan versi PostgreSQL yang terpasang. Output `accepting connections` berarti server menyala.

### 3b. Alternatif: jalankan hanya database server via Docker

Jika Docker Desktop sudah terpasang, database server bisa dibuat tanpa installer native:

```powershell
docker volume create smartmadin-pgdata

docker run -d `
  --name smartmadin-postgres `
  --restart unless-stopped `
  -e POSTGRES_DB=smartmadin `
  -e POSTGRES_USER=smartmadin `
  -e POSTGRES_PASSWORD=CHANGE_ME_STRONG_PASSWORD `
  -p 5432:5432 `
  -v smartmadin-pgdata:/var/lib/postgresql/data `
  postgres:16-alpine
```

Gunakan password lain, lalu sesuaikan `DATABASE_URL`. Jika ingin menggunakan Docker Compose lengkap untuk database + API + web, lihat `docker/docker-compose.yml`; ingat password/JWT default di file itu tidak aman untuk production.

### 3c. Buat user + database khusus SMART MADIN

Buka `psql` dari **PowerShell**. Contoh native PostgreSQL 16:

```powershell
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -h localhost -p 5432 -U postgres
```

Atau buka pgAdmin → **Query Tool** pada server PostgreSQL. Jalankan SQL berikut (ganti password dengan password kuat):

```sql
CREATE USER smartmadin WITH PASSWORD 'CHANGE_ME_STRONG_PASSWORD';
CREATE DATABASE smartmadin OWNER smartmadin;
GRANT ALL PRIVILEGES ON DATABASE smartmadin TO smartmadin;
```

Jika user/database sudah ada, jangan ulangi `CREATE`. Cukup sesuaikan `DATABASE_URL`. Keluar dari `psql` dengan `\q`.

> Boleh memakai user/password lain, tetapi user harus punya hak `CREATE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE` pada schema `public` dan database `smartmadin`. Prisma memerlukan hak membuat/ubah tabel saat `migrate deploy`. Password khusus database **berbeda** dari password login SMART MADIN.

### 3d. Integrasikan PostgreSQL dengan aplikasi Madin

Salin `.env.example` menjadi `.env`, lalu isi koneksi PostgreSQL:

```bash
# PowerShell
copy .env.example .env
notepad .env
```

Minimal konfigurasi database:

```env
DATABASE_URL="postgresql://smartmadin:CHANGE_ME_STRONG_PASSWORD@localhost:5432/smartmadin?schema=public"
```

Penjelasan koneksi:

- `smartmadin` pertama = username PostgreSQL.
- `CHANGE_ME_STRONG_PASSWORD` = password PostgreSQL, bukan password admin web.
- `localhost:5432` = host + port PostgreSQL. Ganti host bila database server di komputer/server lain.
- `smartmadin` setelah `5432/` = nama database.
- `schema=public` = schema PostgreSQL yang dipakai Prisma.
- Jika password mengandung `@`, `:`, `/`, `?`, `#`, `%`, spasi, atau karakter khusus, **URL-encode** password tersebut di `DATABASE_URL`. Sederhananya gunakan password alnum/kuat tanpa karakter URL reserved.
- Untuk PostgreSQL server remote, tambahkan `sslmode=require` bila server memerlukan SSL dan pastikan firewall membuka port ke aplikasi.
- `.env` hanya untuk mesin lokal dan **tidak boleh di-commit**. Jangan taruh DB password di `Aplikasi Data Madin.xlsx`, log, screenshot, atau README.

Jika aplikasi dan PostgreSQL berjalan di Docker network berbeda, `localhost` berarti container aplikasi itu sendiri. Gunakan nama service PostgreSQL (mis. `postgres` di `docker/docker-compose.yml`) sebagai host, atau `host.docker.internal` bila konteksnya sesuai Docker Desktop. Untuk aplikasi Windows biasa + PostgreSQL Windows, `localhost` sudah benar.

Jalankan migration + seed dari root repo:

```powershell
npm install
npm run prisma:generate
Set-Location prisma
npx prisma migrate deploy
Set-Location ..
npm run seed
npm run sync:permissions
```

Penjelasan integrasi:

- `npm install` memasang dependency workspace API + web.
- `prisma:generate` membuat Prisma Client dari `prisma/schema.prisma`.
- `prisma migrate deploy` menerapkan migration di `prisma/migrations` ke database PostgreSQL; tidak menanyakan perubahan destructive dan cocok untuk instalasi/production. `npx prisma migrate dev` hanya untuk pengembangan schema, bukan perintah aman untuk production.
- `seed` membuat akun awal dan data dasar.
- `sync:permissions` menyinkronkan 100 permission + RBAC 6 role; aman dijalankan ulang.
- `npm run import:madin -- --replace` opsional untuk mengimpor `Aplikasi Data Madin.xlsx` setelah migration + seed.

Kalau ingin memakai launcher yang sudah menyiapkan `.env`, memasang dependency, menjalankan `prisma generate`, `migrate deploy`, `seed`, dan `sync:permissions`, gunakan `.\install.cmd` setelah PostgreSQL server berjalan. Pastikan `DATABASE_URL` di `.env` sudah benar sebelum menjalankan launcher.

**Cek koneksi & migration:**

```powershell
Set-Location prisma
npx prisma migrate status --schema schema.prisma
'SELECT 1;' | npx prisma db execute --schema schema.prisma --stdin
```

Perintah `db execute` tidak menampilkan hasil query; keluar sukses berarti koneksi dan SQL `SELECT 1;` diterima. Atau gunakan pgAdmin/psql dengan `SELECT 1;`. Lalu jalankan aplikasi dan cek `http://localhost:3000/api/ppdb/public/years` (200) serta dashboard setelah login.

### 3e. Troubleshooting database

| Gejala | Penyebab & solusi |
|---|---|
| `Can't reach database server` | PostgreSQL belum jalan, host/port salah, firewall, atau `DATABASE_URL` salah. Cek `pg_isready` dan Windows service. |
| `P1000 Authentication failed` | Username/password PostgreSQL salah atau password di URL belum di-encode. Buat ulang password atau pakai `psql` untuk mengecek. |
| `P1003 Database does not exist` | Jalankan `CREATE DATABASE smartmadin OWNER smartmadin;` dan sesuaikan nama database di `.env`. |
| `permission denied for schema public` | Berikan user DB hak membuat tabel, mis. `GRANT ALL PRIVILEGES ON DATABASE smartmadin TO smartmadin;` + `GRANT ALL ON SCHEMA public TO smartmadin;`, lalu jalankan migration ulang. |
| `migration failed` | Jangan hapus folder `prisma/migrations`. Periksa output, backup DB, lalu jalankan `npx prisma migrate status` dan `npx prisma migrate deploy`. |
| `EADDRINUSE` port 5432 | PostgreSQL lain sudah memakai port. Hentikan service lain atau ubah port PostgreSQL + `DATABASE_URL`. |
| `P1001` dari container | Cek host Docker network; jangan pakai `localhost` bila DB berada di container lain. |

## 4. Konfigurasi environment

```bash
# PowerShell
copy .env.example .env
notepad .env
```

Pastikan nilai ini sesuai dengan PostgreSQL Anda:

```env
DATABASE_URL="postgresql://smartmadin:smartmadin@localhost:5432/smartmadin?schema=public"
JWT_SECRET=ganti-dengan-secret-acak-minimal-32-karakter
JWT_REFRESH_SECRET=ganti-dengan-secret-acak-lain-minimal-32-karakter
APP_URL=http://localhost:5173
API_PORT=3000
```

## 5. Install dependensi & database (cara manual)

> Jika sudah menjalankan `install.cmd`, langkah ini **tidak perlu diulang**. Ini hanya alternatif manual.

Masih di folder `smart-madin`:

```bash
npm install
npm run prisma:generate
npm run prisma:migrate -- --name init
npm run seed
npm run sync:permissions
```

Penjelasan singkat:

- `prisma:generate` — membuat Prisma Client.
- `prisma:migrate` — membuat tabel di database.
- `seed` — membuat akun awal & data dasar.
- `sync:permissions` — sinkronkan 100 permission dan hak akses tiap role (aman dijalankan ulang).

## 6. Isi data nyata madrasah (opsional, disarankan)

File `Aplikasi Data Madin.xlsx` sudah disertakan di repo. Untuk mengisi profil madrasah, 21 pegawai, 10 kelas, dan 249 santri:

```bash
npm run import:madin -- --replace
```

Flag `--replace` hanya menghapus data demo berprefiks `STU…` / `EMP…`, bukan data nyata. Script ini idempotent, jadi boleh dijalankan ulang.

Jika ingin memakai file Excel Anda sendiri:

```bash
npm run import:madin -- --replace --file="C:\Path\Ke\Data.xlsx"
```

## 7. Jalankan aplikasi

Cara paling mudah:

```powershell
.\run.cmd
```

Atau manual:

```bash
npm run dev
```

Buka di browser:

- Web: http://localhost:5173
- API: http://localhost:3000/api
- Swagger: http://localhost:3000/api/docs

### Akun awal

| Username | Password | Role |
|---|---|---|
| `admin` | `admin123` | SUPER_ADMIN |
| `headmaster` | `admin123` | HEADMASTER |

## 8. Verifikasi instalasi

```bash
npm run build
npm run test:e2e:api
```

`test:e2e:api` seharusnya menampilkan **11 passed**.

Atau cek cepat lewat browser:

- Tanpa login, buka `http://localhost:3000/api/students` → harus **401**.
- Buka `http://localhost:3000/api/ppdb/public/years` → harus **200**.
- Setelah login sebagai `admin`, dashboard harus menampilkan 249 santri bila impor data sudah dijalankan.

## 9. Update aplikasi dari GitHub

```bash
cd $HOME\smart-madin
git pull origin main
npm install
npm run prisma:generate
npm run prisma:migrate
npm run sync:permissions
npm run dev
```

## Troubleshooting

| Masalah | Solusi |
|---|---|
| `git clone` diminta login terus | Gunakan PAT sebagai password, atau jalankan `git config --global credential.helper manager` lalu ulangi. |
| `Can't reach database server` | Pastikan PostgreSQL berjalan dan `DATABASE_URL` di `.env` benar. |
| `Environment variable wajib belum diisi` | Isi `JWT_SECRET` & `JWT_REFRESH_SECRET` di `.env`. |
| Port 3000/5173 sudah dipakai | Tutup aplikasi lama, atau ubah `API_PORT` / `WEB_PORT` di `.env`. |
| Akses halaman kosong | Jalankan `npm run build` lalu periksa terminal `npm run dev` untuk error. |

Untuk production, jangan pakai password default dan JWT secret default.
