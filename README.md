# Laporan Setup Apache Web Server dan Webmin pada Linux Ubuntu

- **Nama**: Nazif Nizal  
- **NIM**: 09011282328070  
- **Program Studi**: Sistem Komputer  
- **Universitas**: Universitas Sriwijaya  
- **Mata Kuliah**: Sistem Terdistribusi 

---

## Pendahuluan

Web server merupakan salah satu layanan utama dalam sistem jaringan yang berfungsi untuk melayani permintaan halaman web dari klien. Apache Web Server adalah salah satu web server open-source yang paling banyak digunakan karena stabil, fleksibel, dan memiliki komunitas yang besar.

Dalam pengelolaan server berbasis Linux, konfigurasi melalui command line sering kali menjadi kendala bagi pemula. Oleh karena itu, digunakan **Webmin**, yaitu aplikasi berbasis web yang berfungsi sebagai control panel untuk mempermudah administrasi server, termasuk pengelolaan Apache dan database.

Laporan ini membahas proses instalasi dan konfigurasi Apache Web Server dan Webmin pada sistem operasi Ubuntu Desktop.

---

## Tujuan

Tujuan dari kegiatan ini adalah:
1. Menginstal Apache Web Server pada Ubuntu Desktop.
2. Menginstal dan mengakses Webmin sebagai alat manajemen server.
3. Mengelola Apache Web Server melalui Webmin.
4. Membuat dan menjalankan website menggunakan Virtual Host.
5. Melakukan pengujian akses web server melalui browser.

---

## Lingkungan Sistem

- **Sistem Operasi**: Ubuntu Desktop  
- **Web Server**: Apache 2  
- **Control Panel**: Webmin   
- **IP Server**: 192.168.1.36

---

## Instalasi Apache Web Server

Langkah pertama yang dilakukan adalah memperbarui repository dan menginstal Apache Web Server.

```bash
sudo apt update
sudo apt install apache2 -y
```
Setelah proses instalasi selesai, dilakukan pengecekan status Apache:

```bash
sudo systemctl status apache2
```
<img width="877" height="446" alt="image" src="https://github.com/user-attachments/assets/bc79653a-0ef5-4321-967a-7c8abfefd7ac" />

Apache dinyatakan berhasil berjalan apabila status menunjukkan active (running).

jika status inactive jalankan:

```bash
sudo systemctl start apache2
```

Pengujian dilakukan dengan mengakses alamat IP server melalui browser:

Jika tidak memiliki template web maka browser akan menampilkan halaman default dari apache webserver, tetapi jika memilki template web sendiri maka bisa di masukkan ke direktori /var/www/html.

berikut adalah contoh pengujian menggunakan template web :
<img width="1210" height="746" alt="image" src="https://github.com/user-attachments/assets/b8c037c2-f89a-4fea-ae37-ac5992a66d8c" />

## Instalasi dan Akses Webmin
### Setup

Cara termudah dan terbaik untuk mendapatkan Webmin adalah dengan menggunakan skrip webmin-setup-repo.sh otomatis untuk mengkonfigurasi repositori pada sistem turunan RHEL atau Debian. Ini dapat dilakukan dalam dua langkah mudah:

```bash
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```
Skrip ini akan secara otomatis menyiapkan repositori webmin dan menginstal kunci GPG webmin di sistem operasi, serta menyediakan paket webmin untuk instalasi dan peningkatan yang mudah di masa mendatang.

### Install
Jika repositori Webmin telah disiapkan menggunakan webmin-setup-repo.sh seperti yang dijelaskan di atas, maka Webmin dapat diinstal dengan:

```bash
sudo apt-get install webmin --install-recommends
```
### Akses
Setelah instalasi Webmin berhasil, Kita dapat mengakses antarmuka Webmin dengan memasukkan https://IP-Server:10000 di browser. Pada percobaan ini, firewall tidak diaktifkan sehingga akses ke Webmin melalui port 10000 dapat dilakukan tanpa konfigurasi tambahan.

<img width="1206" height="793" alt="image" src="https://github.com/user-attachments/assets/372abe8e-5ba6-458d-b3f3-02a0a66bdfd1" />

## Konfigurasi Apache Web Server Menggunakan Webmin

Setelah Apache Web Server dan Webmin berhasil diinstal, langkah selanjutnya adalah melakukan konfigurasi Apache melalui antarmuka Webmin. Webmin menyediakan modul Apache Webserver yang memungkinkan administrator untuk mengelola konfigurasi Apache secara grafis tanpa harus mengedit file konfigurasi secara langsung melalui terminal.

Konfigurasi Apache dilakukan melalui menu:
Webmin → Servers → Apache Webserver

<img width="1211" height="745" alt="image" src="https://github.com/user-attachments/assets/f50a8b92-fa3e-4a09-a0b5-fc86ab6cc195" /><img width="1205" height="752" alt="image" src="https://github.com/user-attachments/assets/e3434686-1da5-443a-886e-409136b55eae" />



Melalui menu tersebut, administrator dapat melihat status Apache, konfigurasi server default, serta daftar Virtual Host yang telah dibuat. Webmin juga menyediakan fitur untuk melakukan restart Apache setelah perubahan konfigurasi dilakukan, sehingga konfigurasi baru dapat diterapkan dengan mudah.

Penggunaan Webmin dalam konfigurasi Apache bertujuan untuk mempermudah proses administrasi server serta mengurangi risiko kesalahan konfigurasi yang dapat terjadi apabila dilakukan secara manual melalui command line.

## Konfigurasi Multi Website (Virtual Host) Menggunakan Webmin

Webmin memungkinkan administrator untuk menjalankan lebih dari satu website dalam satu server Apache dengan memanfaatkan fitur Virtual Host. Virtual Host berfungsi untuk memisahkan konfigurasi website berdasarkan port, domain, atau direktori tertentu.

Pada percobaan ini, konfigurasi Virtual Host dilakukan melalui menu:
Webmin → Servers → Apache Webserver → Existing virtual hosts

Pada konfigurasi yang dilakukan, dibuat beberapa Virtual Server dengan pengaturan sebagai berikut:
- Virtual Server pada port 80 dengan document root `/var/www/html` sebagai website utama.
- Virtual Server pada port 88 dengan document root `/var/www/pgr` sebagai website tambahan.

Dengan konfigurasi tersebut, satu server Apache dapat melayani lebih dari satu website secara bersamaan dengan menggunakan port yang berbeda. Seluruh proses pembuatan dan pengelolaan Virtual Host dilakukan melalui Webmin tanpa perlu melakukan konfigurasi manual pada file Apache.

Pengujian dilakukan dengan mengakses alamat IP server menggunakan port yang telah ditentukan melalui browser. Hasil pengujian menunjukkan bahwa masing-masing website dapat diakses dengan baik dan menampilkan konten sesuai dengan document root yang telah dikonfigurasi.

Web 1:
<img width="1217" height="731" alt="image" src="https://github.com/user-attachments/assets/f9889a34-df70-4d56-a941-f5b56b79f211" />

Web 2: 
<img width="1210" height="729" alt="image" src="https://github.com/user-attachments/assets/c5aeed43-5f11-45ae-8846-364d310d04aa" />


## Pembahasan fitur/bagian webmin
### Monitoring Layanan Server Menggunakan Webmin (Apache & MariaDB)

Webmin menyediakan fitur monitoring layanan server yang memudahkan administrator dalam mengelola dan mengawasi status service yang berjalan pada sistem operasi Linux. Melalui antarmuka berbasis web, administrator dapat memantau layanan penting seperti Apache Web Server dan MariaDB tanpa harus menggunakan perintah terminal.

Monitoring layanan server dilakukan melalui menu:
Webmin → System → Bootup and Shutdown

<img width="1203" height="755" alt="image" src="https://github.com/user-attachments/assets/eb30293e-0389-456a-b161-fe6f98a5d74b" />


Pada menu tersebut, Webmin menampilkan daftar service yang ada beserta statusnya, apakah sedang berjalan (running) atau berhenti (stopped). Hal ini membantu administrator dalam memastikan bahwa layanan penting selalu aktif dan siap digunakan.

### Manajemen Service Apache Web Server

Apache Web Server merupakan layanan utama dalam penyediaan website. Melalui Webmin, administrator dapat melakukan pengelolaan service Apache secara langsung, seperti:
- Menjalankan layanan Apache (Start)
- Menghentikan layanan Apache (Stop)
- Menjalankan ulang layanan Apache (Restart)

<img width="1213" height="752" alt="image" src="https://github.com/user-attachments/assets/62364eed-a93a-4883-ab15-df32e22a53ca" />


Fitur restart sangat berguna ketika terjadi perubahan konfigurasi, seperti penambahan Virtual Host atau perubahan document root, agar konfigurasi baru dapat diterapkan tanpa harus me-restart seluruh sistem.

### Manajemen Service MariaDB

Selain Apache, Webmin juga digunakan untuk memantau dan mengelola layanan database MariaDB. Melalui menu yang sama, administrator dapat memastikan bahwa MariaDB berjalan dengan normal sehingga website yang menggunakan database dapat diakses tanpa gangguan.

<img width="1216" height="721" alt="image" src="https://github.com/user-attachments/assets/dc998100-e0a2-4e28-aa68-02dc3d4fb590" />

Apabila layanan MariaDB berhenti secara tidak sengaja, administrator dapat segera menjalankannya kembali melalui Webmin tanpa perlu menggunakan perintah `systemctl` pada terminal.

### Manfaat Monitoring Layanan Server

Monitoring layanan server menggunakan Webmin memberikan beberapa manfaat, antara lain:
1. Memudahkan administrator dalam memantau status layanan server secara real-time.
2. Mengurangi risiko downtime akibat layanan yang berhenti tanpa diketahui.
3. Mempercepat proses troubleshooting ketika terjadi gangguan pada web server atau database.
4. Meningkatkan efisiensi pengelolaan server melalui antarmuka grafis yang mudah digunakan.

## Kesimpulan

Berdasarkan hasil instalasi, konfigurasi, dan pengujian yang telah dilakukan, dapat disimpulkan bahwa Apache Web Server dan Webmin berhasil dijalankan dengan baik pada sistem Ubuntu. Webmin memberikan kemudahan dalam pengelolaan Apache Web Server, pembuatan Virtual Host, serta monitoring layanan server seperti Apache dan MariaDB melalui antarmuka berbasis web.

Penggunaan Webmin terbukti membantu proses administrasi server menjadi lebih efisien dan terstruktur, khususnya bagi pengguna yang masih dalam tahap pembelajaran administrasi sistem berbasis Linux.

