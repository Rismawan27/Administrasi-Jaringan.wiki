NAMA : Rismawan Sigit D

NIM  : D11161059

# Konsep Remot Connetion 

Server  Remote  adalah  sebuah  server  yang  didedikasikan  untuk  menangani pengguna  yang  tidak  pada  LAN  tapi  membutuhkan  akses  jarak  jauh  untuk  itu. Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil  ke  jaringan  dari  rumah  menggunakan  modem  analog  atau  koneksi ISDN  akan  mendial ke server  akses remote.  Setelah  pengguna  dikonfirmasi  ia dapat  mengakses  drive  dan  printer  bersama  seolah-olah  ia  secara  fisik terhubung ke LAN kantor.


# Contoh Remot Connetion

Pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.

FTP Server ini merupakan server yang bertindak sebagai protokol pada internet untuk memungkinkan setiap pengguna agar bisa melakukan transfer dan pertukaran file dengan sebuah server dalam jaringan internet.


# Instalasi dan konfigurasi Telnet

#sudo apt-get update
#sudo apt-get -y install telnetd
Jika installasi sudah selesai, kita sudah bisa meremote server dari client. Untuk meremote server, kita bisa menggunakan terminal jika sistem operasi client yang digunakan adalah linux. Namun jika sistem operasi client yang digunakan adalahwindows, kita bisa memanfaatkan aplikasi putty (silahkan download dari internet). Berikut pengujian saat menggunakan client linux ubuntu.


# Testing Telnet

sudo /etc/init.d/xinetd status telnet serverip telnet 29/tcp sudo /etc/init.d/xinetd restart

# Konsep FTP Server

Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut. Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.


# Instalasi dan konfigurasi FTP Server

Masuklah sebagai root dengan perintah sudo su, lalu install aplikasi vsftpd dengan perintah “apt-get install vsftpd”. Instal aplikasi NFS dengan perintah “apt-get install nfs-kernel-server”.


# Testing FTP Server
Buka web browser anda lalu ketikkan “ftp://domain_anda atau ftp://no_IP Masukkan username dan password user yang telah dibuat sebelumnya, jika berhasil maka anda bisa masuk ke dalam home user tersebut.

# Konsep SSH 
Jika saat ini Anda menggunakan Linux atau Mac, maka bukan perkara yang sulit saat menggunakan SSH. Bilamana Anda menggunakan Windows, maka Anda perlu memiliki SSH client untuk membuka koneksi SSH. SSH client yang paling banyak digunakan adalah PuTTY. Informasi selengkapnya bisa Anda baca di sini. Untuk pengguna Mac dan Linux, buka program terminal dan kemudian ikuti prosedurnya di bawah ini: SSH command terdiri atas 3 bagian berbeda:
ssh {user}@{host}

Command SSH key memberi perintah pada sistem Anda bahwa Anda ingin membuka Koneksi Secure Shell yang dienkripsi. {user} merujuk pada akun yang ingin Anda akses. Misalnya, Anda ingin mengakses pengguna root, yang pada dasarnya sama untuk administrator sistem dengan hak lengkap untuk memodifikasi apa pun pada sistem. {host} merujuk pada komputer yang ingin Anda akses. Bisa jadi ini adalah alamat IP (misalnya, 244.235.23.19) atau nama domain (misalnya, www.xyzdomain.com).
 

# Konsep SFTP

SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

Ini suatu pembaruan yang sangat bagus dari pendahulunya yaitu FTP (File Transfer Protocol), yang digunakan hanya untuk melakukan transfer file atau data saja. Dan dibandingkan dengan protocol sebelumnya yaitu SCP, SFTP ini memungkinkan kita dapat melakukan remote file atau dapat dikatakan protocol transfer file jarak jauh dengan metode ssh.


# Install SFTPD
sudo apt-get install proftpd

Pilih “stand alone” ketika muncul pilihan saat installasi.

Setelah terinstall, pastikan kita sudah masuk sebagai akun root, edit file /etc/proftpd/proftpd.conf

nano /etc/proftpd/proftpd.conf

Ubah ServerName dengan domain atau IP server.

ServerName "domain/IP"

Hilangkan # pada DefaultRoot

Save konfigurasinya


# Configure SFTP Access with ProFTPd
Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/ :

nano /etc/proftpd/conf.d/sftp.conf

Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.

