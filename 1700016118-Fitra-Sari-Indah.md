### Visualisasi Data

Visualisasi data adalah teknik untuk menyajikan data secara visual melalui grafik, chart, peta dan sebagainya agar data memiliki tampilan menarik dan informatif. Project visualisasi yang dibuat pada kesempatan kali ini adalah Maplinker(peta). Disini penulis memvisualisasikan data Potensi Produksi Komoditas Sektor Pertanian Provinsi Sumatera Selatan tepatnya pada tahun 2019. Adapun langkah visualisasi sebagai berikut:

1. Menyiapkan Framework Pengembangan
Disini yang dilakukan adalah cloning project yang sudah disiapkan, di local project kita.

2. Menyiapkan Data Row
Data Row merupakan sekumpulan baris data yang memuat beberapa variable informasi. Disini, Saya mendapatkan data dari sumber BPS Provinsi Sumbar (https://sumbar.bps.go.id/statictable/2019/02/22/443/banyaknya-desa-kelurahan-menurut-keberadaan-pembakaran-lahan-dan-penggalian-c.html). Kemudian pilih data yang dibutuhkan pada web BPS Sumbar lalu unduh data. 
![Unduh](https://user-images.githubusercontent.com/43957563/88485415-b0222980-cf9f-11ea-824a-0248333d1a5e.PNG)
3. Menyiapkan Data Dalam File JSON
Untuk memvisualisasikan data dalam project ini kita hanya mengubah atau memasukan isi data pada assets/ID/data.json. Data yang telah diperoleh sebelumnya masih dalam bentuk excel yang kemudian kita ubah dalam bentuk data json.
![2](https://user-images.githubusercontent.com/43957563/88485417-b31d1a00-cf9f-11ea-8630-3dd36d83031b.PNG)
4. Memvisualisasikan Data
* Pastikan data provinsi yang akan dimasukkan kedalam project sesuai dengan "ID" atau "Kode" Provinsi
* Beri judul untuk nama visualisasi kemudian pilih bentuk chart yang digunakan dan jangan lupa untuk memberi nama kolom yang akan divisualisasikan.
![4 1](https://user-images.githubusercontent.com/43957563/88485547-bf55a700-cfa0-11ea-95a1-f84061d98759.PNG)
* Isi data dengan kolom yang sesuai
![3](https://user-images.githubusercontent.com/43957563/88485418-b6180a80-cf9f-11ea-895e-08cc4b098a60.PNG)
5. Setelah selesai diedit pada bagian asset/ID/data.json, simpan perubahan kemudian untuk melihat perubahan dapat dipanggil di localhost.
![4](https://user-images.githubusercontent.com/43957563/88485422-b912fb00-cf9f-11ea-837e-559556f05cf6.PNG)
![5](https://user-images.githubusercontent.com/43957563/88485423-bca68200-cf9f-11ea-928e-fe3fa735731c.PNG)

