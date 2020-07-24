# Data Puskesmas Kalimantan Timur 2015 menggunakan Aplikasi MapLinke

MapLinker adalah alat analisis, serta antarmuka penelusuran, yang memfasilitasi integrasi seluruh rangkaian urutan genom dengan peta fisik berbasis-klon. Menggunakan lokasi penanda urutan pada peta fisik, MapLinker menghasilkan peta urutan sementara genom yang berfungsi untuk memverifikasi peta dan untuk memandu penyelesaian genom-lebar
 
Pusat kesehatan masyarakat (Puskesmas) Kalimantan Timur sebagai ujung tombak dan sekaligus sebagai tolak ukur pelayanan publik di bidang kesehatan, merupakan salah satu pilar dalam memenuhi tuntutan reformasi birokrasi.Selaku pelayanan kesehatan yang langsung bersentuhan dengan masyarakat, tentu harus mendapat pengakuan dari pemerintah dalam memberikan pelayanan.
#
#
# Meyiapkan Data row
Data yang akan divisualisasikan adalah data provinsi yang setiap data berbeda-beda sesuai data yang diinginkan. berikut adalah data Puskesmas Kalimantan Timur 2015 yang bersumber data dari Badan Pusat Statistik Provinsi Kaltim
#
#
![image](https://user-images.githubusercontent.com/61131073/88041373-3ab4e580-cad5-11ea-9e71-dc96ab04b6d8.png)
#
#
# Menyiapkan Data JSON
 
Data JSON yang telah dibuat kemudian dimasukkan kedalam file data JSON sesuai dengan tempatnya masing-masing dan data JSON ini akan diletakkan di kalimantan timur dan jangan lupa di simpan.
sricptnya sebagai berikut :
#
#
      {
        "ID": 21,
        "kode": 64,
        "Propinsi": "KALIMANTAN TIMUR",
        "SUMBER": "Badan Pusat Statistik Provinsi Kalimantan Timur",
        "charts": [{
                "title": "Data Puskesmas Di Kalimantan Timur 2015",
                "type": "ColumnChart",
                "columns": ["Kabupaten/Kota", "Puskesmas", "Puskemas Pembantu", "Dokter Puskemas"],
                "data": [
                    ["Paser", 17, 102, 31],
                    ["Kutai Barat", 18, 86, 41],
                    ["Kutai Kartanegara", 32, 173, 96],
                    ["Kutai Timur", 21, 95, 63],
                    ["Berau", 19, 92, 38],
                    ["Penajam Paser Utara", 11, 44, 33],
                    ["Balik Papan", 27, 14, 154],
                    ["Samarinda", 43, 102, 107],
                    ["Bontang", 6, 2, 35],
                    ["Mahakam Ulu", 5, 18, 9]
                ]
            }
     ],
        "color": "green",
        "markers": []
    },
#
#
Agar mudah dipahami maka akan dibuat chart (Diagram) dengan data yang telah diakses dari Badan Pusat Statistik Provinsi Kaltim. skript diatas telah dibuat Column Chart untuk membandingkan nilai pada tiap kategorinya
#
#
Setelah data berhasil di tampilkan data dapat di push ke repository yang telah tersedia dengan tampilan sebagai berikut
#
#
![image](https://user-images.githubusercontent.com/61131073/88046339-dac13d80-cada-11ea-866a-afbdaca38bbc.png)
#
#
# Gambaran Grafik Puskesmas Kalimantan Timur 2015
#
#
![image](https://user-images.githubusercontent.com/61131073/88014137-23f89980-caa9-11ea-81ee-a841a65152e9.png)
![image](https://user-images.githubusercontent.com/61131073/88014173-3ecb0e00-caa9-11ea-8f3b-e72352964c17.png)
#
#

#
#
