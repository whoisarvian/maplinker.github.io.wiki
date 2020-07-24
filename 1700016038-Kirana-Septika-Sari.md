# Visualisasi Data
Visualisasi data adalah teknik untuk menyajikan data secara visual melalui grafik, chart, peta dan sebagainya agar data memiliki tampilan menarik dan informatif. Project visualisasi yang dibuat pada kesempatan kali ini adalah Maplinker(peta). Disini penulis memvisualisasikan data Potensi Produksi Komoditas Sektor Pertanian Provinsi Sumatera Selatan tepatnya pada tahun 2019. Adapun langkah visualisasi sebagai berikut:

### 1. Menyiapkan Framework Pengembangan
Disini yang dilakukan adalah cloning project yang sudah disiapkan, di local project kita.

### 2. Menyiapkan Data Row
Data Row merupakan sekumpulan baris data yang memuat beberapa variable informasi. Disini, penulis mendapatkan data dari sumber BPS Provinsi Sumsel (https://sumsel.bps.go.id/site/pilihdata.html). Kemudian pilih data yang dibutuhkan pada web BPS Sumsel lalu unduh data.
![](https://user-images.githubusercontent.com/67455876/88363347-f44bd900-cda9-11ea-944c-5ca37afceab9.PNG)

### 3. Menyiapkan Data Dalam File JSON
Untuk memvisualisasikan data dalam project ini penulis hanya mengubah atau menmasukan isi data pada assets/ID/data.json. Data yang telah diperoleh sebelumnya masih dalam bentuk excel yang kemudian kita ubah dalam bentuk data json.

![](https://user-images.githubusercontent.com/67455876/88363356-f746c980-cda9-11ea-895d-7caf33858123.PNG)

### 4. Memvisualisasikan Data
Cara memvisualisaikan yang sudah diperoleh yaitu : 
* Pastikan data provinsi yang akan dimasukkan kedalam project sesuai dengan "ID" atau "Kode" provinsi.

![](https://user-images.githubusercontent.com/67455876/88363351-f57d0600-cda9-11ea-96a4-aae2b2654d10.PNG)

* Beri Judul untuk nama visualisasi, kemudian pilih bentuk chart yang digunakan, dan jangan lupa untuk memberi nama kolom yang akan divisualisasikan.

![](https://user-images.githubusercontent.com/67455876/88363795-6375fd00-cdab-11ea-839f-1ce7ed63f7c3.PNG)

* Isi data dengan colomn yang sesuai.

![](https://user-images.githubusercontent.com/67455876/88363797-653fc080-cdab-11ea-8787-da49b730bfc6.PNG)

### 5. Hasil Visualisasi
Jangan lupa setelah editing pada bagian assets/ID/data.json simpan perubahan. Kemudian untuk menampilkan visualisasi dapat dipanggil pada localhost. Berikut hasil Visualisasinya...

![](https://user-images.githubusercontent.com/67455876/88363352-f6159c80-cda9-11ea-9057-27cd62525d23.PNG)

![](https://user-images.githubusercontent.com/67455876/88363353-f6ae3300-cda9-11ea-94f9-5ec0bedd2e0e.PNG)
