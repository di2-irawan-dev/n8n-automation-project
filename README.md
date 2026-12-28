# n8n Automation Project

Project automation berbasis n8n yang dijalankan secara lokal menggunakan Docker Desktop pada Windows 11.

Repository ini menyimpan konfigurasi infrastruktur, dokumentasi, dan workflow automation yang dikembangkan.

## 1. Environment

| Component | Configuration |
|---|---|
| Operating System | Windows |
| Container Runtime | Docker Desktop |
| Container Engine | Docker Compose |
| n8n Version | 3.7.6 |
| Internal Database | SQLite |
| Task Runner | External |
| JavaScript Runner | Enabled |
| Python Runner | Enabled |
| Timezone | Asia/Jakarta |
| Local URL | http://localhost:5678 |

## 2. Services

Project ini menggunakan dua container:

| Service | Description |
|---|---|
| n8n | Main workflow automation engine |
| task-runners | External JavaScript and Python task execution |

Data n8n disimpan menggunakan Docker Named Volume.

## 3. Project Structure

```text
D:\Automation\
│
├── n8n\
│   ├── docker-compose.yml
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── README.md
│   └── workflows\
│
└── backups\
    └── n8n\
```

Keterangan:

- `docker-compose.yml`: Container configuration.
- `.env`: Environment variables dan secret lokal.
- `.env.example`: Template environment variables.
- `.gitignore`: Daftar file yang tidak boleh masuk Git.
- `README.md`: Project documentation.
- `workflows/`: Export workflow n8n.
- `backups/`: Backup database dan konfigurasi n8n.

## 4. Environment Configuration

Buat file `.env` berdasarkan template:

```cmd
copy .env.example .env
```

Konfigurasi environment:

```env
N8N_VERSION=3.7.6
N8N_ENCRYPTION_KEY=CHANGE_ME
N8N_RUNNERS_AUTH_TOKEN=CHANGE_ME
```

Ketentuan:

- Gunakan encryption key yang kuat dan rahasia.
- Gunakan runner authentication token yang kuat dan rahasia.
- Jangan commit `.env` ke GitHub.
- Jangan membagikan encryption key atau API token.

Untuk instalasi baru, generate encryption key dan runner token yang baru.

Untuk migrasi database lama, gunakan encryption key yang sama dengan instalasi asal.

## 5. Start, Stop, and Monitoring

Pastikan Docker Desktop sudah berjalan.

### Start services

```cmd
docker compose up -d
```

### Stop services

```cmd
docker compose stop
```

### Check status

```cmd
docker compose ps
```

### View n8n logs

```cmd
docker compose logs --tail=80 n8n
```

### View task runner logs

```cmd
docker compose logs --tail=80 task-runners
```

### Follow logs

```cmd
docker compose logs -f
```

### Open n8n

http://localhost:5678

## 6. GitHub Repository

Repository digunakan untuk version control dan menyimpan konfigurasi project.

Repository:

`git@di2.irawan.dev:di2-irawan-dev/n8n-automation-project.git`

### Clone repository

```cmd
mkdir D:\Automation
cd /d D:\Automation

git clone git@di2.irawan.dev:di2-irawan-dev/n8n-automation-project.git n8n

cd n8n
```

### Pull latest changes

```cmd
git pull origin main
```

### Commit changes

```cmd
git add README.md docker-compose.yml
git commit -m "Update project configuration"
git push
```

Catatan: Pastikan Git SSH sudah dikonfigurasi dan memiliki akses ke repository.

## 7. Setup on Another PC or Laptop

Project dapat di-clone dan dijalankan pada PC atau laptop lain.

### Requirements

- Windows 10/11.
- Git for Windows.
- Docker Desktop.
- WSL2.
- SSH key yang memiliki akses ke repository GitHub.

### Installation

Clone repository:

```cmd
mkdir D:\Automation
cd /d D:\Automation

git clone git@di2.irawan.dev:di2-irawan-dev/n8n-automation-project.git n8n

cd n8n
```

Buat file environment:

```cmd
copy .env.example .env
notepad .env
```

Generate encryption key dan runner token baru untuk instalasi independen.

Validasi konfigurasi:

```cmd
docker compose config --quiet
```

Jalankan services:

```cmd
docker compose up -d
```

Periksa container:

```cmd
docker compose ps
```

Buka:

http://localhost:5678

Buat owner account baru apabila instalasi menggunakan database kosong.

### Important: Git Clone vs Data Migration

Git clone hanya mengambil file yang tersimpan di repository.

Git clone tidak otomatis memindahkan:

- Workflow yang hanya tersimpan di database n8n.
- Credentials.
- Execution history.
- Internal SQLite database.
- Docker Volume.
- Owner account.

Untuk memindahkan seluruh data n8n, gunakan prosedur backup dan restore.

## 8. Data Migration and Restore

Ada dua pendekatan penggunaan lintas perangkat.

### Option A: Independent Installation

Setiap PC memiliki instalasi n8n sendiri.

Karakteristik:

- Database SQLite masing-masing.
- Docker Volume masing-masing.
- Credentials masing-masing.
- Owner account masing-masing.
- Workflow dapat dibagikan melalui export/import atau GitHub.

Ini merupakan pendekatan yang direkomendasikan untuk development pada beberapa perangkat.

### Option B: Full Migration

Digunakan untuk memindahkan instalasi n8n secara lengkap dari PC lama ke PC baru.

Prosedur:

1. Stop seluruh container n8n dan task-runners.
2. Backup Docker Volume `n8n_n8n_data`.
3. Backup `.env` secara terpisah dan aman.
4. Pindahkan backup ke perangkat baru.
5. Restore Docker Volume.
6. Gunakan encryption key yang sama.
7. Jalankan Docker Compose.
8. Verifikasi workflow, credentials, dan konfigurasi.

**Important:**

- Jangan menggunakan encryption key berbeda untuk database hasil migrasi.
- Jangan menjalankan dua instalasi SQLite hasil salinan secara bersamaan.
- Jangan menyimpan backup database atau `.env` di GitHub.

## 9. Backup

Backup disimpan di luar repository Git.

Lokasi backup yang direkomendasikan:

```text
D:\Automation\backups\n8n\
```

Backup harus mencakup:

- Docker Volume `n8n_n8n_data`.
- File `.env` atau salinan aman encryption key.
- Konfigurasi Docker Compose.

Pastikan backup dapat dibaca dan diuji proses restore-nya.

## 10. Security

- Never commit `.env`.
- Never commit API keys or passwords.
- Never commit runtime database files.
- Never commit SQLite database backups.
- Keep backups outside the Git repository.
- Use SSH authentication for GitHub.
- Keep Docker services bound to localhost for local development.
- Protect n8n owner account.
- Use least privilege for database connections.
- Do not expose n8n directly to the public internet without proper security configuration.

## 11. Development Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Local n8n Infrastructure | Completed |
| 2 | GitHub Version Control | Completed |
| 3 | Local Workflow Development | Planned |
| 4 | Local Chat Interface | Planned |
| 5 | MySQL Integration | Planned |
| 6 | OpenAI API Integration | Planned |
| 7 | WhatsApp Integration | Planned |
| 8 | Monitoring and Production Readiness | Planned |

---

**Project:** n8n Automation Project  
**Environment:** Local Windows 11 + Docker Desktop  
**Timezone:** Asia/Jakarta