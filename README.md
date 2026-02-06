TUGAS KKA 1-6 DAN TUGAS KELOMPOK SATU BANGKU

Lat 1 : Apa yang terjadi jika kamu mengubah hero1.hp menjadi 500 setelah baris hero1 = Hero...? Coba lakukan print(hero1.hp).
jawab: Jika nilai hero1.hp diubah menjadi 500 setelah baris hero1 = Hero("Layla", 100, 15) lalu dilakukan print(hero1.hp), maka output yang dihasilkan adalah 500.

Lat 2: Perhatikan parameter lawan pada method serang. Parameter tersebut menerima sebuah objek utuh, bukan hanya string nama. Mengapa ini
penting?
jawab: 
Parameter lawan harus berupa objek, bukan string, agar method serang bisa mengakses atribut dan method milik lawan, seperti lawan.name dan lawan.diserang(). Dengan begitu, HP lawan bisa dikurangi dan pertarungan dapat berjalan.

Jawaban Lat 3: 
Jika baris super().__init__(name, hp, attack_power) dihapus, maka akan muncul error:

AttributeError: 'Mage' object has no attribute 'name'

Error ini terjadi karena atribut name, hp, dan attack_power dibuat di constructor class Hero. Saat super().__init__() tidak dipanggil, constructor Hero tidak dijalankan, sehingga atribut-atribut tersebut tidak pernah dibuat, meskipun nilai "Eudora" sudah dikirim saat pembuatan objek.

Peran super() adalah untuk memanggil constructor class Induk (Hero) agar semua atribut dasar Hero bisa diwariskan dan digunakan oleh class Anak (Mage). Tanpa super(), Mage tidak memiliki data milik Hero.

Lat 4: 
1. Percobaan Hacking (Name Mangling)
Nilai HP tetap muncul, tidak error.
Hal ini karena Python menggunakan name mangling, di mana atribut __hp sebenarnya disimpan sebagai _Hero__hp. Jadi walaupun dibuat private, Python masih mengizinkan akses secara paksa.
Namun, cara ini tidak dianjurkan karena melanggar konsep enkapsulasi dan bisa melewati aturan validasi yang sudah dibuat. Dalam pemrograman yang baik, atribut private seharusnya diakses lewat getter dan setter, bukan secara langsung.
2. Uji Validasi Setter
Saat hero1.set_hp(-100) dijalankan, HP hero akan menjadi -100.
Ini terjadi karena tidak ada pengecekan nilai di dalam setter, sehingga HP bisa bernilai tidak wajar.
Karena itu, setter sangat penting untuk menjaga data tetap masuk akal, mencegah bug, dan menghindari kecurangan dalam game.

Lat 5:
1. Melanggar Kontrak (Interface / Abstract Class)
Error yang muncul:
TypeError: Can't instantiate abstract class Hero with abstract method serang
Penjelasan:
Error ini artinya class Hero belum menepati janji yang dibuat oleh GameUnit.
Di GameUnit, method serang() itu wajib ada, tapi karena method tersebut dihapus di Hero, Python menolak membuat objek Hero.
Konsekuensinya kalau kita lupa membuat method yang sudah dijanjikan di interface:
1. Class tersebut tidak bisa dijadikan objek
2. Program langsung error
3. Sistem jadi tidak konsisten karena ada class yang tidak lengkap fungsinya

Lat 6:
1. Uji Skalabilitas (Kemudahan Menambah Fitur)
Jawaban:
Ya, program tetap berjalan lancar meskipun ditambahkan class baru Healer, selama class tersebut masih memiliki method serang().
Hal ini menunjukkan bahwa polimorfisme memudahkan penambahan karakter baru tanpa harus mengubah kode yang sudah ada, khususnya bagian looping. Programmer cukup menambahkan class baru, lalu memasukkannya ke dalam list pasukan.
Kesimpulan:
Keuntungan polimorfisme adalah:
1. Kode lebih fleksibel dan scalable
2. Mudah menambah fitur atau karakter baru
3. Tidak perlu mengutak-atik kode lama, sehingga minim error

PROJEK SEBANGKU:
--- SETUP DATA ---
Berhasil menambahkan stok ROG Zephyrus: 10 unit.
Gagal update stok iPhone 13! Stok tidak boleh negatif (-5).
Berhasil menambahkan stok iPhone 13: 20 unit.

--- STRUK TRANSAKSI ---
1. [LAPTOP] ROG Zephyrus | Proc: Ryzen 9
   Harga Dasar: Rp 20,000,000 | Pajak(10%): Rp 2,000,000
   Beli: 2 unit | Subtotal: Rp 44,000,000
2. [SMARTPHONE] iPhone 13 | Cam: 12MP
   Harga Dasar: Rp 15,000,000 | Pajak(5%): Rp 750,000
   Beli: 1 unit | Subtotal: Rp 15,750,000
----------------------------------------
TOTAL TAGIHAN: Rp 59,750,000
----------------------------------------