# Dokumentasi Visualisasi Data Aplikasi Maplinker

***
Berdasarkan data guru di Indonesia laman [dapo.dikdasmen.kemdikbud.go.id.](dapo.dikdasmen.kemdikbud.go.id.), terdata total 2.724.116 jumlah guru aktif yang sedang bertugas di berbagai provinsi. Provinsi Gorontalo merupakan salah satu provinsi yang memiliki sedikit guru yang bertugas dengan jumlah total 14.798. Oleh karena itu untuk menampilkan informasi yang lebih rinci terkait jumlah guru di Provinsi Gorontalo, analisis eksplorasi data diperlukan untuk membuat data lebih hidup, maka dilakukan visualisasi data. Visualisasi data adalah cara (solusi) mengkomunikasikan data abstrak, membantu pemahaman data dengan memanfaatkan sistem visual manusia. Hasil visualisasi ini adalah grafik yang efektif dan menarik yang tepat untuk data dan berjalan di atas platform aplikasi. Berikut tahapan dalam melakukan visualisasi data guru di Provinsi Gorontalo :
***
## 1. Menyiapkan Data Row
Untuk mendapatkan data guru di provinsi di Gorontalo maka kita perlu mengunduh data melalui [dapo.dikdasmen.kemdikbud.go.id.](dapo.dikdasmen.kemdikbud.go.id.) . Data guru yang akan saya visualisasikan adalah jumlah data guru  aktif di SD, SMP, dan SMA berjenis kelamin laki-laki dan perempuan. Berikut tabel data row : 

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20Row.jpg)

***
## 2. Menyiapkan Data JSON
Setelah mendapatkan data row yang ingin kita visualisasikan, maka selanjutnya kita perlu mengubah data row menjadi format data JSON dengan cara mengubah pada file data.json pada aplikasi Maplinker. berikut format data.json yang perlu di input berdasarkan provnsi pada file data.json : 

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20Awal.jpg)

Pada file tersebut setiap Provinsinya memiliki sebuah ID dan Kode Provinsi masing-masing. Oleh karena itu kita akan mengubah data provinsi Gorontalo dengan ID = 3 dan kode provinsi = 35. Setelah itu kita perlu memasukan data json pada atribut **'chart'**. Data yang perlu kita isikan adalah **'title'** = untuk memberi judul grafik data, **'type'** = untuk menentukan type chart seperti apa yang akan kita gunakan untuk visualisasi data, **'columns'** = untuk menentukan jumlah kolom pada data, dan terahir 'data' = yang berisi informasi data JSON yang akan kita tampilkan. Karena saya akan memvisualisasikan 3 data dengan 3 type chart yang berbeda ( BarChart ( Data Guru SD ), ScatterChart ( Data Guru SMP ), dan LineChart ( Data Guru SMA ) ) maka kita perlu mengisi 3 kali pada atribut 'chart'. Berikut hasilnya : 
1. Data Guru SD

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SD.jpg)

2. Data Guru SMP

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SMP.jpg)

3. Data Guru SMA

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SMA.jpg)

***
## 3. Menampilkan hasil visualisasi data pada Aplikasi Maplinker
Setelah selesai menambahkan isi data json maka pastikan kita telah maka kita perlu menguji cobanya terlebih dahulu pada perangkat kita sebelum melakukan push pada repository github aplikasi maplinker. Tindakan ini dilakukan agar data tidak crash dengan milik mahasiswa lain. Berikut hasil visualisasi data jumlah guru di Provinsi Gorontalo (bisa cek hasil seluruh mahasiswa pada aplikasi maplinker [disini](https://whoisarvian.github.io/maplinker.github.io/) 
1. Tampilan Aplikasi Maplinker

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Maplinker.jpg)

2. Tampilan Visualisasi Data pada Provinsi Gorontalo

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Gorontalo.jpg)

3. Tampilan Visualisasi Data Guru SD Provinsi Gorontalo

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SDSD.jpg)

4. Tampilan Visualisasi Data Guru SMP Provinsi Gorontalo

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SMPSMP.jpg)

5. Tampilan Visualisasi Data Guru SMA di Provinsi Gorontalo

![](https://github.com/Saif45/uasvisin.github.io/blob/master/Data%20SMA%20Chart.jpg)

***
## TRIMAKASIH