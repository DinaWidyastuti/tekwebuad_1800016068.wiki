Langkah - langkah
1.	Pertama pastikan telah menginstal Angular dan Node.Js, dan pastikan juga untuk selalu terhubung ke internet.
2.	Buatlah project baru pada angular melalui command line (cmd) Node.Js, buat folder bernama buku-alamat, perintahnya ng new buku-alamat

![1](https://user-images.githubusercontent.com/62318756/79412578-090d1980-7fd0-11ea-8bdc-2bd1f450d22e.PNG)
 
3.	Kemudian akan muncul pertananyaan “Would you linke to add Angular routing” jawab yes, dan pilih format yang akan di gunakan, pilihlah format css.
4.	Lalu masuk pada folder buku-alamat, perintahnya cd buku-alamat
5.	Run projek pada folder buku-alamat, perintahnya ng serve

![2](https://user-images.githubusercontent.com/62318756/79412624-2641e800-7fd0-11ea-9bb3-5b35407d243c.PNG)
 
6.	Jika sudah maka akan muncul alamat : localhost:4200 yang merupakan alamat yang akan menampilkan hasil project yang di buat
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
-	Maka tampilan list menu akan seperti berikut

![list menu](https://user-images.githubusercontent.com/62318756/79431737-08d34500-7ff5-11ea-993f-608a6b4df97c.PNG)
 
13.	Membuat dialog Tambah alamat
Langkah kali ini membuat MatDialog untuk menambahkan data baru
-	Tambahkan modul MatDialog, MatFormField dan MatInput pada app.module.ts
-	Jika sudah buatlah komponen baru untuk membuat design dialog melalui cmd, perintahnya ng generate component tambah-alamat, maka secara otomatis akan ada komponen baru pada file app.module.ts yaitu komponen TambahAlamatComponent

![ng generate](https://user-images.githubusercontent.com/62318756/79431747-0c66cc00-7ff5-11ea-9a3d-175363c9a8a0.PNG)
 
-	kemudian tambahkan komponen baru tersebut pada EntryComponent di app.module.ts
-	Langkah selanjutnya yaitu membuat design HTML untuk menambahkan alamat baru, tambahkan kode html pada file tambah-alamat.component.html
-	Kemudian tambahkan perintah untuk menampilkan perintah dialog, tambahkan kode pada file app.component.ts untuk memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog
-	Lalu tambahkan trigger pada tombol tambah alamat yang ada pada toolbar yang mana tombol tersebut memanggil fungsi buatAlamat(), tambahkan perintah (click)+”tambahAlamat()” pada file app..component.html
-	Tampilan:

![tampilan tambah alamat](https://user-images.githubusercontent.com/62318756/79431701-fd801980-7ff4-11ea-9987-14b7f6a0d82e.PNG)
 
-	Tampilan pop up tambah alamat

![popup tambahalamat](https://user-images.githubusercontent.com/62318756/79431755-0e308f80-7ff5-11ea-86d5-45c7f7724284.PNG)
 
14.	Membuat dialog detail alamat
Dialog detail alamat menampilkan data alamat secara detail
-	Buatlah komponen baru, perintahnya ng generate component detail-alamat
-	Tambahkan kode html pada detail-alamat.component.html

![detail alamat code](https://user-images.githubusercontent.com/62318756/79431732-0670eb00-7ff5-11ea-89a0-880b8d160e1f.PNG)
 
-	Tambahkan komponen DetailAlamatComponent pada EntryComponent dalam file app.module.ts
-	Tambahkan juga komponen DetailAlamatComponent pada app.component.ts

![update app component ts (step10)](https://user-images.githubusercontent.com/62318756/79431713-007b0a00-7ff5-11ea-890f-80d0c09948fb.PNG)
 
-	Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL list menu.pada file app.component.html

![list menu code](https://user-images.githubusercontent.com/62318756/79431735-083aae80-7ff5-11ea-9293-f543fbdffb31.PNG)
 
-	Maka tampilan detail alamat akan seperti ini

![detail alamat](https://user-images.githubusercontent.com/62318756/79431734-07a21800-7ff5-11ea-8ed1-f051a9a617aa.PNG)
 
15.	Membuat dialog konfirmasi hapus data
-	Buatlah komponen baru dengan perintah ng g c dialog-konfirmasi
-	Tambahkan DialogKOnfirmasiComponent pada atribut entryComponent pada file ap.module.ts Import komponen DialogKonfirmasiComponent pada app.component.ts
-	Lalu tambahkan kode html pada file dialog-konfirmasi.html
-	Tambahkan fungsi konfirmasi() pada dialog-konfirmasi.ts
16.	Membuat API (Apache Web Service) menggunakan codeigniter
API merupakam media komunikasi antara aplikasi angular dengan database, API bertugas untuk megambil, menyimpan, memperbatui atau menghapus data dari database.
-	Langkah pertama bukalah aplikasi xampp terlebih dahulu, aktifkan mysql dan apache
-	Lakukan instalasi codeigniter; unduh file dari repositori github yang telah disediakan lalu extract file tersebut pada folder htdocs pada xampp kemudian ubah nama folder menjadi rest-api

![membuatfolder rest-api](https://user-images.githubusercontent.com/62318756/79431739-096bdb80-7ff5-11ea-8e57-ef65334a9e8c.PNG)
 
-	Kemudian atur koneksi HTTP angular agar terhubung pada API codeigniter; langkahnya pasang modul HttpClientModule pada app.module.ts 
-	Lalu jalankan perintah ‘ng n service api’ pada cmd maka akan menghasilkan dua file baru yakni ‘api.service.spec.ts’ dan ‘api.service.ts’

![ng g service api](https://user-images.githubusercontent.com/62318756/79431745-0bce3580-7ff5-11ea-8b29-582b50aeb368.PNG)
 
-	Tambahkan kode http pada file api.service.ts dan membuat fungsi pada api.service.ts
memanggil data pada server melalui app.component.ts
-	Jalankan aplikasi angular dan periksa halaman console pada browser, maka tampilan akan seperti berikut

![step 13 done](https://user-images.githubusercontent.com/62318756/79431759-0ffa5300-7ff5-11ea-9451-b84bc2efd07a.PNG)
 
-	Gambar diatas menujukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
17	Kemudian langkah selanjutnya menampilkan data server
-	sediakan data pada api, yaitu buat mysql database melalui phpmyadmin, pastikan xampp telah aktif.

![phpmyadmin](https://user-images.githubusercontent.com/62318756/79431749-0cff6280-7ff5-11ea-9618-149d58a9f5e2.PNG)
 
-	Buka file database.php yang terdapat pada folder config lalu isikan buku-alamat pada atribut database

![database php masukann buku-alamat](https://user-images.githubusercontent.com/62318756/79431731-05d85480-7ff5-11ea-81d4-dd1c711dfd10.PNG)
 
18	Selanjutnya menampilkan data pada aplikasi angular
-	Tambahkan perintah baca() pada file api.service.ts
-	Update isi file app.component.ts

![update isi file app component ts](https://user-images.githubusercontent.com/62318756/79431726-04a72780-7ff5-11ea-867a-1a019c4a7649.PNG)
 
-	Jalankan aplikasi angular dan pastikan data alamat yang disediakan API codeigniter sudah tersedia

![update isi aplikasi (data)](https://user-images.githubusercontent.com/62318756/79431722-02dd6400-7ff5-11ea-817b-101a7d29d985.PNG)
 
-	Lalu update isi file app.component.html

![update isi component html (step 14)](https://user-images.githubusercontent.com/62318756/79431724-0375fa80-7ff5-11ea-82ca-c247c7360657.PNG)
 
-	Kemduian lihat aplikasi angular, secara otomatis data akan tampil pada list yang sudah dibuat

![update tampilan step 14](https://user-images.githubusercontent.com/62318756/79431728-053fbe00-7ff5-11ea-9c37-a63253696f37.PNG)

19	Menmbahkan data baru
-	Pertama update kode pada file api.service.ts, pada langkah ini, fungsi simpan(data) yang telah di tambahkan akan mengirimkan data ke server

![update api ts (step 15)](https://user-images.githubusercontent.com/62318756/79431703-feb14680-7ff4-11ea-9cc4-5be33ac1f3c8.PNG)
 
-	Lalu update kode pada file tambah-alamat.component.ts
-	update kode pada file tambah-alamat.component.html
-	tambahkan modul form pada app.module.ts
20	Membuat list daftar alamat otomatis di perbarui
-	Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts
21	Langkah selanjutnya menampilkan data
-	Sesuaikan trigger pada tombol yang membuka dialog detail pada file app.componentn.html, membuka detail alamat di eksekusi oleh (click)=”detailAlamat(item)”

![update app component html (step16)](https://user-images.githubusercontent.com/62318756/79431709-ff49dd00-7ff4-11ea-837e-b0febbcf4e8b.PNG)
 
-	Update kode pada file app.component.ts, tambahkan atribut data:item pada objek dialogref
-	Lalu buka file detail-alamat.component.ts lalu tambahkan kode nya

![update detail-alamat ts (step 16)](https://user-images.githubusercontent.com/62318756/79431719-0244cd80-7ff5-11ea-88b9-491da36f628f.PNG)
 	
-	Update file detail-alamat.component.html

![update detail-alamat html(step16)](https://user-images.githubusercontent.com/62318756/79431716-0113a080-7ff5-11ea-9ea4-7ff6d632f725.PNG)
 
22	Memperbarui data
-	Pastikan tombol edit data pada app.component.html sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
-	Tambahkan perintah editAlamat(data) pada app.component.ts, Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir

![tambahkan kode editalamat (step17)](https://user-images.githubusercontent.com/62318756/79431762-1092e980-7ff5-11ea-8ba0-a82a04f190d4.PNG)
 
-	Tambahkan kode pada file tambah-alamat.component.ts

![tambahkan kode pada tambah-alamat ts (step 17)](https://user-images.githubusercontent.com/62318756/79435710-2fe04580-7ffa-11ea-97b3-a9dec5541f0c.PNG)
 
-	Lalu tambahkan kode pada fungsi buatAlamat() pada file app.component.ts agar fungsi simpan data memliki dua fungsi yakni menambah data dan memperbarui data.

23	Menghapus data
-	Untuk menambahkan fungsi hapus data perlu memodifikasi file app.component.ts
-	Lalu pastikan perintah hapus pada tombol sudah di lengkapi dengan parameter id data.

24	Mendisttribusikan aplikasi ke website
-	Langkah terakhir yaitu mendistribusikan aplikasi angular agar dapat dijalankan pada browser, perintahnya ng build –base-href ./ 

![ng build succes](https://user-images.githubusercontent.com/62318756/79431742-0a9d0880-7ff5-11ea-895f-63793a9278d7.PNG)

-	Perintah tersebut diatas akan menciptakan folder baru bernama dist pada proyek angular
-	Lalu pindahkan isi darifolder tersbut pada folder htdocs yang terdapat pada xampp
-	Pastikan nama folder berupa buku-alamat
-	Kemudian akses melalui brower pada alamat localhost/buku-alamat jika sudah berarti aplikasi angulat berhasil didistribusikan dalam web.

![tampilan buku-almat stlah di post](https://user-images.githubusercontent.com/62318756/79436029-8f3e5580-7ffa-11ea-82cb-a62d4e6a1ef6.PNG)
 
