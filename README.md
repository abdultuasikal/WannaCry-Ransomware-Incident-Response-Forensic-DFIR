# OWASP-Juice-Shop-SQL-Injection-Login-Bypass
Proof of Concept &amp; Security Write-up: SQL Injection Authentication Bypass on OWASP Juice Shop (/rest/user/login) using Burp Suite Professional.

Deskripsi: SQL Injection adalah kerentanan keamanan web yang terjadi ketika masukan yang dikendalikan pengguna disertakan ke dalam kueri basis data tanpa validasi atau parameterisasi yang memadai, sehingga memungkinkan manipulasi logika kueri atau pembacaan data basis data. Pada pengujian ini, pengujian manual menggunakan Burp Suite Professional dan peramban Firefox terhadap endpoint autentikasi [http://192.168.1.19:3000/rest/user/login](http://192.168.1.19:3000/rest/user/login) mengidentifikasi kerentanan SQL Injection pada parameter email menggunakan payload ' OR 1=1-- , yang memungkinkan bypass autentikasi dan masuk ke akun administrator (admin@juice-sh.op) tanpa password yang valid.

OWASP-Juice-Shop-SQLi-Login-Bypass
Dokumentasi pengujian kerentanan SQL Injection (Authentication Bypass) pada target [http://192.168.1.19:3000](http://192.168.1.19:3000) (/#/login dan POST /rest/user/login) di Kali Linux menggunakan peramban Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: SQL Injection — Authentication Bypass (CWE-89)
* Tingkat Keparahan Bug Ini: High
* Aplikasi Target: [http://192.168.1.19:3000](http://192.168.1.19:3000) (tampilan antarmuka OWASP Juice Shop)
* Rute dan Parameter Terdampak: Endpoint POST /rest/user/login (antarmuka /#/login) dengan titik injeksi teridentifikasi pada parameter JSON email
* Perintah dan Payload Pengujian: {"email":"' OR 1=1-- ","password":"password123"} pada Burp Suite Repeater serta ' OR 1=1--  pada kolom input Email di halaman login
* Perilaku yang Diamati: Permintaan awal dengan kredensial attacker@gmail.com dan 12345 mengembalikan 401 Unauthorized (Invalid email or password.), sedangkan pengiriman payload ' OR 1=1--  pada parameter email mengembalikan 200 OK beserta token JWT untuk akun admin@juice-sh.op ("bid": 1) dan meloloskan sesi login di antarmuka web.

## Tingkat Keparahan (Critical, High, Medium, Low)

* Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
* High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas. Bug SQL Injection pada temuan ini berada pada tingkat High.
* Medium: Kerentanan yang memberikan dampak moderat atau memerlukan kondisi maupun batasan tertentu, seperti paparan informasi terbatas, kelemahan kontrol akses tingkat menengah, atau celah yang dampaknya bergantung pada kontrol keamanan lain.
* Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug SQL Injection pada temuan ini diklasifikasikan sebagai High karena injeksi SQL yang terkonfirmasi pada parameter email saat autentikasi memungkinkan penyerang melewati verifikasi kredensial dan memperoleh sesi akun admin@juice-sh.op tanpa mengetahui password aslinya.

## Catatan Teknis dan Rekognisi

* Titik Injeksi dan Teknik: Parameter email pada body JSON POST /rest/user/login menerima karakter kutip tunggal (') dan klausa logika OR 1=1 yang diikuti komentar SQL --  (dengan spasi) sehingga kondisi autentikasi bernilai benar.
* Pengamatan Burp Suite Pro: Proxy Intercept dan Repeater mencatat permintaan POST /rest/user/login ke 192.168.1.19:3000; baseline menghasilkan 401 Unauthorized (Invalid email or password.), sedangkan payload ' OR 1=1--  menghasilkan 200 OK dengan Content-Length: 784 dan objek authentication milik admin@juice-sh.op.
* Validasi Antarmuka Pengguna: Pengujian langsung pada form login di /#/login menggunakan ' OR 1=1--  mengalihkan pengguna ke halaman utama (/#/search) dengan status akun aktif sebagai admin@juice-sh.op.

## Dampak

* Pembajakan / Bypass Autentikasi Akun: Penyerang dapat masuk ke akun pengguna maupun administrator tanpa password yang valid melalui manipulasi logika kueri SQL.
* Eskalasi Akses Fitur Aplikasi: Sesi yang berhasil diperoleh (admin@juice-sh.op) berpotensi digunakan untuk mengakses fitur atau endpoint yang ditujukan bagi pengguna terautentikasi maupun administrator.

## Log Bukti

* Screenshot_2026-12-05_16_29_11.png: Tampilan halaman login OWASP Juice Shop di peramban Firefox pada URL [http://192.168.1.19:3000/#/login](http://192.168.1.19:3000/#/login) dengan input awal attacker@gmail.com.
* Screenshot_2026-12-05_16_29_24.png: Tab Proxy Intercept pada Burp Suite Professional yang menangkap permintaan POST /rest/user/login terhadap 192.168.1.19:3000.
* Screenshot_2026-12-05_16_29_42.png: Tab Repeater pada Burp Suite Professional untuk POST /rest/user/login dengan kredensial awal yang mengembalikan respons 401 Unauthorized (Invalid email or password.).
* Screenshot_2026-12-05_16_29_53.png: Tab Repeater pada Burp Suite Professional setelah parameter email diubah menjadi ' OR 1=1-- , mengembalikan respons 200 OK berisi token JWT dan "umail": "admin@juice-sh.op".
* Screenshot_2026-12-05_16_30_21.png: Tampilan form login di peramban Firefox pada [http://192.168.1.19:3000/#/login](http://192.168.1.19:3000/#/login) dengan payload ' OR 1=1--  pada kolom Email.
* Screenshot_2026-12-05_16_30_28.png: Tampilan antarmuka OWASP Juice Shop setelah proses masuk berhasil, menunjukkan akun aktif admin@juice-sh.op pada menu Account.

## Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena pengujian dilakukan pada lingkungan laboratorium/pelatihan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') ([https://cwe.mitre.org/data/definitions/89.html](https://cwe.mitre.org/data/definitions/89.html))
* OWASP Top 10:2021 - A03:2021 Injection ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* OWASP Testing Guide: Testing for SQL Injection ([https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection))
* Dokumentasi OWASP Juice Shop ([https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/))

---

Sudah jauh lebih konsisten dan fokus ke SQLi bro. Ada lagi yang mau dirapikan sebelum di-*push* ke GitHub?Bener banget bro, jeli kamu! Kata `XSS` itu muncul di bagian definisi **Medium** pada skala keparahan (`Critical, High, Medium, Low`) sebagai contoh umum kerentanan tingkat menengah, padahal temuan kita murni **SQL Injection** (bukan XSS). Biar nggak bikin bingung pembaca portofolio, bagian definisi `Medium` itu lebih pas diubah ke contoh yang relevan sama SQLi / kerentanan akses atau data.

Ini versi yang sudah dibersihkan dari sebutan `XSS`:

---

# OWASP-Juice-Shop-SQL-Injection-Login-Bypass

Deskripsi: SQL Injection adalah kerentanan keamanan web yang terjadi ketika masukan yang dikendalikan pengguna disertakan ke dalam kueri basis data tanpa validasi atau parameterisasi yang memadai, sehingga memungkinkan manipulasi logika kueri atau pembacaan data basis data. Pada pengujian ini, pengujian manual menggunakan Burp Suite Professional dan peramban Firefox terhadap endpoint autentikasi [http://192.168.1.19:3000/rest/user/login](http://192.168.1.19:3000/rest/user/login) mengidentifikasi kerentanan SQL Injection pada parameter email menggunakan payload ' OR 1=1-- , yang memungkinkan bypass autentikasi dan masuk ke akun administrator (admin@juice-sh.op) tanpa password yang valid.

OWASP-Juice-Shop-SQLi-Login-Bypass
Dokumentasi pengujian kerentanan SQL Injection (Authentication Bypass) pada target [http://192.168.1.19:3000](http://192.168.1.19:3000) (/#/login dan POST /rest/user/login) di Kali Linux menggunakan peramban Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: SQL Injection — Authentication Bypass (CWE-89)
* Tingkat Keparahan Bug Ini: High
* Aplikasi Target: [http://192.168.1.19:3000](http://192.168.1.19:3000) (tampilan antarmuka OWASP Juice Shop)
* Rute dan Parameter Terdampak: Endpoint POST /rest/user/login (antarmuka /#/login) dengan titik injeksi teridentifikasi pada parameter JSON email
* Perintah dan Payload Pengujian: {"email":"' OR 1=1-- ","password":"password123"} pada Burp Suite Repeater serta ' OR 1=1--  pada kolom input Email di halaman login
* Perilaku yang Diamati: Permintaan awal dengan kredensial attacker@gmail.com dan 12345 mengembalikan 401 Unauthorized (Invalid email or password.), sedangkan pengiriman payload ' OR 1=1--  pada parameter email mengembalikan 200 OK beserta token JWT untuk akun admin@juice-sh.op ("bid": 1) dan meloloskan sesi login di antarmuka web.

## Tingkat Keparahan (Critical, High, Medium, Low)

* Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
* High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas. Bug SQL Injection pada temuan ini berada pada tingkat High.
* Medium: Kerentanan yang memberikan dampak moderat atau memerlukan kondisi maupun batasan tertentu, seperti paparan informasi terbatas, kelemahan kontrol akses tingkat menengah, atau celah yang dampaknya bergantung pada kontrol keamanan lain.
* Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug SQL Injection pada temuan ini diklasifikasikan sebagai High karena injeksi SQL yang terkonfirmasi pada parameter email saat autentikasi memungkinkan penyerang melewati verifikasi kredensial dan memperoleh sesi akun admin@juice-sh.op tanpa mengetahui password aslinya.

## Catatan Teknis dan Rekognisi

* Titik Injeksi dan Teknik: Parameter email pada body JSON POST /rest/user/login menerima karakter kutip tunggal (') dan klausa logika OR 1=1 yang diikuti komentar SQL --  (dengan spasi) sehingga kondisi autentikasi bernilai benar.
* Pengamatan Burp Suite Pro: Proxy Intercept dan Repeater mencatat permintaan POST /rest/user/login ke 192.168.1.19:3000; baseline menghasilkan 401 Unauthorized (Invalid email or password.), sedangkan payload ' OR 1=1--  menghasilkan 200 OK dengan Content-Length: 784 dan objek authentication milik admin@juice-sh.op.
* Validasi Antarmuka Pengguna: Pengujian langsung pada form login di /#/login menggunakan ' OR 1=1--  mengalihkan pengguna ke halaman utama (/#/search) dengan status akun aktif sebagai admin@juice-sh.op.

## Dampak

* Pembajakan / Bypass Autentikasi Akun: Penyerang dapat masuk ke akun pengguna maupun administrator tanpa password yang valid melalui manipulasi logika kueri SQL.
* Eskalasi Akses Fitur Aplikasi: Sesi yang berhasil diperoleh (admin@juice-sh.op) berpotensi digunakan untuk mengakses fitur atau endpoint yang ditujukan bagi pengguna terautentikasi maupun administrator.

## Log Bukti

* Screenshot_2026-12-05_16_29_11.png: Tampilan halaman login OWASP Juice Shop di peramban Firefox pada URL [http://192.168.1.19:3000/#/login](http://192.168.1.19:3000/#/login) dengan input awal attacker@gmail.com.
* Screenshot_2026-12-05_16_29_24.png: Tab Proxy Intercept pada Burp Suite Professional yang menangkap permintaan POST /rest/user/login terhadap 192.168.1.19:3000.
* Screenshot_2026-12-05_16_29_42.png: Tab Repeater pada Burp Suite Professional untuk POST /rest/user/login dengan kredensial awal yang mengembalikan respons 401 Unauthorized (Invalid email or password.).
* Screenshot_2026-12-05_16_29_53.png: Tab Repeater pada Burp Suite Professional setelah parameter email diubah menjadi ' OR 1=1-- , mengembalikan respons 200 OK berisi token JWT dan "umail": "admin@juice-sh.op".
* Screenshot_2026-12-05_16_30_21.png: Tampilan form login di peramban Firefox pada [http://192.168.1.19:3000/#/login](http://192.168.1.19:3000/#/login) dengan payload ' OR 1=1--  pada kolom Email.
* Screenshot_2026-12-05_16_30_28.png: Tampilan antarmuka OWASP Juice Shop setelah proses masuk berhasil, menunjukkan akun aktif admin@juice-sh.op pada menu Account.

## Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena pengujian dilakukan pada lingkungan laboratorium/pelatihan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') ([https://cwe.mitre.org/data/definitions/89.html](https://cwe.mitre.org/data/definitions/89.html))
* OWASP Top 10:2021 - A03:2021 Injection ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* OWASP Testing Guide: Testing for SQL Injection ([https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection))
* Dokumentasi OWASP Juice Shop ([https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/))

