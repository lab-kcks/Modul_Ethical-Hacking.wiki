# Social Engineering

## Definisi
Social Engineering adalah bentuk serangan kepada seseorang individu atau kelompok untuk mendapatkan data yang bersifat rahasia seperti **password**, **data pribadi**, dan lainnya dengan melakukan exploitasi terhadap emosi dan psikologi manusia.

Social engineering berfokus pada cara berpikir dan perilaku manusia. Setelah attacker mengetahui apa yang memicu tindakan korban, maka attacker dapat dengan mudah memanipulasinya.

Rata - rata social engineering lebih menggunakan komunikasi secara langsung kepada korbannya, daripada menggunakan metode acak untuk mendapatkan data sehingga attacker dapat meyakinkan korban untuk mengorbankan diri sendiri secara tidak langsung.

## Jenis dan Tipe Social Engineering
1. Phising:
    Phishing adalah serangan yang memanfaatkan email, telepon, SMS, media sosial, atau bentuk komunikasi pribadi lainnya untuk mengelabui korban agar mengklik tautan berbahaya, mengunduh file yang terinfeksi, atau mengungkapkan informasi pribadi, seperti kata sandi atau nomor akun.

    Terdapat macam - macam jenis Phising:
    - Spear Phising: Phising yang menargetkan orang atau kelompok tertentu.
    - Vishing: Mirip seperti phising pada umumnya, namun attacker berinteraksi secara langsung dengan VoIP (Voice over IP) seperti telepon.
    - SMiShing: Phising pada umumnya, namun menggunakan dalam bentuk SMS (Short Message Service).
    - BEC: Bussiness Email Compromise merupakan phising yang dimana attacker akan menyamar sebagai seseorang dengan jabatan tinggi.

2. Pharming:
    Pharming adalah dimana attacker mengelabui korban dengan mengarahkan korban ke akses website berbahaya yang sudah dilakukan set-up seperti website resmi atau aslinya.

3. Baiting:
    Baiting adalah bentuk social engineering dimana attacker dengan sengaja meninggalkan atau menjatuhkan media fisik yang telah terinfeksi, saat korban menemukannya dan memasukkannya kedalam komputer.

## Teknik Social Engineering
1. Request:
    Praktikan social engineer akan menyamar sebagai seorang dengan posisi yang dipercaya meminta target sebuah informasi.

2. Interrogation:
    Praktikan social engineer akan menyamar sebagai tokoh berwenang untuk memperoleh informasi intelijen.

3. Surveys:
    Praktikan social engineer akan melakukan survei kepada target untuk memperoleh data dan informasi secara informal.

4. Observation:
    Praktikan social engineer akan melakukan observasi pada target mengenai rutinitas dari hari ke hari pada suatu lingkungan.

## Pencegahan dan Mitigasi Social Engineering
- Tidak membuka email atau attachment dari pengirim tidak dikenal.
- Menggunakan MFA (Multifactor Authentication).
- Hindari menyebarkan tentang informasi pribadi.
- Berhati - hati pada teman yang dikenal secara online melalui media sosial.
- Jangan tinggalkan komputer atau laptop dalam keadaan tidak terkunci di tempat publik.

## Social Engineering Toolkit (SET)
Social Engineering Toolkit (SET) adalah sebuah alat yang didesign untuk mempermudah atau memfasilitasi jenis serangan Social Engineering. Seperti contohnya adalah **Spear Phising**, **Credential Harvester**, **Infectious Media Generator**, dan lainnya.

Alat ini dapat digunakan dalam Linux, Windows, dan bahkan sudah tersedia apabila menggunakan Kali Linux.

![SET](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/0ae4bc7c-70bf-4a82-989f-288808636737)

Berikut adalah contoh melakukan operasi dalam SET untuk melakukan kloning pada sebuah website:

1. Jalankan tool dengan command `sudo setoolkit`.

![SET-1](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/d1cf1a4f-98fd-4173-bcc5-2dabf17c6f5f)

2. Pilih menu Social Engineering Attack, dan pilih Website Attack Vectors.

![SET-2](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/2a158f4e-96c4-47e6-b396-f54845ca59a4)

3. Kemudian pilih opsi Web Jacking Attack Method.

![SET-3](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/a2f9cd2f-9568-4ead-a4f8-44b641477b28)

4. Lalu pilih opsi Site Cloner.

![SET-4](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/f3d06550-35d4-4858-b1c0-b1df1e2d5233)

5. Masukan alamat yang dituju sebagai hasil dari melakukan kloning.

![SET-55](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/bc27de0f-7bb3-4e0e-ba43-3b7f017eeb00)

6. Terakhir masukan alamat yang dituju sebagai sebagai contoh saya menggunakan `google.com`

![image](https://github.com/lab-kcks/Modul_Ethical-Hacking/assets/39010800/fbcd090e-963d-4b70-9976-019eaa36487e)

7. Untuk report dari website yang telah kita lakukan klone akan berada pada directory `/root/.set/reports`

## Referensi
- CompTIA PenTest+ Student Guide (PT0-002)
- https://medium.com/nerd-for-tech/overview-of-social-engineering-5d94530a96cf
- https://medium.com/@cybernoob/beginner-guide-of-social-engineering-toolkit-set-eddf49c4c4f6
