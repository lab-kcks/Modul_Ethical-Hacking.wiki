# Writing a Pentest Report
## Overview
Laporan penetration testing berisi *vulnerability* yang ditemukan selama pengujian, memberikan gambaran rinci tentang proses *vulnerability assesment* dan simulasi serangan siber yang dilakukan oleh pentester. Ini membantu dalam mengidentifikasi kelemahan dalam keamanan suatu organisasi atau sistem tertentu, termasuk situs web, aplikasi, jaringan, dan infrastruktur cloud. Namun, agar laporan benar-benar bermanfaat, laporan tidak boleh hanya sekedar daftar temuan vulnerability. Sebaliknya, laporan tersebut harus menyajikan bukti (*proof of concept*) dari setiap langkah dalam proses pengujian, memberikan wawasan mendalam bagi berbagai pembaca dan tujuan.

## Mengapa Reporting penting dalam Pentest?
Laporan pentest adalah hasil akhir dari serangkaian aktivitas yang panjang dan kompleks. Pentesting melibatkan berbagai langkah yang memerlukan pemahaman teknis yang mendalam. Sebagai seorang penetration tester, keterampilan dalam menyusun laporan menjadi sangat penting. Hal ini karena kita harus mampu mengkomunikasikan temuan kita dengan jelas dan ringkas kepada klien yang mungkin tidak memiliki latar belakang teknis yang sama. Dengan laporan yang baik, klien dapat memahami risiko yang dihadapi dan mengambil langkah-langkah yang diperlukan untuk meningkatkan keamanan sistem mereka.

## Format Laporan Pentest
Setiap proses penetration testing akan menjadi suatu proses yang unik karena infrastruktur TI, *security stack*, *source code application*, API, dan vulnerabilty setiap organisasi akan menjadi suatu kombinasi yang unik. Namun, kegunaan laporan tergantung pada kemampuan penulis untuk mengambil informasi unik tersebut dan menyatukannya ke dalam format laporan yang jelas dan ringkas.

Setiap perusahaan memiliki format laporan pentest masing-masing. Tidak ada suatu acuan format yang wajib diikuti. Namun, umumnya laporan pentest yang baik memiliki beberapa komponen berikut:

### Engagement Summary
Engagement Summary dapat menjadi bagian pertama yang ditulis karena hal tersebut merupakan *statement of work* (perjanjian kerjasama). Bagian ini memberikan konteks untuk hasil pentesting di akhir nanti dan seharusnya menjelaskan baik setiap persyaratan atau batasan tambahan yang diperkenalkan dalam proses testing.

Bagian ini harus mencakup:
- Scope, termasuk alamat IP, sistem, aplikasi, pengecualian, dll.
- Jadwal waktu testing, termasuk tanggal dan waktu (jika terbatas) untuk resource tertentu (contoh: hanya menguji aplikasi web antara pukul 22.00 dan 23.00 pada hari kerja).
- Standar yang diterapkan pada pengujian, seperti standar PTES untuk jaringan, OWASP untuk aplikasi.
- Standar kepatuhan yang dipertimbangkan dalam pengujian.

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/68809ff1-1844-45ef-8b90-8347f38dcb02)
![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/287042c2-ad6e-4881-97b7-c23a4d0407a9)


### Executive Summary
*Executive Summary* merupakan bagian terpenting dari laporan pentest. Ini adalah bagian yang akan dibaca terlebih dahulu oleh manajemen eksekutif atau pemangku kepentingan utama. Ringkasan ini harus memberikan gambaran singkat tentang temuan utama, tingkat risiko yang terkait, serta rekomendasi umum untuk peningkatan keamanan.

Executive summary berisi bagian-bagian yang serupa dengan bagian lain dari laporan, tetapi dalam bentuk ringkasan. Dimana memungkinkan, tabel, grafik, dan gambar harus digunakan untuk membantu menyampaikan temuan dengan cepat berdasarkan tingkat keparahan, item untuk segera ditangani, dll.

Executive summary umumnya akan ditempatkan di bagian awal laporan pentest, tetapi ditulis terakhir setelah semua temuan lainnya telah dikompilasi dan disusun. Ini adalah bagian paling kritis dari laporan karena para eksekutif non-teknis kemungkinan besar akan menentukan anggaran untuk perbaikan vulnerability dan kebutuhan pentesting.

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/9a0d0e5b-ce8d-4999-a5e0-12cb3b1fc8fd)
![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/008ffde4-8c1f-4efa-843d-bd3df68a50f6)

### Key Findings/Techinal Findings
Bagian ini adalah bagian terpenting bagi tim teknis, karena itulah ditempatkan sebagai bagian utama kedua dari laporan.

Untuk setiap vulnerability yang berhasil diidentifikasi, pentester akan membuat laporan mengenenai vulnerability tersebut. Semua vulnerability akan dicantumkan dan dijelaskan secara rinci dalam bagian ini, dengan informasi tambahan yang menjelaskan:
- Vulnerability Name
- Affected resource
- Impact
- Proof of Concept (POC), atau penjelasan tentang bagaimana kerentanan tersebut dapat dieksploitasi.
- Risk secara keseluruhan berdasarkan sifat kerentanan, kemudahan eksploitasi, kemungkinan eksploitasi, dan dampak terhadap bisnis secara keseluruhan.
- Recommendation.

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/ea960722-2a07-4eca-82e9-f0df5ea9b518)

### Full Pentest Results
Bagian ini mencakup semua detail untuk semua pengujian yang dilakukan. Alih-alih berfokus pada kerentanan, bagian ini akan berfokus pada tinjauan sistem demi sistem dan uji demi uji dari proses pengujian penetrasi. Bagian ini akan membahas semua metode serangan yang dicoba, termasuk yang tidak berhasil.

Bagian ini bisa sangat panjang karena akan berisi banyak detail. Biasanya akan ditulis sebagai draf atau catatan awal dalam prosesnya dan pengetes dapat menempatkan catatan dan screenshot di sini secara awal.

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/54212814/2eb7bee2-093b-458d-850c-0328a7756c6f)

## Template Pentest Report
Terdapat beberapa template pentest report yang dapat kita contoh. Salah satu template yang baik adalah milik TCM Security. Berikut adalah template pentest report milik TCM Security:

[TCM Security Pentest Report Template](https://github.com/hmaverickadams/TCM-Security-Sample-Pentest-Report/)