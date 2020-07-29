# **Dokumentasi Proses Visualisasi Data Web Aplikasi Map Linker**

***

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Menyiapkan Data JSON

Pada visualisasi berbasis web ini, untuk menampilkan data yang telah disiapkan, maka data harus dirubah kedalam bentuk JSON(JavaScript Object Notation). Berikut langkah-langkah dalam memasukkan data ke dalam data.json pada proyek ini:

1. Masuk ke file **data.json** pada repository **assets/ID/data.json**;
2. Cari **“ID”** 14 dan **“Kode”** 31 untuk menambahkan data pada provinsi DKI Jakarta, seperti berikut:
    >"ID": 6,<br>
    "kode": 3329,
3. Pada atribut **“SUMBER”** tuliskan dari mana sumber data diperoleh,seperti berikut:
    >  "SUMBER": "Peta Dasar BAKOSURTANAL Skala 1 : 250.000",
4. Pada **“title”** tuliskan judul chart yang ingin dibuat, seperti berikut:
    > "title": "JUMLAH MAKANAN DI JAWA TENGAH",
5. pada **“charts”** isikan data yang ingin ditampilkan, seperti berikut:
6. pada **“type”** menuliskan jenis type chart yang diinginkan, seperti berikut:
    > "type": "PieChart"<br>
7. pada **“columns”** untuk menuliskan jenis label yang ada pada chart, seperti berikut:
    > "columns": [
      "Label",<br>
      "Jumlah Makanan"<br>
       ],<br>

8. Pada **“data”** masukkan data  yang di miliki berdasarkan format data key-value.

9. Berikut data yang penulis tambahkan pada provinsi JAWA TENGAH:<br>
a. Menambahkan data dalam bentuk **Pie Chart**<br>
![1](https://user-images.githubusercontent.com/62318506/88372185-9c1fd180-cdbf-11ea-91eb-2aedca0167b1.PNG)<br>

10. Terakhir merubah warna map, seperti gambar berikut :<br>
![2](https://user-images.githubusercontent.com/62318506/88372192-9f1ac200-cdbf-11ea-920f-b40ca2300592.PNG)

Setelah data sudah dimasukkan, maka harus dilakukan pengujian terlebih dahulu pada localhost, untuk memastikan data berhasil ditampilkan dan sesuai dengan yang dimasukkan. Setelah data berhasil di tampilkan data dan sesuai dengan visualisasi yang diinginkan, lalu dapat di push ke repository yang telah tersedia.

## Berikut Hasil Dari Visualisasi Data "JUMLAH MAKANAN DI JAWA TENGAH"

![3](https://user-images.githubusercontent.com/62318506/88372194-9fb35880-cdbf-11ea-9004-461a2e353ee6.PNG)

![4 (2)](https://user-images.githubusercontent.com/62318506/88372203-a346df80-cdbf-11ea-98a3-b8307f4257d4.PNG)

## Tampilan Infografik Yang DiBuat<br>

![4 (3)](https://user-images.githubusercontent.com/62318506/88372179-9924e100-cdbf-11ea-85eb-5f7f05aff407.PNG)
