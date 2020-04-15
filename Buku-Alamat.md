Langkah - langkah
1.	Pertama pastikan telah menginstal Angular dan Node.Js, dan pastikan juga untuk selalu terhubung ke internet.
2.	Buatlah project baru pada angular melalui command line (cmd) Node.Js, buat folder bernama buku-alamat, perintahnya ng new buku-alamat
3.	Kemudian akan muncul pertananyaan “Would you linke to add Angular routing” jawab yes, dan pilih format yang akan di gunakan, pilihlah format css.
4.	Jika sudah maka akan muncul alamat : localhost:4200 yang merupakan alamat yang akan menampilkan hasil project yang di buat
5.	Lalu masuk pada folder buku-alamat, perintahnya cd buku-alamat
6.	Run projek pada folder buku-alamat, perintahnya ng serve
7.	Buka lah alamat tadi (localhost:4200) jika sudah berhasil di muat berarti siap untuk ke langkah selanjutnya
8.	Memasang template
-	Pertama tambahkan material design kedalam project Angular, perintahnya ng add @angular/material
-	Kemudian akan muncuk pilihan tema yang akan digunakan pada project
9.	Menerapkan template pada aplikasi
-	Masukkan material design pada app.module.ts
-	Masukkan komponen design pada app.component.html
10.	Membuat toolbar
-	Pada langkah ini akan menambahkan tombol Buku Alamat yang diletakkan di sisi kanan Toolbar, caranya yaitu tambahkan css pada file app.component.css
-	Tambahkan modul komponen button pd app.module.ts
-	Tambahkan button pada app.component.html
11.	Membuat card daftar alamat
-	Masukkan komponen card, list dan icon pada file app.module.ts
-	Membuat desain card pada app.component.html
-	Tambahkan css pada app.component.css
12.	Membuat tampilan list menu, daftar menu yang berupa popup ketika tombol di tekan, isi dari daftar menu tersebut yaitu detail, edit, delete
-	Tambahkan MatMenuModule pada app.module.ts
-	Dan tambahkan komponen pada app.component.html
13.	Membuat dialog Tambah alamat
Langkah kali ini membuat MatDialog untuk menambahkan data baru
-	Tambahkan modul MatDialog, MatFormField dan MatInput pada app.module.ts
-	Jika sudah buatlah komponen baru untuk membuat design dialog melalui cmd, perintahnya ng generate component tambah-alamat, maka secara otomatis akan ada komponen baru pada file app.module.ts yaitu komponen TambahAlamatComponent, kemudian tambahkan komponen baru tersebut pada EntryComponent di app.module.ts
-	Langkah selanjutnya yaitu membuat design HTML untuk menambahkan alamat baru, tambahkan kode html pada file tambah-alamat.component.html
-	Kemudian tambahkan perintah untuk menampilkan perintah dialog, tambahkan kode pada file app.component.ts untuk memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog
-	Lalu tambahkan trigger pada tombol tambah alamat yang ada pada toolbar yang mana tombol tersebut memanggil fungsi buatAlamat(), tambahkan perintah (click)+”tambahAlamat()” pada file app..component.html
14.	Membuat dialog detail alamat
Dialog detail alamat menampilkan data alamat secara detail
-	Buatlah komponen baru, perintahnya ng generate component detail-alamat
-	Tambahkan kode html pada detail-alamat.component.html
-	Tambahkan komponen DetailAlamatComponent pada EntryComponent dalam file app.module.ts
-	Tambahkan juga komponen DetailAlamatComponent pada app.component.ts
-	Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL list menu.pada file app.component.html
15.	Membuat dialog konfirmasi hapus data
-	Buatlah komponen baru dengan perintah ng g c dialog-konfirmasi
-	Tambahkan DialogKOnfirmasiComponent pada atribut entryComponent pada file ap.module.ts Import komponen DialogKonfirmasiComponent pada app.component.ts
-	Lalu tambahkan kode html pada file dialog-konfirmasi.html
-	Tambahkan fungsi konfirmasi() pada dialog-konfirmasi.ts
16.	Membuat API (Apache Web Service) menggunakan codeigniter
API merupakam media komunikasi antara aplikasi angular dengan database, API bertugas untuk megambil, menyimpan, memperbatui atau menghapus data dari database.
-	Langkah pertama bukalah aplikasi xampp terlebih dahulu, aktifkan mysql dan apache
-	Lakukan instalasi codeigniter; unduh file dari repositori github yang telah disediakan lalu extract file tersebut pada folder htdocs pada xampp kemudian ubah nama folder menjadi rest-api
-	Kemudian atur koneksi HTTP angular agar terhubung pada API codeigniter; langkahnya pasang modul HttpClientModule pada app.module.ts 
-	Lalu jalankan perintah ‘ng n service api’ pada cmd maka akan menghasilkan dua file baru yakni ‘api.service.spec.ts’ dan ‘api.service.ts’
-	Tambahkan kode http pada file api.service.ts dan membuat fungsi pada api.service.ts
memanggil data pada server melalui app.component.ts
setelah itu maka permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
-	Kemudian langkah selanjutnya menampilkan data server, pertama sediakan data pada api, yaitu buat mysql database melalui phpmyadmin, pastikan xampp telah aktif.
-	Buka file database.php yang terdapat pada folder config lalu isikan buku-alamat pada atribut database
17	Selanjutnya menampilkan data pada aplikasi angular
-	Tambahkan perintah baca() pada file api.service.ts
-	Update isi file app.component.ts
-	Lalu update isi file component.html
18	Menmbahkan data baru
-	Pertama update kode pada file api.service.ts, pada langkah ini, fungsi simpan(data) yang telah di tambahkan akan mengirimkan data ke server
-	Lalu update kode pada file tambah-alamat.component.ts
-	update kode pada file tambah-alamat.component.html
-	tambahkan modul form pada app.module.ts
19	Membuat list daftar alamat otomatis di perbarui
-	Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts
20	Langkah selanjutnya menampilkan data
-	Sesuaikan trigger pada tombol yang membuka dialog detail pada file app.componentn.html, membuka detail alamat di eksekusi oleh (click)=”detailAlamat(item)”
-	Update kode pada file app.component.ts, tambahkan atribut data:item pada objek dialogref
-	Lalu buka file detail-alamat.component.ts lalu tambahkan kode nya	
-	Update file detail-alamat.component.html
21	Memperbarui data
-	Pastikan tombol edit data pada app.component.html sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
-	Tambahkan perintah editAlamat(data) pada app.component.ts, Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir
-	Tambahkan kode pada file tambah-alamat.component.ts
-	Lalu tambahkan kode pada fungsi buatAlamat() pada file app.component.ts agar fungsi simpan data memliki dua fungsi yakni menambah data dan memperbarui data.
22	Menghapus data
-	Untuk menambahkan fungsi hapus data perlu memodifikasi file app.component.ts
-	Lalu pastikan perintah hapus pada tombol sudah di lengkapi dengan parameter id data.
23	Mendisttribusikan aplikasi ke website
-	Langkah terakhir yaitu mendistribusikan aplikasi angular agar dapat dijalankan pada browser, perintahnya ng build –base-href ./
-	Perintah tersebut diatas akan menciptakan folder baru bernama dist pada proyek angular
-	Lalu pindahkan isi darifolder tersbut pada folder htdocs yang terdapat pada xampp
-	Pastikan nama folder berupa buku-alamat
-	Kemudian akses melalui brower pada alamat localhost/buku-alamat jika sudah berarti aplikasi angulat berhasil didistribusikan dalam web.
