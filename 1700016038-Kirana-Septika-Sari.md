# Visualisasi Data
Visualisasi data adalah teknik untuk menyajikan data secara visual melalui grafik, chart, peta dan sebagainya agar data memiliki tampilan menarik dan informatif. Project visualisasi yang dibuat pada kesempatan kali ini adalah Maplinker(peta). Disini penulis memvisualisasikan data Potensi Produksi Komoditas Sektor Pertanian Provinsi Sumatera Selatan tepatnya pada tahun 2019. Adapun langkah visualisasi sebagai berikut:

### 1. Menyiapkan Framework Pengembangan
Disini yang dilakukan adalah cloning project yang sudah disiapkan, di local project kita.

### 2. Menyiapkan Data Row
Data Row merupakan sekumpulan baris data yang memuat beberapa variable informasi. Disini, penulis mendapatkan data dari sumber BPS Provinsi Sumsel (https://sumsel.bps.go.id/site/pilihdata.html). Kemudian pilih data yang dibutuhkan pada web BPS Sumsel lalu unduh data.
![](https://user-images.githubusercontent.com/67455876/88363347-f44bd900-cda9-11ea-944c-5ca37afceab9.PNG)

### 3. Menyiapkan Data Dalam File JSON
Untuk memvisualisasikan data dalam project ini penulis hanya mengubah atau menmasukan isi data pada assets/ID/data.json. Data yang telah diperoleh sebelumnya masih dalam bentuk excel yang kemudian kita ubah dalam bentuk data json.


### 4. Memvisualisasikan Data
Cara memvisualisaikan yang sudah diperoleh yaitu : 
* Pastikan data provinsi yang akan dimasukkan kedalam project sesuai dengan "ID" atau "Kode" provinsi.

* Beri Judul untuk nama visualisasi, kemudian pilih bentuk chart yang digunakan, dan jangan lupa untuk memberi nama kolom yang akan divisualisasikan.

* Isi data dengan colomn yang sesuai.

### 5. Hasil Visualisasi
Jangan lupa setelah editing pada bagian assets/ID/data.json simpan perubahan. Kemudian untuk menampilkan visualisasi dapat dipanggil pada localhost. Berikut hasil Visualisasinya...

