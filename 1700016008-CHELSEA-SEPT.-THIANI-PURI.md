# Visualisasi-Informasi (UAS)
Visualisasi data dilihat oleh banyak bidang ilmu sebagai komunikasi visual modern. Visualisasi data adalah teknik menyajikan data secara visual melalui grafik, chart, peta dengan tujuan informasi tetap informatif dengan tampilan yang menarik dan mudah dipahami. Visualisasi data dapat menggambarkan relasi dan pola antara variabel yang ada dalam data. Tujuan pokok visualisasi data ialah untuk mengomunikasikan informasi secara jelas dan efektif melalui sarana grafis	

## Manfaat Visualisasi Data	
1. Mengkomunikasikan informasi secara jelas dan efisien kepada pengguna lewat grafik informasi	
2. Membantu pengguna dalam menganalisis dan penalaran tentang data dan bukti	
3. Membuat data yang kompleks bisa diakses, dipahami dan berguna	
4. Menghasilkan Komunikasi yang Efektif	
5. Pengambilan Keputusan Lebih Mudah	

## Framework yang digunakan pada visualisasi data ini adalah:	
1. Codeigniter v3.x.x (PHP Framework)	
2. Uikit v3.x.x (UI Framework)	
3. Google Charts (Visualization Framework)	

## Tahapan Visualisasi	

### 1. Menentukan data row yang akan kita olah.	
Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, misalnya, atau berasal dari sumber lain misalnya API sebuah sistem atau file excel. Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data.	

### 2. Menyusun problem statement.	
Data row pada poin 1 memuat variabel gender, semester, dan ipk untuk mahasiswa dengan nim tertentu. Tabel tersebut sudah memiliki informasi, misalnya, mahasiswa dengan nim 0786373 adalah laki-laki yang sedang menempuh semester 3 dan memiliki IPK 3.25. Tetapi data tersebut belum memiliki informasi secara menyeluruh yang dapat memberikan pengetahuan tertentu. Oleh sebab itu kita perlu untuk menyusun problem statemen yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna.	

### 3. Membuat data tabel dalam format cross tabulation.	
Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.	

### 4. Menentukan teknik visualisasi.	
Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.	

### 5. Menentukan layout.	
Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.<p>	

## Algoritma Konversi	
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:	
1. Buatlah variabel array C.	
2. Lakukan perulangan untuk setiap data.	
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.	
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.	

## Membuat Visualisasi Informasi Wilayah Berbasis Web
Hal yang dilakukan pertama kali yaitu mengeclone dari resource yang mempunyai sumber data di folder C:\xampp\htdocs. 
Pada jendela gitbash ketikkan git clone https://github.com/whoisarvian/maplinker.github.io
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/clone.PNG)

Selanjutnya, menjalankan server Apache dan Mysql pada aplikasi XAMPP
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/server.PNG)

Sebelum mengedit file di data.json, git pull terlebih dahulu untuk memastikan ada update data terbaru atau tidak.
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/pull.PNG)

Kemudian edit file data.json pada folder htdocs\maplinker.github.io\assets\ID\data.json sesuai Provinsi yang anda inginkan, disini saya memakai Provinsi Kalimantan Tengah.
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/edit1.PNG)
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/edit2.PNG)

Seteleh selesai mengedit lalu disimpan, kemudian buka melalui http://localhost/maplinker.github.io/ untuk melihat data yang telah di edit lalu akan muncul data di kanan map sesuai Provinsi mana yang di klik.
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/hasil.png)

Bila sudah berhasil kemudian klik pada Provinsi yang dipilih lalu akan muncul data seperti dibawah ini.<p>
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/data1.PNG)<p>
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/data2.PNG)<p>
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/data3.PNG)

Setelah menyelesaikan data, untuk mengupdate hasil dengan membuka jendela git bash lalu ketikkan perintah git add . lalu commit dengan perintah git commit -m "keterangan", lalu perintah git push origin master.

Untuk melihat hasil lebih lengkap nya, buka situs https://whoisarvian.github.io/maplinker.github.io/
![](https://github.com/chelseastp/UAS-Visualisasi-Informasi/blob/master/img/webmap.png)