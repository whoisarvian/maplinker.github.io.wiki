Visualisasi data adalah representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis

## **Menyiapkan Data Row**

Data yang akan di Visualkan adalah sebuah data pada tiap Provinsi yang setiap datanya berbeda dan seorang Mahasiswa bertanggung jawab akan masing-masing data. Data yang saya akan Visualisasikan pada Aplikasi MapLinker ini adalah **Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020**. Data yang di peroleh penulis adalah data resmi dari [Dinas Pariwisata Povinsi Bali](disparda.baliprov.go.id) yang di akses pada 21 juni 2020   Berikut adalah data yang berhasil dikumpulkan :

### **Sumber untuk Data Row**

![image](https://user-images.githubusercontent.com/62318730/88755913-63e80c80-d18c-11ea-8360-6c8883225341.png)

### **Data Asli dari Dinas Pariwisata Povinsi Bali**

![image](https://user-images.githubusercontent.com/62318730/88756236-541cf800-d18d-11ea-83dd-075207d1f916.png)

Dari data yang begitu banyak tersebut penulis menyederhanakan data tersebut ke sub atau lingkup yang lebih kecil untuk di visualisasikan datanya agar mudah di pahami. Data **"DIRECT FOREIGN TOURIST ARRIVALS TO BALI BY NATIONALITY BY MONTH IN 2020"** yang di kecilkan lingkupnya menjadi **"Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020"** agar mudah di pahami dan di visualisasikan menjadi seperti berikut :

### **Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020**

![image](https://user-images.githubusercontent.com/62318730/88754490-ff777e00-d188-11ea-94c0-eee6c4dbc62c.png)

***


## **Memasukan Data ke file JSON**

Dari data Row yang telah disiapkan kemudian di masukkan pada file data.json sesuai dengan Data Provinsi yang akan di Edit. Setiap Provinsinya memiliki sebuah ID dan Kode Provinsi. Karena Data yang akan di ubah adalah data wilayah Provinsi Kalimantan Timur maka edit pada script dengan **ID = 18** dan **kode = 51**.Seperti gambar berikut: 

![image](https://user-images.githubusercontent.com/62318730/88754769-c12e8e80-d189-11ea-800a-03e4e0d44d48.png)

Pembuatan diagram diberikan judul dari chart yang akan di buat **"Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020"** dengan tipe chart yang dipilih adalah Column yang digunakan untuk menunjukkan perubahan data dalam periode waktu tertentu atau menggambarkan perbandingan antar beberapa item. Data yang telah di siapkan tadi di masukan sesuai kolom yang tepat pada setiap labelnya. hasil yang telah di tambahkan pada atribut "charts" adalah seperti berikut:

![image](https://user-images.githubusercontent.com/62318730/88757133-92b3b200-d18f-11ea-8773-6a1a93ab463c.png)

setelah semua **"Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020"** di intputkan pada setiap diagram yang tersedia selanjutnya melakukan push atau update pada gitlab. sebelum mekakukan push pastikan sudah terupdate dahulu dengan perintah **Git Pull**. selanjutya Code di push lagi ke [Repository Gitlab](https://github.com/whoisarvian/maplinker.github.io)

***

## **Melihat Hasil Visualisasi Data**

Berikut hasil dari Visualisasi **"Data Jumlah Wisatawan Asean yang berkunjung ke Bali di Tahun 2020"**. Data keseluruhan MapLinker dapat dilihat pada [MapLinker](https://whoisarvian.github.io/maplinker.github.io/)

![image](https://user-images.githubusercontent.com/62318730/88757860-39e51900-d191-11ea-90bc-14e66cc83392.png)

Untuk melihat data yang sudah di edit tadi lakukan dengan langkah zoom in pada profinsi Bali dan Klik pada profinsi tersebut. Maka hasil data diagram akan muncul seperti berikut : 

![image](https://user-images.githubusercontent.com/62318730/88758236-28504100-d192-11ea-91b6-e370735c311a.png)

Data yang di masukan ke file akan tersusun rapi secara otomatis pada [MapLinker](https://whoisarvian.github.io/maplinker.github.io/) dengan bentuk diagram **BarChart, ScatterChart** dan **LineChart**

***

### **Terimakasih telah membaca Wiki ini, jangan lupa tinggalkan 👍[Like](https://www.instagram.com/ahmad_rofi04/?hl=id)**