# VISUALISASI INFORMASI

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

![1](https://user-images.githubusercontent.com/56033563/88065424-c5114e00-cb96-11ea-8351-d928c8b223f7.PNG)

![2](https://user-images.githubusercontent.com/56033563/88065550-f12ccf00-cb96-11ea-964d-57cc43194ea6.PNG)

![3](https://user-images.githubusercontent.com/56033563/88065780-3cdf7880-cb97-11ea-9e4d-731b42e3d600.PNG)

Untuk Apa Visualisasi Data? Manfaat dari visualisasi data diantaranya adalah:
* Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
* Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
* Membantu pengguna untuk menentukan keputusan.

Syarat Pengembangan:
* Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
* PHP (otomatis tersedia jika menggunakan Xampp).
* Mysql (otomatis tersedia jika menggunakan Xampp).

Untuk dapat menyajikan sejumlah besar informasi sekaligus maka kita perlu mengerjakan visualiasasi ini secara bertahap. Tahapan yang dapat kita lakukan adalah sebagi berikut:

1. Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, misalnya, atau berasal dari sumber lain misalnya API sebuah sistem atau file excel. Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data.

2. Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

3. Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

4. Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

**Menentukan Data Row**
Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file.

Studi kasus ini menggunakan sumber data dalam format file JSON. Oleh sebab itu kita memerlukan prosedur untuk mengkonversi data pada file JSON menjadi data dalam format Array PHP.

**Menyiapkan Data dalam File JSON**
Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori Github. Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter visin-gcharts/assets dan letakkan file json di dalamnya.

**Menyusun Problem Statement**
Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:

1. Bagaimana data penjualan berdasarkan region.
2. Bagaimana data penjualan berdasdarkan sales.
3. Bagaimana data penjualan berdasarkan produk.
4. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

Problem statement tidak terbatas seperti yang dicontohkan diatas. Penentuan problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.

Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.

**Tahap Visualisasi**
1. Lakukan clone dari link yang sudah disediakan ke folder C:\xampp\htdocs

![4](https://user-images.githubusercontent.com/56033563/88070050-6f3fa480-cb9c-11ea-9f86-5ca39776915d.PNG)

2. Jalankan Apache dan MySQL pada XAMPP

![5](https://user-images.githubusercontent.com/56033563/88070190-9bf3bc00-cb9c-11ea-8382-3a2c02e4044a.PNG)

3. Buka situs yang telah disediakan untuk melakukan tes apakah sudah sesuai atau belum

![6](https://user-images.githubusercontent.com/56033563/88070380-d2313b80-cb9c-11ea-8667-d55298739b3e.PNG)

4. Lalu sebelum melakukan editing di file **data.json**, lakukan git pull terlebih dahulu untuk mengetahui apakah ada data yang di-update didalamnya atau tidak

![7](https://user-images.githubusercontent.com/56033563/88070627-16bcd700-cb9d-11ea-9030-48e582722ed6.PNG)

5. Setelah melakukan git pull, kemudian bisa melakukan edit data.json dan menambahkan data kita didalamnya

![8](https://user-images.githubusercontent.com/56033563/88070877-61d6ea00-cb9d-11ea-953f-70cb43ebc9f7.PNG)

![9](https://user-images.githubusercontent.com/56033563/88071217-c1cd9080-cb9d-11ea-9727-91ad42de04d6.PNG)

6. Kemudian jika sudah selesai mengedit file, simpan dan buka http://localhost/maplinker.github.io/ untuk melihat hasil data kita

![10](https://user-images.githubusercontent.com/56033563/88071481-140eb180-cb9e-11ea-82dd-3b2edd3cf539.PNG)

7. Jika berhasil akan muncul hasil penambahan data yang sudah dimasukkan

![11](https://user-images.githubusercontent.com/56033563/88072253-04439d00-cb9f-11ea-9b4b-235a514dbb0d.PNG)

![12](https://user-images.githubusercontent.com/56033563/88072326-19b8c700-cb9f-11ea-8f57-33f13ea36a80.PNG)

![13](https://user-images.githubusercontent.com/56033563/88072497-4bca2900-cb9f-11ea-9392-f4586081f176.PNG)

8. Lalu jika sudah selesai, ketika ingin melakukan push/update ke master di github, jangan lupa di git pull terlebih dahulu 

![7](https://user-images.githubusercontent.com/56033563/88070627-16bcd700-cb9d-11ea-9030-48e582722ed6.PNG)

9. Kemudian ketikkan perintah di jendela GIT yaitu **git add .** , kemudian **git commit -m "judul update"** lalu ****git push origin master****

10. Buka situs https://whoisarvian.github.io/maplinker.github.io/ untuk melihat hasilnya

![14](https://user-images.githubusercontent.com/56033563/88072958-d90d7d80-cb9f-11ea-92f4-afb390a6f0c7.PNG)