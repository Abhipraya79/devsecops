## **LAPORAN WORKSHOP DEVOPS** 

# **BAB 2 : KONSEP CONTAINER DAN INSTALASI DOCKER** 



Oleh: 

**Zhulva Priya Abhipraya (3126640034)** 

Dosen Pengajar: 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

**PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

## **1. PENDAHULUAN DAN TUJUAN PRAKTIKUM** 

Dalam siklus hidup pengembangan perangkat lunak (SDLC) modern, efisiensi dan portabilitas menjadi parameter utama dalam pengiriman aplikasi. Teknologi kontainerisasi telah merevolusi cara aplikasi dikemas dan dijalankan dengan menawarkan isolasi proses yang jauh lebih ringan dibandingkan _Virtual Machine_ (VM) tradisional. Berbeda dengan VM yang melakukan virtualisasi perangkat keras secara penuh dan menyertakan _guest kernel_ , kontainer berbagi kernel host yang sama namun tetap terisolasi melalui mekanisme _namespaces_ dan _control groups_ (cgroups). Pendekatan ini menjamin konsistensi lingkungan eksekusi dari tahap pengembangan hingga produksi, sehingga memitigasi anomali "it works on my machine". 

Praktikum ini dirancang untuk membekali mahasiswa dengan penguasaan teknis atas ekosistem Docker. Adapun tujuan praktikum ini mencakup: 

   - Memahami komponen inti arsitektur Docker (Client, Daemon, Registry, Image, dan Container). 

   - Melakukan instalasi dan konfigurasi Docker Engine pada lingkungan WSL2 dengan prinsip keamanan _rootless_ . 

   - Menganalisis mekanisme kerja kontainer melalui eksekusi _image_ publik dari Docker Hub. 

- Membangun _bespoke image_ yang efisien menggunakan instruksi terstruktur dalam Dockerfile. 

- Pemahaman teoritis mengenai isolasi kernel ini menjadi fondasi penting sebelum memasuki tahap teknis penyiapan infrastruktur laboratorium pada sub-bab berikutnya. 

## **2. MENYIAPKAN ARSITEKTUR LABORATORIUM DAN PRASYARAT LINGKUNGAN** 

Isolasi lingkungan kerja merupakan standar baku dalam administrasi sistem untuk menjaga integritas sistem operasi host. Dengan memanfaatkan _Windows Subsystem for Linux_ (WSL2), praktikan dapat mengakses fitur-fitur kernel Linux yang diperlukan untuk kontainerisasi secara _native_ di atas platform Windows. Selain aspek teknis, manajemen pengguna ( _user management_ ) memegang peranan krusial; membatasi hak akses administratif melalui penggunaan _non-root user_ adalah langkah preventif untuk meminimalkan _attack surface_ pada infrastruktur DevOps. 

**Langkah Teknis Persiapan:** 

1. **Instalasi WSL:** Aktivasi lingkungan Linux dilakukan melalui terminal Windows dengan menginstal distribusi Ubuntu: wsl --install -d Ubuntu [Sisipkan Gambar: Proses Instalasi WSL] 



2. **Manajemen User:** Untuk memisahkan sesi kerja, dibuat pengguna baru bernama devopsabhi. Penggunaan akun non-administrator ini bertujuan untuk mencegah potensi kerusakan sistem jika terjadi kesalahan konfigurasi atau eksploitasi pada level aplikasi. sudo adduser devopsabhi [Sisipkan Gambar: Pembuatan User devopsabhi] 



3. **Akses Sesi Terisolasi:** Berdasarkan standar laboratorium, akses ke sesi pengguna dilakukan menggunakan perintah machinectl shell devopsabhi@ untuk memastikan terciptanya sesi terminal baru yang bersih dan terpisah dari sesi pengguna utama. 

4. **Inisialisasi Direktori Kerja:** Ruang lingkup proyek dibatasi pada direktori spesifik untuk menjaga keteraturan artefak: mkdir -p ~/docker-lab/bab-2 

Kesiapan lingkungan host ini menandakan bahwa infrastruktur telah siap untuk proses instalasi dan konfigurasi _container engine_ . 

## **3. INSTALASI DAN VERIFIKASI DOCKER** 

Docker Engine bertindak sebagai layanan latar belakang ( _daemon_ ) yang mengelola seluruh siklus hidup kontainer. Pada praktikum ini, implementasi Docker dilakukan menggunakan **Rootless Mode** . Berbeda dengan instalasi standar yang berjalan dengan hak akses root, _rootless mode_ memungkinkan Docker daemon berjalan di bawah konteks pengguna biasa, yang secara signifikan mengurangi risiko eskalasi hak akses jika kontainer berhasil dikompromi. 

**Langkah Verifikasi Sistem:** 

1. **Akses User Praktikum:** Seluruh operasional dijalankan di bawah identitas devopsabhi pada host ASUS untuk memastikan prinsip _least privilege_ . 



2. **Verifikasi Container Pertama:** Eksekusi perintah docker run hello-world dilakukan untuk memvalidasi fungsionalitas sistem. Mekanisme internal yang terjadi meliputi: 

   - **Handshake Client-Daemon:** Docker Client mengirimkan instruksi ke Daemon. 

   - `o` **Image Pulling:** Daemon memeriksa ketersediaan _image_ di lokal; jika tidak ditemukan, Daemon melakukan _pulling_ dari Docker Hub. 

   - **Container Initialization:** Daemon membuat kontainer baru dan mengalokasikan sumber daya yang diperlukan. 

   - **Output Streaming:** Kontainer mengeksekusi proses internal dan mengirimkan hasilnya kembali ke Client melalui _standard streams_ (STDOUT). 

3. **Analisis Output:** 







## **4. CONTAINER NGINX DAN CUSTOM DOCKERFILE** 

Dalam arsitektur _microservices_ , pemilihan antara _off-the-shelf image_ (publik) dan _bespoke image_ (kustom) merupakan keputusan strategis. Image publik memberikan kecepatan _deployment_ , namun image kustom memungkinkan optimasi melalui _image layering_ —di mana setiap instruksi dalam Dockerfile menciptakan lapisan baru yang _read-only_ , membantu efisiensi _caching_ dan pengurangan ukuran artefak aplikasi. 

## **Langkah-Langkah Implementasi:** 

1. **Deployment Nginx Public:** Menjalankan layanan Nginx versi 1.26 standar dengan nama webpublic pada port **8082** : docker run -d --name web-public -p 8082:80 nginx:1.26 Pemetaan port -p 8082:80 mengarahkan trafik dari port host 8082 ke port internal kontainer 80, sementara mode -d ( _detached_ ) memastikan layanan berjalan di latar belakang. [Sisipkan Gambar: Running Nginx Public] 





2. **Pengembangan Web Kustom:** Untuk keperluan personalisasi, dibuat file index.html dengan konten: _"Halo, ini adalah web kustom pertama saya di Docker! - devopsabhi"_ . Struktur Dockerfile disusun sebagai berikut: 

FROM nginx:1.26-alpine LABEL maintainer="Zhulva Priya Abhipraya <3126640034@student.pens.ac.id>" COPY index.html /usr/share/nginx/html/index.html EXPOSE 80 



- **Analisis Teknis:** Penggunaan base image alpine sangat direkomendasikan karena ukurannya yang minimal dan jumlah kerentanan (vulnerabilities) yang lebih sedikit. Instruksi COPY menciptakan lapisan baru yang menimpa konten default Nginx dengan konten kustom. 

1. **Build & Run:** Membangun image kustom dengan perintah: docker build -t web-custom:v1 . Selanjutnya, kontainer dijalankan dengan nama web-personal pada port **8081** : docker run -d -- name web-personal -p 8081:80 web-custom:v1 [Sisipkan Gambar: Build dan Running Web Kustom] 



Meskipun alur kerja di atas terlihat linear, praktisi DevOps seringkali menghadapi kendala sintaksis dan logika yang memerlukan kemampuan diagnosis yang tajam. 





## **5. ANALISIS & PROBLEM SOLVING** 

Kemampuan _troubleshooting_ merupakan pembeda utama antara operator dan engineer. Dalam praktikum ini, ditemukan beberapa kegagalan instruksi yang memberikan pelajaran berharga mengenai ketelitian sintaksis dan pemahaman alur kerja CLI Docker. 

**Analisis Kasus Kegagalan:** 

1. **Kesalahan Sintaks pada Dockerfile:** 

   - **Masalah:** Saat proses _build_ , sistem melaporkan kegagalan pada instruksi FROM. Teridentifikasi adanya typo: FROM nginx.1.26-alpine (menggunakan titik sebagai pemisah versi, bukan titik dua). 

   - **Diagnosa:** Docker Engine menginterpretasikan nginx.1.26-alpine sebagai nama repositori yang tidak valid atau tidak ditemukan karena hilangnya penanda tag (:). 

   - **Resolusi:** Melakukan koreksi pada Dockerfile menjadi FROM nginx:1.26-alpine. 

2. **Kesalahan Argumen Build (Missing Build Context):** 

   - **Masalah:** Perintah docker build -t web-custom:v1 menghasilkan pesan error yang menyatakan kekurangan argumen. 

   - **Diagnosa:** Setiap perintah _build_ membutuhkan "build context", yaitu lokasi direktori tempat Docker mencari file yang diperlukan. Praktikan lupa menyertakan tanda titik (.) di akhir perintah. 

   - **Resolusi:** Menambahkan argumen . untuk merepresentasikan direktori saat ini sebagai konteks _build_ . 

3. **Eksplorasi Orchestration:** Ditemukan pula kendala saat mencoba menjalankan docker compose tanpa adanya file docker-compose.yml. Hal ini menegaskan bahwa otomatisasi memerlukan file konfigurasi deklaratif yang valid agar mesin orkestrasi dapat berfungsi. 

Pengalaman ini menunjukkan bahwa pesan _error_ pada CLI adalah panduan diagnostik yang akurat jika dipahami secara teknis. 

## **6. RISIKO KEAMANAN & REKOMENDASI** 

Mengacu pada prinsip DevSecOps, keamanan harus diintegrasikan sedini mungkin dalam infrastruktur kontainer. Infrastruktur yang telah dibangun dianalisis memiliki postur keamanan yang lebih baik karena penggunaan mode _rootless_ , namun tetap memiliki risiko operasional. 

**Analisis Risiko:** Risiko paling kritis dalam ekosistem kontainer adalah "Container Escape". Jika kontainer berjalan dengan hak akses **root** dan terjadi eksploitasi pada aplikasi, penyerang dapat menembus isolasi kernel dan mengambil alih kendali penuh atas sistem host. Selain itu, penggunaan _image_ publik yang tidak terverifikasi dapat membawa _malware_ atau dependensi usang ke dalam jaringan internal. 

## **Rekomendasi Strategis** **<u>(Tabel Mitigasi):</u>** 

|Risiko Teridentifikasi|Tindakan Mitigasi(Rekomendasi)|
|---|---|
|**Container Escape via**<br>**Root Daemon**|Mempertahankan penggunaan**Docker Rootless Mode**secara konsisten<br>untuk membatasi hak akses daemon.|
|**Vulnerable Image Layers**|<sup>Selalu menggunakan base image minimal seperti</sup><sup>**Alpine Linux** untuk</sup><br>memperkecil_attack surface_.|
|**Supply Chain Attack**|Menggunakan alat pemindai kerentanan seperti**Trivy**pada setiap image<br>sebelum dilakukan_deployment_.|
|**Privileged Container**|Menghindari penggunaan flag --privileged yang dapat memberikan akses<br>perangkat keras host secara tidak terkendali.|



Praktikum ini berhasil membuktikan bahwa teknologi kontainer, jika dikonfigurasi dengan prinsip keamanan yang tepat, mampu memberikan efisiensi tinggi tanpa mengorbankan integritas sistem. Penguasaan atas Dockerfile dan kemampuan _troubleshooting_ yang telah dipraktikkan menjadi modal utama dalam membangun alur kerja DevOps yang andal. 

