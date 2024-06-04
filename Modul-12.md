# SSRF dan XXE

## Disclaimer ⚠
Peringatan: Segala bentuk serangan SSRF atau XXE tanpa izin pada pemilik layanan/sistem dapat dikenakan sanksi pidana yang serius. Segala informasi yang dipaparkan di sini hanya untuk tujuan pembelajaran dan tidak boleh digunakan untuk aktivitas ilegal.

## Introduction to SSRF
Server Side Request Forgery (SSRF) adalah *web security vulnerability* yang memungkinkan *attacker* dapat memanipulasi *server* korban untuk melakukan *request* ke lokasi yang tidak diinginkan. Dalam kasus umum, *attacker* dapat memanipulasi *server* korban untuk melakukan *request* terhadap sistem atau layanan yang bersifat internal.

<p align="center">
  <img src="https://portswigger.net/web-security/images/server-side%20request%20forgery.svg">
</p>

## Impact of SSRF
Serangan SSRF yang berhasil biasanya dapat menyebabkan *unauthorized access* terhadap layanan atau data milik suatu perusahaan atau organisasi. Eksploitasi serangan SSRF yang dapat membuat *attacker* melakukan *request* terhadap sistem *third-party* eksternal dapat mengakibatkan serangan lanjutan yang berbahaya. Serangan tersebut terlihat seolah-olah berasal dari organisasi pemilik aplikasi yang rentan.

## Common SSRF attacks
### SSRF attacks against the server
Dalam serangan SSRF terhadap server, *attacker* menyebabkan aplikasi membuat *HTTP request* ke server yang menghosting aplikasi tersebut, melalui *network interface* *loopback*-nya.

Contohnya, terdapat aplikasi *shopping* yang mempunyai fitur untuk menampilkan jumlah stok barang dari suatu toko. Untuk menyediakan informasi tersebut, aplikasi perlu melakukan *request* ke berbagai *REST API backend*. Ini dilakukan dengan mengirimkan URL ke *API endpoint* yang relevan melalui *HTTP request* dari frontend. Ketika seorang *user* melihat stok untuk suatu barang, browser mereka membuat *HTTP request* sebagai berikut:
```
POST /product/stock HTTP/1.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 118

stockApi=http://stock.weliketoshop.net:8080/product/stock/check%3FproductId%3D6%26storeId%3D1
```
Ini menyebabkan server membuat *request* ke URL yang ditentukan, mengambil status stok, dan mengembalikannya ke *user*.

Dalam contoh ini, *attacker* dapat memodifikasi *request* URL ke *internal service*:
```
POST /product/stock HTTP/1.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 118

stockApi=http://localhost/admin
```
*Server* kemudian melakukan *request* ke `/admin` dan mengembalikan `response` ke user.

*Attacker* dapat mengunjungi `/admin` URL, tetapi fungsi administrator umumnya hanya dapat diakses oleh `authenticated users`. Artinya, *attacker* tidak mendapatkan informasi yang menarik. Namun, jika *request* terhadap `/admin` berasal dari local machine, maka autentikasi tidak diperlukan karena *request* tersebut berasal dari lokasi yang terpecaya.

### SSRF attacks against other back-end systems
Dalam beberapa kasus, server aplikasi dapat berinteraksi dengan sistem back-end yang tidak dapat dijangkau langsung oleh *user*. Sistem-sistem ini sering kali memiliki alamat *IP private* yang tidak dapat dijangkau menggunakan internet. Sistem back-end biasanya dilindungi oleh topologi jaringan, sehingga sering kali memiliki keamanan yang lebih lemah. Dalam banyak kasus, sistem internal back-end memiliki fungsi sensitif yang dapat diakses tanpa autentikasi oleh siapa saja yang dapat berinteraksi dengan sistem tersebut.

```
POST /product/stock HTTP/1.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 118

stockApi=http://192.168.0.68/admin
```
Server kemudian akan melakukan *request* ke URL *back-end* yang ditentukan dan mengembalikannya kepada *attacker*.

## SSRF Mitigation
- Terapkan filter dan validasi semua data input yang berasal dari user.
- Terapkan metode *whitelist* URL *scheme*, *port*, dan destinasi.

## Introduction to XXE
XML External Entity Injection (also known as XXE) adalah *web security vulnerability* yang memungkinkan *attacker* untuk memanipulasi pemrosesan data XML pada aplikasi. Hal ini juga dapat memungkinkan *attacker* untuk melihat file di dalam sistem dan berinteraksi dengan sistem internal atau eksternal yang dapat diakses oleh aplikasi itu sendiri.

Dalam beberapa situasi, *attacker* dapat meningkatkan dampak serangan XXE dengan memanfaatkan kerentanan XXE untuk melakukan SSRF.

<p align="center">
  <img src="https://portswigger.net/web-security/images/xxe-injection.svg">
</p>

## How do XXE vulnerabilities arise?
Beberapa aplikasi menggunakan format XML untuk mentransmisikan data antara browser dan server. Aplikasi yang melakukan hal ini umumnya menggunakan *standard library* atau *API platform* untuk memproses data XML di server. XXE muncul karena XML yang mengandung berbagai fitur yang berpotensi berbahaya, dan parser standar mendukung fitur-fitur ini meskipun biasanya tidak digunakan oleh aplikasi.

XML External Entity adalah jenis entity XML khusus yang nilai-nilainya dimuat dari external DTD. External Entity sangat menarik dari perspektif keamanan karena hal tersebut memungkinkan sebuah entitas didefinisikan berdasarkan isi dari *file path* atau URL.

## Exploiting XXE
XXE dapat dieksploitasi untuk berbagai hal:

### Retrieve Files
Untuk mengeksploitasi XXE agar dapat mengambil file dari server, kalian dapat melakukan cara seperti berikut. Misalkan, terdapat suatu aplikasi *shopping* yang mempunyai fitur mengecek stok suatu produk dengan mengirimkan data XML seperti berikut:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck><productId>381</productId></stockCheck>
```
Jika aplikasi tidak menerapkan keamanan apapun terhadap serangan XXE, kalian dapat mengambil isi file `/etc/passwd` dengan mengirimkan payload berikut:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck><productId>&xxe;</productId></stockCheck>
```
Payload di atas mendefinisikan external entity `&xxe;` yang nilainya adalah isi dari file `/etc/passwd` dan menggunakan entity tersebut dalam nilai `productId`. Hal ini akan menyebabkan aplikasi menyertakan isi dari file tersebut:
```
Invalid product ID: root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

### Perform SSRF
Selain untuk mengambil isi dari file, cara lainnya adalah dengan melakukan SSRF. Untuk mengeksploitasi kerentanan XXE guna melakukan SSRF, perlu mendefinisikan external entity XML menggunakan URL yang ditargetkan dan menggunakan entity yang telah didefinisikan dalam nilai data.

Dalam contoh XXE berikut, external entity akan menyebabkan server membuat *HTTP request* ke sistem internal:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "http://localhost/admin"> ]>
<stockCheck><productId>&xxe;</productId></stockCheck>
```

## XXE Mitigation
- Non-aktifkan fitur parser external entity.
- Gunakan *whitelist based* entity.
- Validasi input XML.