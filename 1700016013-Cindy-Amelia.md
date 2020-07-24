# Dokumentasi Proses Visualisasi Data Aplikasi MapLinker
Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Menyiapkan Data Row
Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiwa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah data jumlah Penduduk Berdasarkan Agama yang dianut di Provinsi Maluku Utara. Berikut adalah data yang berhasil dikumpulkan:

![Malut](https://user-images.githubusercontent.com/61260723/88369073-70015200-cdb9-11ea-8790-7e9ca8f61817.PNG)

## Menyiapkan Data JSON
Dari data Row yang telah disiapkan kemudian di masukkan pada file data.json sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Maluku Utara maka edit pada script dengan ID = 9 dan kode = 81. Kemudian Tambahkan pada atribut "charts" :

![Coding1](https://user-images.githubusercontent.com/61260723/88369494-5ca2b680-cdba-11ea-82c8-48738ce2ace7.PNG)

Dalam pembuatan sebuah chart (diagram) agar data dapat mudah di pahami berikan judul dari chart yang akan di buat “Persentase Jumlah Penduduk Menurut Agama yang Dianut” dengan tipe chart yang dipilih adalah Column yang digunakan untuk membandingkan nilai pada tiap kategorinya. Data di tuliskan berdasarkan format data key-value yang biasanya di render dalam kurung kurawal.

![Coding2](https://user-images.githubusercontent.com/61260723/88370211-cff8f800-cdbb-11ea-84ec-2dce111207f8.PNG)

![Coding3](https://user-images.githubusercontent.com/61260723/88370255-e737e580-cdbb-11ea-90fa-6ec3796dd10c.PNG)

Setelah data berhasil dimasukkan maka harus di lakukan pengujian terlebih dahulu untuk memastikan data berhasil ditampilkan sekaligus menghindari kesalahan saat push pada repository. Setelah data berhasil di tampilkan data dapat di push ke repository yang telah tersedia.

## Berikut hasil Visualisasi Data Persentase Jumlah Penduduk menurut Agama yang dianut di Maluku Utara
Data keseluruhan MapLinker dapat dilihat pada MapLinker

![Indonesia](https://user-images.githubusercontent.com/61260723/88370291-f9b21f00-cdbb-11ea-80ce-2e32b3c4fce7.PNG)

## Tampilan Grafik Persentase Jumlah Penduduk menurut Agama yang dianut di Maluku Utara
![Peta Malut](https://user-images.githubusercontent.com/61260723/88370310-0171c380-cdbc-11ea-8d61-e7b844d8ec0e.PNG)  ![Data Malut](https://user-images.githubusercontent.com/61260723/88370323-0767a480-cdbc-11ea-918e-97bde3cb6314.PNG)