Sebagai pengantar, form ini akan terdiri dari dua file yang memiliki ekstensi *.html* sebagai form input dengan *.php* sebagai penampil output. Namun ada yang berbeda dari sebelumnya, yaitu pengubahan nilai value yang akan ditampilkan. Oke mari kita coba,
1. Form HTML
Pertama tama untuk gambaran, kita akan membuat tampilan form yang kurang lebih akan terlihat seperti berikut
<br> ![image](https://user-images.githubusercontent.com/62319865/84590141-276f8400-ae5e-11ea-9265-7adc361af613.png)
<br><br>
Setelah menyiapkan file html dengan judul *fomrmhs.html* dan menyalakan XAMPP, kita mulai dengan membuat form dengan action ke mhs.php yang akan menjadi tempat outputnya nanti.
```html
<html>
<body>
    <form action="mhs.php" method="POST"> 

    </form>
</body>
</html>
```
\
Dilanjutkan dengan menyiapkan input didalam form, (seperti sebelumnya)
* input dengan tipe biasa untuk **NIM** dan **Nama**,
```html
 <label >Jenis_kelamin :</label>
    <input type="radio" name="gender" value="Laki-Laki"> Laki-Laki
  <input type="radio" name="gender" value="Perempuan"> Perempuan <br>
```
* input dengan tipe radio button dan berlabel **Jenis Kelamin**,
```html
 <label >Jenis_kelamin :</label>
    <input type="radio" name="gender" value="Laki-Laki"> Laki-Laki
  <input type="radio" name="gender" value="Perempuan"> Perempuan <br>
```
* Kemudian input dengan tipe textarea dan berlabel **Alamat**
```html
<label> Alamat  : </label><br>
<textarea name="alamat" rows="2" cols="50"></textarea><br>
```
* Setelahnya menambahkan input dengan tipe select dan berlabel **Program Studi**,
 ```html
<label>Program Studi :</label>
    <select >
        <option name="prodi" value="Sistem Informasi" selected> Sistem Informasi</option>
        <option name="prodi" value="Biologi"> Biologi</option>
        <option name="prodi" value="Matematika"> Matematika</option>
        <option name="prodi" value="Fisika"> Fisika</option>
    </select>
```
* Selanjutnya menambahkan input dengan tipe checkbox dan berlabel **Bahasa Pemograman yang dikuasai**,
 ```html
<label> Bahasa Pemograman yang dikuasai</label><br>
            <input type="checkbox" name ="PASCAL/DELPHI" value="NO">PASCAL/DELPHI<br>
            <input type="checkbox" name ="C/C++" value="NO">C++<br>
            <input type="checkbox" name ="VISUAL_BASIC" value="NO">Visual Basic<br>
```
* Lalu tambahkan tombol submit kirim dengan kode berikut,
<br>`<input type="submit" value="kirim">`
<br>Berikut kode komplitnya,
```html
<html>
<body>
    <form action="mhs.php" method="POST">
        <label>NIM : </label><input type="text" name="NIM" value="NIM"><br>
        <label>Nama : </label><input type="text" name="Nama" value="Nama"><br>
        <label>Jenis_kelamin :</label><br>
            <input type="radio" name="gender" value="L"> Laki-Laki
            <input type="radio" name="gender" value="P"> Perempuan<br>
        <label> Alamat  : </label><br>
            <textarea name="alamat" rows="2" cols="50"></textarea><br>
        <label>Program Studi :</label>
        <select name="prodi">
            <option name="prodi" value="SI" selected> Sistem Informasi</option>
            <option name="prodi" value="Bio"> Biologi</option>
            <option name="prodi" value="Mat"> Matematika</option>
            <option name="prodi" value="Fis"> Fisika</option>
        </select> <br>
        <label> Bahasa Pemograman yang dikuasai</label><br>
            <input type="checkbox" name ="PASCAL/DELPHI" value="NO">PASCAL/DELPHI<br>
            <input type="checkbox" name ="C/C++" value="NO">C++<br>
            <input type="checkbox" name ="VISUAL_BASIC" value="NO">Visual Basic<br>
            
        <input type="submit" value="kirim">
    </form>
</body>
</html>
```
>Note : Yang penting untuk diperhatikan disini masih sama yaitu, action, method name dan value tiap input untuk menyambungkan dengan file php nantinya.
<br>

2. Output PHP
Selanjutnya kita akan membuat file php untuk menampilkan output dari file html sebelumnya, dan berikut tampilannya
<br> ![image](https://user-images.githubusercontent.com/62319865/84590141-276f8400-ae5e-11ea-9265-7adc361af613.png)
<br><br>
Pertama kita dapat membuat file php dan judul, kita juga akan menambahkan tabel jadi kodenya seperti berikut,
```php
<?php
    echo '<h2>Hasil Output </h2>';
    echo '<table border="1" style="width:100%">';

    echo '</table>';
?>
```
Kemudian untuk memanggil hasil dari input form dapat dengan menggunakan `. $_POST['input_name'] .`\
dan kode tersebut akan diletakkan didalam tag table yang telah diberi echo agar terbaca 
* input biasa
```php
echo '<tr>';
  echo '<td> NIM </td>';
   echo '<td>'. $_POST["NIM"] . '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Nama </td>';
   echo '<td>'. $_POST["Nama"] . '</td>';
 echo'</tr>';
```
* input radio button, nah disini agak sedikit berbeda karena value tidak sama dengan output. Hal yang akan dilakukan ialah membuat deklarasi untuk kemungkinan yang ada yaitu **value "L" menjadi  "laki-laki"** dan **value "P" menjadi 
 "Perempuan"**. Dan yang paling cocok untuk tugas ini ialah if else, serta alasan lain memakai if else karena memilih pilihan sudah pasti dan tidak ada kemungkinan lain diluar pilihan yang dapat membingungkan user. Maka kodenya akan terlihat seperti berikut,
```php
echo '<tr>';
  echo '<td> Jenis Kelamin </td>';
   echo '<td>';
   if ( $_POST['gender'] == "L") {
    echo'Laki-Laki';
    }
   else{
    echo'Perempuan';
    }
   echo '</td>';
 echo'</tr>';
```
* input textarea, kode untuk input ini akan seperti input biasa. Berikut kodenya,
```php
echo '<tr>';
  echo '<td> Alamat </td>';
   echo '<td>'. $_POST['alamat'] . '</td>';
 echo'</tr>';
```  
* input select, kode untuk input ini berbeda karena valuenya juga berbeda, seperti halnya kode pada input radio button.  Hal yang akan dilakukan ialah membuat deklarasi untuk kemungkinan yang ada yaitu **value "SI" menjadi "Sistem Informasi"**, **value "Bio" menjadi "Biologi"**, **value "Mat" menjadi "Matematika"** dan **value "Fis" menjadi "Fisika"**. Dan yang paling cocok untuk tugas ini ialah if else, namun if else hanya dapat untuk dua kemungkinan yang masih berkaitan, maka dapat menggunakan if, elseif, else. Maka dari itu kodenya akan terlihat seperti berikut,
```php
 echo '<tr>';
  echo '<td> Program Studi </td>';
   echo '<td>';
    if ($_POST['prodi'] == "SI"){
       echo'Sistem Informasi';
    }
    elseif ($_POST['prodi'] == "Bio"){
        echo'Biologi';
    } 
    elseif ($_POST['prodi'] == "Mat"){
        echo'Matematika';
    }
    else {
        echo'Fisika';
    }
   echo '</td>';
 echo'</tr>';
```
* input checkbox, kali ini masih menggunakan if else karena pilihan sudah pasti dan memiliki name yang berbeda beda. Namun kondisinya sedikit lebih sulit dari sebelumnya, karena memilih pilihan lebih dari satu. Jika checkbox hanya bisa memilih satu maka akan seperti ini kodenya,
<br>![image](https://user-images.githubusercontent.com/62319865/84582306-a2ac4800-ae14-11ea-8f6a-c96f29c9ebcf.png)
<br><br> dan hasil outputnya akan seperti ini,<br>
![image](https://user-images.githubusercontent.com/62319865/84582312-ae980a00-ae14-11ea-985e-aff4fc0cfdf9.png)
![image](https://user-images.githubusercontent.com/62319865/84582320-bc4d8f80-ae14-11ea-8d50-3e9aba914fdc.png)
<br><br>
Hal tersebut bisa terjadi karena if elseif else, digunakan untuk pilihan yang memilki kemungkinan yang masih berkaitan maka jika telah ditemukan satu walau program bbelum selesai maka program akan berhenti. Namun akan berbeda jika if else hanya akan disandingkan, maka akan dapat memilih lebih dari satu. Seperti berikut,<br>
![image](https://user-images.githubusercontent.com/62319865/84582324-c2437080-ae14-11ea-8ea0-d9fba069006f.png)
![image](https://user-images.githubusercontent.com/62319865/84582327-c8395180-ae14-11ea-9b1b-a347985899ca.png)
<br><br>Namun hal tersebut memunculkan masalah baru ialah undifined index. Memang karena yang ditandai saja yang dapat dibaca nilainya atau valuenya, maka dari itu akan terjadi Notice seperti itu walau jawabannya benar. Hal tersebut dapat diselesaikan dengan **isset**. isset akan tetap membaca nilai meskipun komponen tersebut tidak dipilih. Sedangkan pada cara sebelumnya tidak akan dibaca nilainya, jika komponennya tidak dipilih. maka kodneya akan seperti berikut,
```php
echo '<tr>';
 echo '<td> Bahasa Pemograman yang dikuasai </td>';
 echo '<td>';
 
 if (isset($_POST['PASCAL/DELPHI']) == "NO")
 echo'PASCAL/DELPHI <br>';
 else{ 
    echo' ';
 }
 if (isset($_POST['C/C++']) == "NO")
 echo'C/C++ <br>';
 else{ 
    echo' ';
 }
 if (isset($_POST['VISUAL_BASIC']) == "NO")
 echo'VISUAL BASIC <br>';
 else{ 
    echo' ';
 }
echo '</td>';
echo'</tr>';
 
 echo '</table>'; 
```
<br>Maka kode keseluruhannya akan terlihat seperti ini,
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
   echo '<td>';
   if ( $_POST['gender'] == "L") {
    echo'Laki-Laki';
    }
   else{
    echo'Perempuan';
    }
   echo '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Alamat </td>';
   echo '<td>'. $_POST['alamat'] . '</td>';
 echo'</tr>';

 echo '<tr>';
  echo '<td> Program Studi </td>';
   echo '<td>';
    if ($_POST['prodi'] == "SI"){
       echo'Sistem Informasi';
    }
    elseif ($_POST['prodi'] == "Bio"){
        echo'Biologi';
    } 
    elseif ($_POST['prodi'] == "Mat"){
        echo'Matematika';
    }
    else {
        echo'Fisika';
    }
   echo '</td>';
 echo'</tr>';

 echo '<tr>';
 echo '<td> Bahasa Pemograman yang dikuasai </td>';
 echo '<td>';
 
 if (isset($_POST['PASCAL/DELPHI']) == "NO")
 echo'PASCAL/DELPHI <br>';
 else{ 
    echo' ';
 }
 if (isset($_POST['C/C++']) == "NO")
 echo'C/C++ <br>';
 else{ 
    echo' ';
 }
 if (isset($_POST['VISUAL_BASIC']) == "NO")
 echo'VISUAL BASIC <br>';
 else{ 
    echo' ';
 }
echo '</td>';
echo'</tr>';
 
 echo '</table>'; 
?>
```