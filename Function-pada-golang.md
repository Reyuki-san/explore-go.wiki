# Function
Berbicara tentang fungsi/method, saya jadi mengingat hal-hal penting terkait hal tersebut:

0. teknik initialize fungsi: declaration dan expression:
- named function expression, anonymous function yang di assign ke sebuah variabel (?) kalau di golang mungkin namanya [function literals](https://go.dev/ref/spec#Function_literals) ya
- anonymous function, merupakan sebuah fungsi tanpa nama dan biasanya digunakan sebagai function as parameter
- IIFE - immediately invoked function expression, merupakan sebuah anonymous function yang langsung dieksekusi/dipanggil
1. closure,  function closure adalah sebuah fungsi yang mengakses variabel-variabel yang berada di lingkup yang lebih tinggi (outer scope/lexical scope) di mana fungsi tersebut didefinisikan. sederhananya fungsi di dalam fungsi :joy: 
2. function as parameter, atau lebih sering disebut sebagai handler dan ada juga function as callback
3. rest parameter, yaitu sebuah istilah untuk fungsi yang menampung lebih dari satu parameter/argumen, di golang namanya variadic :joy:
5. high order function, yaitu fungsi yang mengembalikan fungsi lain sebagai return valuenya, jika di python disebut sebagai [decorator](https://youtu.be/8D3Vmm1BGoY?t=909) jadi inget dependency injection di typescript :v
6. self-referential function, biasa diterapkan pada pattern recursive function, yaitu fungsi yang memanggil dirinya sendiri sebagai return value-nya. biasanya di dalam fungsi ini di beri sebuah pengkondisian, jika pengkondisian tersebut sudah terpenuhi maka akan mengeksekusi perintah untuk menghentikan loop tersebut.
7. multiple return, fungsi yang mengembalikan return value nya lebih dari satu, kalo di js sih pakai array. tapi di golang gege coy, langsung di return seperate by comma! tanpa basa basi kasih square bracket :joy:
8. [Lexical scope](https://en.wikipedia.org/wiki/Scope_(computer_science)#Lexical_scope_vs._dynamic_scope_2:~:text=to%20avoid%20collisions.-,Lexical%20scope,-vs.%20dynamic%20scope) adalah scope dimana variabel dapat diakses oleh scope tempat di definisikannya dan sub-blok scope

sebenernya materi terkait function ini disemua bahasa pemrograman sama2 saja pada intinya, hanya perbedaan pada pattern syntaxnya dan nama istilahnya saja.

untuk implementasi beberapa teknik penggunaan function, silahkan lihat [commit ini](https://github.com/Reyuki-san/explore-go/commit/08879ebbf912363432ca2ff25da353b4469148cc)

referensi:
- [kapan saya harus menggunakan function expression dan literal di go?](https://stackoverflow.com/questions/46323067/when-to-use-function-expression-rather-than-function-declaration-in-go)
- [FUNCTION pada JAVASCRIPT : DECLARATION vs. EXPRESSION](https://www.youtube.com/watch?v=3-Grei4X2NI&list=PLFIM0718LjIWXagluzROrA-iBY9eeUt4w&index=33&ab_channel=WebProgrammingUNPAS)
- [state hoisting](https://developer.android.com/codelabs/jetpack-compose-basics#7:~:text=process%20is%20called-,state%20hoisting,-.%20To%20hoist%20means) in jetpack compose

pembahasan:
- teknik membuat fungsi
1. menggunakan expression (e.g lambda function)
2. menggunakan declaration
- teknik menggunakan fungsi:
1. menggunakan fungsi untuk performing recursion
2. high-order function: [takes one or more functions as arguments (i.e. a procedural parameter, which is a parameter of a procedure that is itself a procedure), returns a function as its result.](https://en.wikipedia.org/wiki/Higher-order_function#:~:text=In%20mathematics%20and,as%20its%20result.) see [conversation](https://g.co/bard/share/b258ec8036ab) about [First-class citizen](https://en.wikipedia.org/wiki/First-class_citizen) for more info
3. passing function as [callback](https://developer.android.com/codelabs/jetpack-compose-basics#7:~:text=passing%20callbacks%20down)