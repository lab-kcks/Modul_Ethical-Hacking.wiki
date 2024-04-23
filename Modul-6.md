# Pengantar Kali Linux dan Web Penetration Testing 

## Kali Linux 
Kali Linux  adalah distribusi Linux berbasis Debian yang bersifat open-source, ditujukan untuk Penetration Testing dan Security Auditing tingkat lanjut.

Kali Linux berisi modifikasi spesifik industri serta beberapa ratus alat yang ditujukan untuk berbagai tugas Keamanan Informasi, seperti Penetration Testing, Riset, Digital Forensic, Reverse Engineering, dan Read Teaming.

### Tools
Beberapa tool yang terdapat di Kali yang paling sering digunakan atau populer adalah:

1. Nmap  
Nmap adalah pemindai jaringan berbasis command-line untuk menemukan dan memetakan jaringan, host, dan layanan yang membantu evaluasi kerentanan jaringan dan meningkatkan keamanan jaringan.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/f94686ca-f408-4663-8298-cd6c01b967f8" alt="nc" width="600"/>
    </p>


2. Netcat  
Netcat adalah utilitas command-line yang memungkinkan pengguna untuk membaca dan menulis data melalui koneksi jaringan. Alat dapat ini memindai, mendengarkan port dan mentransfer file menggunakan protokol TCP dan UDP. Alat ini memfasilitasi debugging dan investigasi, tetapi juga dapat digunakan sebagai backend untuk program dan script.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/e783ed6c-0c6e-4ee8-8c9d-808dfe5578c4" alt="nc" width="600"/>
    </p>

3. Fluxion  
Fluxion adalah alat untuk mengaudit keamanan dan meneliti respons pengguna terhadap serangan Social Engineering. Selain dari aspek Social Engineering, Fluxion juga dapat membuat jaringan nirkabel palsu untuk menguji keamanan nirkabel dengan mensimulasikan serangan Man in the Middle (MITM).
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/2f67c7ce-8ac8-4c5c-b744-c1003e3919df" alt="fluxion" width="600"/>
    </p>

4. Nessus    
Nessus adalah alat penilaian kerentanan yang komprehensif untuk mengidentifikasi kerentanan, kesalahan konfigurasi, dan potensi ancaman pada sistem dan aplikasi. Alat ini menawarkan basis data yang luas tentang pemeriksaan kerentanan yang diperbarui secara berkala untuk penilaian keamanan terkini.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/af59f340-a813-4ccc-bedc-e41b96d8581f" alt="nessus" width="600"/>
    </p>

5. Metasploit Framework  
Metasploit Framework adalah sistem pengujian penetrasi dan platform serta database untuk membuat payload eksploitasi, memungkinkan penguji untuk merancang eksploitasi dan melancarkan eksploitasi di dalam satu environment.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/9f832173-4ae9-43f3-a3f7-110267b9eafe" alt="msf" width="600"/>
    </p>

Selain itu, WPScan dan Social-Engineer Toolkit (SET) yang telah dibahas dalam modul sebelumnya diantara lainnya juga terdapat di Kali Linux. Daftar lengkap alat yang tersedia dapat dilihat di sini: https://www.kali.org/tools/

### Instalation
Untuk menggunakan Kali Linux, Anda dapat menggunakan teknologi virtualisasi untuk menjalankan sistem operasi lain di atas sistem operasi yang telah diinstal di komputer Anda.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/590e9134-d572-47b1-a94f-f0418b65d860" alt="virt" width="300"/>
</p>

Dalam modul ini, akan dibahas Image Kali Linux Pre-built dua hypervisor berikut ini, dan Anda bebas memilih salah satunya:
1. VMWare
2. VirtualBox

Anda juga dapat menginstal Kali Linux menggunakan Windows Subsystem for Linux (WSL), tetapi ini tidak direkomendasikan untuk mata kuliah ini. Jika Anda tertarik, Anda dapat membaca panduannya di [sini](https://www.kali.org/docs/wsl/wsl-preparations/).

#### VirtualBox

1. Install Hypervisor
unduh [VirtualBox](https://download.virtualbox.org/virtualbox/7.0.14/VirtualBox-7.0.14-161095-Win.exe) hypervisor dan ikuti langkah instalasinya

2. Unduh image
unduh [prebuild image](https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-virtualbox-amd64.7z) dari kali linux dan extract zipnya.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/f3eb28fb-64da-4903-a878-edf6e92a7a90" alt="vbx-donlot" width="600"/>
    </p>

3. Buka VirtualBox  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/15738e65-8283-479a-afb2-a41c302a964f" alt="vbx-open" width="500"/>
    </p>

4. Tambahkan virtual machine baru  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/fe69e538-cc17-4b63-a993-7eb50119828c" alt="vbx-add" width="500"/>
    </p>

5. Pilih image telah di unduh  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/51f474b8-23c2-4921-b88f-e66ce9e58890" alt="vbx-choose" width="500"/>
    </p>

6. Hidupkan virtual machine  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/7681a05e-6bb3-461e-9832-7674d5ea2d3d" alt="vm-start" width="500"/>
    </p>

7. Boot Up  
pilih opsi paling pertama dan tekan [**ENTER**]  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/5d016c45-a049-4199-bd90-4925a0f35b04" alt="vm-boot" width="500"/>
    </p>

8. Login  
gunakan kredensial default untuk prebuilt Kali `username: kali; password: kali`  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/09fc3215-adbe-410f-a125-6bb417d32b6a" alt="vm-login" width="500"/>
    </p>

9. Done  
you're a hacker now ... ?
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/34a5525b-c9b4-4ed2-b12c-680fac111bcc" alt="vm-done" width="500"/>
    </p>

#### VMWare
1. Install Hypervisor
unduh [VMWare](https://www.vmware.com/go/getplayer-win) hypervisor dan ikuti langkah instalasinya

2. Unduh image
unduh [prebuild image](https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-vmware-amd64.7z) dari kali linux dan extract zipnya. 
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/07e713b5-ebcb-4a84-9e4c-62cfe012f903" alt="vmw-donlot" width="600"/>
    </p> 

3. Buka VMWare  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/bea4c412-289d-4194-8e68-859ed98377de" alt="vmw-open" width="500"/>
    </p>

4. Tambahkan virtual machine  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/abc4fbd0-79e8-418d-a967-a726dd7d99e3" alt="vmw-add" width="500"/>
    </p>

5. Pilih image yang telah di unduh  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/058bf736-65ac-47be-821c-2791f63720c0" alt="vmw-choose" width="500"/>
    </p>

6. Hidupkan virtual machine 
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/7681a05e-6bb3-461e-9832-7674d5ea2d3d" alt="vm-start" width="500"/>
    </p> 

7. Boot Up  
pilih opsi paling pertama dan tekan **ENTER**  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/5d016c45-a049-4199-bd90-4925a0f35b04" alt="vm-boot" width="500"/>
    </p>

8. Login  
gunakan kredensial default untuk prebuilt Kali `username: kali; password: kali`  
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/09fc3215-adbe-410f-a125-6bb417d32b6a" alt="vm-login" width="500"/>
    </p>

9. Done  
you're a hacker now ... ?
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/34a5525b-c9b4-4ed2-b12c-680fac111bcc" alt="vm-done" width="500"/>
    </p>

## Burpsuite 
Burp Suite adalah web proxy yang bertindak sebagai perantara antara aplikasi web target dan server web. Burp Suite lahir dari pola pikir DAST (Dynamic application security testing) yang mengutilisasi teknologi web proxy. 

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/37104faf-f86c-497c-b10a-babbbe7756ac" alt="burp-1" width="500"/>
</p>

Dalam kasus Burp Suite, web proxy adalah sebuah perangkat lunak yang mencegat semua lalu lintas HTTP client dan web server. Burp Suite bahkan akan melakukan hal ini untuk lalu lintas HTTPS (terenkripsi).

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/ee51bafa-3918-45c4-b5c7-2f1497c78848" alt="burp-2" width="500"/>
</p>

Di sini, Burp Suite akan menangkap Permintaan HTTP yang sedang berlangsung, dengan menggunakan pendekatan web proxy, pentester dapat mengubah respons yang dikirim ke server oleh browser, membuka  peluang untuk mengeksplorasi kerentanan.

silahkan unduh Burp Suite Community di [sini](https://portswigger.net/burp/releases/professional-community-2024-2-1-5?requestededition=community&requestedplatform=) dan ikuti langkah instalasinya.

lalu jalankan Burp Suite, Gunakan **Temporary Project** dan click [**Next**]
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/cb5b501e-8475-4d06-ac0d-61704679c57b" alt="burp-start" width="500"/>
</p>

pilih **Use Burp Default** dan click [**Start Burp**]
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/5fca5ab0-b5f4-429c-85ee-aa9cc607c570" alt="burp-defaults" width="500"/>
</p>

berikut adalah tampilan dashboard Burp Suite yang telah berhasil di install.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/0bb7e1d6-16d5-48c6-a11c-8eaaaa918680" alt="burp-dashboard" width="500"/>
</p>

### FoxyProxy
agar memudahkan web browser dalam switch antara menggunakan web proxy atau tidak kita akan menginstall extension yang memudahkan hidup kita.

1. Tambahkan ekstensi [foxyproxy](https://getfoxyproxy.org/) pada [chrome](https://chromewebstore.google.com/detail/foxyproxy/gcknhkkoolaabfmlnjonogaaifnjlfnp) atau [firefox](https://addons.mozilla.org/id/firefox/addon/foxyproxy-standard/) browser pilihan.

2. Berikut tampilan ekstensi foxyproxy apabila telah berhasil ditambahkan, lalu tekan [**Options**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/c7251e50-9492-4813-a5e1-8e51aa1f0f2d" alt="chrom-ext" width="400"/>
    </p>

3. Click [**add**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/ebd46be0-1535-4831-90da-3596922c172e" alt="chrom-ext" width="800"/>
    </p>

4. Isikan **Title** *(bebas)*, dan **Hostname** `127.0.0.1` serta **Port** `8080` yang merupakan port listening default dari BurpSuite. Lalu click [**save**].
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/04733cfd-a2c8-479d-a962-158e16338e1a" alt="chrom-ext" width="700"/>
    </p>

5. Pada ekstensi FoxyProxy, click pada **Title** yang telah dibuat pada langkah sebelumnya. Hal ini akan membuat seluruh permintaan yang Browser akan lakukan dialihkan kepada BurpSuite.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/14c2189a-d8d5-462d-b7d8-97ba25b47089" alt="chrom-ext" width="400"/>
    </p>

6. Disable FoxyProxy apabila anda tidak ingin menggunakan proxy. 
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/007141c2-4a4f-4ebc-abe0-14b97d5a7e90" alt="chrom-ext" width="400"/>
    </p>

### CA Certificate Configuration

Sebelum kita dapat menggunakan BurpSuite, kita harus menginstall Certificate agar browser mempercayai web proxy yang kita gunakan. Ikuti langkah dibawah ini dengan BurpSuite dijalankan.

Sebelum terjun kepada spesifik dari Browser, mari kita dapatkan CA Certificate dengan mengikut langkah-langkah berikut:
1. Pastikan Burp Suite telah berjalan dan Browser telah terkonfigurasi untuk menggunakan web proxy
2. Kunjungi http://burpsuite
3. click [**CA Certificate**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/7b7bc856-a8cb-4d86-a696-882d0ef62a88" alt="chrom-ext" width="700"/>
    </p>
4. Catat dan ingat lokasi dari Certificate yang telah di unduh
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/11839c98-47ed-4f44-b7b4-b384e11b5ac1" alt="chrom-ext" width="450"/>
    </p>

#### Firefox

1. Buka pada Hamburger menu di ujung kanan atas bukan `Settings` -> `Privacy and Security`.
2. Scroll hingga Bagian `Certificates` lalu click [**View certificates**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/d0876de7-c773-4750-8419-987d982ac65d" alt="chrom-ext" width="450"/>
    </p>
4. Pada Tab `Authorities` click [**Import**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/89033af9-b63b-4873-94cd-96e7efb415e8" alt="chrom-ext" width="450"/>
    </p>
5. Pastikan **Trust this CA to identify websites** telah tercentang. Click [**Ok**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/d174a75e-afb1-4ad4-bdbc-1ae880dd6d33" alt="chrom-ext" width="450"/>
    </p>

#### Chrome
1. Buka `Customize` (Hamburger menu) -> `Settings` -> `Privacy and security` -> `Security`  
2. Click [**Manage certificates**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/2fa8b9dd-77f8-458e-8afb-afeec598c816" alt="chrom-ext" width="600"/>
    </p>
3. Click [**Import**] dan pilih lokasi Certificate yang telah didapatkan sebelumnya. Click [**Next**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/7f27af72-f7b8-44b4-9a16-fdd428b0aa5f" alt="chrom-ext" width="500"/>
    </p>
4. Ubah **Certificate Store** menjadi **Trusted Root Certification Authorities**. Click [**Next**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/91c79ac9-5ccf-4272-87cf-0fe3f5c8a1f2" alt="chrom-ext" width="500"/>
    </p>
5. Click [**Finish**]
6. Apabila terdapat Warning seperti berikut, Click [**Yes**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/ba81b0e6-87c8-4fc5-91cb-5d461ff3c64e" alt="chrom-ext" width="300"/>
    </p>

### Intercepting Requests
menggunakan BurpSuite sebagai proxy, kita dapat melakukan intercept dan melihat dan memanipulasi isi dari request dan response aplikasi web. 

Pada Tab **proxy**, terdapat button intercept yang dapat mengaktifkan dan menonaktifkan fitur tersebut. Silahkan pastikan bahwa fitur tersebut telah diaktifkan sehingga bertuliskan [**Intercept is on**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/7c9695f9-907d-40ee-825e-f197388ebf38" alt="chrom-ext" width="700"/>
    </p>

selanjutnya kita melakukan dua hal, [**Forward**] ataupun [**Drop**]. [**Forward**] akan meneruskan request kepada web server yang dituju, dan response juga akan diterima oleh BurpSuite. sedangkan [**Drop**] akan membatalkan request yang semula sehingga web server tidak akan pernah menerima request dan juga aplikasi web tidak akan pernah mendapatkan responsenya kembali.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/9306635e-23dc-45ba-ac0a-c2e14b033da6" alt="chrom-ext" width="1200"/>
    </p>

### Repeating Requests
Repeating Request memungkinkan kita untuk mengirim kembali request yang sebelumnya pernah dikirim melalui BurpSuite. Pada Tab [**Proxy**], bukalah Subtab [**HTTP History**], disini kita dapat melihat seluruh request dan response yang dilalui oleh BurpSuite termasuk yang tidak kita intercept.
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/ae0dccad-199c-470f-822c-1773d2747bcb" alt="chrom-ext" width="1200"/>
    </p>

Pilihlah salah satu request yang ingin dikirim kan ulang, click mouse kanan dan pilih [**Send to Repeater**]
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/df467cd0-cc18-402e-8764-d8c82c9b5b1c" alt="chrom-ext" width="700"/>
    </p>

Lalu buka Tab Repeater dan dapat menekan button [**Send**] untuk mengirimkan request tersebut. Kita juga dapat merubah request yang ada dalam Tab ini dan request yang dikirimkan akan menyesuaikan dengan perubahan yang telah dilakukan. 
    <p align="center">
        <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/c1880418-90c2-4848-8655-bb6e8c09ec5f" alt="chrom-ext" width="1200"/>
    </p>

### Fuzzing Request with Intruder
Intruder adalah utilitas fuzzing terdapat dalam Burp Suite. Untuk mengirim request ke Intruder, klik kanan pada request lalu pilih [**Send to Intruder**]. 
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/733a703b-e96c-4db7-af89-9435caa9e997" alt="chrom-ext" width="1000"/>
</p>

Lalu di Tab Intruder, kita harus menentukan field atau parameter yang akan dilakukan fuzzing. Highlight value yang ada pada field atau parameter lalu tekan button [**Add**]. 
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/097a7416-d6e9-4f7b-bd5e-017f6856c1e5" alt="chrom-ext" width="1000"/>
</p>

Pada screenshot dibawah dapat dilihan bahwa request akan melakukan sebuah login. terlihat pada request tersebut mengandung 3 query parameter `username`, `password` dan `Login`. Disini kita akan mencoba melakukan brute force untuk dapat login, sehingga kita akan menspesifikasikan value `username` dan `password` sebagai sesuatu yang akan kita fuzzing, dan terlihat bahwa dua value tersebut telah di highlight menjadi warna ungu.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/49154e2e-c55a-4e69-a33e-d28cf4878d47" alt="chrom-ext" width="1000"/>
</p>

Selanjutnya itu kita menentukan tipe serangan yang ingin dilakukan. Terdapat 4 tipe serangan:
1. Sniper
2. Battering ram
3. Pitchfork
4. Cluster Bomb 

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/629c8aa8-a321-4010-a642-5cb8ebc180eb" alt="chrom-ext" width="1000"/>
</p>

Untuk lebih detail mengenai attack types dapat dibaca [disini](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types)

setelah itu kita akan menentukan payload atau wordlist yang akan dipakai untuk melakukan fuzzing. Untuk itu buka Subtab [**Payload**]
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/21ab653a-b82d-4bdb-8a5a-891eb730eb66" alt="chrom-ext" width="500"/>
</p>

**Payload Set** adalah banyaknya posisi, field atau parameter unique yang masing-masing akan memiliki payload yang berbeda ketika fuzzing dilakukan dan ditentukan oleh Attack Types dan banyaknya field yang di highlight pada tahap sebelumnya.

**Payload Type** 
Payload type adalah jenis tipe data yang akan dijadikan sebagai, payload. Umumnya ada 2 yaitu `Number` dan `Simple List`
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/ff1f4e13-3d3e-4155-a635-8963be82f0f2" alt="chrom-ext" width="500"/>
</p>

Pada tipe payload `Number` kita dapat menspesifikasikan untuk nilai awal dan akhir serta step fuzzing numeric tersebut. mirip seperti `range(start, end, step)` yang ada python. Pada contoh dibawah ini saya memulai dari 0 hingga 10 dengan step 2 sehingga ketika serangan diluncurkan, Intruder akan fuzzing dengan nilai-nilai 0, 2, 4, 6, 8, 10. Kasus ini cocok apabila terdapat `id` yang bersifat incremental disebuah request yang dilakukan seperti `http://vulnerable.com/user/:id`
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/434bfc7f-fd09-4525-a8c0-7eb2b2ea6615" alt="chrom-ext" width="500"/>
</p>

Pada tipe payload `Simple List` kita dapat mengisi payload dengan kumpulan string atau value tebakan secara sistematis. Untuk menambahkan value kedalam list kita dapat mengetikkan value tersebut pada form yang terletak disamping button [**Add**] lalu menekan button tersebut. Atau juga dapat menggunakan sebuah file dengan menekan button [**Load**]   
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/43822f82-71c9-4d27-bd97-21dff7db5498" alt="chrom-ext" width="500"/>
</p>

Penjelasan lebih detail untuk tipe2 lainnya dapat dibaca [disini](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)

Apabila semua sudah sedia, maka kita dapat memulai serangan dengan click [**Start Attack**] pada ujung kanan atas. Lalu serangan akan dimulai
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/96c9ae17-aad3-45b5-a919-3a2f27b3c8e7" alt="chrom-ext" width="1000"/>
</p>

### Further Materials
video berikut oleh [CryptoCat](https://github.com/Crypto-Cat/) sangat direkomendasikan apabila ingin mengulang materi atau mempelajari lebih lanjut dasar-dasar dari Burp Suite.  

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/24dUQ1LvopE/0.jpg)](https://www.youtube.com/watch?v=24dUQ1LvopE)

## Common Web Attacks
The Open Web Application Security Project, atau OWASP, adalah sebuah organisasi nirlaba internasional yang didedikasikan untuk keamanan aplikasi web. Salah satu prinsip OWASP adalah bahwa semua materi mereka tersedia secara bebas dan mudah diakses yang termasuk dokumentasi, peralatan, video, dan forum. Salah satu proyek mereka yang paling terkenal adalah OWASP Top 10.

[OWASP Top 10](https://owasp.org/www-project-top-ten/) adalah dokumen standar untuk pengembang dan keamanan aplikasi web. Dokumen ini mewakili konsensus yang luas tentang risiko keamanan yang paling kritis pada aplikasi web. Beberapa dari list tersebut akan menjadi fokus kita dalam modul-modul kedepannya yang lebih praktikal.

Berikut adalah list untuk trend celah keamanan pada aplikasi web serta perubahan yang terjadi antar tahun 2017 hingga 2021.

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/64db61a7-1b7f-4e74-8d66-725739baa50f" alt="burp-1" width="800"/>
</p>

#### 1. Broken Access Control
Access control adalah sistem yang mengatur akses pengguna agar mereka tidak dapat melakukan hal-hal di luar izin yang dimilikinya. Kegagalan dalam sistem ini biasanya mengakibatkan bocornya informasi yang tidak diizinkan, perubahan data, atau penghapusan data secara tidak sah, atau bahkan melakukan fungsi bisnis di luar batas wewenang pengguna tersebut.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/648bfdab-6e3b-4c68-bab0-8870044958b2" alt="burp-1" width="600"/>
</p>

#### 2. Cryptographic Failures 
Kegagalan kriptografi adalah ketika penyerang sering menargetkan data sensitif, seperti kata sandi, nomor kartu kredit, dan informasi pribadi, ketika Anda tidak melindunginya dengan benar. Ini adalah akar penyebab tereksposnya data sensitif yang tidak dilindungi dengan baik.

#### 3. Injection
Serangan injeksi terjadi ketika penyerang mengeksploitasi kerentanan pada aplikasi web yang menerima data yang tidak dipercaya. Jenis yang termasuk SQL Injections dan Command Injection. Kategori ini sekarang juga mencakup Cross Site Scripting (XSS). Dengan memasukkan kode berbahaya ke dalam kolom input, penyerang dapat menjalankan perintah yang tidak sah, mengakses basis data yang sensitif, dan berpotensi mendapatkan kendali atas sistem.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/9fec20d8-d5d6-43f1-8ead-4d5be57b7dee" alt="burp-1" width="600"/>
</p>

#### 4. Insecure Design
Insecure Design adalah kategori baru yang berfokus pada kerentanan desain dan kontrol yang tidak efektif dibandingkan dengan implementasi yang lemah atau cacat. Menciptakan desain yang aman dan siklus pengembangan perangkat lunak yang aman membutuhkan kombinasi budaya, metodologi, dan alat. Pelatihan pengembang dan pemodelan ancaman yang kuat tentang pola desain yang aman harus diterapkan untuk mengurangi risiko desain yang tidak aman yang menciptakan kerentanan kritis.

#### 5. Security Misconfiguration
Pentingnya menyadari bahwa menggunakan konfigurasi standar secara otomatis tidak menjamin keamanan perangkat lunak. kesalahan konfigurasi keamanan seperti izin yang terlalu luas, nilai default yang tidak aman yang tidak diubah, atau pesan kesalahan yang terlalu terbuka dapat memberikan jalur yang mudah bagi penyerang untuk membobol aplikasi.

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/d547a311-009e-4305-9abf-c54c916e84d2" alt="burp-1" width="600"/>
</p>

#### 6. Vulnerable and Outdated Components
Aplikasi modern dibangun dengan menggunakan library, framework, package ataupun module third party yang umumnya bersifat open source. Seperti yang diharapkan dari perangkat lunak apa pun, kerentanan pada library dan komponen akan secara rutin ditemukan, diperbaiki, dan versi baru dirilis. Tantangan untuk mengidentifikasi semua komponen yang digunakan, melacak status kerentanannya, dan secara rutin membangun kembali dan menguji perangkat lunak yang digunakan adalah hal yang sangat penting. Jika salah satu komponen tersebut rentan, bisa terjadi pencurian data atau pengambilalihan server. Jika aplikasi menggunakan komponen yang diketahui memiliki kerentanan, ini dapat memicu serangan yang menyebabkan kerugian.

#### 7. Identification and Authentication Failures
Mengidentifikasi dan mengesahkan pengguna adalah praktik keamanan yang mendasar. Kelemahan dalam cara aplikasi mengizinkan akses atau mengidentifikasi pengguna adalah kerentanan yang kritis. Sering kali, implementasi fungsi aplikasi terkait otentikasi dan manajemen sesi tidak dilakukan dengan benar. Hal ini membuka peluang bagi penyerang untuk meretas kata sandi, kunci, atau token sesi, atau untuk memanfaatkan kerentanan implementasi lainnya guna meniru atau menggunakan identitas pengguna lain secara sementara atau permanen.

#### 8. Software and Data Integrity Failures
Software and Data Integrity Failures berkaitan dengan kode dan infrastruktur yang lemah sehingga menerima kode yang tidak memiliki integritas yang seharusnya. Contohnya adalah ketika sebuah aplikasi bergantung pada plugin, library, atau modul dari sumber yang tidak tepercaya, Pipeline CI/CD yang tidak aman, kode berbahaya, atau kompromi sistem. Terakhir, banyak aplikasi sekarang menyertakan fungsionalitas pembaruan otomatis, di mana pembaruan diunduh tanpa verifikasi integritas yang memadai dan diterapkan pada aplikasi yang sebelumnya dipercaya. Penyerang berpotensi mengunggah pembaruan mereka sendiri untuk didistribusikan dan dijalankan pada semua instalasi. Contoh lainnya adalah ketika objek atau data dikodekan atau diserialisasikan ke dalam struktur yang dapat dilihat dan dimodifikasi oleh penyerang yang rentan terhadap deserialisasi yang tidak aman.
<p align="center">
    <img src="https://media.discordapp.net/attachments/1073613218817245285/1224687806840967208/GKHKbNqW4AAVaGP.png?ex=6630db66&is=661e6666&hm=7f24c22bb579ff344aa88979d7ca33792aeea9ccc8361a3ed5b18a3526f545fc&=&format=webp&quality=lossless&width=345&height=437" alt="burp-1" width="300"/>
</p>

#### 9. Security Logging and Monitoring Failures
Security Logging and Monitoring penting untuk memiliki pencatatan dan pemantauan yang memadai dalam mendeteksi bahaya lebih awal, dengan harapan dapat membatasi kerusakan, dan dalam forensik insiden untuk menentukan ruang lingkup insiden. Hanya dengan menghasilkan data saja jelas tidak cukup, organisasi harus memiliki proses pengumpulan, penyimpanan, peringatan, dan eskalasi yang memadai. Organisasi juga harus memverifikasi bahwa proses-proses ini bekerja dengan benar.

#### 10. Server-Side Request Forgery (SSRF)
SSRF terjadi setiap kali aplikasi web mengirim permintaan kepada sumber resource lainnya tanpa memvalidasi URL yang disediakan pengguna. Hal ini memungkinkan penyerang untuk memaksa aplikasi mengirim permintaan yang dibuat ke tujuan yang tidak diharapkan, bahkan ketika dilindungi oleh firewall, VPN, atau jenis access control lainnya. Peningkatan aplikasi web modern berkaitan erat dengan pengambilan resouce pada sumber lainnya menjadi hal yang makin umum akibatnya, kejadian SSRF meningkat. Selain itu, tingkat keparahan SSRF menjadi lebih tinggi karena layanan cloud dan kompleksitas arsitektur.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/131709f5-4031-450a-91e2-f838ed6da66b" alt="burp-1" width="400"/>
</p>

untuk penjelasan lebih detail mengenai OWASP TOP-10 dapat diakses pada link [ini](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) . 

## Password Cracking

### Introduction
Anggaplah ada aplikasi web yang memiliki fitur login, di mana aplikasi tersebut harus menyimpan kredensial pengguna seperti email dan password di dalam suatu database.

Jika pada satu saat, ketika database tersebut mungkin terancam dan datanya dapat diperoleh oleh aktor jahat. Jika password disimpan dalam bentuk _plaintext_, maka informasi sensitif yang dipercayakan pengguna kepada Anda: password mereka, yang mungkin saja digunakan juga dalam aplikasi lainnya.

Maka dari itu, kata password biasanya di-hash dengan _one-way hashing function_. Alasan mengapa hash lebih disukai daripada enkripsi adalah karena enkripsi dapat bekerja dua arah, artinya data yang dienkripsi dapat diubah kembali menjadi data aslinya. Namun, hash adalah fungsi satu arah saja, artinya keluaran hash tidak dapat diubah kembali menjadi nilai aslinya. Yang maknanya apabila aktor jahat mendapatkan sebuah password hash, maka ia tidak akan dapat mengembalikannya kedalam bentuk password semulanya. 

<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/71c2cc56-f3db-4e45-89b0-87941e1c4ca2" alt="" width=500>
</p>


Fungsi hash itu ada banyak dengan masing-masing algoritma, kompleksitas dan keamanan yang berbeda. Listnya dapat dilihat dari [wikipedia](https://en.wikipedia.org/wiki/List_of_hash_functions)

Tetapi hash itu tidak sempurna, informasi yang di-hash akan tetap berguna: Karena fungsi hash yang sama akan selalu menghasilkan hash yang sama untuk input yang sama. Aktor jahat dapat mencoba semua meng-hash beberapa kemungkinan password yang mungkin digunakan oleh user dan membandingkan hasil hashnya dengan hash yang ditemukan pada database aplikasi.

Password Cracking adalah jenis serangan siber yang melibatkan proses memulihkan password dari data yang telah disimpan atau dikirim oleh sistem komputer dalam bentuk acak dengan memecahkan (atau berhasil menebak) password yang digunakan untuk melindungi akun-akun sensitif. Umumnya terdapat 2 cara untuk melakukan Password Cracking seperti tabel dibawah ini

| Brute Force Attack | Dictionary Attack | 
| :---: | :---: |
| Mencoba menebak kata sandi dengan mencoba secara sistematis setiap kombinasi karakter yang mungkin | Mencoba menebak kata sandi dengan mencoba secara sistematis setiap kata yang mungkin ada di dalam kamus |
| Lambat dan intensif secara komputasi | Cepat tetapi dibatasi oleh kata-kata dalam kamus |
| Dapat menebak kata sandi dengan panjang berapa pun | Biasanya terbatas pada kata sandi dengan panjang yang masuk akal |

Pada modul ini kita akan melakukan serangan yang berbasis _Dictionary Attack_. Di dalam Kali Linux, terdapat sebuah file yang disebut **rockyou.txt**. File ini sangat besar dan diisi baris per baris dengan password yang bocor dan disebarkan kepada publik yang pernah terjadi ini.

_Dictionary Attack_ akan mencoba meng-hash baris per baris dalam file tersebut (atau kita sebut dengan kamus/wordlist) dan akan membandingkannya dengan hash yang telah dibocorkan. Apabila hashnya sama maka password sebenarnya telah ditemukan.
<p align="center">
    <img src="https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/c62401c8-9dc4-48bd-b739-723c9b944e9d" alt="" width=600>
</p>

terdapat banyak dictionary lain untuk kasus dan kegunaannya masing, diantara lain:
- [SecList](https://github.com/danielmiessler/SecLists)
- [Indonesian Wordlist](https://github.com/geovedi/indonesian-wordlist)
- etc...

### John the Ripper
John adalah command-line tool yang paling mudah digunakan dan ramah pemula untuk password cracking. Asumsikan kita memiliki file `hashes.txt` dengan konten sebagai berikut:
```bash
┌──(kali㉿kali)-[~/Documents/wiki]
└─$ cat hashes.txt 
MisterH:$2y$10$IT4k5kmSGvHSO9d6M/1w0eYiB5Ne9XzArQRFJTGThNiy/yBtkIj12
MyMom:$2a$12$SOn8Pf6z8fO/nVsNbAAequ/P6vLRJJl7gCUEiYBU2iLHn4G/p/Zw2
``` 

cara umum untuk crack password menggunakan john adalah seperti berikut, tanpa menspesifikasikan sebuah wordlist, john akan menggunakan dictionary defaultnya sendiri.
```bash
john <hash_file> 
```

untuk menggunakan dictionary khusus atau custom selain dictionary default john dapat dilakukan sebagai berikut
```bash
john <hash_file> --wordlist=/path/to/wordlist.txt
```

untuk menampilkan password dari hash yang berhasil di crack, dapat menggunakan perintah berikut
```bash
john --show <hash_file>
```

berikut contoh menggunakan file hash yang sebelumnya telah dicontohkan
```bash
┌──(kali㉿kali)-[~/Documents/wiki]
└─$ john hashes.txt --wordlist=/usr/share/wordlists/rockyou.txt
Using default input encoding: UTF-8
Loaded 2 password hashes with 2 different salts (bcrypt [Blowfish 32/64 X3])
Remaining 1 password hash
Cost 1 (iteration count) is 4096 for all loaded hashes
Will run 6 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
spongebob1       (MyMom)     
1g 0:00:00:25 DONE (2024-04-23 13:03) 0.03974g/s 53.65p/s 53.65c/s 53.65C/s winston..eunice
Use the "--show" option to display all of the cracked passwords reliably
Session completed.

┌──(kali㉿kali)-[~/Documents/wiki]
└─$ john --show hashes.txt                                     
MisterH:tequieromucho
MyMom:spongebob1

2 password hashes cracked, 0 left
```

gunakan `john -h` atau `man john` untuk detail lebih lanjut. Atau gunakan cheatsheet dibawah ini untuk kasus-kasus dimana john sering digunakan:

| Command | tldr; |
| :--- | :---- |
| `john path/to/hashes.txt` | Crack password hashes |
| `john --show path/to/hashes.tx`t | Show passwords cracked |
| `john --show --users=user_ids path/to/hashes1.txt path/to/hashes2.txt ...` | Display users' cracked passwords by user identifier from multiple files |
| `john --wordlist=path/to/wordlist.txt path/to/hashes.txt` | Crack password hashes, using a custom wordlist |
| `john --list=formats` | List available hash formats |
| `john --format=md5crypt path/to/hashes.txt` | Crack password hashes, using a specific hash format |
| `john --rules path/to/hashes.txt` | Crack password hashes, enabling word mangling rules |
| `john --restore=path/to/mycrack.rec` | Restore an interrupted cracking session from a state file, e.g. mycrack.rec |

### Hashcat
Hashcat adalah alternatif lain untuk tool cracking password. Hashcat sendiri menawarkan fitur yang lebih advanced dan mungkin saja tidak ramah untuk pemula. 

cara umum untuk crack password menggunakan Hashcat adalah seperti berikut
```bash
hashcat -a <attack mode> -m <hash type> <hash file> <wordlist>
```

`attack mode` adalah jenis serangan yang akan dipakai.
| # | Mode |
| :--: | :-- |
| 0 | Straight |
| 1 | Combination |
| 3 | Brute-force |
| 6 | Hybrid Wordlist + Mask |
| 7 | Hybrid Mask + Wordlist |
| 9 | Association |

`hash type` adalah jenis hash yang dicoba untuk di crack. tanpa menspesifikan hash type, Hashcat akan mencoba menentukan tipe hash secara otomatis, namun hal ini tidak akan selalu berhasil. hash type serta contohnya hashnya dapat dilihat pada [hashcat examples](https://hashcat.net/wiki/doku.php?id=example_hashes).

Dalam contoh ini kita akan menggunakan jenis hash tipe NetNTLMv2 yang dipakai oleh Windows dan Active Directory.
```
┌──(kali㉿kali)-[~/Documents/wiki]
└─$ cat NetNTLMv2.txt   
Administrator::WIN-487IMQOIA8E:997b18cc61099ba2:3CC46296B0CCFC7A231D918AE1DAE521:0101000000000000B09B51939BA6D40140C54ED46AD58E890000000002000E004E004F004D00410054004300480001000A0053004D0042003100320004000A0053004D0042003100320003000A0053004D0042003100320005000A0053004D0042003100320008003000300000000000000000000000003000004289286EDA193B087E214F3E16E2BE88FEC5D9FF73197456C9A6861FF5B5D3330000000000000000
```

Berikut contoh penggunaan untuk hashcat untuk crash password diatas:
```bash
┌──(kali㉿kali)-[~/Documents/wiki]
└─$ hashcat -a 0 -m 5600 NetNTLMv2.txt /usr/share/wordlists/rockyou.txt 
hashcat (v6.2.6) starting

OpenCL API (OpenCL 3.0 PoCL 3.1+debian  Linux, None+Asserts, RELOC, SPIR, LLVM 15.0.6, SLEEF, DISTRO, POCL_DEBUG) - Platform #1 [The pocl project]
==================================================================================================================================================
* Device #1: pthread-sandybridge-AMD Ryzen 5 5600H with Radeon Graphics, 5613/11290 MB (2048 MB allocatable), 6MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Temperature abort trigger set to 90c

Host memory required for this attack: 1 MB

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344385
* Bytes.....: 139921507
* Keyspace..: 14344385

ADMINISTRATOR::WIN-487IMQOIA8E:997b18cc61099ba2:3cc46296b0ccfc7a231d918ae1dae521:0101000000000000b09b51939ba6d40140c54ed46ad58e890000000002000e004e004f004d00410054004300480001000a0053004d0042003100320004000a0053004d0042003100320003000a0053004d0042003100320005000a0053004d0042003100320008003000300000000000000000000000003000004289286eda193b087e214f3e16e2be88fec5d9ff73197456c9a6861ff5b5d3330000000000000000:P@ssword
                                                          
Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 5600 (NetNTLMv2)
Hash.Target......: ADMINISTRATOR::WIN-487IMQOIA8E:997b18cc61099ba2:3cc...000000
Time.Started.....: Tue Apr 23 13:24:28 2024 (1 sec)
Time.Estimated...: Tue Apr 23 13:24:29 2024 (0 secs)
Kernel.Feature...: Pure Kernel
Guess.Base.......: File (/usr/share/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#1.........:  1686.5 kH/s (2.33ms) @ Accel:1024 Loops:1 Thr:1 Vec:8
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 79872/14344385 (0.56%)
Rejected.........: 0/79872 (0.00%)
Restore.Point....: 73728/14344385 (0.51%)
Restore.Sub.#1...: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#1....: compu -> Bulldog
Hardware.Mon.#1..: Util: 21%

Started: Tue Apr 23 13:24:28 2024
Stopped: Tue Apr 23 13:24:31 2024
```

gunakan `hashcat -h` atau `man hashcat` untuk detail lebih lanjut. Atau gunakan cheatsheet dibawah ini untuk kasus-kasus dimana hashcat sering digunakan:

| Command | tldr; |
| :--- | :---- |
| `hashcat --hash-type hash_type_id --attack-mode 3 hash_value` | Perform a brute-force attack (mode 3) with the default hashcat mask |
| `hashcat --hash-type hash_type_id --attack-mode 3 hash_value "?d?d?d?d"` | Perform a brute-force attack (mode 3) with a known pattern of 4 digits|
| `hashcat --hash-type hash_type_id --attack-mode 3 --increment hash_value "?a?a?a?a?a?a?a?a"` | Perform a brute-force attack (mode 3) using at most 8 of all printable ASCII characters |
| `hashcat --hash-type hash_type_id --attack-mode 0 hash_value /usr/share/wordlists/rockyou.txt` | Perform a dictionary attack (mode 0) using the RockYou wordlist of a Kali Linux box |
| `hashcat --hash-type hash_type_id --attack-mode 0 --rules-file /usr/share/hashcat/rules/best64.rule hash_value /usr/share/wordlists/rockyou.txt` | Perform a rule-based dictionary attack (mode 0) using the RockYou wordlist mutated with common password variations |
| `hashcat --hash-type hash_type_id --attack-mode 1 hash_value /path/to/dictionary1.txt /path/to/dictionary2.txt` | Perform a combination attack (mode 1) using the concatenation of words from two different custom dictionaries |
| `hashcat --show hash_value` | Show result of an already cracked hash |
| `hashcat --example-hashes` | Show all example hashes | 

## Referensi
- https://portswigger.net/burp/application-security-testing/dast
- https://www.hackingarticles.in/burp-suite-for-pentester-configuring-proxy/
- https://www.kali.org/get-kali/#kali-platforms
- https://www.kali.org/tools/
- https://www.kali.org/docs/wsl/wsl-preparations/
- https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate
- https://owasp.org/www-project-top-ten/