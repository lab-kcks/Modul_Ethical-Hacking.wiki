# Broken Access Control and Business Logic Vulnerability

## Business Logic Vulnerability

### Introduction
Business Logic Vulnerabilities adalah kecacatan dalam desain dan implementasi sebuah aplikasi yang memungkinkan seorang penyerang melakukan tindakan jahat.

> Dalam konteks ini, istilah "business logic" merujuk pada aturan yang menentukan bagaimana aplikasi beroperasi sehingga dikenal juga sebagai "application logic vulnerabilities" atau "kecacatan logika".

Karena jenis kerentanan ini sangat spesifik dan relatif terhadap logika aplikasi suatu aplikasi, sangat sulit untuk mencakup semua jenis kerentanan yang dapat disebabkan karena setiap aplikasi akan berbeda.

Business logic vulnerabilities sering muncul karena tim desain dan developer membuat asumsi yang salah tentang bagaimana pengguna akan berinteraksi dengan aplikasi.

### Impact
Dampaknya bervariasi tergantung pada fungsionalitas yang mengandung kecacatan Business Logic. Tidak ada generalisasi dan bisa merupakan kombinasi dari CIA Triad.

### Prevention
Singkatnya, kunci untuk mencegah Business Logic Vulnerability adalah:

- Pastikan developer dan testers memahami domain yang akan dilayani oleh aplikasi tersebut.
- Hindari membuat asumsi implisit tentang perilaku pengguna atau perilaku bagian lain dari aplikasi.

### External Resources
- https://portswigger.net/web-security/logic-flaws#what-is-the-impact-of-business-logic-vulnerabilities
- https://portswigger.net/web-security/logic-flaws/examples
- Rana Khalil Youtube Playlist:    
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/HLS2-kGHupU/0.jpg)](https://www.youtube.com/watch?v=HLS2-kGHupU&list=PLuyTk2_mYISIbsZEVy7aZmlW2qEhCfWpq)

## Broken Access Control

### Introduction
Access control  adalah penerapan pembatasan pada siapa atau apa yang diizinkan untuk melakukan tindakan atau mengakses sumber daya.

Hal ini beberapa melibatkan komponen, antara lain:
1. Authentication: memverifikasi siapa pengguna tersebut 
2. Authorization: memverifikasi apa yang mereka miliki aksesnya
3. Session Management: mengidentifikasi permintaan menyusul/beruntun dibuat oleh pengguna yang sama.

Karena desain dan manajemen access control adalah masalah yang kompleks dan dinamis, kemungkinan munculnya kesalahan sangat tinggi. Baca lebih lanjut: [Access control security models](https://portswigger.net/web-security/access-control/security-models)

Kerentanan Broken Access Control muncul ketika pengguna dapat bertindak di luar izin atau batasan yang telah ditetapkan untuk mereka.

### Access Control Types
Dari sudut pandang pengguna, Access Control dapat diklasifikasikan menjadi tiga kelompok:

#### A. Vertical Access Control
Vertical access control adalah mekanisme untuk membatasi akses ke fungsionalitas sensitif berdasarkan jenis pengguna.

Sebagai contoh, seorang administrator mungkin dapat memodifikasi atau menghapus ke semua akun pengguna, sementara pengguna biasa tidak memiliki akses ke tindakan-tindakan tersebut.

![image-2](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/46ae916f-0efa-419e-8e4e-e2b2700bfdb5)

#### B. Horizontal Access Control
Horizontal access control adalah mekanisme untuk membatasi akses ke sumber daya hanya kepada pengguna yang secara khusus diizinkan untuk mengakses sumber daya tersebut.

Sebagai contoh, sebuah aplikasi Bank akan memungkinkan seorang pengguna untuk melihat transaksi dan melakukan pembayaran dari akun mereka sendiri, namun tidak dari akun pengguna lainnya.

![image-3](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/fee47387-1a6b-48b7-b251-9f4a4894bb2b)

#### C. Context-Dependent Access Control
Context-dependent access control mechanisms adalah mekanisme untuk membatasi akses ke fungsionalitas dan sumber daya berdasarkan keadaan aplikasi atau interaksi pengguna dengan aplikasi tersebut. Access Control ini umumnya ber-overlap dengan Business Logic karena mencegah pengguna melakukan tindakan dalam urutan yang salah.

### Attack Types
Sama seperti ada tiga jenis Access Control yang berbeda, ada juga tiga jenis broken access control:

#### A. Vertical Privilege Escalation
Vertical privilege escalation terjadi ketika seorang penyerang memperoleh akses ke fungsionalitas yang berhak istimewa yang seharusnya tidak diizinkan bagi mereka (Unprotected functionality).

Salah satu kasusnya adalah mengakses dashboard admin yang umumnya tidak dapat terlihat dari home page pengguna. Namun, pengguna dapat saja mengakses dashboard admin dengan langsung menelusuri URL yang relevan.

- `http://vulnerable.com/admin`
- `http://vulnerable.com/administrator`
- `http://vulnerable.com/web_admin`

Kasus lain adalah fungsi yang menentukan hak akses atau role pengguna di lokasi yang dapat dikendalikan. Lalu, aplikasi membuat keputusan access control berdasarkan nilai yang dikirimkan seperti:
- hidden field
- cookie
- query parameter

![image-1](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/c8a33ed6-e00a-4b0c-8ca8-038a103623d0)

#### B. Horinzontal Privilege Escalation
Horinzontal privilege escalation terjadi ketika seorang penyerang memperoleh akses ke sumber daya yang dimiliki oleh pengguna lain.


Ini juga disebut sebagai Insecure Direct Object Reference (IDOR). Hal ini terjadi ketika sebuah aplikasi memberikan akses langsung ke objek berdasarkan input yang diberikan oleh pengguna.

Jenis pertama dari IDOR adalah yang melakukan referensi pada database object.  

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/b815e750-804e-4c54-93a4-387b0cf8dc7a)

Di sini, `id` digunakan secara langsung sebagai indeks dalam query yang dilakukan pada database. Jika tidak ada kontrol yang diterapkan, seorang penyerang dapat dengan mudah memodifikasi nilai `id`, untuk melihat rekaman-rekaman pelanggan lain.

Jenis kedua dari IDOR adalah yang melakukan referensi pada file statis. Kerentanan IDOR sering muncul ketika sumber daya sensitif terletak dalam file statis pada sistem file server. Seperti:

`http://vulnerable.com/payments/1.png`

Seringkali, a horizontal privilege escalation adapat memunkinkan untuk melakukan Vertical privilege escalation, dengan cara mengompromi pengguna yang memiliki hak akses lebih tinggi.

#### C. Multi-Step Process Bypass
Jenis kerentanan ini terjadi ketika aturan access control diterapkan pada beberapa langkah, tetapi langkah-langkah tersebut diabaikan atau diloncati.

![image-4](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/106898320/aa3da517-f8bb-4785-9a48-37b1896c880f)

### Impact
Sangat beergantung pada jenis kerentanan access control yang ditemukan, beberapa di antaranya dapat mengakibatkan pembocoran informasi sensitif, dapat mengakibatkan akses tidak sah atau bahkan modifikasi atau penghancuran data.

### Prevention
- Jangan hanya mengandalkan penyamaran saja untuk kontrol akses..
- Kecuali sumber daya dimaksudkan untuk diakses secara publik, tolak akses secara default.
- Dimanapun memungkinkan, dedikasikan mekanisme satu aplikasi yang menegakkan kontrol akses untuk aplikasi lainnya.
- Lakukan audit dan pengujian yang teliti terhadap kontrol akses untuk memastikan bahwa mereka berfungsi sesuai dengan yang direncanakan.

### External Resources
- https://portswigger.net/web-security/access-control
- https://medium.com/@insightfulrohit/all-about-broken-access-control-cf6ec98a990b
- https://portswigger.net/web-security/access-control/security-models
- Rana Khalil Youtube Playlist:   
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/_jz5qFWhLcg/0.jpg)](https://www.youtube.com/watch?v=_jz5qFWhLcg&list=PLuyTk2_mYISId4_l9YET7Gv29cHcNguq-)

