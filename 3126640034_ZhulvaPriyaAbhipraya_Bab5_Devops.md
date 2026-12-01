# **LAPORAN WORKSHOP DEVOPS BAB 5: DATABASE SERVICE DI DOCKER (POSTGRESQL & PGADMIN)** 



Oleh: 

**Zhulva Priya Abhipraya (3126640034)** 

Dosen Pengajar: 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

# **PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA** 

# **DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

# **I. PENDAHULUAN DAN TUJUAN PRAKTIKUM** 

Layanan basis data relasional seperti PostgreSQL merupakan komponen stateful inti pada arsitektur perangkat lunak modern. Tidak seperti mikroservis stateless yang dapat dihancurkan dan dibuat ulang kapan saja tanpa kehilangan status, container basis data mengelola data transaksi yang memerlukan perlakuan khusus terhadap siklus hidup storage, hak akses, isolasi jaringan, serta strategi pencadangan (backup) dan pemulihan (restore). 

Praktikum Bab 5 ini bertujuan untuk membekali mahasiswa dengan keterampilan operasional dalam mengelola PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose, mengimplementasikan otomatisasi skema database melalui entrypoint init script, memverifikasi persistensi data menggunakan Named Volumes, serta mengeksekusi logical backup dan restore test. 

## **Tujuan Khusus Praktikum:** 

- Membangun lingkungan multi-container PostgreSQL 16 dan pgAdmin 4 terisolasi di dalam Docker Network data-net. 

- Mengamankan kredensial basis data menggunakan file variabel lingkungan .env dengan pembatasan hak akses chmod 600. 

- Mengonfigurasi skrip otomatisasi inisialisasi tabel dan data awal mahasiswa pada direktori /dockerentrypoint-initdb.d. 

- Membuktikan sifat persistensi data menggunakan Named Volume pg-data melintasi perintah pembongkaran container (docker compose down). 

- Mengeksekusi prosedur pencadangan logis (pg_dump), pengujian integritas checksum (SHA-256), serta pemulihan data (pg_restore) ke database terpisah. 

# **II. LANDASAN TEORI DAN PRINSIP DEVSECOPS** 

## **1. Persistensi Data dan Lifecyle Entrypoint Init Script:** 

Image resmi PostgreSQL di Docker dilengkapi dengan skrip entrypoint yang secara otomatis akan mengeksekusi berkas berkestensi .sql dan .sh yang dipasang pada direktori /dockerentrypoint-initdb.d. Namun, mekanisme ini memiliki sifat kritis: skrip inisialisasi HANYA dieksekusi saat direktori data PostgreSQL (/var/lib/postgresql/data) berada dalam keadaan kosong murni. Jika volume data telah terisi dari eksekusi sebelumnya, PostgreSQL akan melewati tahap init script dan langsung membaca struktur data eksisting pada volume. 

## **2. Isolasi Kredensial dan Secret Management (.env):** 

Menanamkan password basis data secara eksplisit (plaintext) di dalam file compose.yaml atau Dockerfile merupakan pelanggaran serius terhadap prinsip DevSecOps. Dalam laboratorium ini, variabel sensitif seperti POSTGRES_PASSWORD dan PGADMIN_DEFAULT_PASSWORD diisolasi ke dalam berkas .env yang diberi hak akses ketat (chmod 600) dan dikonfigurasi pada .gitignore agar tidak terkirim ke repositori terpusat. 

## **3. Logical Backup vs Physical Volume Backup:** 

Logical backup menggunakan perkakas pg_dump menghasilkan instruksi DDL dan DML SQL atau format custom terkompresi yang independen dari arsitektur CPU dan versi OS host. Hal ini berbeda dengan physical volume backup (salinan berkas mentah PostgreSQL) yang rentan terhadap korupsi data jika diambil saat proses PostgreSQL sedang aktif melakukan transaksi (hot backup tanpa WAL archiving). 

# **III. LANGKAH KERJA, PEMBUKTIAN, DAN ANALISIS GAMBAR** 

## **1. Inisialisasi Lingkungan Kerja dan File Konfigurasi** 

Praktikum diawali dengan pembuatan struktur direktori terpisah ~/docker-lab/bab5/{init,backup,pgadmin,scripts} pada lingkungan WSL 2 Ubuntu devopsabhi@ASUS. Selanjutnya disusun file .env, compose.yaml, init/01-schema.sql, dan pgadmin/servers.json. 







Gambar di atas menampilkan struktur direktori kerja Bab 5 beserta pembuatan file isolasi konfigurasi. Eksekusi `docker compose config` memverifikasi bahwa interpolasi variabel lingkungan dari berkas .env ke dalam berkas compose.yaml berjalan sukses tanpa adanya galat sintaksis. Hak akses berkas .env telah 

dibatasi menggunakan `chmod 600` untuk mencegah keterbacaan oleh user tidak berwenang pada sistem host. 

## **2. Pengoperasian Stack Container dan Healthcheck Engine** 

Eksekusi perintah `docker compose up -d` mengunduh image postgres:16-alpine dan dpage/pgadmin4:latest, membuat jaringan terisolasi bab-5_data-net, serta membuat volume persisten bab-5_pg-data dan bab-5_pgadmin-data. 



Gambar di atas membuktikan bahwa layanan `postgres-db` telah berhasil melewati pengujian kesehatan internal (healthcheck) `pg_isready -U labuser -d labdb` dan mencapai status `healthy` dalam waktu 50 detik. Service `pgadmin` bergantung pada kriteria `condition: service_healthy` milik `postgres-db`, sehingga pgAdmin baru dinyalakan setelah PostgreSQL benar-benar siap menerima koneksi. 

## **3. Pembuktian Eksekusi Inisialisasi Skema dan Query Data Mahasiswa** 

Inisialisasi otomatis skema dieksekusi oleh PostgreSQL menggunakan berkas init/01-schema.sql. Pengujian query langsung dilakukan melalui antarmuka CLI psql di dalam kontainer. 



Hasil eksekusi `psql -U labuser -d labdb -c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"` mengonfirmasi bahwa skrip 01-schema.sql berhasil membuat tabel `students` dengan constraint PRIMARY KEY dan UNIQUE pada kolom nrp. Data mahasiswa milik Zhulva Priya Abhipraya (NRP: 3126640034) beserta data sintetis berhasil di-insert secara otomatis pada proses boot pertama. 

## **4. Pengujian Antarmuka Administrasi Web pgAdmin 4** 

Akses UI pgAdmin 4 dilakukan melalui peramban web pada URL `http://localhost:5050` dengan kredensial admin@pens.ac.id. 





Berkas `pgadmin/servers.json` memungkinkan pgAdmin 4 mendaftarkan server 'PostgreSQL Bab 5' secara otomatis saat pertama kali dibuka. Karena pgAdmin dan PostgreSQL berada di dalam jaringan Docker terisolasi `data-net`, pgAdmin terhubung menggunakan hostname internal `postgres-db` pada port 5432, membuktikan bahwa resolusi nama DNS internal Docker Engine berjalan sempurna. 

## **5. Pembuktian Persistensi Data pada Named Volume (pg-data)** 

Untuk menguji ketahanan data, ditambahkan record mahasiswa baru, diikuti pembongkaran total kontainer menggunakan `docker compose down`, lalu dinyalakan kembali dengan `docker compose up -d`. 



Gambar di atas menunjukkan bahwa data transaksi yang baru dimasukkan tetap bertahan 100% utuh tanpa mengalami korupsi atau penghapusan. Hal ini membuktikan bahwa berkas data fisik disimpan pada Named Volume `pg-data` di luar writable layer kontainer, sehingga data terpisah secara aman dari lifecycle kontainer. 

## **6. Pengujian Backup Logis (pg_dump) dan Restore Test** 

Pencadangan logis dieksekusi menggunakan perintah `pg_dump` dengan format custom terkompresi, dilanjutkan verifikasi nilai Hash SHA-256 dan uji pemulihan menggunakan `pg_restore` ke database terpisah `labdb_restore_test`. 





Proses backup menghasilkan berkas dump non-kosong pada direktori host ./backup/ beserta berkas checksum .sha256. Pengujian restore terbukti sukses 100% pada database target terpisah tanpa mengganggu database produksi `labdb`, memenuhi standar pemulihan bencana RPO dan RTO DevSecOps. 

# **IV. DIAGNOSIS MASALAH DAN PROBLEM SOLVING** 

## **Analisis Kendala Port Collision (Port 5432 Error):** 

Pada saat pertama kali mengeksekusi `docker compose up -d`, muncul pesan kesalahan daemon: `Error response from daemon: Ports are not available: exposing port TCP 127.0.0.1:5432: bind: An attempt was made to access a socket in a way forbidden by its access permissions.` 

## **Diagnosis dan Solusi Teknis:** 

Kesalahan ini disebabkan oleh port `5432` pada sistem host Windows/WSL2 yang sedang digunakan oleh layanan PostgreSQL lokal lain atau masuk ke dalam reserved port range WinNAT/Hyper-V. Diagnosis dilakukan dengan memeriksa pemetaan port pada `compose.yaml`. Pemecahan masalah dilakukan secara elegan dengan mengubah port publik yang dipublikasikan ke host dari `127.0.0.1:5432:5432` menjadi `127.0.0.1:5433:5432`. 

Dampak Arsitektur: Perubahan port host menjadi `5433` SAMA SEKALI TIDAK MENGGANGGU komunikasi internal antara pgAdmin dan PostgreSQL. Komunikasi antarcontainer di dalam Docker Network (`data-net`) tetap berjalan melalui port standar `5432` menggunakan alias hostname `postgres-db`, sehingga keamanan dan fungsi sistem tetap terjaga penuh. 

# **V. KESIMPULAN DAN REKOMENDASI SECURITY** 

## **1. Kesimpulan Praktikum:** 

Praktikum Bab 5 berhasil membuktikan bahwa pengoperasian basis data terkontainerisasi PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose sangat andal, terisolasi, dan berkinerja tinggi. Otomatisasi inisialisasi skema SQL, persistensi data via Named Volume, 

serta mekanisme backup/restore berbasis checksum SHA-256 telah terverifikasi secara sempurna. 

## **2. Rekomendasi Hardening Lingkungan Produksi:** 

- Secret Management: Pada lingkungan produksi, hindari penggunaan file .env dan beralihlah ke Docker Secrets atau HashiCorp Vault. 

- Transport Layer Security (TLS/SSL): Wajib mengaktifkan enkripsi SSL/TLS pada PostgreSQL (`ssl = on`) dan pgAdmin untuk melindungi data sensitif dalam transit. 

- Least Privilege Roles: Buat role khusus dengan hak akses terbatas (read-only / read-write) untuk aplikasi harian, dan batasi penggunaan superuser `labuser` hanya untuk pemeliharaan skema. 

