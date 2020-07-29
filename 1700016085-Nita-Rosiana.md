# UAS - VISUALISASI INFORMASI

***
Visualisasi data merupakan representasi data atau informasi dalam bentuk grafik, bagan, atau format visual lainnya. Tujuan utamanya adalah untuk memperlihatkan hubungan antara suatu data dengan data lainnya. Dengan melakukan visualisasi data kita dapat melihat pola dan tren dari suatu data. apalagi saat ini kita memasuki era big data dimana data menjadi komoditas yang sangat penting. Visualisasi data tidak hanya dilakukan oleh data analyst dan data scientist, sekarang kegiatan ini juga sudah dilakukan di segala bidang seperti dibagian marketing,finance,design,dll.

## Jenis-Jenis visualisasi data
Sekarang saatnya kita mengenal jenis jenisnya, karena setiap kasus memerlukan cara penanganannya tersendiri agar hasilnya maksimal, berikut beberapa jenis visualisasi data:
* Line Chart
* Area Chart
* Bar Chart
* Histogram
* Scatter plot
* Bubble Chart
* Pie Chart
* Gauge
* Map
* Heat Map
* Frame Diagram

## Poin Penting Dalam Visualisasi Data
1. Tampilannya menarik
1. Scalable
1. Informasinya valid
1. Accessable
1. Terupdate

## Tools visualisasi data
Banyak sekali tools yang bisa digunakan untuk data visualization, berikut beberapa diantaranya:
* Tableau
* Infogram
* ChartBlocks
* DataWrapper
* D3.JS
* Google Charts
* Fusion Charts
* Chart.js
* Grafana
* Chartist.js
* Polymaps
* Seaborn
* Matplotlib

## Manfaat visualisasi data
1. Membawa Wawasan Lebih Cepat
1. Membuat Keputusan yang Lebih Cerdas dan Lebih Cepat
1. Memberdayakan orang dengan Advanced Analytics
1. Meningkatkan Nilai Produk atau Jasa
1. Meluangkan Lebih Sedikit Waktu untuk Permintaan Analisis Kustom

## Tahapan Visualisasi
Tahapan yang dapat kita lakukan adalah sebagi berikut:
1. Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi.Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data.
1. Menyusun problem statement yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna.
1. Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.
1. Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart.
1. Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus.

## Visualisasi Informasi Berbasis Web
Langkah pertama yang harus dilakukan adalah meng clone dari sumber data https://github.com/whoisarvian/maplinker.github.io.git. Clone pada folder C:\xampp\htdocs
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/1.PNG)

Setelah itu jalankan server Apache dan MySql di xampp
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/2.PNG)

Git pull terlebih dahulu untuk mengetahui apakah ada data yang diupdate atau tidak
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/3.PNG)

Lalu edit file data.json sesuai provinsi yang dinginkan (Sulawesi Tengah)
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/4.PNG)

Kemudian simpan dan buka di http://localhost/maplinker.github.io/ dan lihat hasilnya
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/5.PNG)

Jika sukses, akan muncul gambar sesuai data yang telah diisi

![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/6.PNG)

![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/7.PNG)

Setelah itu git pull dulu sebelum di push ke master di github
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/3.PNG)

Lalu update hasilnya dengan mengetikkan perintah git add . -> git commit -m "upadate sulawesi tengah" -> git push origin master

![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/9.PNG)

Lihat hasil nya di https://whoisarvian.github.io/maplinker.github.io/
![](https://github.com/nitarosiana/DokumentasiKP/blob/master/docs%20visin/8.PNG)