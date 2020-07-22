# **Dokumentasi Proses Visualisasi Data Web Aplikasi Map Linker**

***

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Persiapan Data Row

Data yang akan di Visualisasikan pada proyek kali ini merupakan data yang memiliki cakupan tiap Provinsi, setiap data diharapkan  mampu memberikan informasi yang ada pada provinsi tersebut. Pada tugas ini, penulis membuat visualisasikan data proyeksi jumlah kelahiran dan kematian penduduk pada provinsi DKI Jakarta. Berikut data yang berhasil dikumpulkan oleh penulis :

![Table UAS](https://user-images.githubusercontent.com/56098129/88208469-74275580-cc7b-11ea-8ac1-ebcf62fb924e.PNG)

## Menyiapkan Data JSON

Pada visualisasi berbasis web ini, untuk menampilkan data yang telah disiapkan, maka data harus dirubah kedalam bentuk JSON(JavaScript Object Notation). Berikut langkah-langkah dalam memasukkan data ke dalam data.json pada proyek ini:

1. Masuk ke file **data.json** pada repository **assets/ID/data.json**;
2. Cari **“ID”** 14 dan **“Kode”** 31 untuk menambahkan data pada provinsi DKI Jakarta, seperti berikut:
    >"ID": 14,<br>
    "kode": 31,
3. Pada atribut **“SUMBER”** tuliskan dari mana sumber data diperoleh,seperti berikut:
    >  "SUMBER": "Badan Pusat Statistik (BPS) Indonesia",
4. Pada **“title”** tuliskan judul chart yang ingin dibuat, seperti berikut:
    > "title": "Proyeksi Jumlah Kelahiran & Kematian Penduduk di Provinsi DKI Jakarta",
5. pada **“charts”** isikan data yang ingin ditampilkan, seperti berikut:
6. pada **“type”** menuliskan jenis type chart yang diinginkan, seperti berikut:
    > "type": "BarChart"<br>
    > "type": "ScatterChart"<br>
    > "type": "LineChart"<br>
7. pada **“columns”** untuk menuliskan jenis label yang ada pada chart, seperti berikut:
    > "columns": [
      "Label",<br>
      "Proyeksi Jumlah Kelahiran Penduduk",<br>
      "Proyeksi Jumlah Kematian Penduduk"<br>
       ],<br>

8. Pada **“data”** masukkan data  yang di miliki berdasarkan format data key-value.

9. Berikut data yang penulis tambahkan pada provinsi DKI Jakarta:<br>
a. Menambahkan data dalam bentuk **Bar Chart**<br>
![UAS 2](https://user-images.githubusercontent.com/56098129/88074169-440b8400-cba1-11ea-8252-ee1789aa8b22.PNG)<br>
b. Menambahkan data dalam bentuk Scatter Chart<br>
![UAS 3](https://user-images.githubusercontent.com/56098129/88074171-44a41a80-cba1-11ea-8b26-8e3b9c1d7292.PNG)<br>
c. Menambahkan data dalam bentuk Line Chart<br>
![UAS 4](https://user-images.githubusercontent.com/56098129/88074174-453cb100-cba1-11ea-8bc9-a2f382132c19.PNG)

10. Terakhir merubah warna map, seperti gambar berikut :<br>
![UAS 5](https://user-images.githubusercontent.com/56098129/88074175-453cb100-cba1-11ea-85de-dc9112fc45be.PNG)

Setelah data sudah dimasukkan, maka harus dilakukan pengujian terlebih dahulu pada localhost, untuk memastikan data berhasil ditampilkan dan sesuai dengan yang dimasukkan. Setelah data berhasil di tampilkan data dan sesuai dengan visualisasi yang diinginkan, lalu dapat di push ke repository yang telah tersedia.

## Berikut Hasil Dari Visualisasi Data "Proyeksi Jumlah Kelahiran & Kematian Penduduk di Provinsi DKI Jakarta"

![UAS 6](https://user-images.githubusercontent.com/56098129/88074176-45d54780-cba1-11ea-8631-58d03f0a4c5d.PNG)

![UAS 7](https://user-images.githubusercontent.com/56098129/88074177-466dde00-cba1-11ea-8326-21fe82423aee.PNG)

## Tampilan Tiga Infografik Yang DiBuat<br>
![UAS 8](https://user-images.githubusercontent.com/56098129/88074178-47067480-cba1-11ea-8ed0-14f75753dbf4.PNG)
![UAS 9](https://user-images.githubusercontent.com/56098129/88074180-47067480-cba1-11ea-839d-e4125821843c.PNG)
![UAS 10](https://user-images.githubusercontent.com/56098129/88074181-479f0b00-cba1-11ea-8ee1-c9d510381d9d.PNG)
