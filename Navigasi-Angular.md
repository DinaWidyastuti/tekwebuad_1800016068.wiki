#Langkah – langkah

1.	Pada pertemuan ke empat ini kita akan membuat url yang akan di arahkan ke halaman yang di tuju

2.	Pertama pastikan telah mengaktifkan CMD nya untuk menjalankan aplikasinya dengan mengetikkan ng serve

3.	Lalu langkah selanjutnya membuat tampilan awal nya yang ada di app.component.html beserta URL yang akan di tampilkan

![1 1](https://user-images.githubusercontent.com/62318756/78163313-6fdbf000-7472-11ea-8ee2-5156641b7427.png)

4.	Langkah selanjutnya membuat halaman baru dari URL yang sudah di buat, dengan membuka git bash pada folder tekweb1800016068

![2](https://user-images.githubusercontent.com/62318756/78163703-ec6ece80-7472-11ea-87c0-2aa2d2902bf8.PNG)

5.	Selanjutnya yaitu mengatur routing nya agar ketika misal di kllik “home” maka akan muncul tampilan “home” nya, yaitu pada app.routing.module.ts buatkan objek barunya.

![home](https://user-images.githubusercontent.com/62318756/78164323-cbf34400-7473-11ea-8ec3-24094fa5911d.PNG)

6.	Langkah selanjutnya membuat router untuk mengarahkan “home” ke halaman nya masing-masing, yaitu memanggil home component yang di atur oleh routing, buatlah pada app.component.html

![linkhome](https://user-images.githubusercontent.com/62318756/78164205-9c443c00-7473-11ea-9539-c78ea3549deb.PNG)

7.	Selanjutnya buat kembali page seperti langkah sebelumnya pada student dan teacher, kali ini menggunakan cara manual

8.	Sehingga menampilkan tambahan page student dan teacher seperti di bawah ini

![studentteacher](https://user-images.githubusercontent.com/62318756/78165034-eed22800-7474-11ea-9119-ab3b9aff1f02.PNG)

9.	Langkah terakhir yaitu mengupload nya kedalam github (mengupdate repositori yang ada)

![update](https://user-images.githubusercontent.com/62318756/78166507-1aeea880-7477-11ea-862e-0156da0faea2.PNG)

10.	Kesimpulan : Jadi setiap penambahan satu halaman itu minimal di setiap halamannya memliki satu component dan satu html dan setiap component atau halaman baru yang di buat itu harus di masukkan kedalam halaman utama, setelah di import dalam module utama harus di definisikan dalam deklarasi module nya, kemudian untuk mengatur URL dari halaman yang akan di tuju harus di atur dalam routing module.


