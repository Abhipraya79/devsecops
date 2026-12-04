## LAPORAN WORKSHOP DEVOPS BAB 5: DATABASE SERVICE DI DOCKER (POSTGRESQL & PGADMIN)

Oleh:

Zhulva Priya Abhipraya (3126640034)

Dosen Pengajar:

Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA

## I. PENDAHULUAN DAN TUJUAN PRAKTIKUM

Layanan basis data relasional seperti PostgreSQL merupakan komponen stateful inti pada arsitektur perangkat lunak modern. Tidak seperti mikroservis stateless yang dapat dihancurkan dan dibuat ulang kapan saja tanpa kehilangan status, container basis data mengelola data transaksi yang memerlukan perlakuan khusus terhadap siklus hidup storage, hak akses, isolasi jaringan, serta strategi pencadangan (backup) dan pemulihan (restore).

Praktikum Bab 5 ini bertujuan untuk membekali mahasiswa dengan keterampilan operasional dalam mengelola PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose, mengimplementasikan otomatisasi skema database melalui entrypoint init script, memverifikasi persistensi data menggunakan Named Volumes, serta mengeksekusi logical backup dan restore test.

## Tujuan Khusus Praktikum:

• Membangun lingkungan multi-container PostgreSQL 16 dan pgAdmin 4 terisolasi di dalam Docker Network data-net.  
• Mengamankan kredensial basis data menggunakan file variabel lingkungan .env dengan pembatasan hak akses chmod 600.  
• Mengonfigurasi skrip otomatisasi inisialisasi tabel dan data awal mahasiswa pada direktori /dockerentrypoint-initdb.d.  
• Membuktikan sifat persistensi data menggunakan Named Volume pg-data melintasi perintah pembongkaran container (docker compose down).  
• Mengeksekusi prosedur pencadangan logis (pg\_dump), pengujian integritas checksum (SHA-256), serta pemulihan data (pg\_restore) ke database terpisah.

## II. LANDASAN TEORI DAN PRINSIP DEVSECOPS

## 1. Persistensi Data dan Lifecyle Entrypoint Init Script:

Image resmi PostgreSQL di Docker dilengkapi dengan skrip entrypoint yang secara otomatis akan mengeksekusi berkas berkestensi .sql dan .sh yang dipasang pada direktori /dockerentrypoint-initdb.d. Namun, mekanisme ini memiliki sifat kritis: skrip inisialisasi HANYA dieksekusi saat direktori data PostgreSQL (/var/lib/postgresql/data) berada dalam keadaan kosong murni. Jika volume data telah terisi dari eksekusi sebelumnya, PostgreSQL akan melewati tahap init script dan langsung membaca struktur data eksisting pada volume.

## 2. Isolasi Kredensial dan Secret Management (.env):

Menanamkan password basis data secara eksplisit (plaintext) di dalam file compose.yaml atau Dockerfile merupakan pelanggaran serius terhadap prinsip DevSecOps. Dalam laboratorium ini, variabel sensitif seperti POSTGRES\_PASSWORD dan PGADMIN\_DEFAULT\_PASSWORD diisolasi ke dalam berkas .env yang diberi hak akses ketat (chmod 600) dan dikonfigurasi pada .gitignore agar tidak terkirim ke repositori terpusat.

## 3. Logical Backup vs Physical Volume Backup:

Logical backup menggunakan perkakas pg\_dump menghasilkan instruksi DDL dan DML SQL atau format custom terkompresi yang independen dari arsitektur CPU dan versi OS host. Hal ini berbeda dengan physical volume backup (salinan berkas mentah PostgreSQL) yang rentan terhadap korupsi data jika diambil saat proses PostgreSQL sedang aktif melakukan transaksi (hot backup tanpa WAL archiving).

## III. LANGKAH KERJA, PEMBUKTIAN, DAN ANALISIS GAMBAR

## 1. Inisialisasi Lingkungan Kerja dan File Konfigurasi

Praktikum diawali dengan pembuatan struktur direktori terpisah ~/docker-lab/bab- 5/{init,backup,pgadmin,scripts} pada lingkungan WSL 2 Ubuntu devopsabhi@ASUS.

Selanjutnya disusun file .env, compose.yaml, init/01-schema.sql, dan pgadmin/servers.json.

PS C:\WINDOWS\system32> wsl --version WSL version: 2.7.11.0 Kernel version: 6.18.33.2-2 WSLg version: 1.0.73.2 MSRDC version: 1.2.7214 Direct3D version: 1.611.1-81528511 DXCore version: 10.0.26100.1-240331-1435.ge-release Windows version: 10.0.26200.9550

POSTGRES\_DB=labdb POSTGRES\_USER=labuser POSTGRES\_PASSWORD=Labpass123 PGADMIN\_DEFAULT\_EMAIL=admin@pens.ac.id PGADMIN\_DEFAULT\_PASSWORD=admin123

PS C:\WINDOWS\system32> wsl -d Ubuntu -u devopsabhi devopsabhi@ASUS:/mnt/c/WINDOWS/system32\$ mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scri devopsabhi@ASUS:/mnt/c/WINDOWS/system32\$ cd dockler-lab -bash: cd: dockler-lab: No such file or directory devopsabhi@ASUS:/mnt/c/WINDOWS/system32\$ cd ~/docker-lab/bab-5 devopsabhi@ASUS:~/docker-lab/bab-5\$ cat << 'EOF' > .env

EOF

chmod 600 .env

devopsabhi@ASUS:~/docker-lab/bab-5\$

devopsabhi@ASUS:~/docker-lab/bab-5\$ cat << 'EOF' > init/01-schema. CREATE TABLE IF NOT EXISTS students (

);

id BIGSERIAL PRIMARY KEY, nxp VARCHAR(20) UNIQUE NOT NULL, name TEXT NOT NULL, created\_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT\_TIMESTAMP

INSERT INTO students (nrp, name)

VALUES ('3126640034', 'Zhulva Priya Abhipraya'), ('31230001', 'Mahasiswa Satu'), ('31230002', 'Mahasiswa Dua') ON CONFLICT (nrp) DO NOTHING;

CREATE INDEX IF NOT EXISTS idx\_students\_name

ON students (name);

EOF

devopsabhi@ASUS:~/docker-lab/bab-5\$ devopsabhi@ASUS:~/docker-lab/bab-5\$ hmod 600 .env devopsabhi@ASUS:~/docker-lab/bab-5\$ cat << 'EOF' > compose.yaml services:

postgres-db:

image: postgres:16-alpine environment: POSTGRES\_DB: \$POSTGRES\_DB} POSTGRES\_USER: \$POSTGRES\_USER} POSTGRES\_PASSWORD: \$[POSTGRES\_PASSWORD} ports: "127.0.0.1:5432:5432" volumes: - pg-data:/var/lib/postgresql/data - ./init:/docker-entrypoint-initdb.d:ro networks: - data-net healthcheck: test: - CMD-SHELL - "pg\_isready -U 
$$(POSTGRES_USER} -d$$
(POSTGRES\_DB}" interval: 5s timeout: 5s retries: 10 start\_period: 10s restart: unless-stopped pgadmin:

image: dpage/pgadmin4:latest

environment: PGADMIN\_DEFAULT\_EMAIL: \$PGADMIN\_DEFAULT\_EMAIL} PGADMIN\_DEFAULT\_PASSWORD: \$PGADMIN\_DEFAULT\_PASSWORD} ports:

EUT devopsabhi@ASUS:~/docker-lab/bab-5\$ docker compose config name: bab-5 services: pgadmin: depends\_on: postgres-db: condition: service\_healthy required: true environment: PGADMIN\_DEFAULT\_EMAIL: admin@pens.ac.id PGADMIN\_DEFAULT\_PASSWORD: admin123 image: dpage/pgadmin4:latest networks: data-net: null ports: - mode: ingress host\_ip: 127.0.0.1 target: 80 published: "5050" protocol: tep restart: unless-stopped volumes: – type: volume source: pgadmin-data target: /var/lib/pgadmin volume: {} – type: bind source: /home/devopsabhi/docker-lab/bab-5/pgadmin/servers. json target: /pgadmin4/servers.json read\_only: true bind: EOF

devopsabhi@ASUS:~/docker-lab/bab-5\$ cat << 'EOF1> pgadmin/servers.j: "Servers": { 10: "Name": "PostgreSQL Bab 5", "Group": "Laboratorium DevSecOps", "Host": "postgres-db", "Port": 5432, "MaintenanceDB": "labdb", "Username": "labuser", "SSLMode": "prefer"

EOF

devopsabhi@ASUS:~/docker-lab/bab-5\$

Gambar di atas menampilkan struktur direktori kerja Bab 5 beserta pembuatan file isolasi konfigurasi. Eksekusi `docker compose config` memverifikasi bahwa interpolasi variabel lingkungan dari berkas .env ke dalam berkas compose.yaml berjalan sukses tanpa adanya galat sintaksis. Hak akses berkas .env telah

dibatasi menggunakan `chmod 600` untuk mencegah keterbacaan oleh user tidak berwenang pada sistem host.

## 2. Pengoperasian Stack Container dan Healthcheck Engine

Eksekusi perintah `docker compose up -d` mengunduh image postgres:16-alpine dan dpage/pgadmin4:latest, membuat jaringan terisolasi bab-5\_data-net, serta membuat volume persisten bab-5\_pg-data dan bab-5\_pgadmin-data.

| 4: latest                         | "/entrypoir int sh                 | SERVICE pgadmin | CREATED 6 minutes ago | STATUS Up 43 seconds                   | PORTS 443/2 |
|-----------------------------------|------------------------------------|-----------------|-----------------------|----------------------------------------|-------------|
| alpine                            | "docker-entrypoint.s." postgres-db |                 |                       | 52 seconds ago Up 50 seconds (healthy) | 127.0       |
| cker co ose exec =T postgres-db \ |                                    |                 |                       |                                        |             |

Gambar di atas membuktikan bahwa layanan `postgres-db` telah berhasil melewati pengujian kesehatan internal (healthcheck) `pg\_isready -U labuser -d labdb` dan mencapai status `healthy` dalam waktu 50 detik. Service `pgadmin` bergantung pada kriteria `condition: service\_healthy` milik `postgres-db`, sehingga pgAdmin baru dinyalakan setelah PostgreSQL benar-benar siap menerima koneksi.

## 3. Pembuktian Eksekusi Inisialisasi Skema dan Query Data Mahasiswa

Inisialisasi otomatis skema dieksekusi oleh PostgreSQL menggunakan berkas init/01-schema.sql. Pengujian query langsung dilakukan melalui antarmuka CLI psql di dalam kontainer.

|              |                                                                | dado postoresa i postures: to atpane docker-entry point. s. postores                          |                                        |
|--------------|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------|
|              |                                                                | .0.1:5433->5432/tcp devopsabhi@ASUS:~/docker-lab/bab-5\$ docker compose exec -T postgres-db \ |                                        |
| id   nrp     | psql -U labuser -d labdb \ c "SELECT id, nrp, name, created_at | name                                                                                          | FROM students ORDER BY id;" created_at |
| 3126640034   |                                                                | Zhulva Priya Abhipraya                                                                        | I   2026-10-09 14:41:53.363722+00      |
| 2 31230001   | Mahasiswa Satu                                                 |                                                                                               | 2026-10-09 14:41:53.363722+00          |
| 3   31230002 | Mahasiswa Dua                                                  |                                                                                               | 2026-10-09 14:41:53.363722+00          |
| (3 rows)     |                                                                |                                                                                               |                                        |

## devopsabhi@ASUS:~/docker-lab/bab-5\$

Hasil eksekusi `psql -U labuser -d labdb -c "SELECT id, nrp, name, created\_at FROM students ORDER BY id;"` mengonfirmasi bahwa skrip 01-schema.sql berhasil membuat tabel `students` dengan constraint PRIMARY KEY dan UNIQUE pada kolom nrp. Data mahasiswa milik Zhulva Priya Abhipraya (NRP: 3126640034) beserta data sintetis berhasil di-insert secara otomatis pada proses boot pertama.

## 4. Pengujian Antarmuka Administrasi Web pgAdmin 4

Akses UI pgAdmin 4 dilakukan melalui peramban web pada URL `http://localhost:5050` dengan kredensial admin@pens.ac.id.

| v 9 pgAdmin 4 x +                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                       |                                                                                                                                                      |                   | 4- Minta Gemini o X |                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|---------------------|----------------------------------|
| + → O localhost 5050/browser/                                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                       |                                                                                                                                                      | ९ ர ೨ ೬் இ        |                     |                                  |
| Admin File • Object Explorer ) Laboratorium DevSecOps • Servers                                                                                                                                                                                                                                                                                                                                                | Object v Tools v Help v                                                                                                                                                                                                                                                                                                 | I Dashboard × Properties × SQL × Statistics × Dependencies × Dependents × Processes ×                                                                                                                                                 |                                                                                                                                                      |                   |                     | * adminipens. ac.id (internal) v |
| Welcome gAdmin ement Tools for PostgreSQL Feature rich   Maximises PostgreSQL   Open Source pgAdmin is an Open Source administration and management tool for the PostgreSQL database. It includes a graphical administration interface, an SQL query tool, a procedural code debugger and much more. The tool is designed to answer the needs of developers, DBAs and system administrators alike. Quick Links |                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                       |                                                                                                                                                      |                   |                     |                                  |
|                                                                                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                         | Add New Server Getting Started an PostgreSOL Documentation pgAdmin Website                                                                                                                                                            |                                                                                                                                                      | Community Support |                     |                                  |
| • 86* 3                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                       |                                                                                                                                                      |                   |                     | 10:01 PM ~ ~ 40 50% 10/9/2026    |
| Tools v Helpv Admin Alle Object v #1• Object Explorer T GP PostgreSQL Bab 5 • Query Tool Workspace - labdb ) Casts Catalogs ) Event Triggers Extensions Foreign Data Wrappers Languages ) Publications . ซ Schemas (1)                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                         | HE Q Dashboard × Properties × SQL × Statistics × Dependencies × Dependents × Processes × Epublic.students/labdb/labuser@PostgreSQL Bab 5 × v 8 - v No limit - • Query Query History 1 SELECT = FROM public.students ORDER BY id ASC 2 | public.students/labdb/labuser@PostgreSQL Bab 5 • ✓ 0 0 3 - 0                                                                                         |                   |                     |                                  |
|                                                                                                                                                                                                                                                                                                                                                                                                                | public > Aggregates Collations Domains ) FTS Configurations § FTS Dictionaries > Aa FTS Parsers ) FTS Templates ) Foreign Tables ) () Functions Materialized Views Operators » (() Procedures ) 1.3 Sequences ✓ Tables (1) ✓ S students Columns 5 + 4 Constraints ndexes >RLS Policies Rules Triggers Trigger Functions | Data Output Messages Notifications 4 - 0 II N id name nrp [PK] bigint character varying (20) text 1 3126640034 2 2 31230001 Mahasiswa Satu 3 3 31230002 Mahasiswa Dua                                                                 | created_at timestamp with time zone Zhulva Priya Abhipra.. 2026-10-09 14:41:53.363722+.. 2026-10-09 14:41:53.363722+.. 2026-10-09 14:41:53.363722+.. |                   |                     | Showing rows: 1                  |
| *                                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                         | Total rows: 3 Query complete 00:00:00.799                                                                                                                                                                                             |                                                                                                                                                      |                   |                     | ✓ Suci                           |

Berkas `pgadmin/servers.json` memungkinkan pgAdmin 4 mendaftarkan server 'PostgreSQL Bab 5' secara otomatis saat pertama kali dibuka. Karena pgAdmin dan PostgreSQL berada di dalam jaringan Docker terisolasi `data-net`, pgAdmin terhubung menggunakan hostname internal `postgres-db` pada port 5432, membuktikan bahwa resolusi nama DNS internal Docker Engine berjalan sempurna.

## 5. Pembuktian Persistensi Data pada Named Volume (pg-data)

Untuk menguji ketahanan data, ditambahkan record mahasiswa baru, diikuti pembongkaran total kontainer menggunakan `docker compose down`, lalu dinyalakan kembali dengan `docker compose up -d`.

docker ose up -d c -T postgres-db \ BY id;"

Gambar di atas menunjukkan bahwa data transaksi yang baru dimasukkan tetap bertahan 100% utuh tanpa mengalami korupsi atau penghapusan. Hal ini membuktikan bahwa berkas data fisik disimpan pada Named Volume `pg-data` di luar writable layer kontainer, sehingga data terpisah secara aman dari lifecycle kontainer.

## 6. Pengujian Backup Logis (pg\_dump) dan Restore Test

Pencadangan logis dieksekusi menggunakan perintah `pg\_dump` dengan format custom terkompresi, dilanjutkan verifikasi nilai Hash SHA-256 dan uji pemulihan menggunakan pg\_restore` ke database terpisah `labdb\_restore\_test`.

pg\_dump -U labuser -d labdb -F c -b -v -f /tmp/labdb\_backup.dump ne dump. identifuno avtonsion monbere

pgdump: reading table inheritance information

an aume cavine databaco definitian

t

Successfully copied 5.12kB to /home/devopsabhi/docker-lab/bab-5/backup/labdb\_backup.dump Successfully copied 5.12kB to /home/devopsabhi/docker-lab/bab-5/backup/labdb\_backup.dump

total 8.0K

fb7aa56520fd5735a7f6c5e1f612dble11a0971cabbe134947396a9ad388ba04 ./backup/labdb\_backup. dump

devopsabhi@ASUS:=/docker-lab/bab-5\$ docker compose exec =T postgres-db\ CREATE DATABASE labdb restore test:

## pg\_restore: creating SEQUENCE "public.students\_id\_seq"

|                                     | pytatore tatatang amoun tatustuntenan                                                                             |                                                        |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
|                                     | devopsabhi@ASUS:~/docker-lab/bab-5\$ docker compose exec -T postgres-db \ psql -U labuser -d labdb_restore_test \ |                                                        |
| id                                  | nrp                                                                                                               | "SELECT id, nrp, name FROM students ORDER BY id;" name |
| 3126640034   Zhulva Priya Abhipraya |                                                                                                                   |                                                        |
| 2                                   | 31230001                                                                                                          | Mahasiswa Satu                                         |
|                                     | 31230002                                                                                                          | Mahasiswa Dua                                          |
| 4                                   | 3126640099                                                                                                        | Mahasiswa Uji Persistensi                              |
| (4 rows)                            |                                                                                                                   |                                                        |

devopsabhi@ASUS:~/docker-lab/bab-5\$|

Proses backup menghasilkan berkas dump non-kosong pada direktori host ./backup/ beserta berkas checksum .sha256. Pengujian restore terbukti sukses 100% pada database target terpisah tanpa mengganggu database produksi `labdb`, memenuhi standar pemulihan bencana RPO dan RTO DevSecOps.

## IV. DIAGNOSIS MASALAH DAN PROBLEM SOLVING

Analisis Kendala Port Collision (Port 5432 Error):

Pada saat pertama kali mengeksekusi `docker compose up -d`, muncul pesan kesalahan daemon: Error response from daemon: Ports are not available: exposing port TCP 127.0.0.1:5432: bind: An attempt was made to access a socket in a way forbidden by its access permissions.`

## Diagnosis dan Solusi Teknis:

Kesalahan ini disebabkan oleh port `5432` pada sistem host Windows/WSL2 yang sedang digunakan oleh layanan PostgreSQL lokal lain atau masuk ke dalam reserved port range WinNAT/Hyper-V. Diagnosis dilakukan dengan memeriksa pemetaan port pada compose.yaml`. Pemecahan masalah dilakukan secara elegan dengan mengubah port publik yang dipublikasikan ke host dari `127.0.0.1:5432:5432` menjadi `127.0.0.1:5433:5432`.

Dampak Arsitektur: Perubahan port host menjadi `5433` SAMA SEKALI TIDAK MENGGANGGU komunikasi internal antara pgAdmin dan PostgreSQL. Komunikasi antarcontainer di dalam Docker Network (`data-net`) tetap berjalan melalui port standar `5432` menggunakan alias hostname `postgres-db`, sehingga keamanan dan fungsi sistem tetap terjaga penuh.

## V. KESIMPULAN DAN REKOMENDASI SECURITY

## 1. Kesimpulan Praktikum:

Praktikum Bab 5 berhasil membuktikan bahwa pengoperasian basis data terkontainerisasi PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose sangat andal, terisolasi, dan berkinerja tinggi. Otomatisasi inisialisasi skema SQL, persistensi data via Named Volume,

serta mekanisme backup/restore berbasis checksum SHA-256 telah terverifikasi secara sempurna.

2. Rekomendasi Hardening Lingkungan Produksi:

• Secret Management: Pada lingkungan produksi, hindari penggunaan file .env dan beralihlah ke Docker Secrets atau HashiCorp Vault.  
• Transport Layer Security (TLS/SSL): Wajib mengaktifkan enkripsi SSL/TLS pada PostgreSQL (`ssl = on`) dan pgAdmin untuk melindungi data sensitif dalam transit.  
• Least Privilege Roles: Buat role khusus dengan hak akses terbatas (read-only / read-write) untuk aplikasi harian, dan batasi penggunaan superuser `labuser` hanya untuk pemeliharaan skema.