# Struct
Merupakan sebuah tipe data key-value pair, mungkin dapat di sama kan dengan object? tapi sepertinya under the hood behaviour-nya berbeda

struct pada golang dapat di implementasikan dengan berbagai cara, untuk melihat metode-metode pengimplementasianya silahkan kunjungi [commit ini](https://github.com/Reyuki-san/explore-go/commit/ef5a157cca3356d0773cff7dcd41d11ccec2979a)

---
adapun struct yang tidak mengandung property apapun alias kosong, biasanya digunakan sebagai return value yang void seperti contoh berikut:
```go
type Success struct{}
type Failure struct{}

func DoSomething() interface{} {
    if success {
        return Success{}
    } else {
        return Failure{}
    }
}
```

contoh kode di atas mungkin akan berguna jika ada method yang di-bind pada struct kosong tersebut sehingga return value nya dapat di casting dan di panggil method yang berkaitan dengan salah satu struct tersebut (?)

---
dan perlu diingat juga, bahwa struct yang belum di assign, default valuenya adalah zero-value berdasarkan data tipenya masing2, seperti jika string maka zero-value nya adalah empty string `""` dimana jika value tersebut di print tidak akan mengeluarkan apa2.

---
di golang juga struct dapat di inheritkan, contohnya dapat dilihat pada [commit ini](https://github.com/Reyuki-san/explore-go/commit/ea25da6a92185339b793f93a3e58d647a54f89d6)

---
pembelajaran penting dalam section ini adalah: saya jadi menyadari bahwa keyword var dan type di golang itu ternyata penting. Dimana dengan keyword `var` anda dapat membuat sebuah variabel, sedangkan keyword `type` hanya membuat tipe saja. Tetapi yang unik di golang adalah keyword `type` dapat di assign pada sebuah variabel dimana typescript tidak bisa melakukan itu :v

---
tetapi asssign type pada variabel juga memiliki sebuah persyaratan, yaitu harus assign value pada saat yang bersamaan
```go
// hanya deklarasi
var student struct {
    grade int
}

// deklarasi sekaligus inisialisasi
var student = struct {
    grade int
} {
    12,
}
```

---
kita juga dapat membuat sebuah tag property pada struct, tag property itu singkatnya seperti aliases untuk mengakses prop tersebut (?)
```go
type person struct {
    name string `tag1`
    age  int    `tag2`
}
```
umumnya penggunaan tag ini sering digunakan pada saat bermain dengan json dan bisa diakses pula melewati reflect :>

dan ada satu lagi teknik yang sering dipakai ketika bermain dengan json, yaitu penulisan struct secara nested seperti berikut
```go
type student struct {
    person struct {
        name string
        age  int
    }
    grade   int
    hobbies []string
}
```

---
untuk mengkonversi data json agar dapat digunakan pada golang, anda dapat menkonversinya menjadi struct ataupun `map[string]interface{}`
untuk melihat bagaimana cara mengolah sebuah data json, silahkan kunjungi [commit ini](https://github.com/Reyuki-san/explore-go/commit/7a56b3dea2fe1774ac25b54a9a62b282c6d7db39)

---
kita juga dapat membuat type alias pada sebuah struct
```go
type Person struct {
    name string
    age  int
}
type People = Person
```

teknik tersebut dapat berguna jika kita melakukan casting type pada satu tipe ke tipe lain:
```go
people := People{"wick", 21}
fmt.Println(Person(people))

person := Person{"wick", 21}
fmt.Println(People(person))
```
jadi fungsi ini sangat berguna untuk fleksibilitas, dan perlu di ingat type alias dapat dilakukan pada semua tipe data, tidak hanya struct saja.

- Referensi
[Penasaran](http://disq.us/p/2tixh0p)

# Array
merupakan sebuah tipe data yang berisi kumpulan/collection dari berbagai native tipe data seperti bool, string, number, dll maupun non-native seperti fungsi, struct, dll
dalam bahasa pemrograman ada beberapa tipe data lainnya yang termasuk kedalam keluarga array, jika di javascript seperti map, set (?). dan jika di golang itu ada slice, dan di python dictionary, dll (?)
lalu apa perbedaan antara slice dan array di golang? silahkan simak tabel berikut untuk memahami perbedaannya:
<html>
<body>
<!--StartFragment-->

Array | Slice
-- | --
kumpulan nilai atau elemen | referensi dari tiap elemen tersebut - untuk membuat sebuah referensi kesebuah array/slice lain kamu dapat menggunakan teknik 2 index seperti `array[startIndex:beforeIndex]`
ukuran / length untuk alokasinya wajib ditentukan pada saat deklarasi | opsional
tetapi lengthnya dapat diset otomatis dengan syarat declare+assign secara bersamaan | tidak memerlukan persyaratan tersebut
\- | merupakan sebuah tipe data reference - perubahan yang ada pada slice akan berdampak pada slice lain yang memiliki alamat memory yang sama

<!--EndFragment-->
</body>
</html>

---
fungsi utilitas yang biasa digunakan pada slice
<html>
<body>
<!--StartFragment-->

Len | Cap
-- | --
return jumlah item/length yang tersedia saat ini | return max kapasitas yang dapat ditampung - kapasitas dapat berubah jika start indexnya berubah juga, tetapi tidak akan berpengaruh pada beforeIndex
<!--EndFragment-->
</body>
</html>

---
# Slice
Perlu diperhatikan bahwa slice literal pada dasarnnya reference ke array, namun secara implicit

---
# Map
Merupakan keluarga array juga, namun dia itu array asosiatif, sama seperti array asosiatif pada php, sayangnya javascript tidak punya array assoc ya, kasian langsung di convert ke object aowkawo :v. Berbeda dengan syntax type pada typescript, di golang anda dapat menuliskan type dan valuenya (walau valuenya kosong juga bisa) secara inline lhooo, anjay ga tuh :joy:
```go
var data map[string]int // map berisi nil tapi di print ga keluar nil nya bjir :v 
data["one"] = 1 // karna isi mapnya nil tidak bisa assign 😂
// maka akan muncul error panic!

data = map[string]int{}  // map berisi zero value dari int = 0? ntahlah kawan :v
data["one"] = 1
// tidak ada error karena map nil-nya dah di replace oleh operasi assignment di atas 😂
```

walau sama-sama key-value pair, tetapi map dan struct bukanlah hal yang sama, untuk melihat perbedaan antara Map dan Struct silahkan perhatikan tabel berikut:
<html>
<body>
<!--StartFragment-->

Map | Struct
-- | --
sebuah slice asosiatif | like an object
pointer type | value type
can iterate with for range loop | doesn't support for range loop (but in js you can do it lol :v)
kalo value-nya di definisikan sebagai int, ya int semua | boleh campur-campur koq!

<!--EndFragment-->
</body>
</html>

untuk contoh pengimplementasian: array, slice dan map bisa kamu kunjungi di commit ini: [array](https://github.com/Reyuki-san/explore-go/commit/e0833fdbfabf5ce66491980e5503c08330e2c0f4) [slice](https://github.com/Reyuki-san/explore-go/commit/13a6cc09253d1f0204f5fe546d3bbcc1182370a5) [map](https://github.com/Reyuki-san/explore-go/commit/bb391b95d9df06529b18b591cc32c8d6818307c5) [map+slice](https://github.com/Reyuki-san/explore-go/commit/8e0cd8539862c0eb9279538a3088aa3eefe85b21)

---
1. saya juga menyadari bahwa sepertinya setiap tipe data yang non-primitive / non-vanilla itu dapat di kombinasikan ya (?) seperti kombinasi antara struct, map, slice, dll
2. dan juga saya menyadari hal penting lainnya, bahwa kita perlu mengetahui beberapa hal berikut:
- pass by value
- pass by reference
- pointer type / reference type vs copy type (duplikat data not pointer)
3. saya jadi menyadari bahwa variable yang diberi prefix _ akan di ignore oleh compiler, sehingga menjadi lebih efesien (?)

referensi:
- mungkin percakapan di link ini [about the weirdness of nil in golang](https://discord.com/channels/722002048643497994/858888460563513374/1086092050576982016) akan membantu anda dalam memahami contoh kode di atas :v 