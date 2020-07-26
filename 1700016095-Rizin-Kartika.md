 1.	Pengantar

 A.	Pengertian Visualisasi Data

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

 B.	Tujuan Visualisasi Data
 
Tujuan utama dari visualisasi data adalah untuk mengkomunikasikan informasi secara jelas dan efisien kepada penggunanya melalui grafik infomasi yang dipilih, seperti tabel atau grafik. Visualisasi yang efektif membantu penggunanya dalam menganalisa dan penalaran tentang data dan bukti, sehingga data yang kompleks menjadi mudah dipahami dan berguna.

 C.	Jenis-jenis charts dan fungsinya

 1)	Column charts (Grafik Kolom)

Grafik Kolom berguna untuk menunjukkan perubahan data dalam periode waktu tertentu atau menggambarkan perbandingan antar beberapa item.

 2)	Line charts (Grafik Garis)

Grafik garis dapat menunjukkan data secara terus menerus atau berkelanjutan selama periode waktu tertentu. Grafik ini sangat ideal untuk menampilkan tren data pada interval/rentang waktu yang sama.

 3)	Pie charts (Grafik lingkaran)

Grafik lingkaran menunjukkan ukuran dari suatu item dalam suatu rangkaian data, secara proporsional terhadap jumlah dari keseluruhan item. Poin atau nilai dari item-item tersebut ditunjukkan dalam bentuk presentase dari keseluruhan data (dalam bentuk satu lingkaran).

 4)	Bar charts (Grafik batang)

Grafik batang menggambarkan perbandingan antar beberapa item.

 5)	Area charts (Grafik bidang)

Grafik bidang menekankan besarnya perubahan dari waktu ke waktu.

 6)	XY (scatter) charts (Grafik penyebaran)

Grafik penyebaran menunjukkan hubungan antara nilai numerik pada beberapa rangkaian data.

 7)	Stock charts (Grafik stok)

Grafik stok banyak digunakan untuk menggambarkan fluktuasi harga stok. Namun grafik ini juga dapat digunakan untuk data ilmiah. Sebagai contoh, kita dapat menggunakannya untuk menunjukkan fluktuasi suhu harian.

 8)	Surface charts (Grafik permukaan)

Grafik permukaan berguna untuk mencari kombinasi yang optimal dari 2 rangkaian data. Seperti dalam peta topografi, warna dan pola menunjukkan daerah yang berada dalam kisaran nilai yang sama.

 9)	Doughnut charts (Grafik donat)

Seperti grafik lingkaran, grafik donat menunjukkan hubungan dari suatu bagian dengan keseluruhan data, tetapi dapat berisi lebih dari satu rangkaian data.

 10)	Bubble charts (Grafik gelembung)

Data diatur dalam kolom sehingga nilai-nilai x (horizontal) tercantum pada kolom pertama (kiri) dan nilai-nilai y (vertical) yang sesuai dan nilai-nilai ukuran gelembung tercantum dalam kolom yang berdekatan, dapat diplot dalam grafik gelembung.

 11)	Radar charts (Grafik radar)

Grafik radar membandingkan nilai keseluruhan dari sejumlah rangkaian data


 2.	Membuat Visualisasi Data Persentase Luas Wilayah, Jumlah Desa Data Tahun 2013 dan Jumlah Ekspor Data Tahun 2009-2013 di Propinsi Nusa Tenggara Barat.

 a)	 Data jumlah Desa tahun 2013 di NTB (menggunakan Bar chart)

Langkah –langkahnya sebagai berikut :
 -	Melakukan clone pull data code maplinker dari github di computer local dan letakkan di dalam xampp;htdocs
 -	Membuka file assets;ID;Data Json

 ![1](https://user-images.githubusercontent.com/63991520/88482172-d6d56580-cf89-11ea-9932-dc0703f95b29.png)

 ![2](https://user-images.githubusercontent.com/63991520/88482174-db9a1980-cf89-11ea-8e42-0f727ff3ca45.png)

 -	Melakukan edit pada data json sesuai Propinsi yang dipilih seperti pada gambar

 ![3](https://user-images.githubusercontent.com/63991520/88482179-e05ecd80-cf89-11ea-8ded-8719470f1fe9.png)

Keterangan gambar : Type menunjukkan tipe dari chart yang akan kita gunakan yaitu Bar chart, Columns mengenai Data apa yang akan ditampilkan dan Data mendeskripsikan Data dari Columns, seperti Nama Kabupaten dan jumlah Desa untuk setiap Kabupaten di Propinsi Nusa Tenggara Barat.

b)	Data Volume Ekspor Provinsi Nusa Tenggara Barat Tahun 2008-2013

 ![4](https://user-images.githubusercontent.com/63991520/88482183-e5238180-cf89-11ea-8fbf-eafa6c35f83d.png)

c)	Data Persentase Luas Wilayah Provinsi Nusa Tenggara Barat

 ![5](https://user-images.githubusercontent.com/63991520/88482186-e94f9f00-cf89-11ea-931b-7cf6ecb86e2e.png)

 -	Membuka hasil dari data yang telah dimasukkan dengan cara membuka xampp; start Apache dan mysql.

 ![6](https://user-images.githubusercontent.com/63991520/88482188-ee145300-cf89-11ea-84cc-aef0a1ee9d18.png)

 -	Membuka http://localhost/uas%20visin/maplinker.github.io/ pada browser, maka akan muncul tampilan seperti pada gambar 

![7](https://user-images.githubusercontent.com/63991520/88482278-74c93000-cf8a-11ea-918f-8d01c6ec5b61.png)

 -	Mengklik Propinsi yang dipilih pada Map, maka akan tampil data-data sesuai yang di masukkan, seperti pada gambar 

 ![8 ](https://user-images.githubusercontent.com/63991520/88482281-798de400-cf8a-11ea-8610-5903f0248409.png)

 ![9](https://user-images.githubusercontent.com/63991520/88482283-7dba0180-cf8a-11ea-9459-cd051d9b5a7c.png)


