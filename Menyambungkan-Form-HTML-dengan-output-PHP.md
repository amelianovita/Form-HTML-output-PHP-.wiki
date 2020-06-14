## Menyambungkan Form HTML dengan output PHP
Sebagai pengantar form ini akan terdirii dari dua file yang memiliki ekstensi *.html* sebagai form input dengan *.php* sebagai penampil output. 
1.  Pertama tama kita akan membuat form HTML seperti ini,
<br><br>
![image](https://user-images.githubusercontent.com/62319865/84582294-83adb600-ae14-11ea-9b9e-5b5dc3a289ec.png)
<br><br>
Untuk memulainya dapat menyalakan XAMPP dan membuat file baru dengan judul **input.html** atau yang lainnya.
<br> siapkan file HTML kemudian tambahkan tag form kemudian tambahkan action dengan nama file yang akan dibuat nanti untuk memuat kode php dan method dengan "post" agar tidak dimuat pada url.
```html
<html> 
<body>
<form action="Biodata.php" method="POST">

</form>
</body>
</html>
```
\
Kemudian buat input biasa didalam tag form dengan kode berikut
```html
<label>NIM    : </label><input type="text" name="NIM" value="NIM"><br><br>
<label>Nama   : </label><input type="text" name="Nama" value="Nama"><br><br>
```
\
Maka akan terlihat seperti ini,
<br>![image](https://user-images.githubusercontent.com/62319865/84582297-8b6d5a80-ae14-11ea-8389-d14f2ae6e3f5.png)
<br><br>
Kemudian menambahkan input dengan tipe radio button dengan label Jenis Kelamin,
```html
 <label >Jenis_kelamin :</label>
    <input type="radio" name="gender" value="Laki-Laki"> Laki-Laki
  <input type="radio" name="gender" value="Perempuan"> Perempuan <br>
```
\
Setelahnya menambahkan input dengan tipe select dengan label Program Studi,
 ```html
<label>Program Studi :</label>
    <select >
        <option name="prodi" value="Sistem Informasi" selected> Sistem Informasi</option>
        <option name="prodi" value="Biologi"> Biologi</option>
        <option name="prodi" value="Matematika"> Matematika</option>
        <option name="prodi" value="Fisika"> Fisika</option>
    </select>
```
\
Lalu tambahkan tombol submit kirim dengan kode berikut,
<br>`<input type="submit" value="kirim">`\
Berikut kode komplitnya,
```html
<html> 
<body>
    <form action="Biodata.php" method="POST">
    <label>NIM    : </label><input type="text" name="NIM" value="NIM"><br><br>
    <label>Nama   : </label><input type="text" name="Nama" value="Nama"><br><br>
    <label >Jenis_kelamin :</label>
    <input type="radio" name="gender" value="Laki-Laki"> Laki-Laki
  <input type="radio" name="gender" value="Perempuan"> Perempuan<br>
  <br><br>
  <label>Program Studi :</label>
    <select >
        <option name="prodi" value="Sistem Informasi" selected> Sistem Informasi</option>
        <option name="prodi" value="Biologi"> Biologi</option>
        <option name="prodi" value="Matematika"> Matematika</option>
        <option name="prodi" value="Fisika"> Fisika</option>
    </select>
<br><br>
        <input type="submit" value="kirim">
    </form>
</body>
</html>
```
>Note : Yang penting untuk diperhatikan disini ialah, action, method name dan value tiap input untuk menyambungkan dengan file php nantinya.
<br>

2.  Selanjutnya kita akan membuat file php untuk menampilkan output dari file html sebelumnya, dan berikut tampilannya
<br> ![image](https://user-images.githubusercontent.com/62319865/84582300-8f00e180-ae14-11ea-9739-f1b0a098e4dc.png)
<br><br>
Pertama kita dapat membuat file php dan judul, kita juga akan menambahkan tabel jadi kodenya seperti berikut,
```php
    echo '<h2>Hasil Output </h2>';
    echo '<table border="1" style="width:100%">';

    echo '</table>';
```
Kemudian untuk memanggil hasil dari input form dapat dengan menggunakan `. $_POST['input_name'] .`\
dan kode tersebut akan diletakkan didalam tag table yang telah diberi echo agar terbaca 
<br> Maka kode keseluruhannya akan terlihat seperti ini,
```php
   <?php
 echo '<h2>Hasil Output </h2>';
 echo '<table border="1" style="width:100%">';
 
 echo '<tr>';
  echo '<td> NIM </td>';
   echo '<td>'. $_POST["NIM"] . '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Nama </td>';
   echo '<td>'. $_POST["Nama"] . '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Jenis Kelamin </td>';
   echo '<td>'. $_POST['gender'] . '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Program Studi </td>';
   echo '<td>' . $_POST['prodi'] . '</td>';
 echo'</tr>';
 
 echo '</table>'; 
?>
```
***

                                             Sekian dan terima kasih! ^^

***