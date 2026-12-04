## LAPORAN PRAKTIKUM WORKSHOP DEVOPS BAB 6: CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL PADA APLIKASI PMB (PMBAPP)

Oleh:

Zhulva Priya Abhipraya (3126640034)

Dosen Pengajar:

Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA

## 1.1 Konsep Structured Logging dan Correlation ID

Structured logging merupakan praktik menyajikan pesan log dalam format terstruktur yang konsisten (seperti JSON) sehingga dapat diparse dan diindeks secara otomatis oleh komputer. Komponen utama terstruktur meliputi timestamp dalam UTC, severity (INFO, WARN, ERROR), nama service, event type, serta X-Request-ID. X- Request-ID (Correlation ID) berfungsi sebagai pengenal tunggal yang diteruskan di sepanjang jalur eksekusi transaksi lintas service (misalnya dari Portal API menuju Auth Service dan Asynchronous Worker), memungkinkan rekonstruksi kronologi insiden secara akurat.

## 1.2 Peran Fluent Bit dan Storage JSONB pada PostgreSQL

Fluent Bit 4.2.8 bertindak sebagai log collector dan forwarder yang sangat ringan (lightweight telemetry agent). Fluent Bit membaca stream log dari Docker Fluentd logging driver via protokol Forward (port 24224), mengolah buffer pada filesystem (flb-storage), lalu mengirimkan record ke backend penyimpanan. PostgreSQL 16 Alpine dimanfaatkan sebagai database penyimpanan log terpusat dengan kolom bertipe JSONB (JSON Binary). Penggunaan JSONB memungkinkan eksekusi query dinamis terhadap field di dalam log tanpa memerlukan perubahan schema database setiap kali ada penambahan atribut log baru.

## 2.1 ARSITEKTUR SISTEM DAN SPESIFIKASI STACK PMBAPP

Aplikasi Penerimaan Mahasiswa Baru (pmbApp) merupakan paket laboratorium microservices terintegrasi yang dirancang untuk mensimulasikan alur pendaftaran mahasiswa baru lengkap dengan pipeline pendaftaran, verifikasi latar belakang asinkronis, dan pengumpulan log terpusat. Seluruh komponen dijalankan di atas Docker Compose v2 pada lingkungan WSL2 Ubuntu (devopsabhi@ASUS).

| Service Name        | Fungsi Utama                                   | Penyimpanan / Port                     | Network     |
|---------------------|------------------------------------------------|----------------------------------------|-------------|
| registration-api    | Portal PMB, UI Web, handling pendaftaran       | Port Host 8085:8080 (TCP)              | app-net     |
| auth-service        | Autentikasi akun lab & verifikasi kredensial   | Internal (tmpfs /tmp)                  | app-net     |
| verification-worker | Verifikasi dokumen asinkron & pemrosesan retry | Internal Python Worker                 | app-net     |
| app-db              | Database transaksi pendaftaran (registrations) | Named Volume pg-data                   | app-net     |
| fluent-bit          | Log collector, buffer, & router telemetry      | Port 24224 (Forward), 2020 (Metrics)   | logging-net |
| log-db              | Database penyimpanan log terpusat (JSONB)      | Named Volume log-data (logs.fluentbit) | logging-net |

## 3.1 Eksekusi Praktikum Bab 6 (Fluent Bit & PostgreSQL Logging)

Praktikum dimulai di direktori ~/docker-lab/bab-6. Penyiapan kredensial dilakukan pada file .env, dilanjutkan penyiapan skrip inisialisasi database init/01-init-logging.sh, konfigurasi fluent-bit/fluentbit.conf, dan compose.yaml.

## devopsabhi@ASUS:/mnt/c/WINDOWS/System32\$ cd

devopsabhi@ASUS:/mnt/c/WINDOWS\$ mkdir -p ~/docker-lab/bab-6/(init,fluent-bit,queries,scripts} devopsabhi@ASUS:/mnt/c/WINDOWS\$ cd ~/docker-lab/bab-6 devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF'> .env

POSTGRES\_DB=labdb

POSTGRES\_USER=labadmin

POSTGRES\_PASSWORD=Labadminpass123

FLUENTBIT\_DB\_USER=Fluentbit\_user

FLUENTBIT\_DB\_PASSWORD=Fluentbitpass123

EOF

devopsabhi@ASUS:~/docker-lab/bab-6\$ nano .env

devopsabhi@ASUS:~/docker-lab/bab-6\$ chmod 600 .env

| devopsabhi@ASUS:~/docker-lab/bab-6\$ chmod +x init/01-init-logging.sh devopsabhi@ASUS:~/docker-lab/bab-6\$ |            |                                                 |
|------------------------------------------------------------------------------------------------------------|------------|-------------------------------------------------|
| devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF'> fluent-bit/fluent-bit.conf [SERVICE]                    |            |                                                 |
| Flush                                                                                                      |            | 1                                               |
| Daemon                                                                                                     |            | Off                                             |
| Log_Level storage.path storage. sync storage.checksum storage.backlog.mem_limit                            |            | info /var/log/flb-storage normal on             |
| HTTP_Server                                                                                                |            | 10M On                                          |
| HTTP_Listen HTTP_Port                                                                                      |            | 0.0.0.0 2020                                    |
| [INPUT]                                                                                                    |            |                                                 |
| Name                                                                                                       | forward    |                                                 |
| Listen                                                                                                     | 0.0.0.0    |                                                 |
| Port                                                                                                       | 24224      |                                                 |
| Mem_Buf_Limit                                                                                              | 10M        |                                                 |
| storage.type                                                                                               | filesystem |                                                 |
| [OUTPUT]                                                                                                   |            |                                                 |
| Name                                                                                                       |            | pgsql                                           |
| Match                                                                                                      |            | *                                               |
| Host                                                                                                       |            | postgres-db                                     |
| Port                                                                                                       |            | 5432                                            |
| User Password                                                                                              |            | \${FLUENTBIT_DB_USER} \${FLUENTBIT_DB_PASSWORD} |
| Database Table                                                                                             |            | \${POSTGRES_DB} fluentbit                       |

| EVOS DE CASOS CRE D PE R                                                                  |
|-------------------------------------------------------------------------------------------|
| devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF'> compose.yaml                           |
| services:                                                                                 |
| postgres-db: image: postgres:16-alpine environment:                                       |
| POSTGRES_DB: \$POSTGRES_DB}                                                               |
| POSTGRES_USER: \$POSTGRES_USER} POSTGRES_PASSWORD: \$[POSTGRES_PASSWORD}                  |
| FLUENTBIT_DB_USER: \$FLUENTBIT_DB_USER} FLUENTBIT_DB_PASSWORD: \$FLUENTBIT_DB_PASSWORD}   |
| volumes:                                                                                  |
| - pg-data:/var/lib/postgresql/data ./init:/docker-entrypoint-initdb.d:ro                  |
| networks:                                                                                 |
| – logging-net healthcheck:                                                                |
| test: ["CMD-SHELL", "pgisready -U \$\$(POSTGRES_USER} -d \$\$(POSTGRES_DB}"] interval: 5s |
| timeout: 5s                                                                               |
| retries: 12                                                                               |
| start_period: 10s restart: unless-stopped                                                 |
| fluent-bit: image: fluent/fluent-bit:4.2.8 environment:                                   |

devopsabhi@ASUS:=/docker-lab/bab-6\$ docker compose up -d

POSTGRES\_DB: \$POSTGRES\_DB} FLUENTBIT\_DB\_USER: \$FLUENTBIT\_DB\_USER} FLUENTBIT\_DB\_PASSWORD: \${FLUENTBIT\_DB\_PASSWORD}

| fluent-bit Pulled                     | 41.5s |
|---------------------------------------|-------|
| 3214acf345c0 Pull complete            | 3.4s  |
| dd64bf2dd177 Pull complete            | 11.2s |
| 338603175377 Pull complete            | 37.0s |
| b839dfae01f6 Pull complete            | 11.3s |
| c172f21841df Pull complete            | 4.8s  |
| ebddc55facdc Pull complete            | 12.1s |
| bdfd7f7e5bf6 Pull complete            | 13.9s |
| 99515e7b4d35 Pull complete            | 5.6s  |
| 2d4d7adf6272 Pull complete            | 27.2s |
| 99ba982a9142 Pull complete            | 7.1s  |
| cf397222899a Pull complete            | 28.6s |
| bd8962e29291 Pull complete            | 29.3s |
| d6blb89eccac Pull complete            | 7.8s  |
| cac2ae@193cb Pull complete            | 29.8s |
| 2780920e5dbf Pull complete            | 8.7s  |
| ddød9bfd3bee Pull complete            | 29.9s |
| 7cc70dfd88cf Pull complete            | 30.7s |
| 7c12895b777b Pull complete            | 9.7s  |
| 8224d91da70b Pull complete            | 31.0s |
| la4be5562d92 Pull complete            | 31.2s |
| 52630fc75a18 Pull complete            | 10.8s |
| 5b1b2ecf2483 Pull complete            | 33.5s |
| 4076510954fc Pull complete            | 34.4s |
| leed391ea893 Pull complete            | 4.3s  |
| Rur                                   |       |
| Network bab-6_default Created         | 0.2s  |
| Network bab-6_logging-net Created     | 0.2s  |
| Volume "bab-6_pg-data" Created        | 0.0s  |
| Volume "bab-6_flb-storage" Created    | 0.0s  |
| Container bab-6-postgres-db-1 Healthy | 17.1s |

| Container bab-6-generator-auth-1 Started | 16.6s |
|------------------------------------------|-------|
|------------------------------------------|-------|

devopsabhi@ASUS:~/docker-lab/bab-6\$ sleep 25

devopsabhi@ASUS:~/docker-lab/bab-6\$ docker compose ps

| NAME                                                              | IMAGE                   | COMMAND                            | SERVICE    | CREATED STATUS                              |
|-------------------------------------------------------------------|-------------------------|------------------------------------|------------|---------------------------------------------|
| PORTS bab-6-fluent-bit-1                                          | fluent/fluent-bit:4.2.8 | "/fluent-bit/bin/flu."             | fluent-bit | 10 minutes ago Restarting (1) 3 seconds ago |
| bab-6-postgres-db-1 5432/tcp devopsabhi@ASUS:~/docker-lab/bab-6\$ | postgres:16-alpine      | "docker-entrypoint.s." postgres-db |            | 10 minutes ago Up 10 minutes (healthy)      |
|                                                                   |                         |                                    |            |                                             |

## 3.2 Persiapan Environment dan Inisialisasi Stack app pmb

Langkah awal diawali dengan melakukan pencermatan repositori git, penyalinan file variabel lingkungan, dan pembaruan konfigurasi port:

| dovanentisaatii antamiah haku/ambiant tel p .env.example .env                                                                  |                                                                            |
|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| MANIFEST.sha256 Makefile README.md                                                                                             | VERSION app compose.yaml docs fluent-bit init-app init-log queries scripts |
| devopsabhi@ASUS:~/docker-lab/bab-6/pm                                                                                          | bApp\$ ls                                                                  |
| MANIFEST.sha256 Makefile README.md                                                                                             | VERSION app compose.yaml docs fluent-bit init-app init-log queries scripts |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$                                                                                    | nano                                                                       |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$                                                                                    | git checkout compose.yaml                                                  |
| Updated 1 path from the index                                                                                                  |                                                                            |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbA                                                                                        | App\$ nano compose.yaml                                                    |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$                                                                                    | docker compose u                                                           |
| error while interpolating networks.logging-net internal: failed to cast to expected type: invalid boolean: bridge              |                                                                            |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ nano compose.yaml                                                                  |                                                                            |
| devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ nano compose.yaml devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ docker compose up -d |                                                                            |

# Mengatur port binding 8085:8080 pada registration-api di compose.yaml

Verifikasi status kontainer menunjukkan seluruh 6 service berjalan sehat (healthy):

## 3.2 Skenario 1: Simulasi Transaksi Normal (demo-normal.sh)

Skenario normal mensimulasikan calon mahasiswa yang melakukan login dan mengirimkan formulir pendaftaran. Skrip demo-normal.sh mengeksekusi request HTTP ke portal di http://localhost:8085. Seluruh alur berjalan mulus hingga status verifikasi berubah menjadi VERIFIED.

devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ ./scripts/demo-normal.sh

| [PASS] Portal PMB siap [INFO] Request ID: public_id | REQ-c4a0161bc28b4161929af451ddeled6d status     | attempt   failure_code | request_id                           |
|-----------------------------------------------------|-------------------------------------------------|------------------------|--------------------------------------|
| (1 row)                                             | 0778938a-0552-4933-9655-ce2d637f3625   VERIFIED | 1                      | REQ-c4a0161bc28b4161929af451ddeled6d |

[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.

## 3.3 Skenario 2: Simulasi Insiden Timeout Dependency (demo-incident.sh)

Skenario insiden bertujuan untuk menguji keandalan penanganan error, mekanisme retry, serta rekaman log insiden saat terjadi kegagalan sistem. Mode insiden diaktifkan menggunakan skrip set-incident.sh timeout.

## devopsabhi@ASUS:~/docker-Lab/bab-6/pmbApp\$ ./scripts/set-incident.sh timeout UPDATE 1

|         | key 1 value                          | updated_at         |
|---------|--------------------------------------|--------------------|
|         | incident_mode   timeout   2026-10-29 | 04:34:37.311342+00 |
| (1 row) |                                      |                    |

## [PASS] Mode insiden: timeout

|               | devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ ./scripts/set-incident.sh none |                    |
|---------------|----------------------------------------------------------------------------|--------------------|
| UPDATE 1 key  | value                                                                      | updated_at         |
| incident_mode | none   2026-10-29                                                          | 04:36:11.155475+00 |

## (1 row)

Hasil pengamatan insiden pada verification-worker:

Worker melakukan percobaan verifikasi sebanyak 3 kali (verification\_retry attempt 1, 2, dan 3). Karena dependency pihak ketiga mengalami timeout secara deterministik, worker menghentikan percobaan dan

## menerbitkan event dependency\_timeout. Status transaksi di app-db berubah menjadi VERIFY-TIMEOUT / FAILED.

./scripts/set-incident.sh none # Mengembalikan mode ke kondisi normal

## 3.4 Verifikasi Query SQL dan Analisis Log Terpusat

Eksekusi query SQL pada log-db dilakukan untuk memeriksa record log terpusat yang ditangkap oleh Fluent Bit:

|                                                                              |                                                                | devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ docker compose exec =T log-db \ psql -U "\$LOG_DBADMIN_USER" -d "\$LOG_DB_NAME"\ -c "SELECT time, tag, replace(data->>'container_name','/','') AS container, data->>'log' AS log_message FROM logs.fluentbit ORDER BY time DESC LIMIT 10;" |                                                                                                                                                                                                                                                |                                                                                                     |
|------------------------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| -c "SELECT time, tag, replace(data->>'container_name'                        | Beel - SLOS DE ADMIN USER - SLOS DE MAMEN time tag log_message |                                                                                                                                                                                                                                                                                        | ,'/',1') AS container, data->>'log' AS log_message FROM logs.fluentbit ORDER BY time DESC LIMIT 10;" container                                                                                                                                 |                                                                                                     |
| 2026-10-29 05:30:58   pnb.pmb-lab-auth-service-1 41 "-" "python-urllib/3.12" |                                                                |                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                | pmb-lab-auth-service-1   127.0.0.1 - - [29/Oct/2026:05:30:58 +0000] "GET /healthz HTTP/1.1" 200     |
|                                                                              |                                                                | 2026-10-29 05:30:58   pmb.pmb-lab-registration-api-1 everity:PINFOM.Pevent.ht Phtto.renuesta,                                                                                                                                                                                          | pmb-lab-registration-api-1 Frenuest_Son:"REQ-263bSF3312ublenggcSFSGSFGfu@2cbd”,“aethodt:PCET®,Poath”:!/heal.that,istatust:200) “ 1.                                                                                                            |                                                                                                     |
| 2026-10-29 05:30:58   45 "-" "python-urllib/3.12"                            |                                                                | pmb.pmb-lab-registration-api-1                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                | pmb-lab-registration-api-1   127.0.0.1 - - [29/0ct/2026:05:30:58 +0000] "GET /healthz HTTP/1.1" 200 |
| 2026-10-29 05:30:52   pmb.pmb-lab-auth-service-1 41 "-" "python-urllib/3.12" |                                                                |                                                                                                                                                                                                                                                                                        | pmb-lab-auth-service-1                                                                                                                                                                                                                         | 127.0.0.1 - - [29/Oct/2026:05:30:52 +0000] "GET /healthz HTTP/1.1" 200                              |
| 2026-10-29 05:30:52   pmb.pmb-lab-registration-api-1                         |                                                                |                                                                                                                                                                                                                                                                                        | pmb-lab-registration-api-1   {"timestamp":"2026-10-29T05:30:52.350Z","service":"registration-api","s everity":"INFO","event":"http_request","request_id":"REQ-aaac9d8c670444c@a8711909e882767a","method":"GET","path":"/healthz","status":200} |                                                                                                     |
| 2026-10-29 05:30:52   pmb.pmb-lab-registration-api-1                         |                                                                |                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                | pmb-lab-registration-api-1   127.0.0.1 - - [29/0ct/2026:05:30:52 +0000] "GET /healthz HTTP/1.1" 200 |
| 45 "-" "python-urllib/3.12"                                                  |                                                                |                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                |                                                                                                     |
| 2026-10-29 05:30:45 pmb.pmb-lab-auth-service-1                               |                                                                |                                                                                                                                                                                                                                                                                        | pmb-lab-auth-service-1                                                                                                                                                                                                                         | 127.0.0.1 - - [29/0ct/2026:05:30:45 +0000] "GET /healthz HTTP/1.1" 200                              |
| 41 "-" "python-urllib/3.12"                                                  |                                                                |                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                |                                                                                                     |
| 2026-10-29 05:30:45   overity TNTO" neventy                                  |                                                                | pmb.pmb-lab-registration-api-1 here request request in                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                | pro-ameranderestessessa" "method, GET most healther etatuen 200)                                    |
| 45 "-" "python-urllib/3.12"                                                  |                                                                | 2026-10-29 05:30:45   pmb.pmb-lab-registration-api-1                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                | pmb-lab-registration-api-1   127.0.0.1 - - [29/0ct/2026:05:30:45 +0000] "GET /healthz HTTP/1.1" 200 |
| 41 "-" "python-urllib/3.12"                                                  | 2026-10-29 05:30:39   pnb.pmb-lab-auth-service-1               |                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                | pmb-lab-auth-service-1   127.0.0.1 - - [29/0ct/2026:05:30:39 +0000] "GET /healthz HTTP/1.1" 200     |

Terlihat status dari data mahasiswa yang terverifikasi dan failed, status akan failed jika mengubah value pada incident menjadi timeout, kemudian terverifikasi itu Adalah status dari mahasiswa yang diinputkan sebelum value pada tabel incident timeout yaitu “none”.

## devopsabhi@ASUS:~/docker-lab/bab-6/pmbApp\$ docker compose exec -T app-db\

## psql -U " $APP_DBADMIN_USER" -d "$ APP\_DB\_NAME" \

| -c "SELECT public_id, status, attempt, public_id |                                                                           | failure_code, status | attempt | request_id FROM registrations failure_code - | ORDER BY submitted_at DESC LIMIT 5;" request_id                              |
|--------------------------------------------------|---------------------------------------------------------------------------|----------------------|---------|----------------------------------------------|------------------------------------------------------------------------------|
| (5 rows)                                         | 0778938a-0552-4933-9655-ce2d637f3625 920b4ddd-0f81-464b-98b5-2addc963643a | VERIFIED VERIFIED    |         |                                              | REQ-4c5acffd6fe54e87ad084efb18e627c9                                         |
|                                                  | e88aebb0-2dd3-4ffd-9017-baff26a0e01a                                      | FAILED               |         | 3 VERIFY-TIMEOUT                             | REQ-61c4ee 505c9e4a859ad 241ee18329520                                       |
|                                                  | 489885ae-403c-4c2c-ad0a-9da9dec01e45                                      | FAILED               |         | 3 VERIFY-TIMEOUT                             | REQ-cb7e0466982544b1b10bfaad 57cb5f23                                        |
|                                                  | d744b21f-a7cd-4e30-a701-e4936c7ea30e                                      | VERIFIED             | 1       |                                              | REQ-c4a0161bc 28b4161929af451ddeled6d REQ-583bbe 3405f54fc 39618a5aa9953ecf4 |

DEVSECOPS LABORATORY

Portal Pendaftaran Mahasiswa Baru

LANGKAH 1 Masuk ke portal Gunakan akun sintetis laboratorium. Credential ini tidak boleh digunakan pada sistem lain. Nama pengguna student Kata sandi

## Masuk

Akun lab: student / StudentLab!2026

Login berhasil.

## Data yang dicatat

| LANGKAH 2                                                                                   |
|---------------------------------------------------------------------------------------------|
| Formulir pendaftaran                                                                        |
| Setiap pengiriman menghasilkan request ID yang dapat dikorelasikan pada log API dan worker. |
| Nama lengkap                                                                                |
| Email sintetis                                                                              |
| mahasiswa@example.test                                                                      |
| Program studi                                                                               |
| Pilih program studi                                                                         |
| Kirim pendaftaran                                                                           |

| KONTRAK LOG                                         |
|-----------------------------------------------------|
| • request_id untuk korelasi                         |
| • user_ref yang tidak langsung mengungkap identitas |
| • status, program, event, dan waktu                 |
| • retry dan kode kegagalan worker                   |
| Nama, email, password, cookie, dan token            |
| tidak ditulis ke log aplikasi.                      |

Data dalam aplikasi ini bersifat sintetis dan hanya diqunakan untuk praktikum.

## DEVSECOPS LABORATORY

## Portal Pendaftaran Mahasiswa Baru

Pendaftaran Status Keluar

## LANGKAH 3

## Status verifikasi

| Mode insiden saat ini: none |                         |          |           |         |                                   | Pendaftaran baru       |
|-----------------------------|-------------------------|----------|-----------|---------|-----------------------------------|------------------------|
| ID                          | PROGRAM                 | STATUS   | PERCOBAAN | KODE    | REQUEST ID                        | DIPERBARUI             |
| ceae91d6                    | Magister Terapan Teknik | VERIFIED | 1         |         | REQ-                              | 2026-10-29             |
|                             | Informatika             |          |           |         | 8f10eea28a2743e9883f796725c74378  | 05:35:51.392514+00:00  |
| 0778938a                    | Sarjana Terapan Teknik  | VERIFIED | 1         |         | REQ-                              | 2026-10-29             |
|                             | Informatika             |          |           |         | c4a0161bc 28b4161929af451ddeled6d | 05:10:49.506307 +00:00 |
| 920b4ddd                    | Magister Terapan Teknik | VERIFIED | 1         |         | REQ-                              | 2026-10-29             |
|                             | Informatika             |          |           |         | 4c5acffd6fe54e87ad084efb18e627c9  | 04:36:31.400262+00:00  |
| e88aebb0                    | D3 Teknik Informatika   | FAILED   | 3         | VERIFY- | REQ-                              | 2026-10-29             |
|                             |                         |          |           | TIMEOUT | 61c4ee505c9e4a859ad241ee18329520  | 04:35:44.765959+00:00  |
| 489885ac                    | D3 Teknik Informatika   | FAILED   | 3         | VERIFY- | REQ-                              | 2026-10-29             |
|                             |                         |          |           | TIMEOUT | cb7e0466982544b1b10bfaad57cb5f23  | 04:35:30.303932 +00:00 |
| d744b21f                    | D3 Teknik Informatika   | VERIFIED | 1         |         | REQ-                              | 2026-10-29             |
|                             |                         |          |           |         | 583bbe 3405f54fc39618a5aa9953ecf4 | 04:33:20.985242 +00:00 |
| cfd7369c                    | D3 Teknik Informatika   | VERIFIED | 1         |         | REQ-                              | 2026-10-29             |
|                             |                         |          |           |         | 0f7912f065b84110a0159931ba3b888c  | 04:32:33.943482 +00:00 |

## 4.1 Troubleshooting

Selama proses konfigurasi dan eksekusi laboratorium, ditemukan beberapa kendala teknis nyata terkait port binding, sintaks YAML Docker Compose, dan keberadaan file variabel lingkungan. Berikut adalah analisis dan resolusi teknis terperinci:

## 1. Kendala Akses dan Konflik Port Binding (Ports are not available)

Pada saat menjalankan perintah docker compose up -d, proses pembuatan kontainer terhenti akibat pesan kesalahan dari daemon Docker berupa Error response from daemon: Ports are not available: exposing port TCP 127.0.0.1:8080 -> 127.0.0.1:0: listen tcp 127.0.0.1:8080: bind: An attempt was made to access a socket in a way forbidden by its access permissions. Secara teknis, kendala ini disebabkan oleh kegagalan proses socket binding pada port 8080 host Windows (sistem tempat WSL2 berjalan), di mana port tersebut sudah dialokasikan atau

diblokir oleh layanan internal Windows seperti WinNAT, reserved port range Hyper-V, maupun web server IIS. Sebagai langkah resolusi teknis, pemetaan port untuk layanan registration-api pada berkas compose.yaml diubah dari yang semula "8080:8080" menjadi "8085:8080". Selanjutnya, seluruh referensi port pada berkas variabel lingkungan dan skrip pengujian diperbarui secara menyeluruh menggunakan perintah sed -i 's/8080/8085/g' scripts/\* .env. Solusi ini berhasil mempublikasikan aplikasi pada port host 8085 secara stabil tanpa berbenturan dengan aturan alokasi port sistem Windows.2. Kesalahan Tipe Data pada Konfigurasi Network (invalid boolean: bridge)

## 2. Kesalahan Tipe Data pada Konfigurasi Network (invalid boolean: bridge)

Saat menjalankan perintah docker compose up -d, proses startup mengalami kegagalan interpolation jaringan dengan pesan kesalahan error while interpolating networks.logging-net.internal: failed to cast to expected type: invalid boolean: bridge. Secara teknis, kendala ini disebabkan oleh kesalahan penulisan atribut internal: pada definisi jaringan logging-net di berkas compose.yaml yang diisikan nilai bridge. Dalam skema YAML Docker Compose, atribut internal merupakan variabel boolean yang hanya menerima nilai true atau false untuk menentukan isolasi jaringan dari akses luar, sedangkan bridge merupakan jenis driver jaringan yang seharusnya dipasangkan dengan kata kunci driver:. Sebagai langkah resolusi teknis, konfigurasi jaringan logging-net pada bagian bawah berkas compose.yaml diperbaiki dengan mengganti kata kunci internal: bridge menjadi driver: bridge. Penyesuaian ini berhasil menyelesaikan kesalahan validasi skema dan membuat alokasi jaringan bridge antara kontainer fluent-bit, log-db, serta microservice terkait dapat terbentuk secara sempurna.

## 3. Kegagalan Koneksi Aplikasi Akibat Berkas Environment Belum Terdefinisi (curl: (7) Failed to connect)

Saat skrip pengujian pendaftaran dijalankan, terminal menampilkan pesan kegagalan koneksi curl: (7) Failed to connect to 127.0.0.1 port 8080 / 8085 beserta notifikasi kegagalan [FAIL] CSRF login tidak ditemukan. Secara teknis, kendala ini terjadi karena lingkungan kerja aplikasi belum memiliki berkas variabel lingkungan .env dan hanya menyediakan berkas templat .env.example. Akibatnya, saat kontainer dikreasi, variabel-variabel krusial seperti kredensial database (POSTGRES\_USER, POSTGRES\_PASSWORD) serta rahasia sesi (SESSION\_SECRET) bernilai kosong atau tidak terdefinisi. Hal tersebut menyebabkan kontainer aplikasi gagal melewati tahap healthcheck sehingga tidak dapat menerima lalu lintas data HTTP secara normal. Sebagai langkah resolusi teknis, berkas variabel lingkungan dibuat terlebih dahulu dengan menyalin templat dasar melalui perintah cp .env.example .env. Setelah nilai variabel terdefinisi, seluruh stack kontainer dimatikan dan dibersihkan menggunakan perintah docker compose down --remove-orphans, kemudian dinyalakan kembali menggunakan docker compose up -d agar seluruh variabel lingkungan terinjeksi secara sempurna ke dalam runtime kontainer.

## 4.2 Latihan Mandiri BAB 6

## 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

Jawaban: Jika Fluent Bit mati, log dari Docker ditahan sementara di buffer memori Docker. Buffer ini terbatas, jadi kalau Fluent Bit mati terlalu lama, log baru akan dibuang (data loss). Kalau mode async dimatikan (blocking), aplikasi bisa hang karena menunggu log terkirim.

## 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

Jawaban: Structured logging memakai format JSON dengan key-value yang konsisten (timestamp, severity, service, dll.), sehingga bisa langsung di-filter dan di-index. Di PostgreSQL, JSONB dengan indeks GIN membuat pencarian berdasarkan atribut cepat. Plain text harus dicari dengan string matching atau regex yang lebih lambat dan sulit diurai.

## 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

Jawaban: Saat volume log sangat besar (terabyte per hari atau puluhan ribu event per detik) dan butuh retensi jangka panjang dengan kompresi tinggi. PostgreSQL adalah database OLTP, sehingga performanya turun karena indeks cepat membesar dan beban vacuum tinggi. Untuk skala besar, lebih cocok Loki, ClickHouse, atau OpenSearch.

## 4. Apa perbedaan log untuk observability dan log untuk forensik?

Jawaban: Log observability dipakai untuk memantau kesehatan sistem dan troubleshooting cepat, dengan retensi pendek (sekitar 7-30 hari). Log forensik dipakai sebagai bukti audit (siapa melakukan apa dan kapan), sehingga harus tidak bisa diubah (immutable), terjamin integritasnya (checksum), dan disimpan lama (1-5 tahun).

## 5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.

## Jawaban:

## SELECT

date\_trunc('minute', time) AS minute\_bucket, count(\*) AS total\_logs

FROM logs.fluentbit

WHERE time >= NOW() - INTERVAL '10 minutes'

GROUP BY minutebucket

ORDER BY minutebucket DESC;

## Verifikasi Skenario Pengujian bab 6

[x] Fluent Bit menerima log dari minimal tiga container. [x] Tabel logs.fluentbit berisi data dengan tag, time, dan data JSONB. [x] View recent\_logs menampilkan log terbaru. [x] Query distribusi per tag dan pencarian keyword berjalan. [x] Mahasiswa memahami apa yang terjadi jika collector mati sementara.

## Penggunaan AI

Dalam pengerjaan laporan Bab 6 ini, saya menggunakan AI (NotebookLM) sekitar 21% sebagai asisten diagnostik untuk membantu menganalisis error (seperti konflik port 8080 dan salah sintaks YAML) serta merapikan susunan tata bahasa laporan. Sedangkan 79% sisanya murni saya kerjakan secara mandiri, mulai dari setup WSL2 Ubuntu, konfigurasi Docker Compose, pengujian simulasi incident timeout, hingga mengeksekusi query database langsung di terminal devopsabhi@ASUS. Singkatnya, AI hanya berperan sebagai teman diskusi untuk troubleshooting, sementara seluruh eksekusi teknis dan kendala sistem tetap 100% saya yang pegang kendali.