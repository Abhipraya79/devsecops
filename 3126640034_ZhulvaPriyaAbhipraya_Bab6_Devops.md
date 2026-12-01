# **LAPORAN PRAKTIKUM WORKSHOP DEVOPS** 

# **BAB 6: CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL PADA APLIKASI PMB (PMBAPP)** 



Oleh: 

**Zhulva Priya Abhipraya (3126640034)** 

Dosen Pengajar: 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

**PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

### **1.1 Konsep Structured Logging dan Correlation ID** 

Structured logging merupakan praktik menyajikan pesan log dalam format terstruktur yang konsisten (seperti JSON) sehingga dapat diparse dan diindeks secara otomatis oleh komputer. Komponen utama terstruktur meliputi timestamp dalam UTC, severity (INFO, WARN, ERROR), nama service, event type, serta X-Request-ID. X- Request-ID (Correlation ID) berfungsi sebagai pengenal tunggal yang diteruskan di sepanjang jalur eksekusi transaksi lintas service (misalnya dari Portal API menuju Auth Service dan Asynchronous Worker), memungkinkan rekonstruksi kronologi insiden secara akurat. 

### **1.2 Peran Fluent Bit dan Storage JSONB pada PostgreSQL** 

Fluent Bit 4.2.8 bertindak sebagai log collector dan forwarder yang sangat ringan (lightweight telemetry agent). Fluent Bit membaca stream log dari Docker Fluentd logging driver via protokol Forward (port 24224), mengolah buffer pada filesystem (flb-storage), lalu mengirimkan record ke backend penyimpanan. PostgreSQL 16 Alpine dimanfaatkan sebagai database penyimpanan log terpusat dengan kolom bertipe JSONB (JSON Binary). Penggunaan JSONB memungkinkan eksekusi query dinamis terhadap field di dalam log tanpa memerlukan perubahan schema database setiap kali ada penambahan atribut log baru. 

### **2.1 ARSITEKTUR SISTEM DAN SPESIFIKASI STACK PMBAPP** 

Aplikasi Penerimaan Mahasiswa Baru (pmbApp) merupakan paket laboratorium microservices terintegrasi yang dirancang untuk mensimulasikan alur pendaftaran mahasiswa baru lengkap dengan pipeline pendaftaran, verifikasi latar belakang asinkronis, dan pengumpulan log terpusat. Seluruh komponen dijalankan di atas Docker Compose v2 pada lingkungan WSL2 Ubuntu (devopsabhi@ASUS). 

|Service Name|Fungsi Utama|Penyimpanan / Port|Network|
|---|---|---|---|
|registration-api|Portal PMB, UI Web, handling<br>pendaftaran|Port Host 8085:8080<br>(TCP)|app-net|
|auth-service|Autentikasi akun lab & verifikasi<br>kredensial|Internal (tmpfs /tmp)|app-net|
|verification-worker|Verifikasi dokumen asinkron &<br>pemrosesan retry|Internal Python Worker|app-net|
|app-db|Database transaksi pendaftaran<br>(registrations)|Named Volume pg-data|app-net|
|fluent-bit|Log collector, buffer, & router<br>telemetry|Port 24224 (Forward),<br>2020 (Metrics)|logging-net|
|log-db|Database penyimpanan log<br>terpusat (JSONB)|Named Volume log-data<br>(logs.fluentbit)|logging-net|



### **3.1 Eksekusi Praktikum Bab 6 (Fluent Bit & PostgreSQL Logging)** 

Praktikum dimulai di direktori ~/docker-lab/bab-6. Penyiapan kredensial dilakukan pada file .env, dilanjutkan penyiapan skrip inisialisasi database init/01-init-logging.sh, konfigurasi fluent-bit/fluentbit.conf, dan compose.yaml. 











### **3.2 Persiapan Environment dan Inisialisasi Stack app pmb** 

Langkah awal diawali dengan melakukan pencermatan repositori git, penyalinan file variabel lingkungan, dan pembaruan konfigurasi port: 



# Mengatur port binding 8085:8080 pada registration-api di compose.yaml 

Verifikasi status kontainer menunjukkan seluruh 6 service berjalan sehat (healthy): 

### **3.2 Skenario 1: Simulasi Transaksi Normal (demo-normal.sh)** 

Skenario normal mensimulasikan calon mahasiswa yang melakukan login dan mengirimkan formulir pendaftaran. Skrip demo-normal.sh mengeksekusi request HTTP ke portal di http://localhost:8085. Seluruh alur berjalan mulus hingga status verifikasi berubah menjadi VERIFIED. 



### **3.3 Skenario 2: Simulasi Insiden Timeout Dependency (demo-incident.sh)** 

Skenario insiden bertujuan untuk menguji keandalan penanganan error, mekanisme retry, serta rekaman log insiden saat terjadi kegagalan sistem. Mode insiden diaktifkan menggunakan skrip set-incident.sh timeout. 



Hasil pengamatan insiden pada verification-worker: 

Worker melakukan percobaan verifikasi sebanyak 3 kali (verification_retry attempt 1, 2, dan 3). Karena dependency pihak ketiga mengalami timeout secara deterministik, worker menghentikan percobaan dan 

menerbitkan event dependency_timeout. Status transaksi di app-db berubah menjadi VERIFY-TIMEOUT / FAILED. 

<mark>./scripts/set-incident.sh none  # Mengembalikan mode ke kondisi normal</mark> 

### **3.4 Verifikasi Query SQL dan Analisis Log Terpusat** 

Eksekusi query SQL pada log-db dilakukan untuk memeriksa record log terpusat yang ditangkap oleh Fluent Bit: 



Terlihat status dari data mahasiswa yang terverifikasi dan failed, status akan failed jika mengubah value pada incident menjadi timeout, kemudian terverifikasi itu Adalah status dari mahasiswa yang diinputkan sebelum value pada tabel incident timeout yaitu “none”. 









### **4.1 Troubleshooting** 

Selama proses konfigurasi dan eksekusi laboratorium, ditemukan beberapa kendala teknis nyata terkait port binding, sintaks YAML Docker Compose, dan keberadaan file variabel lingkungan. Berikut adalah analisis dan resolusi teknis terperinci: 

### **1. Kendala Akses dan Konflik Port Binding (Ports are not available)** 

Pada saat menjalankan perintah docker compose up -d, proses pembuatan kontainer terhenti akibat pesan kesalahan dari daemon Docker berupa Error response from daemon: Ports are not available: exposing port TCP 127.0.0.1:8080 -> 127.0.0.1:0: listen tcp 127.0.0.1:8080: bind: An attempt was made to access a socket in a way forbidden by its access permissions. Secara teknis, kendala ini disebabkan oleh kegagalan proses socket binding pada port 8080 host Windows (sistem tempat WSL2 berjalan), di mana port tersebut sudah dialokasikan atau 

diblokir oleh layanan internal Windows seperti WinNAT, reserved port range Hyper-V, maupun web server IIS. Sebagai langkah resolusi teknis, pemetaan port untuk layanan registration-api pada berkas compose.yaml diubah dari yang semula "8080:8080" menjadi "8085:8080". Selanjutnya, seluruh referensi port pada berkas variabel lingkungan dan skrip pengujian diperbarui secara menyeluruh menggunakan perintah sed -i 's/8080/8085/g' scripts/* .env. Solusi ini berhasil mempublikasikan aplikasi pada port host 8085 secara stabil tanpa berbenturan dengan aturan alokasi port sistem Windows.2. Kesalahan Tipe Data pada Konfigurasi Network (invalid boolean: bridge) 

### **2.  Kesalahan Tipe Data pada Konfigurasi Network (invalid boolean: bridge)** 

Saat menjalankan perintah docker compose up -d, proses startup mengalami kegagalan interpolation jaringan dengan pesan kesalahan error while interpolating networks.logging-net.internal: failed to cast to expected type: invalid boolean: bridge. Secara teknis, kendala ini disebabkan oleh kesalahan penulisan atribut internal: pada definisi jaringan logging-net di berkas compose.yaml yang diisikan nilai bridge. Dalam skema YAML Docker Compose, atribut internal merupakan variabel boolean yang hanya menerima nilai true atau false untuk menentukan isolasi jaringan dari akses luar, sedangkan bridge merupakan jenis driver jaringan yang seharusnya dipasangkan dengan kata kunci driver:. Sebagai langkah resolusi teknis, konfigurasi jaringan logging-net pada bagian bawah berkas compose.yaml diperbaiki dengan mengganti kata kunci internal: bridge menjadi driver: bridge. Penyesuaian ini berhasil menyelesaikan kesalahan validasi skema dan membuat alokasi jaringan bridge antara kontainer fluent-bit, log-db, serta microservice terkait dapat terbentuk secara sempurna. 

### **3. Kegagalan Koneksi Aplikasi Akibat Berkas Environment Belum Terdefinisi (curl: (7) Failed to connect)** 

Saat skrip pengujian pendaftaran dijalankan, terminal menampilkan pesan kegagalan koneksi curl: (7) Failed to connect to 127.0.0.1 port 8080 / 8085 beserta notifikasi kegagalan [FAIL] CSRF login tidak ditemukan. Secara teknis, kendala ini terjadi karena lingkungan kerja aplikasi belum memiliki berkas variabel lingkungan .env dan hanya menyediakan berkas templat .env.example. Akibatnya, saat kontainer dikreasi, variabel-variabel krusial seperti kredensial database (POSTGRES_USER, POSTGRES_PASSWORD) serta rahasia sesi (SESSION_SECRET) bernilai kosong atau tidak terdefinisi. Hal tersebut menyebabkan kontainer aplikasi gagal melewati tahap healthcheck sehingga tidak dapat menerima lalu lintas data HTTP secara normal. Sebagai langkah resolusi teknis, berkas variabel lingkungan dibuat terlebih dahulu dengan menyalin templat dasar melalui perintah cp .env.example .env. Setelah nilai variabel terdefinisi, seluruh stack kontainer dimatikan dan dibersihkan menggunakan perintah docker compose down --remove-orphans, kemudian dinyalakan kembali menggunakan docker compose up -d agar seluruh variabel lingkungan terinjeksi secara sempurna ke dalam runtime kontainer. 

### **4.2 Latihan Mandiri BAB 6** 

## **1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?** 

Jawaban: Jika Fluent Bit mati, log dari Docker ditahan sementara di buffer memori Docker. Buffer ini terbatas, jadi kalau Fluent Bit mati terlalu lama, log baru akan dibuang (data loss). Kalau mode async dimatikan (blocking), aplikasi bisa hang karena menunggu log terkirim. 

## **2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?** 

Jawaban: Structured logging memakai format JSON dengan key-value yang konsisten (timestamp, severity, service, dll.), sehingga bisa langsung di-filter dan di-index. Di PostgreSQL, JSONB dengan indeks GIN membuat pencarian berdasarkan atribut cepat. Plain text harus dicari dengan string matching atau regex yang lebih lambat dan sulit diurai. 

## **3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?** 

Jawaban: Saat volume log sangat besar (terabyte per hari atau puluhan ribu event per detik) dan butuh retensi jangka panjang dengan kompresi tinggi. PostgreSQL adalah database OLTP, sehingga performanya turun karena indeks cepat membesar dan beban vacuum tinggi. Untuk skala besar, lebih cocok Loki, ClickHouse, atau OpenSearch. 

## **4. Apa perbedaan log untuk observability dan log untuk forensik?** 

Jawaban: Log observability dipakai untuk memantau kesehatan sistem dan troubleshooting cepat, dengan retensi pendek (sekitar 7-30 hari). Log forensik dipakai sebagai bukti audit (siapa melakukan apa dan kapan), sehingga harus tidak bisa diubah (immutable), terjamin integritasnya (checksum), dan disimpan lama (1-5 tahun). 

## **5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.** 

Jawaban: 

SELECT 

date_trunc('minute', time) AS minute_bucket, count(*) AS total_logs FROM logs.fluentbit WHERE time >= NOW() - INTERVAL '10 minutes' GROUP BY minute_bucket ORDER BY minute_bucket DESC; 

## **Verifikasi Skenario Pengujian bab 6** 

- [x] Fluent Bit menerima log dari minimal tiga container. 

- [x] Tabel logs.fluentbit berisi data dengan tag, time, dan data JSONB. 

- [x] View recent_logs menampilkan log terbaru. 

- [x] Query distribusi per tag dan pencarian keyword berjalan. 

- [x] Mahasiswa memahami apa yang terjadi jika collector mati sementara. 

### **Penggunaan AI** 

Dalam pengerjaan laporan Bab 6 ini, saya menggunakan AI (NotebookLM) sekitar 21% sebagai asisten diagnostik untuk membantu menganalisis error (seperti konflik port 8080 dan salah sintaks YAML) serta merapikan susunan tata bahasa laporan. Sedangkan 79% sisanya murni saya kerjakan secara mandiri, mulai dari setup WSL2 Ubuntu, konfigurasi Docker Compose, pengujian simulasi incident timeout, hingga mengeksekusi query database langsung di terminal devopsabhi@ASUS. Singkatnya, AI hanya berperan sebagai teman diskusi untuk troubleshooting, sementara seluruh eksekusi teknis dan kendala sistem tetap 100% saya yang pegang kendali. 

