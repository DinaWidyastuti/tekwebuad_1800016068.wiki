- Ulasan mengenai Node.js

Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.
Untuk mengeksekusi Javascript sebagai bahasa server diperlukan engine yang cepat dan mempunyai performansi yang bagus. Engine Javascript dari Google bernama V8-lah yang dipakai oleh Node.js yang juga merupakan engine yang dipakai oleh browser Google Chrome.

Bagaimana Node.js Bekerja?
Berbeda dengan bahasa pemrograman sisi server pada umumnya yang bersifat blocking, Node.js bersifat non-blocking, sebagaimana halnya JavaScript bekerja. Node.js berjalan dengan basis event (event-driven). Maksud dari Blocking secara sederhana adalah, bahwa suatu kode program akan dijalankan hingga selesai, baru kemudian beralih ke kode program selanjutnya.
Misalkan kita memiliki program dengan algoritma berikut:
Terima rekues untuk halaman blog
ambil data blog dari database
tulis html berisi data blog
kirim respon ke klien
Bila kita menggunakan bahasa pemrograman blocking yang bersifat multi-thread, pada poin kedua saat program mengambil data dari database selama jangka waktu tertentu pada satu thread, maka thread lain yang disiapkan untuk menjalankan poin ketiga (yakni menulis data dari database ke dalam bentuk HTML) tidak akan dijalankan hingga thread untuk poin kedua mengembalikan data. Ini sebenarnya bukan masalah karena CPU menjalankan proses dengan sangat cepat. Hanya saja, Node.js dengan single-threaded-nya melakukan dengan cara yang berbeda.

Node.js, alih-alih mengalokasikan thread untuk setiap poin, dia hanya akan membuat thread hanya apabila ada event yang membutuhkan hal tersebut. Contohnya untuk kasus di atas, ketika program mengambil data dari database, program hanya akan membuat thread atau dengan kata lain mulai memproses poin ketiga hanya apabila data dari database sudah diterima, menggunakan callback. Selain itu, bila ada proses lain yang tidak tergantung pada data tadi, maka proses tersebut akan dijalankan tanpa harus menunggu pengambilan data selesai.

Siapa Pembuat Node.js Pertama Kali?
Node.js pertama kali diciptakan dan diperkenalkan oleh Ryan Dahl, pada tahun 2009 sehingga JavaScript bisa digunakan sebagai bahasa pemrograman di sisi server, sekelas dengan PHP, ASP, C#, Ruby dan lain sebagainya. Ryan Dahl adalah seorang pengembang dari Joyent yang merupakan sebuah perusahaan perangkat lunak dan infrasturktur Cloud. Ia memiliki ketertarikan dengan penerapan single-threaded pada bahasa pemrograman sisi server dan akhirnya memilih JavaScript sebagai bahasa untuk Node, setelah sebelumnya mencoba menggunakan Haskell, Lua dan C.

- Ekosistem Sistem Operasi pada Perangkat saya :
Sistem Operasi : Windows 7 Ultimate
Version : 6.1 (Build 7601: Service Pack 1)
System Type : 64-bit Operating System

- Langkah-Langkah Instalasi Node.js NPM pada Sistem Operasi Windows

Langkah 1 : Download NodeJS
Pilih Installer
Pilih Installer

Bagi pengguna Windows, NodeJS Installer tersedia pada situs resmi NodeJS, yakni dialamat https://nodejs.org/download/. Pilih Windows Installer dan jangan lupa untuk menyesuaikan kondisi versi Windows pembaca, apakah sistem dengan 32 bit atau 64 bit ?

Langkah 2 : Memasang NodeJS
Cukup mudah memasang NodeJS pada komputer dengan spesifikasi Windows begitu juga Linux. Pada praktik ini Penulis menggunakan OS Windows 7. Berikut adalah detail langkah-langkah yang perlu pembaca ketahui :

Lakukan instalasi step by step seperti biasa.
Sesampai pada bagian Custom Setup, pembaca perlu berhenti sejenak dan memahami bahwa Installer NodeJS akan melakukan pengesetan otomatis Path NPM / Node pada environment variable Windows.
Path
Path

Klik Next dan tunggu hingga instalasi usai.

Langkah 3 : Cek Instalasi NodeJS
Untuk melakukan verifikasi apakah NodeJS / NPM telah terpasang dengan sempurna di Windows, pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah npm  kemudian Enter, seperti gambar berikut :

Tes NPM Command
Tes NPM Command

Jika hasil command seperti tampilan diatas, maka instalasi NodeJS sudah berhasil.

Langkah 4 : Mengetes Servis NodeJS
Perlu pembaca ketahui bahwa selain berupa Framework, NodeJS juga memiliki web server sendiri yang terpasang otomatis setelah instalasi NodeJS berhasil. Pembaca tidak perlu melakukan instalasi web server semacam XAMPP ataupun AppServ untuk melakukan uji coba ini.

Buat folder baru di dalam folder Documents user dengan nama NodeTest atau apapun
Buka editor kesukaan pembaca dan tulis kode berikut :
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello John\n');
}).listen(9001, '127.0.0.1');
console.log('Server running at http://127.0.0.1:9001/');
Simpan di dalam folder yang tadi telah pembaca buat dengan nama index.js atau terserah pembaca (dengan catatan harus berekstensi .js).
Buka CMD dan masuklah ke folder yang telah pembaca buat melalui Command CMD (Asumsikan bahwa default folder saat CMD dibuka pertama kali adalah C:\User\[Computer Name]\) :
Akses Direktori dengan CMD
Akses Direktori dengan CMD

Setelah berhasil masuk ke dalam foder NodeTest kemudian ketik perintah berikut :
node index.js
Buka browser dan masuklah ke alamat http://127.0.0.1:9001 atau http://localhost:9001, berikut adalah hasil tampilannya :
Tes NodeJS Web Server
Tes NodeJS Web Server

Jika seperti demikian, maka pembaca telah berhasil melakukan instalasi NodeJS secara sempurna di sistem operasi Windows
Langkah 5 : Memasang Library Cordova / Phonegap
Melalui NPM kita pun bisa dengan mudah memasang library Cordova Phonegap yang nantinya dapat kita pakai untuk melakukan development aplikasi mobile berbasis Phonegap.

Pada CMD ketik perintah berikut : npm install -g cordova
Tunggu beberapa saat, karena proses ini membutuhkan “koneksi internet” dimana NPM akan melakukan request dan mendownload library Cordova dari server NPM ke OS Windows pengguna secara otomatis.
Jika berhasil, kemudian ketik perintah cordova create aplikasiku. Perintah tersebut akan membuat folder project Cordova baru bernama aplikasiku
Jika folder aplikasiku tersedia, maka Pembaca telah berhasil melakukan instalasi Cordova melalui NPM NodeJS
Untuk tutorial selanjutnya, penulis akan membahas lebih dalam mengenai development Phonegap menggunakan CLI dengan Integrasi Eclipse dan Genymotion untuk simulasi aplikasi.

- Hasil Instalasi
![node js_npm](https://user-images.githubusercontent.com/62318756/76927373-59318700-6911-11ea-9d21-3fd74be40cc5.png)
