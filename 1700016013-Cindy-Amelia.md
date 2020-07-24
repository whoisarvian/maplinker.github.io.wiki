# Dokumentasi Proses Visualisasi Data Aplikasi MapLinker
Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Menyiapkan Data Row
Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiwa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah data jumlah Penduduk Berdasarkan Agama yang dianut di Provinsi Maluku Utara. Berikut adalah data yang berhasil dikumpulkan:

![Malut](https://user-images.githubusercontent.com/61260723/88369073-70015200-cdb9-11ea-8790-7e9ca8f61817.PNG)

## Menyiapkan Data JSON
Dari data Row yang telah disiapkan kemudian di masukkan pada file data.json sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Maluku Utara maka edit pada script dengan ID = 9 dan kode = 81. Kemudian Tambahkan pada atribut "charts" :