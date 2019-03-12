Nama : Rismawan Sigit D

NIM : D11161059

Network Administration Tools

1. ubuntu Server 16.04
2. Instalasi ubuntu server 16.04

Persyaratan Sistem
  untuk spesifikasi hardware yang dibutuhkan, Ubuntu 16.04 mendukung tiga arsitektur besar: Intel x86, AMD64 dan ARM. Tabel di bawah ini daftar direkomendasikan spesifikasi hardware. Tergantung pada kebutuhan Anda. semakin tinggi spesifikasinya semakin baik performnya.

Langkah-langkah installasi Ubuntu Server 16.04 

Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer. Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk. Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD. Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM.
1. Pilihan Instalasi
2. Memilih Bahasa Menu Instalasi
Setelah komputer anda boot ke DVD installer Ubuntu Server menu pertama yang akan muncul adalah pilihan bahasa menu instalasi. Kita akan menggunakan bahasa Inggris untuk tutorial ini.
3. Pilihan Lokasi
Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih Other - Asia - indonesia
4. Locale
Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).
5. Konfigurasi Keyboard
Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih No.
6.Deteksi Hardware
Installer ubuntu melakukan deteksi hardware
7. Konfigurasi Hostname 
      Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.
8. Memasukkan Informasi User 
      Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo.
User ini bisa melakukan command apapun lewat sudo. 9. Nama Lengkap Pengguna 
10. Username 
11. Password 
      Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.
12. Konfirmasi Password 
13. Enkripsi Direktori Home 
14. Konfigurasi Timezone 
15. Partisi 
Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi.-yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan.- Yes 
16. Konfigurasi Proxy 
17. Log instalasi 
18. Konfigurasi Update 
19. Memilih Software Yang Akan Di Install 
Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi standard system utilities dan OpenSSH Server 
20. Instalasi Boot Loader 
21. Instalasi Selesai 
Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue.
installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.
22. Menu Boot Loader 
Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.
23. Login Prompt Ubuntu Server 16.04 


# Updating installasi dan Pemeriksaan service
Untuk Update package gunakan printah apt-get update