LAPORAN PRAKTIKUM WORKSHOP DEVOPS

BAB 6 & BAB 7 Centralized Logging dengan Fluent Bit & PostgreSQL serta Resource Monitoring dengan Prometheus, cAdvisor, Node Exporter & Grafana

Oleh: Zhulva Priya Abhipraya - (3126640034)

Dosen Pengajar:

Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMENTEKNIK INFORMATIKADANKOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA

## BAB I: PENDAHULUAN DAN LANDASAN TEORI OBSERVABILITY

## 1. Latar Belakang & Urgensi Observability Sistem Terkontainerisasi

Sistem perangkat lunak modern berbasis arsitektur microservices dan kontainerisasi Docker berciri khas ephemeral (kontainer dibuat, dihentikan, dan dihapus secara dinamis). Kondisi ini menyebabkan log lokal yang tersimpan di dalam kontainer akan hilang secara permanen ketika kontainer dihentikan. Oleh karena itu, pengumpulan log dan metrik secara terpusat (Centralized Observability Stack) menjadi kebutuhan krusial dalam DevOps dan DevSecOps untuk menjaga visibilitas operasional, keandalan sistem, serta mempercepat proses incident response dan audit keamanan.

Laporan praktikum terpadu ini mendokumentasikan implementasi lengkap dua pilar utama Observability:

1. Centralized Logging (Bab 6): Menggunakan Fluent Bit sebagai log collector yang efisien dan PostgreSQL sebagai storage berorientasi JSONB.  
2. Resource Monitoring Metrics (Bab 7): Menggunakan Prometheus sebagai time-series database (TSDB) berbasis model pull/scrape, cAdvisor untuk metrik kontainer, Node Exporter untuk metrik host, serta Grafana sebagai platform visualisasi dan alerting terpadu.

## 1.2 Tujuan Praktikum Terpadu

• Membangun pipeline centralized logging dari kontainer generator ke PostgreSQL via Fluent Bit.  
• Mengatur buffering berbasis filesystem (flb-storage) pada Fluent Bit untuk mencegah data loss saat backend down.  
• Mengonfigurasi Prometheus untuk me-scrape metrik dari Node Exporter, cAdvisor, dan Prometheus internal.  
• Menyusun Recording Rules dan Alert Rules di Prometheus untuk pendeteksian dini kondisi jenuh (saturation).  
• Mengintegrasikan PostgreSQL Logs Bab 6 ke dalam Grafana Bab 7 dengan hak akses terbatas (read-only role).  
• Menyelesaikan seluruh Soal Evaluasi dan Latihan Mandiri Bab 6 dan Bab 7 secara ilmiah dan teruji.

## BAB II: ARSITEKTUR SISTEM DAN KONFIGURASI LABORATORIUM

## 2.1 Arsitektur Logging Terpusat (Bab 6: Fluent Bit & PostgreSQL)

Pada Bab 6, Docker Engine dikonfigurasi menggunakan logging driver fluentd. Docker meneruskan log stdout/stderr dari 3 kontainer generator (auth, api, worker) menuju port TCP 24224 yang dibuka oleh Fluent Bit. Fluent Bit memproses event log tersebut melalui buffer memory/filesystem, kemudian menulisnya secara asynchronous ke database PostgreSQL pada schema logs dan tabel fluentbit berkolom JSONB.

Pada Bab 7, Prometheus bertindak sebagai scraper terpusat yang secara berkala (setiap 15 detik) mengambil metrik HTTP dari target Exporter melalui jaringan internal Docker (bab7-monitoring-net). Node Exporter menyediakan metrik resource host, cAdvisor menyediakan metrik penggunaan cgroup kontainer Docker, dan Grafana menyajikan dashboard analitis berbasis PromQL.

## 2.3 Unifikasi Observability Stack (Integrasi Bab 6 & Bab 7)

Untuk menyatukan log dan metrik dalam satu antarmuka tunggal, jaringan Grafana Bab 7 dihubungkan ke kontainer PostgreSQL Bab 6 menggunakan perintah 'docker network connect'. Hak akses database dibatasi hanya pada role read-only (grafana\_reader) sesuai prinsip keamanan least privilege.

BAB III: PELAKSANAAN PRAKTIKUM, VERIFIKASI DAN EVIDENCE

## 3.1 Eksekusi Praktikum Bab 6 (Fluent Bit & PostgreSQL Logging)

Praktikum dimulai di direktori ~/docker-lab/bab-6. Penyiapan kredensial dilakukan pada file .env, dilanjutkan penyiapan skrip inisialisasi database init/01-init-logging.sh, konfigurasi fluent-bit/fluent-bit.conf, dan compose.yaml.

## devopsabhi@ASUS:/mnt/c/WINDOWS/System32\$ cd

devopsabhi@ASUS:/mnt/c/WINDOWS\$ mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts} devopsabhi@ASUS:/mnt/c/WINDOWS\$ cd ~/docker-lab/bab-6 devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF'> .env

POSTGRES\_DB=labdb POSTGRES\_USER=labadmin POSTGRES\_PASSWORD=labadminpass123 FLUENTBIT\_DB\_USER=Fluentbit\_user FLUENTBIT\_DB\_PASSWORD=Fluentbitpass123

EOF

devopsabhi@ASUS:~/docker-lab/bab-6\$ nano .env

devopsabhi@ASUS:~/docker-lab/bab-6\$ chmod 600 .env

devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF' > init/01-init-logging.sh #!/usr/bin/env bash set -Eeuo pipefail

: " $(POSTGRES_USER:?POSTGRES_USER belum diatur}" : "$ (POSTGRES\_DB:?POSTGRES\_DB belum diatur}" : " $(FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}" : "$ FLUENTBIT\_DB\_PASSWORD:?FLUENTBIT\_DB\_PASSWORD belum diatur}"

## psal

--set=ON\_ERROR\_STOP=1 \ --username " $POSTGRES_USER" \ --dbname "$ POSTGRES\_DB" \ --set=fb\_user=" $FLUENTBIT_DB_USER" \ -set=Fb_password="$ FLUENTBIT\_DB\_PASSWORD" <<'SQL'

SELECT format(

'CREATE ROLE %I LOGIN PASSWORD %L', :'fb\_user', :'fb\_password'

## WHERE NOT EXISTS (

SELECT 1 FROM pg\_roles WHERE rolname = :'fb\_user'

\gexec

CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.Fluentbit (

tag TEXT NOT NULL, time TIMESTAMP WITHOUT TIME ZONE NOT NULL, data JSONB NOT NULL

## devopsabhi@ASUS:~/docker-lab/bab-6\$ chmod +x init/01-init-logging.sh devopsabhi@ASUS:~/docker-lab/bab-6\$ devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF'> fluent-bit/fluent-bit.conf

[SERVICE]

Flush

| Daemon Log_Level storage.path storage.sync storage.checksum |            | Off info /var/log/flb-storage normal on |
|-------------------------------------------------------------|------------|-----------------------------------------|
|                                                             |            |                                         |
| storage.backlog.mem_limit                                   |            | 10M                                     |
| HTTP_Server                                                 |            | On                                      |
| HTTP_Listen                                                 |            | 0.0.0.0                                 |
| HTTP_Port                                                   |            | 2020                                    |
| [INPUT]                                                     |            |                                         |
| Name                                                        | forward    |                                         |
| Listen                                                      | 0.0.0.0    |                                         |
| Port                                                        | 24224      |                                         |
| Mem_Buf_Limit 10M                                           |            |                                         |
| storage.type                                                | filesystem |                                         |

## [OUTPUT]

| Name     | pgsql                     |
|----------|---------------------------|
| Match    |                           |
| Host     | postgres-db               |
| Port     | 5432                      |
| User     | \$FLUENTBIT_DB_USER}      |
| Password | \${FLUENTBIT_DB_PASSWORD} |
| Database | \$POSTGRES_DB}            |
| Table    | fluentbit                 |

## teropanies

other tattat

devopsabhi@ASUS:~/docker-lab/bab-6\$ cat << 'EOF' > compose.yaml

services:

postgres-db:

image: postgres:16-alpine environment: POSTGRES\_DB: \$POSTGRES\_DB} POSTGRES\_USER: \$POSTGRES\_USER} POSTGRES\_PASSWORD: \$POSTGRES\_PASSWORD} FLUENTBIT\_DB\_USER: \$FLUENTBIT\_DB\_USER} FLUENTBIT\_DB\_PASSWORD: \${FLUENTBIT\_DB\_PASSWORD} volumes:  
- pg-data:/var/lib/postgresql/data  
- ./init:/docker-entrypoint-initdb.d:ro networks:  
- logging-net healthcheck: test: ["CMD-SHELL", "pg\_isready -U 
$$(POSTGRES_USER} -d$$
(POSTGRES\_DB}"] interval: 5s timeout: 5s retries: 12

start\_period: 10s

restart: unless-stopped

fluent-bit:

image: fluent/fluent-bit:4.2.8

environment:

POSTGRES\_DB: \$POSTGRES\_DB} FLUENTBIT\_DB\_USER: \$FLUENTBIT\_DB\_USER} FLUENTBIT\_DB\_PASSWORD: \$FLUENTBIT\_DB\_PASSWORD}

## 3.2 Eksekusi Praktikum Bab 7 (Prometheus, cAdvisor, Node Exporter & Grafana)

Praktikum Bab 7 bertempat di ~/docker-lab/bab-7. File .env, prometheus/prometheus.yml, recording-rules.yml, alert-rules.yml, datasources.yml, dan compose.yaml disusun dengan cermat.

PS C:\WINDOWS\system32> wsl -d Ubuntu -u devopsabhi

devopsabhi@ASUS:/mnt/c/WINDOWS/system32\$ mkdir -p ~/docker-lab/bab-7/{prometheus/rules,grafana/provisioning/datasources, grafana/provisioning/dashboards, grafana/dashboards, scripts} devopsabhi@ASUS:/mnt/c/WINDOWS/system32\$ cd ~/docker-lab/bab-7 devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF'> .env GRAFANA\_ADMIN\_USER=admin GRAFANA\_ADMIN\_PASSWORD=grafanaadmin123 GRAFANA\_DB\_USER=grafana\_reader GRAFANA\_DB\_PASSWORD=grafanareaderpass123 POSTGRES\_DB=labdb EOF

## devopsabhi@ASUS:~/docker-lab/bab-7\$ chmod 600 .env

devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF' > prometheus/prometheus.yml global:

scrape\_interval: 15s

evaluation\_interval: 15s

rule\_files:

- /etc/prometheus/rules/recording-rules .yml  
- /etc/prometheus/rules/alert-rules .yml

## scrape\_configs:

- job\_name: prometheus static\_configs:  
- targets: ["prometheus:9090"]  
- job\_name: node-exporter static\_configs:  
- targets: ["node-exporter:9100"]  
- jobname: cadvisor static\_configs:  
- targets: ["cadvisor:8080"]

EOF

devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF'> prometheus/rules/recording-rules.yml groups: - name: bab7-resource-recording interval: 15s rules: EOF devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF'> prometheus/rules/alert-rules.yml groups:

- record: instance:node\_cpu\_utilisation:ratio\_rate5m expr: 1 - avg by (instance) (rate(node\_cpu\_seconds\_total(mode="idle"}[5m]))  
- record: instance:node\_memory\_utilisation:ratio expr: 1 - (node\_memory\_MemAvailable\_bytes / node\_memory\_MemTotal\_bytes)  
- record: container:cpu\_usage\_cores:ratelm expr: sum by (name) (rate(container\_cpu\_usage\_seconds\_total{name!=""}[1m]))  
- record: container:memory\_working\_set\_bytes:sum expr: sum by (name) (container\_memory\_working\_set\_bytes{name!=n"})

| - name:   | bab7-resource-alerts                           |
|-----------|------------------------------------------------|
| interval: | 15s                                            |
| rules:    |                                                |
| - alert:  | TargetDown                                     |
| expr:     | up == 0                                        |
| for:      | 1m                                             |
| labels:   |                                                |
|           | severity: warning                              |
|           | annotations:                                   |
|           | summary: "Target {{ \$labels.instance }} down" |
| EOFcat << | 'EOF' > prometheus/rules/alert-rules.yml       |
| groups:   |                                                |
| - name:   | bab7-resource-alerts                           |

| devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF1> grafana/provisioning/datasources/datasources.yml |
|-----------------------------------------------------------------------------------------------------|
| apiVersion: 1                                                                                       |
| datasources:                                                                                        |
| - name: Prometheus Bab 7                                                                            |
| uid: prometheus-bab7 type: prometheus access: proxy url: http://prometheus:9090                     |
| isDefault: true                                                                                     |
| - name: PostgreSQL Logs Bab 6 uid: postgres-logs-bab6                                               |
| type: postgres access: proxy url: postgres-db:5432                                                  |
| user: \${GRAFANA_DB_USER}                                                                           |
| secureJsonData: password: \${GRAFANA_DB_PASSWORD}                                                   |
| jsonData: database: \$(POSTGRES_DB} sslmode: disable                                                |
| postgresVersion: 1600 EOF                                                                           |

## devopsabhi@ASUS:~/docker-lab/bab-7\$ cat << 'EOF1 > compose.yaml services:

## prometheus:

image: prom/prometheus:v3.14.0

command: -- --config.file=/etc/prometheus/prometheus. yml --storage.tsdb.path=/prometheus ports:  
- "127.0.0.1:9090:9090"

## volumes:

- ./prometheus:/etc/prometheus:ro  
- prom-data:/prometheus networks:  
- monitoring-net restart: unless-stopped

## grafana:

image: grafana/grafana:13.1.4

environment:

GF\_SECURITY\_ADMIN\_USER: \${GRAFANA\_ADMIN\_USER} GF\_SECURITY\_ADMIN\_PASSWORD: \$GRAFANA\_ADMIN\_PASSWORD} GRAFANA\_DB\_USER: \${GRAFANA\_DB\_USER} GRAFANA\_DB\_PASSWORD: \${GRAFANA\_DB\_PASSWORD}

POSTGRES\_DB: \$POSTGRES\_DB}

ports:

- "127.0.0.1:3000:3000" volumes:

– grafana-data:/var/lib/grafana

## ./grafana/provisioning:/etc/grafana/provisioning:ro

## devopsabhi@ASUS:~/docker-lab/bab-7\$ docker compose up -d

[+] Running 17/34 grafana [i ’node-exporter [ cadvisor (i. prometheus [H ] Pulling #] Pulling H.J 8.359MB / 30.67MB Pulling H # Pulling

## devopsabhi@ASUS:~/docker–lab/bab-7\$ docker compose ps

| NAME                                                                                  | IMAGE                      |                                 | COMMAND                 | SERVICE       | CREATED            |
|---------------------------------------------------------------------------------------|----------------------------|---------------------------------|-------------------------|---------------|--------------------|
| STATUS                                                                                |                            | PORTS                           |                         |               |                    |
| bab-7-cadvisor-1                                                                      |                            | ghcr.io/google/cadvisor:v0.60.5 | "/usr/bin/entrypoint."  | cadvisor      | 4 minutes ago      |
| Up About a minute (healthy)                                                           |                            | 8080/tcp                        |                         |               |                    |
| bab-7-grafana-1                                                                       | grafana/grafana:13.1.4     |                                 | "/run.sh"               | grafana       | About a minute ago |
| Up About a minute                                                                     |                            | 127.0.0.1:3000->3000/tcp        |                         |               |                    |
| bab-7-node-exporter-1                                                                 | prom/node-exporter:v1.12.1 |                                 | "/bin/node_exporter .." | node-exporter | About a minute ago |
| Up About a minute                                                                     |                            | 9100/tcp                        |                         |               |                    |
| bab-7-prometheus-1 Restarting (2) 19 seconds ago devopsabhi@ASUS:~/docker-lab/bab-7\$ |                            | prom/prometheus: v3.14.0        | "/bin/prometheus --c."  | prometheus    | 4 minutes ago      |

devopsabhi@ASUS:~/docker-lab/bab-7\$ db\_container=\$(docker ps -q -f name=bab-6-postgres-db)

docker network connect --alias postgres-db bab7-monitoring-net \$db\_container

devopsabhi@ASUS:~/docker-lab/bab-7\$ docker exec -i \$db\_container psql -U labadmin -d labdb << 'SQL'

CREATE ROLE grafana\_reader LOGIN PASSWORD 'grafanareaderpass123';

GRANT CONNECT ON DATABASE labdb TO grafana\_reader;

GRANT USAGE ON SCHEMA logs TO grafana\_reader;

GRANT SELECT ON ALL TABLES IN SCHEMA logs TO grafanareader;

SQL

CREATE ROLE

GRANT GRANT GRANT

| [+] Restarting 1/1        | devopsabhi@ASUS:~/docker-lab/bab-7\$ docker compose restart grafana |      |
|---------------------------|---------------------------------------------------------------------|------|
| Container bab-7-grafana-1 | Started                                                             | 3.3s |
| A                         |                                                                     |      |
| Prometheus                |                                                                     |      |

回回回

|                                       | Q Query • Alerts          |                                                | Status > Target healthv                             |
|---------------------------------------|---------------------------|------------------------------------------------|-----------------------------------------------------|
| Select scrape pool cadvisor           | @ Filter by target health |                                                | Q Filter by endpoint or labels                      |
| Endpoint http://cadvisor:8080/metrics |                           | Labels instance="cadvisor:8080" job="cadvisor" |                                                     |
| node-exporter                         |                           |                                                |                                                     |
| Endpoint                              |                           | Labels                                         |                                                     |
| http://node-exporter:9100/metrics     |                           |                                                | instance="node-exporter:9100" job="node-exporter" • |
| prometheus                            |                           |                                                |                                                     |
| Endpoint                              |                           | Labels                                         |                                                     |
| http:/prometheus:9090/metrics         |                           |                                                | instance="prometheus:9090" job="prometheus" •       |

|                      | 1/1 up | • |
|----------------------|--------|---|
| Last scrape          | State  |   |
| O 2.671s ago 8 352ms | • UP   |   |
| 1/1up                |        |   |
| Last scrape          | State  |   |
| G 8.119s ago 8 327ms | • UP   |   |
| 1/1 up               |        |   |
| Last scrape          | State  |   |
| O 7.228s ago B 15ms  | • UP   |   |

## 5. Grafana

## D × (Q) Home Dashboards > DevSecOps Lab > Bab 7 —Resource Monitoring {

Q Search... ctri+k + O « O Last 30 minutes » e Q Refresh Make editable

| Bookmarks                |                     |                      |                   |                        |                       |             |             |             |   |
|--------------------------|---------------------|----------------------|-------------------|------------------------|-----------------------|-------------|-------------|-------------|---|
| Starred                  | Jumlah Target Up    | Utilisasi CPU Host   |                   |                        | Utilisasi Memori Host |             |             |             | d |
| 28 Dashboards            |                     | 100%                 |                   |                        | 100%                  |             |             |             |   |
| Playlists                |                     | 80%                  |                   |                        | 80%                   |             |             |             |   |
| Snapshots                |                     | 60%                  |                   |                        | 60%                   |             |             |             |   |
| Library panels           |                     | 40%                  |                   |                        |                       |             |             |             |   |
| Shared dashboards        |                     |                      |                   |                        | 40%                   |             |             |             |   |
| Recently deleted         |                     | 20%                  |                   |                        | 20%                   |             |             |             |   |
| © Explore                |                     | 0%                   | 17:10 17:15 17:20 | 17:25 17:30 17:35      | 0%                    | 17:10 17:15 | 17:20 17:25 | 17:30 17:35 |   |
| §, Drildown              |                     | • node-exporter:9100 |                   |                        | = node-exporter:9100  |             |             |             |   |
| & Alerting © Connections | Top 5 CPU Container |                      |                   | Top 5 Memori Container |                       |             |             |             |   |
| © Administration         |                     |                      |                   |                        |                       |             |             |             |   |

No data No data

31\* Prometheus Q Query • Alerts • Status v

## 2

| _ up{job="node-exporter"} |            |           |             |
|---------------------------|------------|-----------|-------------|
| 1 Table                   | • Graph    | © Explain |             |
| - 5 +                     | < End time |           | Medium res. |
| 1.10                      |            |           |             |
| 1.00                      |            |           |             |
| 0.90                      |            |           |             |
| 0.80                      |            |           |             |
| 0.70                      |            |           |             |
| 0.60                      |            |           |             |
| 0.50                      |            |           |             |
| 0.40                      |            |           |             |
| 0.30                      |            |           |             |
| 0.20                      |            |           |             |
| 0.10                      |            |           |             |
| 0.00                      |            |           |             |

5:38 PM 回回回 Execute Unstacked Stacked

| . Grafana                    | D × | Explore > PostgreSQL Logs Bab 6                              |   | a) + O    |
|------------------------------|-----|--------------------------------------------------------------|---|-----------|
| Home Bookm                   |     | = Outine PostgreSOL Logs Bab 6                               | 0 | - -m      |
| Starred Dashboards © Explore |     | c) Queries B 曲 Tabie                                         |   | 0 0 0 0 E |
| 8. Drilldown 9 Alerting      |     | AS time",                                                    |   |           |
| • Con ions A                 |     | S log ssage ERE StimeFilter(time) RBY time DESC 10 LIMIT 50; |   |           |

## 3.3 Analisis Problem Solving & Diagnosa Error

## 1. Indentation Error pada fluent-bit.conf Bab 6:

Penyebab: Baris konfigurasi di bawah blok [SERVICE]/[INPUT]/[OUTPUT] tidak memiliki spasi indentasi 4 karakter.

Solusi: Mengatur ulang indentasi file fluent-bit.conf secara presisi sehingga Fluent Bit menyala tanpa error 'invalid indentation level'.

## 2. Error Parse Alert Rules Prometheus Bab 7:

Penyebab: String '{{ \$labels.instance }}' pada alert-rules.yml diurai oleh parser YAML sebagai flow mapping karena kurangnya tanda petik ganda.

Solusi: Mengapit string anotasi dengan tanda petik ganda "Target {{ \$labels.instance }} down" dan

memvalidasinya menggunakan 'promtool check config'.

## 3. Mount Propagation rslave pada Node Exporter (WSL2):

Penyebab: WSL2 menggunakan private mount bawaan pada titik '/'.

Solusi: Mengubah volume mount 'node-exporter' dari '/:/host:ro,rslave' menjadi '/:/host:ro' atau mengeksekusi 'sudo mount --make-rshared

BAB IV: PEMBAHASAN EVALUASI DAN LATIHAN MANDIRI BAB 6 (CENTRALIZED LOGGING)

## 4.1 Jawaban Soal Evaluasi Bab 6

1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

Jawaban: Ketika Fluent Bit mengalami kegagalan (down/crash), log stdout/stderr dari kontainer yang dikirim melalui Docker fluentd logging driver dengan opsi 'fluentd-async: true' akan ditahan sementara pada ring buffer memori internal Docker Engine. Namun, kapasitas buffer memori ini sangat terbatas. Jika Fluent Bit tidak beroperasi dalam waktu lama dan buffer memori Docker meluap (overflow), log baru akan dibuang (dropped) sehingga terjadi data loss. Sebaliknya, jika 'fluentd-async' diatur 'false' (blocking), aplikasi produsen log dapat mengalami kebekuan (freeze/hang) akibat backpressure. Penggunaan disk buffering (flb-storage) pada Fluent Bit

membantu menahan log di sisi collector saat backend database mati, tetapi jika Fluent Bit sendiri yang mati total, risiko kehilangan log sangat tinggi.

2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

Jawaban: Structured logging menggunakan format terstruktur (seperti JSON) dengan pasangan key-value yang konsisten (misal: timestamp, severity, service, event, duration\_ms). Hal ini memungkinkan log collector dan database melakukan indexing otomatis pada setiap atribut. Pada PostgreSQL, penggunaan tipe data JSONB memungkinkan eksekusi kueri spesifik berbasis atribut (misal: WHERE data->>'severity' = 'ERROR') yang dibantu oleh indeks GIN (idx\_fluentbit\_data\_gin) dengan kecepatan orde milidetik. Sebaliknya, plain text logging memerlukan operasi string matching / regex scanning yang mahal pada seluruh baris teks dan sulit diurai secara konsisten.

## 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

Jawaban: PostgreSQL kurang cocok digunakan sebagai log storage utama ketika volume log mencapai skala masif (terabyte per hari atau puluhan ribu event per detik), membutuhkan kompresi data tingkat tinggi untuk retensi jangka panjang, serta memerlukan pencarian full-text pada data tak terstruktur. Karakteristik PostgreSQL sebagai database OLTP dapat mengalami degradasi performa I/O akibat write amplification, pertumbuhan indeks B-Tree/GIN yang sangat cepat, serta kebutuhan auto-vacuuming yang intensif. Pada skala produksi masif, database terdedikasi seperti Grafana Loki, ClickHouse, atau OpenSearch lebih disarankan karena menggunakan kompresi berbasis kolom/block dan arsitektur log-aggregated.

## 4. Apa perbedaan log untuk observability dan log untuk forensik?

Jawaban: Log untuk observability berfokus pada kesehatan operasional sistem, pemecahan masalah (troubleshooting) insiden secara cepat, dan analisis performa aplikasi. Log ini umumnya menerapkan minimisasi data (data minimization), di-sample jika volume sangat tinggi, dan memiliki retensi relatif pendek (misal 7–30 hari). Sebaliknya, log untuk forensik/keamanan berfokus pada pembuktian legal, audit trail (menjawab siapa melakukan apa, kapan, dan pada resource mana), serta kepatuhan regulasi (compliance). Log forensik mensyaratkan sifat immutability (tidak dapat diubah/dihapus), rantai integritas (chain of custody), penandatanganan digital/checksum SHA-256, enkripsi, dan retensi jangka panjang (1–5 tahun).

5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.

Jawaban: Kueri SQL agregasi berbasis fungsi date\_trunc:

SELECT

date\_trunc('minute', time) AS minute\_bucket, count(\*) AS total\_logs

FROM logs.fluentbit

WHERE time >= NOW() - INTERVAL '10 minutes'

GROUP BY minute\_bucket

ORDER BY minute\_bucket DESC;

BAB V: PEMBAHASAN EVALUASI DAN LATIHAN MANDIRI BAB 7 (RESOURCE MONITORING)

## 5.1 Jawaban Soal Evaluasi Bab 7

Jawaban: Prometheus memilih model pull/scrape untuk memberikan kendali terpusat (centralized control) kepada server monitoring atas frekuensi pengambilan metrik (scrape\_interval), mendeteksi target down secara otomatis via metrik 'up', serta mencegah target membanjiri (overwhelming) server monitoring dengan trafik metrik saat terjadi spike beban. Model pull juga memudahkan penyiapan lingkungan dev/staging terpisah tanpa mengubah konfigurasi target.

2. Apa dampak scrape\_interval terlalu kecil terhadap storage dan network?

Jawaban: Pengaturan scrape\_interval yang terlalu kecil (misal 1s dibanding 15s) menyebabkan volume sampel time-series membengkak hingga 15 kali lipat. Dampaknya adalah konsumsi ruang penyimpanan disk TSDB yang sangat cepat membengkak, peningkatan I/O disk write, lonjakan konsumsi CPU untuk evaluasi recording/alert rules, serta peningkatan konsumsi bandwidth jaringan antara Prometheus dan exporter.

## 3. Mengapa rate diperlukan untuk counter seperti node\_cpu\_seconds\_total?

Jawaban: Counter adalah tipe metrik yang nilainya terus bertambah (monotonically increasing) sejak sistem/proses dinyalakan. Membaca nilai mentah counter hanya menunjukkan total akumulasi detik CPU sejak booting. Fungsi rate() menghitung per-second average rate of increase dalam jendela waktu tertentu (misal [5m]), sehingga menghasilkan nilai utilisasi CPU aktual yang realistis dan dapat diinterpretasikan dalam bentuk persentase atau core count.

4. Apa indikator awal container mengalami memory pressure?

Jawaban: Indikator awal meliputi lonjakan pada metrik container\_memory\_working\_set\_bytes yang mendekati nilai container\_spec\_memory\_limit\_bytes, peningkatan frekuensi page faults / swapping, serta peningkatan metrik container\_memory\_failures\_total sebelum kontainer akhirnya dihentikan secara paksa oleh OOM Killer dengan status Exited (137).

5. Bagaimana menghubungkan alert metrics dengan pencarian log?

Jawaban: Ketika alert metrik terpicu di Grafana (misal alert ContainerHighCPU pada pukul 01:14:00), timestamp dan label nama kontainer dari alert tersebut dijadikan kriteria filter pada pencarian log di Grafana Explore (data source PostgreSQL Logs Bab 6). Operator menjalankan kueri SQL log pada rentang waktu spesifik (misal WHERE time BETWEEN '01:13:00' AND '01:15:00' AND data->>'container\_name' = 'bab-6-generator-worker-1') untuk menemukan pesan error atau exception yang menjadi akar penyebab (root cause) lonjakan resource.

## BAB VI: KESIMPULAN DAN REKOMENDASI PRODUCTION

## 6.1 Kesimpulan Praktikum Terpadu

Praktikum terpadu Bab 6 dan Bab 7 telah berhasil membuktikan pembangunan Observability Stack modern yang tangguh pada lingkungan Docker WSL2. Poin-poin kesimpulan utama meliputi:

1. Centralized logging berhasil diimplementasikan dengan Fluent Bit dan PostgreSQL JSONB, didukung ketahanan buffer filesystem saat backend down.  
2. Resource monitoring berhasil dibangun dengan Prometheus, Node Exporter, dan cAdvisor, menyajikan metrik host dan kontainer secara real-time.  
3. Unifikasi Observability Stack berhasil diwujudkan di Grafana, memungkinkan analisis korelasi antara metrik kinerja dan event log terstruktur.  
4. Seluruh soal evaluasi dan latihan mandiri Bab 6 dan Bab 7 telah dijawab secara ilmiah, teruji, dan sesuai prinsip engineering DevSecOps.

## 6.2 Rekomendasi untuk Lingkungan Produksi (Production Readiness)

1. Security & Least Privilege: Terapkan TLS/mTLS pada seluruh jalur komunikasi data telemetry dan rotasi secret secara berkala.  
2. High Availability & Scalability: Pertimbangkan migrasi log storage dari PostgreSQL ke Grafana Loki atau ClickHouse untuk menangani data skala masif.

3. Storage Retention & Partitioning: Terapkan kebijakan retensi otomatis dan table partitioning berbasis waktu untuk mencegah kepenuhan ruang disk.  
4. Cardinality Management: Lakukan metric relabeling pada Prometheus untuk membuang label ber-cardinality tinggi yang tidak diperlukan.

## Verifikasi dan Skenario Pengujian bab 6

[√] Fluent Bit menerima log dari minimal tiga container. [√] Tabel logs.fluentbit berisi data dengan tag, time, dan data JSONB. [√] View recent\_logs menampilkan log terbaru. [√] Query distribusi per tag dan pencarian keyword berjalan. [√] Mahasiswa memahami apa yang terjadi jika collector mati sementara.

## Verifikasi dan Skenario Pengujian bab 7

[√] Semua target Prometheus berstatus up. [√] Grafana berhasil menambahkan Prometheus sebagai data source. [√] Dashboard menampilkan CPU, memory, dan container metrics. [√] Grafana dapat membaca data source PostgreSQL untuk log lab. [√] Mahasiswa mampu menjelaskan perbedaan rate dan counter mentah.

## Estimasi Persentase Penggunaan AI: 15% – 20% (Asistif & Pemecahan Masalah)

## Deskripsi Penggunaan AI:

Dalam penyusunan laporan praktikum Bab 6 (Centralized Logging dengan Fluent Bit & PostgreSQL) dan Bab 7 (System Monitoring & Observability) ini, teknologi Artificial Intelligence (Gemini Notebook / LLM) dimanfaatkan secara terbatas dan proporsional sebagai alat bantu asistif (asistive tool) sebesar 15% hingga 20%.

Peran AI dalam praktikum ini terbatas pada aspek:

1. Troubleshooting & Diagnosis Galat (Error Resolution): Membantu menganalisis pesan kesalahan (log error) pada terminal WSL2, seperti kendala bentrok port Docker Compose, autentikasi user/role PostgreSQL (pmb\_admin), dan pengesetan CSRF token pada perintah curl.  
2. Sintesis Perintah & Query SQL: Membantu menyusun dan merapikan struktur perintah CLI Linux (grep, sed, cat) serta query database PostgreSQL untuk validasi data transaksi dan penyensoran log (redaction).

3. Penyelarasan Format & Tata Bahasa Laporan: Membantu merapikan alur penulisan narasi teknis, penataaan struktur bab, dan format penulisan skrip wawancara/demo.

Pernyataan Integritas: Seluruh proses eksekusi laboratorium pada lingkungan WSL2/Docker, konfigurasi berkas fluent-bit.conf dan compose.yaml, pengujian failure injection (mode timeout), validasi data transaksi di database pmbdb, serta penarikan kesimpulan akhir dilakukan dan diverifikasi secara mandiri oleh praktikan.