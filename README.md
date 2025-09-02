### Nama   : Nadhifah Afiyah Qurota'ain
### NIM    : 362458302100
### Kelas  : TRPL 2D

## Membangun Layout di Flutter

#### Langkah 1

membuat project baru dengan nama "praktikum2"
![praktikum2](images/2.png)

kemudian buka file main.dart
![main.dart awal](images/3.png)

setelah itu ganti kode pada main dengan syntax berikut, dan isi title dengan nama dan nim masing masing 
![text title](images/5.png)

mengimplementasikan title row, dengan menambahkan syntax dibawah ini di dalam metode build() yg berada di dalam kelas MyApp
![tittle row](images/6.png)

kemudian pada bagian isi body text 'hello world' diganti dengan variabel titleSection seperti berikut
![titleSection](images/7.png)

hasil tampilannya akan seperti ini
![hasil1](images/8.png)


#### Langkah 2

membuat method Column _buildButtonCoulmn yang mempunyai parameter warna, icon dan text sehingga dapat mengembalikan kolom dengan widget sesuai dengan warna tertentu
![button](images/9.png)

membuat widget buttonSection untuk menambahkan ikon langsung ke kolom. teks berada di dalam container dengan margin hanya di bagian atas, yang memisahkan teks dari icon. dan menambahkan variabel buttonSection ke dalam body. maka tampilannya akan seperti ini
![buttonSection](images/10.png)


#### Langkah 3

membuat widget textSection, menentukan bagian teks sebagai variabel. kemudian teks di masukkan ke dalam container dan ditambahkan padding di sepanjang setiap tepi. nilai softWrap = true, baris teks akan memenuhi lebar kolom sebelum membungkusnya pada batas kata. kemudia menambahkan variabel textSection ke dalam body
![textSection](images/11.png)


#### Langkah 4

membuat folder images di root project praktikum2 kemudian memasukkan file gambar teluk hijau
![images](images/12.png)

lalu set nama file tersebut ke file pubspec.yaml
![pubspec.yaml](images/13.png)

setelah menambahkan ke file pubspec.yaml kemudian melakukan flutter pub get
![pub get](images/14.png)

menambahkan aset gambar ke dalam body dan mengubah column menjadi ListView seperti berikut
![ListView](images/15.png)

berikut tampilan akhirnya
![tampilan akhir](images/16.png)

tampilan di emulator
![tampilanAkhir](images/17.jpg)

