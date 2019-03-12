NAMA : Rismawan Sigit D

NIM  : D11161059


# PRINSIP KERJA DNS
Prinsip kerja DNS adalah dengan pendelegasian setiap name server. Setiap name server mengikuti hierarki penamaan DNS tersebut.Misalnya untuk alamat station.arc.itb.ac.id kurang lebih langkah yang dilakukan adalah seperti ini:

Diperlukan nameserver, untuk root server, top level domain (.id), name server academic (.ac.id), name server itb(.itb.ac.id) dan name server arc (.arc.itb.ac.id). Untuk menemukan alamat IP dari station.arc.itb.ac.id ,

1. Pertama-tama komputer client akan menanyakan pada local name servernya.
2. Pada local name server akan menanyakan station.arc.itb.ac.id pada root server, biasanya tipe alamat server ini sudah diketahui name server. Karena alamatnya memang cenderung sudah fixed, maka disebut tipe hint (cache). Pada instalasi program name sever biasanya langsung didapatkan data root server ini (kalau tidak salah ada 13 root server di dunia).
3. Root server akan menjawab bahwa, domain .id sudah ia delegasikan pada name server .id
4. Local name server akan menanyakan pada name server .id,
5. name server .id manjawab, bahwa domain .ac.id, sudah ia delegasikan pada name server academic .ac.id
6. Local name server menanyakan pada name server academic .ac.id
7. Name server academic .ac.id, menjawab, bahwa domain .itb.ac.id sudah ia delagasikan pada name server itb .itb.ac.id
6. Local name server menanyakan pada name server itb .itb.ac.id
7. Name server academic .ac.id, menjawab, bahwa domain arc.itb.ac.id sudah ia delegasikan pada name server arc .arc.itb.ac.id
6. Local name server menanyakan pada name server arc .arc.itb.ac.id
7. Name server .arc.itb.ac.id melookup databasenya, dan ternyata station.arc.itb.ac.id memang berada pada zonenya dan dalam database zone
8. Name server ARC, .arc.itb.ac.id, menjawab ke local domain name server berupa alamat station.arc.itb.ac.id, selanjutnya local name sever meneruskan jawaban ke komputer client
9. Akhirnya komputer client mengetahui alamat IP station.arc.itb.ac.id, sehingga ia dapat memulai koneksi TCP/IP le station.arc.itb.ac.id

# Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16

-> Konfigurasi Ip Address

nano /etc/network/interfaces

Isikan konfigurasi Ip Address seperti dibawah

The primary network interface

auto enp0s3

iface enp0s3 inet static <- Alamat Ip Server

    `address 192.168.5.5`

    `netmask 255.255.255.0`

    `network 192.168.5.0`

    `dns-nameservers 192.168.5.5`

    `dns-search bem.poltektedc.org`
auto enp0s8

iface enp0s8 inet dhcp <- Alamat Ip ISP Untuk Koneksi ke Internet

->Install DNS Server

apt-get install bind9

->Masuk ke Direktori Bind9

cd /etc/bind

->konfigurasi File named.conf.local

nano named.conf.local

Isikan konfigurasi Seperti Dibawah

zone "bem.poltektedc.org" {

type master;

file "/etc/bind/db.1";

};

zone "5.168.192.in-addr.arpa" {

type master;

file "/etc/bind/db.2";

};

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

->Copykan file db.local ke db.1 dan db.127 ke db.2

cp db.local db.1

cp db.127 db.2

-> Lalu Konfigurasi File db.1

nano db.1

Lalu Sesuaikan konfigurasi seperti dibawah

;

; BIND data file for local loopback interface

;

$TTL 604800

@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (

                          `2         ; Serial`

                     `604800         ; Refresh`

                      `86400         ; Retry`

                    `2419200         ; Expire`

                     `604800 )       ; Negative Cache TTL`
;

@ IN NS bem.poltektedc.org.

IN A 192.168.5.5

IN A 192.168.5.5

www IN A 192.168.5.5

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Lalu Konfigurasi File db.2

;

; BIND reverse data file for local loopback interface

;

$TTL 604800

@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (

                          `1         ; Serial`

                     `604800         ; Refresh`

                      `86400         ; Retry`

                    `2419200         ; Expire`

                     `604800 )       ; Negative Cache TTL`
;

@ IN NS bem.poltektedc.org.

5 IN PTR bem.poltektedc.org.

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Lalu Konfigurasi Hosts Server

Lalu Sesuaikan Konfigurasinya Seperti Dibawah

127.0.0.1 localhost

192.168.5.5 bem.poltektedc.org

#The following lines are desirable for IPv6 capable hosts

::1 localhost ip6-localhost ip6-loopback

ff02::1 ip6-allnodes

ff02::2 ip6-allrouters

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Sesudah Semuanya Selesai Restart Service Bind9 dan Network Interfaces

/etc/init.d/bind9 restart

/etc/init.d/networking restart

-> Lalu Coba DNS Server Yang Telah Dibuat Dengan Perintah nslookup

Kalau Berhasil Maka Hasilnya Seperti Dibawah

nslookup bem.poltektedc.org

Server: 192.168.5.5

Address: 192.168.5.5#53

Name: bem.poltektedc.org

Address: 192.168.5.5

-> Coba nslookup Lagi Dengan Menggunakan Ip Server

nslookup 192.168.5.5

Kalau Berhasil Maka Hasilnya Akan Sama Seperti Dibawah

Server: 192.168.5.5

Address: 192.168.5.5#53

5.5.168.192.in-addr.arpa name = bem.poltektedc.org.


# Prinsip Kerja Proxy

Proxy merupakan pihak ketiga yang berdiri ditengah-tengah antara kedua pihak yang saling berhubungan dan berfungsi sebagai perantara Secara prinsip pihak pertama dan pihak kedua tidak secara langsung berhubungan, akan tetapi masing-masing berhubungan dengan perantara, yaitu proxy Dalam kehidupan di sekolah, fungsi proxy server dapat dianalogikan sebagai berikut. Seorang siswa meminjam buku di perpustakaan, kadang si siswa tidak diperbolehkan langsung mencari dan mengambil sendiri buku yang diinginkan. dari rak, tetapi ia meminta buku tersebut kepada petugas, tentu saja dengan memberikan nomor atau kode bukunya, dan kemudian petugas tersebut yang akan mencarikan dan mengambilkan bukunya. Dalam kasus ini, petugas perpustakaan tersebut telah bertindak sebagai perantara atau Proxy. Petugas tersebut juga bisa memastikan dan menjaga misalnya, agar siswa hanya bisa meminjam buku untuk siswa, sedangkan guru boleh meminjam buku semua buku, atau masyarakat umum hanya boleh meminjam buku tertentu Mungkin proses tersebut menjadi lebih lama dibandingkan bila kita langsung mencari dan mengambil sendiri buku yang kita inginkan. Namun bila saja setiap kali petugas mencari dan mengambil buku untuk seseorang, si petugas juga membuat beberapa salinan dari buku tersebut sebelum memberikan bukunya kepada orang yang meminta, dan menyimpannya di atas meja pelayanan, maka bila ada orang lain yang meminta buku tertentu, sangat besar kemungkinan buku yang diminta sudah tersedia salinannya diatas meja, dan si petugas tinggal memberikannya langsung. Hasilnya adalah layanan yang lebih cepat dan sekaligus keamanan yang baik

# Instalasi dan konfigurasi DNS Server

1.	Install aplikasi Squid3
2.	Mengubah alamat IP
Ketikkan perintah berikut di terminal: “nano /etc/network/interfaces”, Lalu masukkan alamat IP yang akan digunakan untuk proxy server
3.	Restart network
Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah “/etc/init.d/networking restart” pada terminal untuk merestart jaringan.
4.	Mengkonfigurasi file squid
Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah “nano squid.conf”.
5.	Membuat file “urlblok.txt” pada direktori squid
Langkah selanjutnya membuat file urlblok.txt pada direktori squid untuk memblok situs-situs  yang kita inginkan.
6.	Mengkonfigurasi jaringan browser
Bukalah browser anda, Open menu-Preferences-Advanced-Network-Setting dan lakukan konfigurasi
7.	Buka situs yang kita setting pada urlblok.txt
Bukalah situs yang kita blokir dan tampilan situs yang kita buka
8.	Menambahkan Authentication
kita bisa menambahkan authentication atau hak akses berupa Username dan Password dengan menginstall “Apache2-utils” dengan mengetikkan perintah “apt-get install apache2-utils” pada terminal.
9.	Mengubah isi konfigurasi squid
Buka kembali kofigurasi squid dan edit isi file squid.conf
10.	Membuat hak akses
Ketikkan perintah “htpasswd –c /etc/squid.users [nama user]” pada terminal untuk membuat hak akses.
11.	Buka situs yang kita blokir
Buka kembali situs yang telah kita blokir dan proxy akan meminta hak akses untuk membuka situs.

