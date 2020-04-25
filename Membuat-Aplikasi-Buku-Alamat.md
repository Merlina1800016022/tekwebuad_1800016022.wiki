Langkah-Langkah Membuat Buku Alamat:

1. Membuat project baru Angular dengan menggunakan CMD NodeJs jika menggunakan Windows . Tulislah perintah berikut:
**ng new buku-alamat** . Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N).
Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
Perintah ng new buku-alamat akan menghasilkan folder baru bernama buku-alamat. Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini :
![](![00](https://user-images.githubusercontent.com/62318698/80265754-cda2d700-86c2-11ea-9a63-ff4cbce490d5.PNG) 

2. Buka browser Anda dan arahkan ke alamat localhost:4200
![2y](https://user-images.githubusercontent.com/62318698/80265768-df847a00-86c2-11ea-98c1-86bf1b42a7cd.PNG)

3. Selanjutnya ketikkan perintah sebagai berikut **ng add @angular/material** untuk memilih MD ( Material Desain )
![4](https://user-images.githubusercontent.com/62318698/80265779-ec08d280-86c2-11ea-8bd2-9b75bde8344e.PNG)

4. Gambar tampilan awal aplikasi buku alamat
error : Tanda titik 3  tidak bisa kesamping
![5](https://user-images.githubusercontent.com/62318698/80265786-f0cd8680-86c2-11ea-9153-99b9d1b877e0.PNG)

5. Membuat Component baru untuk membuat desain dialog. Melalui terminal, Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut

![6](https://user-images.githubusercontent.com/62318698/80265794-f4f9a400-86c2-11ea-9b40-bb47f5caaee0.PNG) 

6. Hasil Tampilan dialog
![7](https://user-images.githubusercontent.com/62318698/80265797-f7f49480-86c2-11ea-9401-a4c9573a6ed6.PNG) 

7. Membuat component detail alamat dapat menggunakan perintah ** ng generate component detail-alamat** . Dialog detail alamat digunakan untuk menampilkan data alamat secara detail

![8](https://user-images.githubusercontent.com/62318698/80265803-fcb94880-86c2-11ea-9661-ffcbdf777111.PNG) 

8. Hasil tampilan untuk detail alamat

![9](https://user-images.githubusercontent.com/62318698/80265809-ffb43900-86c2-11ea-8de9-3c93e4f24cb0.PNG) 

9. Membuat dialog konfirmasi untuk menghapus data
![-10](https://user-images.githubusercontent.com/62318698/80265815-0642b080-86c3-11ea-94b2-06388ab82351.PNG))