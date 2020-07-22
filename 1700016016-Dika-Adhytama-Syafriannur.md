# Dokumentasi proses Visualisasi Data aplikasi MapLinker

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.


## Menyiapkan Data Row
Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiwa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah **Data Banyak Kecamatan Kalimantan Timur Pada Tahun 2015**. Berikut adalah data yang berhasil dikumpulkan :

### Data Banyak Kecamatan Kalimantan Timur Pada Tahun 2015

![image](https://user-images.githubusercontent.com/43957406/88143806-71504480-cc2a-11ea-9e29-04c53bd20ca1.png)

## Menyiapkan Data JSON

Dari data Row yang telah disiapkan kemudian di masukkan pada file data.json sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Kalimantan Timur maka edit pada script dengan `ID = 21` dan `kode = 64`. Kemudian Tambahkan pada atribut `"charts"` :

![image](https://user-images.githubusercontent.com/43957406/88145108-84641400-cc2c-11ea-9c01-f2aebbc3bb6c.png)

Dalam pembuatan sebuah chart (diagram) agar data dapat mudah di pahami berikan judul dari chart yang akan di buat **"Data Banyak Kecamatan Kalimantan Timur Pada Tahun 2015"** dengan tipe chart yang dipilih adalah Column yang digunakan untuk menunjukkan perubahan data dalam periode waktu tertentu atau menggambarkan perbandingan antar beberapa item. Data di tuliskan berdasarkan format data key-value yang biasanya di render dalam kurung kurawal.

> "data" {
> "key" : "value",
> "key" : "value",
> "key" : "value"
> }

![image](https://user-images.githubusercontent.com/43957406/88145269-c3926500-cc2c-11ea-8611-ade6935fca6d.png)

Setelah data berhasil dimasukkan maka harus di lakukan pengujian terlebih dahulu untuk memastikan data berhasil ditampilkan sekaligus menghindari kesalahan saat push pada repository. Setelah data berhasil di tampilkan data dapat di push ke repository yang telah tersedia.

Berikut hasil dari Visualisasi Data Banyak Kecamatan Kalimantan Timur Pada Tahun 2015.
Data keseluruhan MapLinker dapat dilihat pada [MapLinker](https://whoisarvian.github.io/maplinker.github.io/)

![image](https://user-images.githubusercontent.com/43957406/88146873-081f0000-cc2f-11ea-9ab2-4c40accacc6b.png)

## Tampilan Grafik Data Banyak Kecamatan Kalimantan Timur Pada Tahun 2015
![image](https://user-images.githubusercontent.com/43957406/88146719-d0b05380-cc2e-11ea-8b2f-7be54b15dba1.png)