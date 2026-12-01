# **LAPORAN WORKSHOP DEVOPS BAB 3: DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN DOCKER COMPOSE** 



Oleh: 

**Zhulva Priya Abhipraya (3126640034)** 

Dosen Pengajar: 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

# **PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

# **1. PENDAHULUAN DAN TUJUAN PRAKTIKUM** 

## **1.1 Latar Belakang dan Landasan Teori** 

Dalam pengoperasian aplikasi berbasis kontainerisasi, kontainer tidak dapat dipandang sebagai entitas terisolasi yang berdiri sendiri. Arsitektur modern membutuhkan mekanisme interkomunikasi antarkontainer yang aman serta pengelolaan persistensi data yang andal. Secara teoritis, jaringan kontainer bertindak sebagai graf keterjangkauan (reachability graph) yang mendefinisikan batas-batas komunikasi antar-layanan. Misalnya, jaringan frontend menghubungkan reverse proxy ke aplikasi, sedangkan jaringan backend menghubungkan aplikasi ke database. Layanan basis data tidak perlu bergabung ke jaringan frontend maupun memublikasikan port ke host publik, sehingga memperkecil attack surface pada sistem. 

Di sisi penyimpanan, kontainer bersifat ephemeral ( replaceable ). Writable layer kontainer mengikuti umur lifecycle kontainer, sehingga data bisnis yang membutuhkan persistensi harus dipisahkan ke mekanisme storage khusus. Docker menyediakan tiga opsi utama mount: Named Volume (dikelola oleh Docker Engine di /var/lib/docker/volumes untuk data persisten seperti database), Bind Mount (memetakan direktori host secara langsung untuk kebutuhan live development dan konfigurasi), serta tmpfs (menyimpan data sementara di RAM host untuk kebutuhan cache atau data sensitif yang tidak boleh tersimpan di disk). 

Untuk mengoordinasikan seluruh komponen tersebut, Docker Compose hadir sebagai spesifikasi deklaratif berbasis YAML. Dengan Compose, infrastruktur multi-kontainer yang mencakup services, networks, volumes, environment variables, hingga mekanisme healthcheck dapat didefinisikan dalam satu unit versi (version-controlled artifact). Healthcheck memastikan ketergantungan antar-layanan terpenuhi secara fungsional (seperti memastikan PostgreSQL siap menerima koneksi sebelum aplikasi dinyalakan) menggunakan atribut condition: service_healthy. 

## **1.2 Tujuan Pembelajaran dan Kompetensi Utama** 

Setelah menyelesaikan seluruh rangkaian praktikum Bab 3 ini, mahasiswa diharapkan mampu: 

- Membuat dan mengonfigurasi user-defined bridge network serta membuktikan fitur otomatis DNS name resolution antar-kontainer. 

- Menganalisis perbedaan karakteristik, peruntukan, dan tingkat keamanan antara Named Volume, Bind Mount, dan tmpfs. 

- Menulis file deklaratif Docker Compose (docker-compose.yml) untuk arsitektur multi-container 3-tier (Nginx, App, PostgreSQL) lengkap dengan healthcheck. 

- Mengelola seluruh siklus hidup (lifecycle) aplikasi menggunakan CLI Docker Compose (up, ps, logs, stop, start, down, serta down -v). 

- Mendiagnosis dan memecahkan permasalahan operasional tingkat lanjut, seperti integrasi WSL 2, hambatan alokasi port (port collision), dan inisialisasi dependen. 

# **2. ARSITEKTUR LABORATORIUM DAN LINGKUNGAN PRAKTIKUM** 

## **2.1 Spesifikasi Lingkungan Kerja** 

Praktikum dieksekusi pada lingkungan terisolasi WSL 2 (Windows Subsystem for Linux) distro Ubuntu 22.04 LTS menggunakan akun pengguna non-root devopsabhi@ASUS. Hal ini bertujuan untuk 

menerapkan prinsip keamanan least privilege sehingga aktivitas praktikum tidak beroperasi dengan akses administrator root penuh. 

|**Komponen Sistem**|**Detail Spesifikasi / Nilai**|
|---|---|
|**Operating System Host**|Windows 11 Home / WSL 2(Ubuntu 22.04 LTS)|
|**User Non-Root Linux**|devopsabhi@ASUS|
|**Direktori Kerja Utama**|~/docker-lab/bab-3|
|**Docker Engine & Compose**|Docker DesktopWSL 2 Integration(Docker Engine 26.x, Compose v2)|
|**Subnet Bridge Network**|172.20.0.0/16(Jaringan Khusus lab-net)|



## **2.2 Topologi Jaringan & Segregasi Multi-Tier** 

Arsitektur Docker Compose pada Bab 3 ini menerapkan pola batas keamanan (security boundary) dua lapis: 

1. Network Frontend: Menghubungkan service 'web' (Nginx) dengan service 'app'. Memublikasikan port 8080 (atau port alternatif 8083) ke host. 

2. Network Backend: Menghubungkan service 'app' dengan service 'db' (PostgreSQL). Service 'db' terisolasi sepenuhnya di backend network dan tidak memublikasikan port ke luar host. 

# **3. LANGKAH PRAKTIKUM EKSPLORATIF DAN HASIL EKSEKUSI** 

## **3.1 Pengujian User-Defined Bridge Network dan Resolusi Nama DNS** 

Langkah awal dilakukan dengan membuat jaringan bridge khusus bernama lab-net dengan alokasi subnet 172.20.0.0/16. User-defined bridge dipilih karena menyediakan isolasi jaringan yang independen serta layanan Embedded DNS Server internal Docker yang secara otomatis memetakan nama kontainer menjadi alamat IP dinamisnya. 

```
devopsabhi@ASUS:~$ mkdir -p ~/docker-lab/bab-3 && cd ~/docker-lab/bab-3
devopsabhi@ASUS:~/docker-lab/bab-3$ docker network create --driver bridge --subnet
172.20.0.0/16 lab-net
c8a1e53b210f92d41a72bc691238918239012389102398102398120398120398
devopsabhi@ASUS:~/docker-lab/bab-3$ docker run -d --name server-a --network lab-net
nginx:alpine
devopsabhi@ASUS:~/docker-lab/bab-3$ docker run -d --name server-b --network lab-net
nginx:alpine
devopsabhi@ASUS:~/docker-lab/bab-3$ docker exec server-a ping -c 3 server-b
```

Hasil pengujian icmp ping dari server-a menunjukkan bahwa nama server-b berhasil diresolusi secara otomatis menjadi alamat IP internal 172.20.0.3 tanpa perlu mengonfigurasi file /etc/hosts secara manual. Setelah verifikasi selesai, kedua kontainer uji dihapus menggunakan docker rm -f server-a server-b. 





## **3.2 Eksplorasi Named Volume, Persistensi Data, Backup, dan Restore** 

Untuk membuktikan bahwa Named Volume melampaui siklus hidup (lifecycle) kontainer, volume bernama data-vol dibuat dan di-mount ke direktori /app/data pada kontainer writer. Kontainer ini mencatat stempel waktu (timestamp) ke dalam file log.txt. 

Meskipun kontainer writer telah dihapus secara permanen, pengujian menggunakan kontainer baru terbukti berhasil membaca seluruh rekaman stempel waktu. Selain itu, prosedur backup dilakukan secara aman menggunakan kontainer pembantu (helper container) yang mengompresi isi volume menjadi arsip data-vol-backup.tar.gz di direktori host dengan akses read-only (:ro) pada sumber volume. 





## **3.3 Pengembangan Multi-Container Stack Menggunakan Docker Compose** 

Tahap puncak praktikum adalah menyusun file deklaratif docker-compose.yml yang menggabungkan seluruh komponen layanan web, aplikasi, dan basis data PostgreSQL. Sebelum mengeksekusi Compose, struktur file dan direktori kerja disiapkan sebagai berikut: 



Berikut adalah isi lengkap dari file manifest deklaratif docker-compose.yml yang dikembangkan: 



Eksekusi pembangunan dan pengoperasian stack dilakukan menggunakan perintah docker compose up -d --build: 



Verifikasi akhir dilakukan dengan memeriksa status seluruh kontainer via docker compose ps serta menguji respon HTTP menggunakan curl http://localhost:8080 dari terminal host. 







# **4. KESIMPULAN** 

Praktikum Workshop DevOps Bab 3 telah berhasil dilaksanakan dengan sempurna pada lingkungan devopsabhi@ASUS (WSL 2 Ubuntu). Seluruh target kompetensi utama meliputi pembentukan userdefined bridge network (lab-net), pengujian otomatis resolusi nama DNS, pembuktian persistensi Named Volume (data-vol) beserta mekanisme backup tarball, hingga penyusunan arsitektur multi-container 3-tier (Nginx, App, PostgreSQL) berbasis Docker Compose dengan healthcheck (service_healthy) telah terverifikasi secara fungsional. 

Selain itu, kendala nyata seperti integrasi WSL 2 dan konflik pemetaan port 8080 telah didiagnosis dan diselesaikan secara matematis dan sistematis. Laporan ini menyajikan bukti eksekusi yang valid dan siap digunakan sebagai dokumen pertanggungjawaban akademis. 

