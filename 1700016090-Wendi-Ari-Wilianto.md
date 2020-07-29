
***

# VISUALISASI DATA

***
Visualisasi data adalah representasi grafis dari data untuk membantu orang untuk memahami konteks dan signifikansi dari suatu data. Pada projek yang sedang dibuat ini adalah MapLinker yang memberikan informasi dari berbagai daerah di indonesia. pada kesempatan kali ini penulis menambahkan sebuah informasi data berkaitan dengan jumlah sarana kesehatan di Provinsi RIAU.

Berikut tahapan dalam memvisualisasikan data sarana kesehatan di RIAU :

### 1. Menyiapkan data ROW

Data sarana kesehatan yang penulis siapkan bersumber dari [riau.bps.go.id](https://riau.bps.go.id/dynamictable/2020/04/06/121/jumlah-rumah-sakit-umum-rumah-sakit-khusus-rumah-sakit-rumah-bersalin-puskesmas-klinik-balai-kesehatan-posyandu-dan-polindes-di-provinsi-riau-menurut-kabupaten-kota-2018-dan-2019.html), data ini memiliki cakupan informasi sarana kesehatan dari berbagai kabupatan/kota di Riau pada tahun 2018 dan tahun 2019

![data 1](https://user-images.githubusercontent.com/64460650/88756834-d5c15580-d18e-11ea-8d5c-f6a9bf897e12.PNG)

Dari data diatas penulis akan memberikan 2 infomasi, yaitu jumlah sarana kesehatan di Riau pada tahun 2019 dan jumlah rumah sakit umum di Riau.

### 2. Menyiapkan Data dalam file JSON
Untuk memvisualisasikan data yang disiapkan sebelumnya, penulis harus mengubah menjadi data JSON atau memasukkan pada file **assets/ID/data.json**. Berikut adalah data yang telah dimasukkan data pada **data.json**.


![json](https://user-images.githubusercontent.com/64460650/88758502-c9d79280-d192-11ea-9010-3c71bc780f82.PNG)

### 3. Tahap Memvisualisasikan Data
Berikut adalah tahapan dalam memvisualisasikan data :

a. Pastikan bahwa data yang akan dimasukkan tepat berada pada Provinsi yang dipilih dengan memperhatikan **ID **dan **Kode** pada Provinsi.

![id prov](https://user-images.githubusercontent.com/64460650/88758862-b547ca00-d193-11ea-8264-98944f3080a7.PNG)

b. Selanjutnya berikan judul pada data yang akan kita visuliasikan, dan pilih bentuk chart yang akan digunakan dan juga masukkan data.

![code 1](https://user-images.githubusercontent.com/64460650/88758512-d0fea080-d192-11ea-84a9-b37acb47a469.PNG)

![code 2](https://user-images.githubusercontent.com/64460650/88758521-d4922780-d192-11ea-910e-8f33346c217b.PNG)

### 4. Hasil Visualisasi Data
Dibawah ini adalah hasil dari visualisasi yang telah dilakukan, dengan tahapan-tahapan diatas.



![sarana 19](https://user-images.githubusercontent.com/64460650/88756841-d8bc4600-d18e-11ea-9376-7bb348156105.PNG)



![sarana 2](https://user-images.githubusercontent.com/64460650/88756847-dc4fcd00-d18e-11ea-9ea2-62855f32ce27.PNG)


![full map](https://user-images.githubusercontent.com/64460650/88756852-e1ad1780-d18e-11ea-926d-1b7808121923.PNG)
