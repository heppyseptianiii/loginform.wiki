1. pertama kita download aplikasi codeigniter sesuai kebutuhan windows. Jika sudah di download save folder di xampp-htdocs. Rename folder menjadi login-form : 

![1](https://user-images.githubusercontent.com/62324524/87056376-bb4f2880-c22f-11ea-80d3-2c3b011688dd.PNG)

2. membuat Database kemudian buat tabel **user** seperti pada tabel berikut :

<img width="960" alt="1110" src="https://user-images.githubusercontent.com/62324524/87051833-4c230580-c22a-11ea-86ae-90222937c0e2.PNG">

3. Kemudian Input data kedalam tabel seprti berikut :
<img width="780" alt="1111" src="https://user-images.githubusercontent.com/62324524/87052077-96a48200-c22a-11ea-9d56-c740c2f67787.PNG">

4. Buat database dan sesuaikan settingan database.php seperti dibawah : 
<img width="960" alt="1112" src="https://user-images.githubusercontent.com/62324524/87052093-9b693600-c22a-11ea-8228-d9ba7a6ffbed.PNG">

5. membuat user.php pada folder models dan buat function get_data agar aplikasi yang kita buat dapat membaca tabel user, codenya seperti dibawah : 
<img width="960" alt="1113" src="https://user-images.githubusercontent.com/62324524/87052108-9efcbd00-c22a-11ea-9060-4e280769a053.PNG">

6. membuat login.php pada Controllers dan memuat function index, login dan logout, seperti berikut : 

<img width="960" alt="1114" src="https://user-images.githubusercontent.com/62324524/87052117-a0c68080-c22a-11ea-841b-5ab52052a08e.PNG">

7. membuat user.php pada controllers seperti berikut : 
<img width="960" alt="1115" src="https://user-images.githubusercontent.com/62324524/87052129-a45a0780-c22a-11ea-9b7c-30f20fbd3a53.PNG">
8. membuat user_form.php pada folder views untuk tampilan awal form, seperti di bawah : 
<img width="960" alt="1116" src="https://user-images.githubusercontent.com/62324524/87052162-ab811580-c22a-11ea-9bd6-10a974349a5d.PNG">
9. membuat user_view.php pada folder views untuk  tampilan home, seperti di bawah : 
<img width="960" alt="1117" src="https://user-images.githubusercontent.com/62324524/87052251-c3589980-c22a-11ea-8f92-0d204999b00e.PNG">
10. tampilan awal form, hasilnya seperti dibawah : 
<img width="960" alt="2221" src="https://user-images.githubusercontent.com/62324524/87052316-d8cdc380-c22a-11ea-8ceb-cccbb30c368b.PNG"> 
11. tampilan ketika kita klik button login tetapi kita belum mengisi email dan password : 
<img width="960" alt="2222" src="https://user-images.githubusercontent.com/62324524/87052322-d9fef080-c22a-11ea-94ec-82f5224d85b8.PNG"> 
12. tampilan ketika password dan email yang kita masukan salah, seperti dibawah : 
<img width="960" alt="2223" src="https://user-images.githubusercontent.com/62324524/87052330-dbc8b400-c22a-11ea-81f2-ac673eda96ba.PNG">
13. Tampilan setelah login
<img width="960" alt="2224" src="https://user-images.githubusercontent.com/62324524/87052342-dff4d180-c22a-11ea-9665-307ae8b0e7a8.PNG">


selesaii...
