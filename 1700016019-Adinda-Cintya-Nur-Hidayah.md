# Dokumentasi proses Visualisasi Data aplikasi MapLinker

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Menyiapkan Data Row 
Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiwa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah data jumlah Bandara Udara yang ada di Provinsi Kalimantan Timur.
Berikut adalah data yang berhasil dikumpulkan :

![data awal](https://user-images.githubusercontent.com/55944547/88017678-ba37c880-cb58-11ea-9906-9ccfa742abf9.PNG)
 
## Menyiapkan Data JSON
Dari data Row yang telah disiapkan kemudian di masukkan pada file `data.json` sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Kalimantan Timur maka edit pada script dengan `ID = 21` dan  `kode =  64`. Kemudian Tambahkan pada atribut `"charts" :`
 
![1](https://user-images.githubusercontent.com/55944547/88017783-f9661980-cb58-11ea-8eae-72a186d9b24a.PNG)
 
Dalam pembuatan sebuah chart (diagram) agar data dapat mudah di pahami berikan judul dari chart yang akan di buat “Data Bandar Udara di Kalimantan Timur 2020” dengan tipe chart yang dipilih adalah Column yang digunakan untuk membandingkan nilai pada tiap kategorinya. Data di tuliskan berdasarkan format data key-value yang biasanya di render dalam kurung kurawal.
>"data" { <br>
<space>"key" : "value", <br>
"key" : "value", <br>
"key" : "value" <br>
}

![2 data bandara](https://user-images.githubusercontent.com/55944547/88017773-f539fc00-cb58-11ea-9697-985c3662099e.PNG)

![3](https://user-images.githubusercontent.com/55944547/88017780-f834ec80-cb58-11ea-9080-720db353191b.PNG)  

Setelah data berhasil dimasukkan maka harus di lakukan pengujian terlebih dahulu untuk memastikan data berhasil ditampilkan sekaligus menghindari kesalahan saat push pada repository. Setelah data berhasil di tampilkan data dapat di push ke repository yang telah tersedia.

### Berikut hasil dari Visualisasi Data Bandar Udara di Kalimantan Timur
Data keseluruhan MapLinker dapat dilihat pada [MapLinker](https://whoisarvian.github.io/maplinker.github.io/)

![peta](https://user-images.githubusercontent.com/55944547/88017894-33372000-cb59-11ea-89be-43c6361e3344.PNG)


### Tampilan Grafik Data Bandar Udara di Kalimantan Timur
 
 ![peta dan data](https://user-images.githubusercontent.com/55944547/88017890-30d4c600-cb59-11ea-8424-efa70e4930ef.PNG)

