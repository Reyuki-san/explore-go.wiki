# Golang merupakan bahasa yang concurren(t/cy).
Yang berarti dia tidak berjalan secara paralel, tetapi kita dapat membuatnya terlihat seperti paralel dengan memanfaatkan goroutine. Goroutine itu bukan sebuah thread, karna semua goroutine juga pada dasarnya berjalan pada single thread. tetapi mungkin mirip seperti thread? Perlu diingat 
juga bahwa sifat goroutine itu berjalan secara asynchronus, tetapi serah-terima (di sebuah channel) itu berjalan secara blocking/synchronus
fungsi main di package main pada golang juga merupakan goroutine. Namun ia adalah main goroutine, yang berarti bahwa jika main goroutine sudah selesai dieksekusi, maka goroutine yang dispawn di dalam main goroutine tersebut tidak akan terkesekusi, oleh karena itu umumnya tutorial goroutine menggunakan kode blocking agar main goroutine tertahan dan goroutine yang di spawn tersebut dapat dieksekusi.

untuk contoh implementasinya bisa dilihat pada [commit history ini](https://github.com/Reyuki-san/explore-go/commit/c91adfb141d9fd488c1050c39f1a0d154e58679b)

---
di channel juga terdapat opsi untuk menentukan jumlah data yang diterima, istilah itu disebut buffered channel. apa perbedaannya dengan channel biasa? jika channel biasa, goroutine akan selalu berjalan secara async tetapi pada buffered channel goroutine yang menerima data dari channel akan memblock/synchronus apabila channel sudah berisi lebih dari panjang dari buffer yang ditentukan. Tetapi untuk serah-terimanya tetap terjadi secara synchronus sama seperti channel biasa yang dijelaskan sebelumnya

untuk contoh buffered channel, bisa dilihat pada [commit ini](https://github.com/Reyuki-san/explore-go/commit/51b9431546cae3b7b05f68a17b4aa8d42219bb16)

---
kita juga dapat mengontrol sebuah channel menggunakan keyword select, ini mirip seperti konsep switch case, hanya saja diperuntukan khusus untuk channel, dengan keyword tersebut anda dapat mengontrol output dari berbagai channel dan mengarahkannya ketujuan yang ingin dituju

untuk contoh pengimplementasiannya, silahkan kunjungi [commit ini](https://github.com/Reyuki-san/explore-go/commit/705c79bd17e90ff50d88caace8054dfdf75d7e96)