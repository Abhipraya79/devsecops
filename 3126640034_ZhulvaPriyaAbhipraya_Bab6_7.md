## **LAPORAN PRAKTIKUM WORKSHOP DEVOPS** 

**BAB 6 & BAB 7 Centralized Logging dengan Fluent Bit & PostgreSQL serta Resource Monitoring dengan Prometheus, cAdvisor, Node Exporter & Grafana** 



Oleh: 

**Zhulva Priya Abhipraya (3126640034)** 

Dosen Pengajar: 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

# **PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK** 

**ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

### **BAB I: PENDAHULUAN DAN LANDASAN TEORI OBSERVABILITY** 

### **1. Latar Belakang & Urgensi Observability Sistem Terkontainerisasi** 

Sistem perangkat lunak modern berbasis arsitektur microservices dan kontainerisasi Docker berciri khas ephemeral (kontainer dibuat, dihentikan, dan dihapus secara dinamis). Kondisi ini menyebabkan log lokal yang tersimpan di dalam kontainer akan hilang secara permanen ketika kontainer dihentikan. Oleh karena itu, pengumpulan log dan metrik secara terpusat (Centralized Observability Stack) menjadi kebutuhan krusial dalam DevOps dan DevSecOps untuk menjaga visibilitas operasional, keandalan sistem, serta mempercepat proses incident response dan audit keamanan. 

Laporan praktikum terpadu ini mendokumentasikan implementasi lengkap dua pilar utama Observability: 1. Centralized Logging (Bab 6): Menggunakan Fluent Bit sebagai log collector yang efisien dan PostgreSQL sebagai storage berorientasi JSONB. 

2. Resource Monitoring Metrics (Bab 7): Menggunakan Prometheus sebagai time-series database (TSDB) berbasis model pull/scrape, cAdvisor untuk metrik kontainer, Node Exporter untuk metrik host, serta Grafana sebagai platform visualisasi dan alerting terpadu. 

### **1.2 Tujuan Praktikum Terpadu** 

- Membangun pipeline centralized logging dari kontainer generator ke PostgreSQL via Fluent Bit. 

- Mengatur buffering berbasis filesystem (flb-storage) pada Fluent Bit untuk mencegah data loss saat backend down. 

- Mengonfigurasi Prometheus untuk me-scrape metrik dari Node Exporter, cAdvisor, dan Prometheus internal. 

- Menyusun Recording Rules dan Alert Rules di Prometheus untuk pendeteksian dini kondisi jenuh (saturation). 

- Mengintegrasikan PostgreSQL Logs Bab 6 ke dalam Grafana Bab 7 dengan hak akses terbatas (read-only role). 

- Menyelesaikan seluruh Soal Evaluasi dan Latihan Mandiri Bab 6 dan Bab 7 secara ilmiah dan teruji. 

### **BAB II: ARSITEKTUR SISTEM DAN KONFIGURASI LABORATORIUM** 

### **2.1 Arsitektur Logging Terpusat (Bab 6: Fluent Bit & PostgreSQL)** 

Pada Bab 6, Docker Engine dikonfigurasi menggunakan logging driver fluentd. Docker meneruskan log stdout/stderr dari 3 kontainer generator (auth, api, worker) menuju port TCP 24224 yang dibuka oleh Fluent Bit. Fluent Bit memproses event log tersebut melalui buffer memory/filesystem, kemudian menulisnya secara asynchronous ke database PostgreSQL pada schema logs dan tabel fluentbit berkolom JSONB. 

Flowchart Bab 6: [Generator Auth/API/Worker] --(fluentd driver :24224)--> [Fluent Bit Collector] | +---------------+--------------+ |                              | (pgsql plugin)                 (flb-storage) v                              v [PostgreSQL db:labdb]           [Volume Persistence] 

- 2.2 Arsitektur Resource Monitoring (Bab 7: Prometheus, cAdvisor, Node Exporter & Grafana) 

Pada Bab 7, Prometheus bertindak sebagai scraper terpusat yang secara berkala (setiap 15 detik) mengambil metrik HTTP dari target Exporter melalui jaringan internal Docker (bab7-monitoring-net). Node Exporter menyediakan metrik resource host, cAdvisor menyediakan metrik penggunaan cgroup kontainer Docker, dan Grafana menyajikan dashboard analitis berbasis PromQL. 

### **2.3 Unifikasi Observability Stack (Integrasi Bab 6 & Bab 7)** 

Untuk menyatukan log dan metrik dalam satu antarmuka tunggal, jaringan Grafana Bab 7 dihubungkan ke kontainer PostgreSQL Bab 6 menggunakan perintah 'docker network connect'. Hak akses database dibatasi hanya pada role read-only (grafana_reader) sesuai prinsip keamanan least privilege. 

BAB III: PELAKSANAAN PRAKTIKUM, VERIFIKASI DAN EVIDENCE 

### **3.1 Eksekusi Praktikum Bab 6 (Fluent Bit & PostgreSQL Logging)** 

Praktikum dimulai di direktori ~/docker-lab/bab-6. Penyiapan kredensial dilakukan pada file .env, dilanjutkan penyiapan skrip inisialisasi database init/01-init-logging.sh, konfigurasi fluent-bit/fluent-bit.conf, dan compose.yaml. 









### **3.2 Eksekusi Praktikum Bab 7 (Prometheus, cAdvisor, Node Exporter & Grafana)** 

Praktikum Bab 7 bertempat di ~/docker-lab/bab-7. File .env, prometheus/prometheus.yml, recording-rules.yml, alert-rules.yml, datasources.yml, dan compose.yaml disusun dengan cermat. 



























### **3.3 Analisis Problem Solving & Diagnosa Error** 

1. Indentation Error pada fluent-bit.conf Bab 6: 

Penyebab: Baris konfigurasi di bawah blok [SERVICE]/[INPUT]/[OUTPUT] tidak memiliki spasi indentasi 4 karakter. 

Solusi: Mengatur ulang indentasi file fluent-bit.conf secara presisi sehingga Fluent Bit menyala tanpa error 'invalid indentation level'. 

### 2. Error Parse Alert Rules Prometheus Bab 7: 

Penyebab: String '{{ $labels.instance }}' pada alert-rules.yml diurai oleh parser YAML sebagai flow mapping karena kurangnya tanda petik ganda. 

Solusi: Mengapit string anotasi dengan tanda petik ganda "Target {{ $labels.instance }} down" dan memvalidasinya menggunakan 'promtool check config'. 

### 3. Mount Propagation rslave pada Node Exporter (WSL2): 

Penyebab: WSL2 menggunakan private mount bawaan pada titik '/'. 

Solusi: Mengubah volume mount 'node-exporter' dari '/:/host:ro,rslave' menjadi '/:/host:ro' atau mengeksekusi 'sudo mount --make-rshared 

### **BAB IV: PEMBAHASAN EVALUASI DAN LATIHAN MANDIRI BAB 6 (CENTRALIZED LOGGING)** 

### **4.1 Jawaban Soal Evaluasi Bab 6** 

1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia? 

Jawaban: Ketika Fluent Bit mengalami kegagalan (down/crash), log stdout/stderr dari kontainer yang dikirim melalui Docker fluentd logging driver dengan opsi 'fluentd-async: true' akan ditahan sementara pada ring buffer memori internal Docker Engine. Namun, kapasitas buffer memori ini sangat terbatas. Jika Fluent Bit tidak beroperasi dalam waktu lama dan buffer memori Docker meluap (overflow), log baru akan dibuang (dropped) sehingga terjadi data loss. Sebaliknya, jika 'fluentd-async' diatur 'false' (blocking), aplikasi produsen log dapat mengalami kebekuan (freeze/hang) akibat backpressure. Penggunaan disk buffering (flb-storage) pada Fluent Bit 

membantu menahan log di sisi collector saat backend database mati, tetapi jika Fluent Bit sendiri yang mati total, risiko kehilangan log sangat tinggi. 

### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging? 

Jawaban: Structured logging menggunakan format terstruktur (seperti JSON) dengan pasangan key-value yang konsisten (misal: timestamp, severity, service, event, duration_ms). Hal ini memungkinkan log collector dan database melakukan indexing otomatis pada setiap atribut. Pada PostgreSQL, penggunaan tipe data JSONB memungkinkan eksekusi kueri spesifik berbasis atribut (misal: WHERE data->>'severity' = 'ERROR') yang dibantu oleh indeks GIN (idx_fluentbit_data_gin) dengan kecepatan orde milidetik. Sebaliknya, plain text logging memerlukan operasi string matching / regex scanning yang mahal pada seluruh baris teks dan sulit diurai secara konsisten. 

### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama? 

Jawaban: PostgreSQL kurang cocok digunakan sebagai log storage utama ketika volume log mencapai skala masif (terabyte per hari atau puluhan ribu event per detik), membutuhkan kompresi data tingkat tinggi untuk retensi jangka panjang, serta memerlukan pencarian full-text pada data tak terstruktur. Karakteristik PostgreSQL sebagai database OLTP dapat mengalami degradasi performa I/O akibat write amplification, pertumbuhan indeks B-Tree/GIN yang sangat cepat, serta kebutuhan auto-vacuuming yang intensif. Pada skala produksi masif, database terdedikasi seperti Grafana Loki, ClickHouse, atau OpenSearch lebih disarankan karena menggunakan kompresi berbasis kolom/block dan arsitektur log-aggregated. 

### 4. Apa perbedaan log untuk observability dan log untuk forensik? 

Jawaban: Log untuk observability berfokus pada kesehatan operasional sistem, pemecahan masalah (troubleshooting) insiden secara cepat, dan analisis performa aplikasi. Log ini umumnya menerapkan minimisasi data (data minimization), di-sample jika volume sangat tinggi, dan memiliki retensi relatif pendek (misal 7–30 hari). Sebaliknya, log untuk forensik/keamanan berfokus pada pembuktian legal, audit trail (menjawab siapa melakukan apa, kapan, dan pada resource mana), serta kepatuhan regulasi (compliance). Log forensik mensyaratkan sifat immutability (tidak dapat diubah/dihapus), rantai integritas (chain of custody), penandatanganan digital/checksum SHA-256, enkripsi, dan retensi jangka panjang (1–5 tahun). 

5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir. 

Jawaban: Kueri SQL agregasi berbasis fungsi date_trunc: 

SELECT 

date_trunc('minute', time) AS minute_bucket, count(*) AS total_logs FROM logs.fluentbit WHERE time >= NOW() - INTERVAL '10 minutes' GROUP BY minute_bucket ORDER BY minute_bucket DESC; 

### **BAB V: PEMBAHASAN EVALUASI DAN LATIHAN MANDIRI BAB 7 (RESOURCE MONITORING)** 

### **5.1 Jawaban Soal Evaluasi Bab 7** 

1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model? 

Jawaban: Prometheus memilih model pull/scrape untuk memberikan kendali terpusat (centralized control) kepada server monitoring atas frekuensi pengambilan metrik (scrape_interval), mendeteksi target down secara otomatis via metrik 'up', serta mencegah target membanjiri (overwhelming) server monitoring dengan trafik metrik saat terjadi spike beban. Model pull juga memudahkan penyiapan lingkungan dev/staging terpisah tanpa mengubah konfigurasi target. 

### 2. Apa dampak scrape_interval terlalu kecil terhadap storage dan network? 

Jawaban: Pengaturan scrape_interval yang terlalu kecil (misal 1s dibanding 15s) menyebabkan volume sampel time-series membengkak hingga 15 kali lipat. Dampaknya adalah konsumsi ruang penyimpanan disk TSDB yang sangat cepat membengkak, peningkatan I/O disk write, lonjakan konsumsi CPU untuk evaluasi recording/alert rules, serta peningkatan konsumsi bandwidth jaringan antara Prometheus dan exporter. 

### 3. Mengapa rate diperlukan untuk counter seperti node_cpu_seconds_total? 

Jawaban: Counter adalah tipe metrik yang nilainya terus bertambah (monotonically increasing) sejak sistem/proses dinyalakan. Membaca nilai mentah counter hanya menunjukkan total akumulasi detik CPU sejak booting. Fungsi rate() menghitung per-second average rate of increase dalam jendela waktu tertentu (misal [5m]), sehingga menghasilkan nilai utilisasi CPU aktual yang realistis dan dapat diinterpretasikan dalam bentuk persentase atau core count. 

### 4. Apa indikator awal container mengalami memory pressure? 

Jawaban: Indikator awal meliputi lonjakan pada metrik container_memory_working_set_bytes yang mendekati nilai container_spec_memory_limit_bytes, peningkatan frekuensi page faults / swapping, serta peningkatan metrik container_memory_failures_total sebelum kontainer akhirnya dihentikan secara paksa oleh OOM Killer dengan status Exited (137). 

### 5. Bagaimana menghubungkan alert metrics dengan pencarian log? 

Jawaban: Ketika alert metrik terpicu di Grafana (misal alert ContainerHighCPU pada pukul 01:14:00), timestamp dan label nama kontainer dari alert tersebut dijadikan kriteria filter pada pencarian log di Grafana Explore (data source PostgreSQL Logs Bab 6). Operator menjalankan kueri SQL log pada rentang waktu spesifik (misal WHERE time BETWEEN '01:13:00' AND '01:15:00' AND data->>'container_name' = 'bab-6-generator-worker-1') untuk menemukan pesan error atau exception yang menjadi akar penyebab (root cause) lonjakan resource. 

### **BAB VI: KESIMPULAN DAN REKOMENDASI PRODUCTION** 

### **6.1 Kesimpulan Praktikum Terpadu** 

Praktikum terpadu Bab 6 dan Bab 7 telah berhasil membuktikan pembangunan Observability Stack modern yang tangguh pada lingkungan Docker WSL2. Poin-poin kesimpulan utama meliputi: 

1. Centralized logging berhasil diimplementasikan dengan Fluent Bit dan PostgreSQL JSONB, didukung ketahanan buffer filesystem saat backend down. 

2. Resource monitoring berhasil dibangun dengan Prometheus, Node Exporter, dan cAdvisor, menyajikan metrik host dan kontainer secara real-time. 

3. Unifikasi Observability Stack berhasil diwujudkan di Grafana, memungkinkan analisis korelasi antara metrik kinerja dan event log terstruktur. 

4. Seluruh soal evaluasi dan latihan mandiri Bab 6 dan Bab 7 telah dijawab secara ilmiah, teruji, dan sesuai prinsip engineering DevSecOps. 

### **6.2 Rekomendasi untuk Lingkungan Produksi (Production Readiness)** 

1. Security & Least Privilege: Terapkan TLS/mTLS pada seluruh jalur komunikasi data telemetry dan rotasi secret secara berkala. 

2. High Availability & Scalability: Pertimbangkan migrasi log storage dari PostgreSQL ke Grafana Loki atau ClickHouse untuk menangani data skala masif. 

3. Storage Retention & Partitioning: Terapkan kebijakan retensi otomatis dan table partitioning berbasis waktu untuk mencegah kepenuhan ruang disk. 

4. Cardinality Management: Lakukan metric relabeling pada Prometheus untuk membuang label ber-cardinality tinggi yang tidak diperlukan. 

### **Verifikasi dan Skenario Pengujian bab 6** 

[√] Fluent Bit menerima log dari minimal tiga container. 

[√] Tabel logs.fluentbit berisi data dengan tag, time, dan data JSONB. 

[√] View recent_logs menampilkan log terbaru. 

[√] Query distribusi per tag dan pencarian keyword berjalan. 

[√] Mahasiswa memahami apa yang terjadi jika collector mati sementara. 

### **Verifikasi dan Skenario Pengujian bab 7** 

[√] Semua target Prometheus berstatus up. 

[√] Grafana berhasil menambahkan Prometheus sebagai data source. 

[√] Dashboard menampilkan CPU, memory, dan container metrics. 

[√] Grafana dapat membaca data source PostgreSQL untuk log lab. 

[√] Mahasiswa mampu menjelaskan perbedaan rate dan counter mentah. 

**Estimasi Persentase Penggunaan AI: 15% – 20%** (Asistif & Pemecahan Masalah) 

**Deskripsi Penggunaan AI:** 

_Dalam penyusunan laporan praktikum_ **Bab 6 (Centralized Logging dengan Fluent Bit & PostgreSQL)** _dan_ **Bab 7 (System Monitoring & Observability)** _ini, teknologi_ Artificial Intelligence _(Gemini Notebook / LLM) dimanfaatkan secara terbatas dan proporsional sebagai_ **alat bantu asistif (asistive tool)** _sebesar_ **15% hingga 20%** _._ 

_Peran AI dalam praktikum ini terbatas pada aspek:_ 

_1._ **Troubleshooting & Diagnosis Galat (Error Resolution):** _Membantu menganalisis pesan kesalahan (_ log error _) pada terminal WSL2, seperti kendala bentrok port Docker Compose, autentikasi user/role PostgreSQL (pmb_admin), dan pengesetan CSRF token pada perintah curl._ 

_2._ **Sintesis Perintah & Query SQL:** _Membantu menyusun dan merapikan struktur perintah CLI Linux (grep, sed, cat) serta query database PostgreSQL untuk validasi data transaksi dan penyensoran log (_ redaction _)._ 

_3._ **Penyelarasan Format & Tata Bahasa Laporan:** _Membantu merapikan alur penulisan narasi teknis, penataaan struktur bab, dan format penulisan skrip wawancara/demo._ 

**Pernyataan Integritas:** _Seluruh proses eksekusi laboratorium pada lingkungan WSL2/Docker, konfigurasi berkas fluent-bit.conf dan compose.yaml, pengujian_ failure injection _(mode timeout), validasi data transaksi di database pmbdb, serta penarikan kesimpulan akhir_ **dilakukan dan diverifikasi secara mandiri oleh praktikan** _._ 

