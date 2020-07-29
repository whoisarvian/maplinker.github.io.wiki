# VISUALISASI INFORMASI - UAS


Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

### Manfaat Visualisasi Data

1. Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
2. Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
3. Membantu pengguna untuk menentukan keputusan.

### Syarat Pengembangan
* Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
* PHP (otomatis tersedia jika menggunakan Xampp).
* Mysql (otomatis tersedia jika menggunakan Xampp).

### Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.x.x (PHP Framework)
* Uikit v3.x.x (UI Framework)
* Google Charts (Visualization Framework)

### Tahapan Visualisasi

##### 1. Menentukan data row yang akan kita olah. 

Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, misalnya, atau berasal dari sumber lain misalnya API sebuah sistem atau file excel. Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data. 

#### 2. Menyusun problem statement.

Data row pada poin 1 memuat variabel gender, semester, dan ipk untuk mahasiswa dengan nim tertentu. Tabel tersebut sudah memiliki informasi, misalnya, mahasiswa dengan nim 0786373 adalah laki-laki yang sedang menempuh semester 3 dan memiliki IPK 3.25. Tetapi data tersebut belum memiliki informasi secara menyeluruh yang dapat memberikan pengetahuan tertentu. Oleh sebab itu kita perlu untuk menyusun problem statemen yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna.

#### 3. Membuat data tabel dalam format cross tabulation.

Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

#### 4. Menentukan teknik visualisasi. 

Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.
Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

### Algoritma Konversi

Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. 
* Buatlah variabel array C.
* Lakukan perulangan untuk setiap data.
* Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
* Jika terdapat region yang sama dalam C maka jumlahkan unit.

### Perencanaan Visualisasi Informasi berbasis Web

Hal pertama yang bisa dilakkan adalah clone dari resource yang memiliki sumber data pada folder C:\xampp\htdocs

https://github.com/whoisarvian/maplinker.github.io.git

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/clone.png">


Kemudian jalan kan server Apache dan MySQL pada XAMPP

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/server.png">


Edit data di file data.json.Namun sebelum itu git pull terlebih dahulu untuk refresh data apakah ada update data atau tidak

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/pull.png">


Kemudian edit file data.json yang terletak di C:\xampp\htdocs\maplink.github.io\assets\ID sesuai provinsi yang diinginkan

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/edit.png">
<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/edit2.png">


Setelah di edit, simpan hasilnya. Buka melalui http://localhost/maplinker.github.io/ untuk melihat hasil data yang telah diedit

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/hasil.png">


Jika berhasil, akan muncul data yang sudah dimasukkan 

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/1.png">
<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/2.png">
<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/3.png">


setelah selesai, git pull terlebih dahulu sebelj push ke master di github

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/refresh.png">


Update hasilnya dengan mengetikkan perintah di jendela git bash dengan git add . , kemudian git commit -m "judul update" lalu git push origin master

Buka situs https://whoisarvian.github.io/maplinker.github.io/ untuk melihat hasilnya

<img src="https://github.com/rsramadhani/UAS-Visualisasi-Informasi/blob/master/img/web.png">