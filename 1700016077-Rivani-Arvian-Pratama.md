# Dokumentasi proses Visualisasi Data aplikasi MapLinker

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Menyiapkan Data Row 
Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiwa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah data Jumlah Penduduk berdasarkan jenis kelamin dan umur di Provinsi Jawa Timur.

## Menyiapkan Data JSON
Dari data Row yang telah disiapkan kemudian di masukkan pada file `data.json` sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Jawa Timur maka edit pada script dengan `ID = 8` dan  `kode =  35`. Kemudian Tambahkan pada atribut `"charts" :`
 
![image](https://user-images.githubusercontent.com/55955184/88138934-e87cdd00-cc18-11ea-87fe-91d29fffc9c5.png)
 
Dalam pembuatan sebuah chart (diagram) agar data dapat mudah di pahami berikan judul dari chart yang akan di buat “Data Jumlah Penduduk berdasarkan jenis kelamin dan umur” dengan tipe chart yang dipilih adalah BarChart, ScatterChart dan LineChart. Data di tuliskan berdasarkan format data key-value yang biasanya di render dalam kurung kurawal.
>"data" { <br>
<space>"key" : "value", <br>
"key" : "value", <br>
"key" : "value" <br>
}

![image](https://user-images.githubusercontent.com/55955184/88139069-2bd74b80-cc19-11ea-9584-9b91d61c1a80.png)

![image](https://user-images.githubusercontent.com/55955184/88139127-45789300-cc19-11ea-9842-4f73f2f6a7b9.png)

![image](https://user-images.githubusercontent.com/55955184/88139147-545f4580-cc19-11ea-9b06-0db37967e3a1.png)  

Setelah data berhasil dimasukkan maka harus di lakukan pengujian terlebih dahulu untuk memastikan data berhasil ditampilkan sekaligus menghindari kesalahan saat push pada repository. Setelah data berhasil di tampilkan data dapat di push ke repository yang telah tersedia.

### Berikut hasil dari Visualisasi Data Jumlah Penduduk berdasarkan jenis kelamin dan umur di Jawa Timur
Data keseluruhan MapLinker dapat dilihat pada [MapLinker](https://whoisarvian.github.io/maplinker.github.io/)

![peta](https://user-images.githubusercontent.com/55944547/88017894-33372000-cb59-11ea-89be-43c6361e3344.PNG)


### Tampilan Grafik Data Jumlah Penduduk berdasarkan jenis kelamin dan umur di Jawa Timur
 
![image](https://user-images.githubusercontent.com/55955184/88139256-87a1d480-cc19-11ea-87a4-cd9ab87d8cbb.png)


