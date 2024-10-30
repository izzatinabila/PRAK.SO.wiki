# Nama  : Izzati Nabila 
# **NIM   : 09011282227079**
# **PRAK.SO**

# REMOTE UBUNTU SERVER dengan PROTOKOL SSH

Linux adalah sistem operasi open-source berbasis Unix yang dirancang untuk memberikan stabilitas, keamanan, dan fleksibilitas. Sistem ini pertama kali dikembangkan oleh Linus Torvalds pada tahun 1991 dan kini menjadi proyek global dengan kontribusi dari pengembang di seluruh dunia. Linux terkenal stabil dan aman, menjadikannya pilihan utama untuk server, pusat data, dan perangkat yang memerlukan ketahanan tinggi. Mendukung banyak pengguna dan proses secara bersamaan, Linux sangat ideal untuk multitasking. Beragam distribusi seperti Ubuntu, Fedora, dan Debian memungkinkan Linux digunakan di berbagai perangkat, dari komputer hingga superkomputer, dengan fleksibilitas yang sesuai untuk kebutuhan personal maupun komersial.

Remote server adalah server yang berada di lokasi fisik yang berbeda dari pengguna, memungkinkan akses dan pengelolaan dari jarak jauh melalui jaringan atau internet. Server ini digunakan untuk menyimpan data, menjalankan aplikasi, dan menyediakan berbagai layanan tanpa harus berada di lokasi server tersebut. Dengan remote server, pengguna dapat mengakses sumber daya komputasi yang kuat tanpa memerlukan perangkat keras lokal yang besar atau mahal. Biasanya, koneksi ke remote server dilakukan menggunakan protokol seperti SSH (Secure Shell) untuk memastikan keamanan data dan komunikasi. Remote server banyak dimanfaatkan dalam berbagai aplikasi, termasuk web hosting, penyimpanan data cloud, layanan aplikasi jarak jauh, serta pengembangan dan pengujian software.

## Langkah-Langkah Remote Ubuntu Server dengan SSH
1.Bukalah Ubuntu server yang telah didownload

2.Mengisntal Openssh dalam terminal ubuntu server

![image](https://github.com/user-attachments/assets/66614089-75b1-485b-a499-1ad0b9f4e63b)



3.start dan cek status service openssh

![image](https://github.com/user-attachments/assets/f798c810-9cf1-4657-893d-5b7bddd08133)


4.Gantilah Port ssh menjadi 40
__
_nano /etc/ssh/sshd_config_

![image](https://github.com/user-attachments/assets/21af3804-e250-4df9-91f9-9c50eb457430)




5.selanjutnya start dan cek status port ssh

![image](https://github.com/user-attachments/assets/b22045dd-72c0-4054-bc2d-29f688cfee1d)


6.Mengecek alamat ip

![image](https://github.com/user-attachments/assets/8a4b4e8a-c582-4a23-bfda-0b1c7523b424)


7.Buka aplikasi Putty dan masukkan ip

![image](https://github.com/user-attachments/assets/3e7e989a-3176-4c3c-b8f4-86d058593db8)



8.Setelah memasukkan ip akan keluar login

![image](https://github.com/user-attachments/assets/018f3dde-1372-4798-9b42-62c61ad372c1)



perangkat sudah bisa dikendalikan melalui metode SSH server.







