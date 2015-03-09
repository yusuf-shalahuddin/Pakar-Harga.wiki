Welcome to the Pakar-Harga wiki!

 
Daftar Isi
Daftar Gambar	4
High Level Requirement	6
Domain Model	1
Desain Graphical User Interface	2
Desain GUI Welcome Screen	2
Desain GUI Halaman Utama Guest	3
Desain GUI Halaman Login	3
Desain GUI Halaman Utama Member	4
Desain GUI Halaman Detil Informasi	4
Desain GUI Halaman View by Item	5
Desain GUI Halaman View by Location	5
Desain GUI Halaman Update	6
Use Case	7
1.	Guest	7
a.	Sign Up	7
b.	View Detail	7
2.	Member	8
a.	User Login	8
b.	Member Update Information	9
c.	Member View Item by Location	9
d.	Member View Item by Item	10
e.	Member Post a Comment	10
4.	Administrator	11
a.	View Comment	11
b.	Login as Admin	12
c.	Delete Comment	12
d.	View User List	12
e.	Delete User	13
f.	Validate Price	13
g.	Delete Price	14
Robustness Analysis Diagram	15
1.	Guest	15
a.	Sign Up	15
b.	View Detail	15
2.	Member	16
a.	User Login	16
b.	Member Update Information	16
c.	Member View Item by Location	17
d.	Member View Item by Item	17
e.	Member Post a Comment	18
4.	Administrator	19
a.	Login	19
b.	View User	19
c.	Validate User	20
d.	Delete User	20
e.	View Comment	21
f.	Delete Comment	21
g.	View Price	22
h.	Validate Price	22
i.	Delete Price	23
Updated Use Case	24
Updated Domain Model	25
Technical Architecture	26
Framework	26
PhoneGap	26
PlayFramework	27
Realtime Surabaya Architecture	29
Sequence Diagram	31
1.	Guest	31
a.	Sign Up	31
b.	View Detail	32
2.	Member	32
a.	User Login	32
b.	Member Update Information	33
c.	Member View Item	34
3.	Administrator	35
a.	Login	35
b.	View User	35
c.	Validate User	36
d.	Delete User	36
e.	View Comment	37
f.	Delete Comment	37
g.	View Price	38
h.	Validate Price	38
i.	Delete Price	39
Class Diagram	40

 
Daftar Gambar
Gambar 1 Domain Model Awal	1
Gambar 2 GUI Welcome Screen	2
Gambar 3 GUI Halaman Utama Guest	3
Gambar 4 GUI Login	3
Gambar 5 GUI Halaman Utama Member	4
Gambar 6 GUI Detil Informasi	4
Gambar 7 GUI View Item by Item	5
Gambar 8 GUI View Item by Location	5
Gambar 9 GUI Update	6
Gambar 10 Use Case Diagram Guest	7
Gambar 11 Use Case Diagram Member	8
Gambar 12 Use Case Diagram Administrator	11
Gambar 13 Robustness Diagram Guest sign Up	15
Gambar 14 Robustness Diagram Guest View Detail Information	15
Gambar 15 Robustness Diagram Member Login	16
Gambar 16 Robustness Diagram Member Update Information	16
Gambar 17 Robustness Diagram Member View Item by Location	17
Gambar 18 Robustness Diagram Member View Item by Item	17
Gambar 19 Robustness Diagram Member Post a Comment	18
Gambar 20 Robustness Diagram Admin Login	19
Gambar 21 Robustness Diagram Admin View User	19
Gambar 22 Robustness Diagram Admin Delete User	20
Gambar 23 Robustness Diagram Admin View Comment	21
Gambar 24 Robustness Diagram Admin Delete Comment	21
Gambar 25 Robustness Diagram Admin Validate Price	22
Gambar 26 Robustness Diagram Admin Delete Price	23
Gambar 27 PhoneGap Application Architecture	26
Gambar 28 PlayFramework	27
Gambar 29 Cara Kerja HTTP Request	28
Gambar 30	29
Gambar 31	30
Gambar 32 Sequence Diagram Guest Sign Up	31
Gambar 33 Sequence Diagram Guest View Detail	32
Gambar 34 Sequence Diagram Member Login	32
Gambar 35 Sequence Diagram Member Update Information	33
Gambar 36 Sequence Diagram Member View Item	34
Gambar 37 Sequence Diagram Admin Login	35
Gambar 38 Sequence Diagram Admin View User	35
Gambar 39 Sequence Diagram Admin Validate User	36
Gambar 40 Sequence Diagram Admin Delete User	36
Gambar 41 Sequence Diagram Admin View Comment	37
Gambar 42 Sequence Diagram Admin Delete Comment	37
Gambar 43 Sequence Diagram Admin View Price	38
Gambar 44 Sequence Diagram Admin Validate Price	38
Gambar 45 Sequence Diagram Admin Delete Price	39
 
High Level Requirement
Berikut ini adalah hasil analisa mengenai Hight Level Requirement dari aplikasi Pakar Harga :
1.	Aplikasi PakarHarga adalah aplikasi berbasis mobile yang bisa menampilkan informasi tentang harga barang-barang pokok yang dijual di pasar/toko.
2.	Aplikasi PakarHarga mampu menampilkan harga barang beserta lokasi tempat barang tersebut dijual.
3.	Aplikasi PakarHarga mampu membandingkan harga barang yang sama di lokasi penjualan yang berbeda.
4.	Pengguna Aplikasi PakarHarga terbagi menjadi 4 kategori, yaitu:
	Administrator, sebagai orang yang bertanggung jawab terhadap manajemen akun, manajemen barang, verifikasi dan validasi item atau harga dengan melihat, mengedit atau menghapus item yang ada pada sistem.
	Member, sebagai pengguna yang memberikan informasi terkait barang yang dijual di  tempat dia berjualan
	Guest, sebagai pengguna tanpa perlu login dan hanya dapat melihat informasi yang diberikan.
5.	Member yang sering melakukan update informasi yang akurat akan mendapatkan point berupa badge.
6.	Member dapat memberikan komentar terhadap informasi yang diberikan oleh member lainnya.
7.	Member dapat melakukan pencarian terkait informasi barang – barang pasar.
8.	Member Pakar Harga dapat melihat profil lengkapnya.
9.	User dapat mendaftar pada aplikasi.
10.	User dapat melakukan login dengan menggunakan username dan password.
11.	User dapat melakukan logoout.
12.	Pengguna aplikasi PakarHarga dapat melihat harga barang berdasarkan item atau lokasi.
13.	Sistem harus menampilkan informasi yang akurat dengan adanya validasi dari administrator.
14.	Administrator dapat mengelola semua data user yang sudah terdaftar. 
15.	Sistem harus mampu melakukan konversi dari berbagai macam satuan terkait dengan harga dari item tertentu.
16.	Sistem harus bisa melakukan back up data paling tidak 1 kali dalam seminggu.
17.	Sistem harus mampu menampung lebih dari 1.000.000 data user.
18.	Sistem harus mampu merespon tindakan yang dilakukan user dengan waktu kurang dari 5 detik.
19.	Sistem menyediakan pengaturan bahasa untuk memudahkan pengguna.
Dari analisa High Level Requirement di atas, didapatkan beberapa hal – hal penting yang akan dimasukkan ke dalam Domain Model awal yaitu :
 
-	Pasar
-	Toko
-	Harga
-	Barang
-	Administrator
-	Member
-	Guest
-	Poin
-	Komentar
-	Satuan
 
 
Domain Model
Berikut ini adalah hasil dari analisa Domain Model awal aplikasi Pakar Harga.
 
Desain Graphical User Interface
Berikut ini adalah beberapa Desain dari GUI aplikasi Pakar Harga.
Desain GUI Welcome Screen

















	Halaman ini akan muncul ketika pengguna / user membuka aplikasi. Halaman ini hanya merupakan halaman sambutan untuk user ketika menunggu aplikasi melakukan loading.  
Desain GUI Halaman Utama Guest



Pada halaman utama sebagai Guest, akan langsung terdapat informasi yang ditampilkan mengenai update terkini terhadap item pada suatu tempat. Pada halaman ini user bisa melihat semua update yang ada tanpa harus melakukan proses Login. Dapat di lihat pada bagian atas window hanya terdapat 1 Icon saja yakni Icon untuk menu Recent Update.







Desain GUI Halaman Login
 

Pada halaman Login ini terdapat 2 Field yaitu Field Username dan juga Field Password. Terdapat juga Tombol LOGIN yang dapat digunakan ketika user sudah mengisikan semua field yang diperlukan dan ingin melakukan proses Login. Selain itu pada halaman ini juga terdapat pilihan Sign Up yang tepat berada di bawah tombol LOGIN. Menu ini dapat digunakan oleh user yang belum terdaftar untuk melakukan proses pendafataran. 
Desain GUI Halaman Utama Member


Ini merupakan desain halaman utama dari seorang member yang akan muncul setelah berhasil melakukan proses Login. Informasi mengenai update terkini pada pilihan menu Recent Update akan secara langsung terilih sebagai default ketika member berhasil Login. Terdapat beberapa pilihan menu yang dapat digunakan oleh member yang berbentuk icon dan terdapat pada gabian atas window. User dapat secara langsung menggunakan semua menu tersebut hanya dengan melakukan klik.






Desain GUI Halaman Detil Informasi


Ini merupakan halaman detil informasi yang akan muncul ketika user memilih salah satu informasi yang ditampilkan pada halaman Recent Update. Pada halaman ini akan dtampilkan detail dari informasi mengenai update tertentu dari user (member) lainnya. Selain itu, pada halaman ini juga terdapat Field Comment yang dapat digunakan oleh user yang sudah terdaftar untuk memberikan komentar terhadap informasi tersebut. di sebelah field komentar juga terdapat tombol SEND yang berguna untuk memposting komentar yang sudah diberikan pada field komentar. 
Desain GUI Halaman View by Item


Pada halaman View Item, terdapat dua pulihan yaitu View by Item dan View by Location. Pada View by Item ini, terdapat field pilihan utama yaitu field Item yang harus diisikan dengan memilih nama item yang tersedia ketika user terdaftar ingin melakukan pencarian mengenai item dengan nama tersebut. Terdapat juga Tombol SEARCH yang berguna untuk memulai proses pencarian.  







Desain GUI Halaman View by Location

Pada halaman View Item, terdapat dua pulihan yaitu View by Item dan View by Location. Pada View by Location ini, terdapat field utama yaitu field Lokasi yang harus diisikan ketika user terdaftar ingin melakukan pencarian mengenai item dengan lokasi tertentu. Terdapat dua pilihan yang dapat digunakan untuk mengisikan field Lokasi ini yaitu dengan mengisikan secara langsung (input nama lokasi) atau dengan menggunakan pilihan My Location. Jika menggunakan pilihan My Location, field ini akan secara otomatis terisi dengan lokasi user jika memang Lokasi user berada pada saat itu sudah terdaftar dalam aplikasi. Terdapat juga Tombol SEARCH yang berguna untuk memulai proses pencarian.  
 
Desain GUI Halaman Update



Halaman Update ini akan muncul ketika user terdaftar memilih menu Update dengan mengklik Icon Update pada bagian kanan atas window. Pada halaman ini terdapat beberapa field yang harus diisikan oleh user yaitu Field Item, Harga, Satuan, dan juga Lokasi. Jika lokasi yang diisikan pada field lokasi memang sudah terdaftar, maka akan muncul pada tampilan Map yang ada pada bagian bawah field. Terdapat juga tombol POST yang bergunaa untuk memposting semua data yang sudah diisikan pada semua field yang dibutuhkan. 
Use Case
1.	Guest









a.	Sign Up
Basic Course
	User berada pada Halaman utama aplikasi yang menampilkan update terikini. User memilih Menu Login kemudian memilih pilihan Sign Up. Sistem akan menampilkan Form Sign Up yang berisikan Email, Username, Password serta password checking, kemudian menekan Tombol Signup. Sistem melakukan checking terhadap username dan juga password yang telah dimasukkan, Sistem menampilkan Form Login kembali.

Alternate Course
Username sudah terdaftar : Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan form signup kembali.
Password tidak sesuai :  Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan pesan kenapa user gagal masuk. Sistem kemudian kembali manampilkan form signup.

b.	View Detail
Basic Course
User berada pada Halaman Recent Update yang menampilkan 10 update terkini. User memilih salah satu Postingan kemudian Sistem menampilkan detail informasi terkait dengan Postingan yang telah dipilih oleh user. 

Alternate Course
Update Terkini tidak tersedia atau kosong : sistem akan menampilkan pesan bahwa informasi untuk update terkini masih belum tersedia.
2.	Member
















a.	User Login
Basic Course
User berada pada Halaman utama aplikasi yang menampilkan update terikini. User memilih Menu Login kemudian Sistem menampilkan Form Login yang berisikan Field Username dan juga Password. User mengisikan Username dan juga password, kemudian menekan Tombol Login. Sistem melakukan cheking terhadap username dan juga password yang telah dimasukkan, sistem kemudian memberikan hak akses masuk kepada user.
Alternate Course
Username tidak terdaftar : Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan pesan kenapa user gagal masuk.
Password tidak sesuai :  Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan pesan kenapa user gagal masuk. Sistem kemudian kembali manampilkan form login.

b.	Member Update Information
Basic Course
User berada pada halaman utama aplikasi yang menampilkan update terikini. User memilih dan menekan Pilihan Update kemudian Sistem menampilkan Form Update yang berisikan Field nama Item, Harga, Satuan, dan juga Lokasi. User mengisikan data terkait form Update yaitu Nama Item, Harga, Satuan, dan juga Lokasinya. User kemudian menekan Tombol Post. Sistem memastikan bahwa semua data yang diberikan oleh user telah sesuai. Sistem kemudian menampilkan halaman Recent Update dan menampilkan pesan bahwa data yang diberikan user telah berhasil di posting.

Alternate Course
User belum Login : Sistem akan membawa user ke halaman Login terlebih dahulu kemudian ke halaman View item setelah user melakukan proses Login.
Lokasi user tidak ditemukan : Sistem akan menampilkan pesan mengenai hal yang terkait dan  meminta konfirmasi user apakah ingin tetap melakukan posting.
User mengisi field Lokasi Secara manual : Sistem akan melakukan kalkulasi terhadap input yang dimasukkan pada field Lokasi, dan jika Lokasi tidak ditemukan sistem akan menampilkan pesan yang meminta konfirmasi dari user jika ingin menambahkan lokasi baru sesuai dengan inputan tersebut. User memilih Yes, kemudian sistem kembali ke halaman Recent Update dan menampilkan pesan bahwa data yang diberikan user telah berhasil di posting.
Data yang dimasukkan pada field Lokasi tidak tepat : Sistem akan menampilkan pesan terkait dengan hal tersebut, kemudian sistem akan membawa pointer kembali ke Field Lokasi.
Data yang dimasukkan pada field Satuan tidak tepat : Sistem akan menampilkan pesan terkait dengan hal tersebut, kemudian sistem akan membawa pointer kembali ke Field Satuan.
Data yang dimasukkan pada field Harga tidak tepat : Sistem akan menampilkan pesan terkait dengan hal tersebut, kemudian sistem akan membawa pointer kembali ke Field Harga.

c.	Member View Item by Location
Basic Course
User berada pada Halaman Search Item yang menampilkan Pilihan mengenai berdasarkan apa item yang ingin dilihat user yaitu View by Item, atau View by Location. User memilih View by Location kemudian Sistem menampilkan Form View by Location yang berisikan Field Lokasi. User kemudian mengetikkan Lokasi pada pada type location here. User klik Search.  Sistem mengkonfirmasi pilihan user dan mengumpulkan informasi yang diperlukan kemudian Sistem menampilkan daftar Item yang tersedia di lokasi yang telah dipilih oleh user.
 
Alternate Course
User belum Login : Sistem akan membawa user ke halaman Login terlebih dahulu kemudian ke halaman View item setelah user melakukan proses Login.
Lokasi user tidak ditemukan : Sistem akan menampilkan pesan gagal dalam memperoleh informasi mengenai lokasi user dan kemudian kembali menampilkan form View by Location.
User mengisikan Lokasi secara manual : Sistem akan melakukan kalkulasi terhadap inputan yang diberikan user dalam field Lokasi, kemudian sistem akan menampilkan daftar item yang tersedia dengan radius 100 – 1000 meter dari Lokasi trsebut.
Informasi Item tidak tersedia pada Lokasi terkait : Sistem akan menampilkan pesan mengenai Item terkait dengan Lokasi yang sudah dipilih, kemudian kembali menampilkan form View by Location.

d.	Member View Item by Item
Basic Course	
User berada pada Halaman Search Item yang menampilkan Pilihan mengenai berdasarkan apa item yang ingin dilihat user yaitu View by Item, atau View by Location. . User memilih View by Item kemudian Sistem menampilkan Form View by Item yang berisikan Pilihan Nama Item. User memilih salah satu Item dan menekan tombol Search. Sistem mengkonfirmasi pilihan user dan mengumpulkan informasi yang diperlukan, kemudian Sistem menampilkan daftar Item sesuai dengan nama Item yang telah dipilih oleh user.
Alternate Course
User belum Login : Sistem akan membawa user ke halaman Login terlebih dahulu kemudian ke halaman View item setelah user melakukan proses Login.
Informasi mengenai Item yang dipilih tidak tersedia : Sistem akan menampilkan pesan terkait dengan Item, kemudian menampilkan kembali form View by Item.

e.	Member Post a Comment
Basic Course
User berada pada Halaman Recent Update yang menampilkan 10 update terkini. User memilih salah satu Postingan kemudian Sistem menampilkan detail informasi terkait dengan Postingan yang telah dipilih oleh user. User menekan Tombol Comment. Sistem menampilkan Form Comment yang berisikan Field Komentar. User kemudian mengisikan komentar dan menekan Tombol Post. Sistem memastikan input pada Form Comment oleh user tidak terlalu panjang serta telah sesuai dan menampilakan pesan bahwa komentar telah di Posting. Sistem kemudian membawa user kembali ke Halaman Recent Update.
Alternate Course
User belum Login : Sistem akan membawa user ke halaman Login terlebih dahulu kemudian ke halaman Recent Update setelah user melakukan proses Login.
Input oleh user pada Form Comment terlalu panjang : Sistem tidak akan memposting komentar yang telah diberikan user dan menampilkan pesan / alasan terkait dengan hal tersebut. Sistem kemudian kembali menampilkan Form Comment.

4.	Administrator












a.	View Comment
Basic Course	
Administrator berada pada Halaman Admin (Back-End) yang menampilkan daftar aktivitas postingan user. Administrator memilih salah satu postingan. Sistem menampilkan detail informasi yang terdapat comment yang dipilih. Lalu administrator melihat komentar yang tersedia.
Alternate Course
Comment tidak tersedia : Sistem akan menampilkan pesan terkait dengan posting yang dipilih belum memiliki komentar.

b.	Login as Admin
Basic Course
User berada pada Halaman utama aplikasi yang menampilkan update terikini. User memilih Halaman Login kemudian Sistem menampilkan Form Login yang berisikan Field Username dan juga Password. User mengisikan Username dan juga password, kemudian menekan Tombol Login. Sistem melakukan cheking terhadap username dan juga password yang telah dimasukkan, Sistem akan menampilkan tampilan utama dengan user Administrator.
Alternate Course
Username tidak terdaftar : Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan pesan kenapa user gagal masuk.
Password tidak sesuai :  Sistem menolak pemberian hak akses masuk kepada user, dan menampilkan pesan kenapa user gagal masuk. Sistem kemudian kembali manampilkan form login.
Jika gagal login 3x, maka sistem akan memblokir IP selama 30 menit untuk mengakses ke dalam sistem sebagai Admin.

c.	Delete Comment
Basic Course	
Administrator berada pada Halaman Admin (Back-End) yang menampilkan daftar aktivitas postingan user. Administrator memilih salah satu postingan. Sistem menampilkan detail informasi yang terdapat comment yang dipilih. Lalu administrator melihat komentar yang tersedia. Jika komentar terindikasi spamming atau memuat informasi yang tidak patut, administrator menekan Tombol Delete Comment. Sistem akan menampilkan Form Confirmation to Delete. Administrator lalu menekan tombol yes. Maka sistem memproses penghapusan komentar dan mengembalikan ke form detail informasi.
Alternate Course
Comment tidak tersedia : Sistem akan menampilkan pesan terkait dengan Item yang dipilih belum memiliki komentar.
Menolak konfirmasi : Sistem akan mengembalikan comment yang akan dihapus ke dalam detail informasi postingan tersebut.

d.	View User List
Basic Course	
Administrator berada pada Halaman Admin (Back-End) yang menampilkan daftar aktivitas postingan user. Administrator memilih menu User List. Sistem menampilkan form User List. Lalu administrator memilih salah satu user yang ingin dilihat. Sistem memproses dan menampilkan detail informasi terkait user, baik email, history aktivitas, dan rating. Administrator bisa mencari berdasarkan username dan aktivitas terakhir melalui form View by.
Alternate Course
Tidak bisa melihat user list : terjadi kesalahan dalam database connection.
History tidak tersedia : Sistem akan menampilkan pesan terkait dengan user yang dipilih belum memiliki history.
Rating rendah : Sistem akan menampilkan pesain terkait user yang dipilih memiliki rating yang buruk.

e.	Delete User
Basic Course	
Administrator berada pada Halaman Admin (Back-End) yang menampilkan daftar aktivitas postingan user. Administrator memilih menu User List. Sistem menampilkan form User List yang berisi data user terkait username dan aktivitas terakhir. Administrator bisa mencari berdasarkan username dan aktivitas terakhir melalui form View by. Lalu administrator memilih salah satu user yang ingin dilihat. Sistem memproses dan menampilkan detail informasi terkait user. Jika terindikasi spam profile, Administrator menekan Tombol Delete User. Sistem akan menampilkan Form Confirmation to Delete. Administrator lalu menekan tombol yes. Maka sistem memproses penghapusan user dan mengembalikan ke form  User List.
Alternate Course
History tidak tersedia : Sistem akan menampilkan pesan terkait dengan user yang dipilih belum memiliki history.
Rating rendah : Sistem akan menampilkan pesain terkait user yang dipilih memiliki rating yang buruk.
Menolak konfirmasi : Sistem akan mengembalikan user yang akan dihapus ke dalam User List.

f.	Validate Price
Basic Course	
Administrator berada pada Halaman Admin yang menampilkan daftar aktivitas postingan user. Administrator memilih menu Price List. Sistem menampilkan form Price List yang berisi data barang beserta price terakhir, price tertinggi, dan price terendah. Administrator bisa memvalidasi dengan cara menekan tombol Validate Price. Sistem akan memeriksa barang terkait persebaran harga dan Lokasi. Sistem akan menampilkan hasil validasi.
Alternate Course
Tidak bisa melakukan validasi : Sistem akan menampilkan pesan bahwa price barang tersebut memiliki price tertinggi dan terendah yang sama.

g.	Delete Price
Basic Course	
Administrator berada pada Halaman Admin yang menampilkan daftar aktivitas postingan user. Administrator memilih menu Price List. Sistem menampilkan form Price List yang berisi data barang beserta price terakhir, price tertinggi, dan price terendah beserta hasil validasi. Jika harga gagal lolos validasi, Administrator menekan Tombol Delete Price. Sistem akan menampilkan Form Confirmation to Delete. Administrator lalu menekan tombol Yes. Maka sistem memproses penghapusan harga dan mengembalikan ke form Price List.
Alternate Course
Tidak bisa melakukan validasi : Sistem akan menampilkan pesan bahwa price barang tersebut memiliki price tertinggi dan terendah yang sama dan tidak bisa dihapus.
Menolak konfirmasi : Sistem akan mengembalikan price yang akan dihapus ke dalam Price List.
 
Robustness Analysis Diagram
1.	Guest
a.	Sign Up












b.	View Detail

 
2.	Member
a.	User Login

 









b.	Member Update Information

  
c.	Member View Item by Location














d.	Member View Item by Item

 
e.	Member Post a Comment












 
4.	Administrator
a.	Login











b.	View User

 
c.	Validate User











d.	Delete User



 
e.	View Comment











f.	Delete Comment












 
g.	View Price









h.	 Validate Price

 
i.	Delete Price


 
Updated Use Case



 
Updated Domain Model


 
Technical Architecture 
Framework
PhoneGap
Phonegap merupakan framework yang digunakan dalam membuat aplikasi mobile menggunakan HTML5, Javascript dan CSS3. PhoneGap memiliki kelebihan, yaitu kompabilitas pada tiga OS mobile besar, yaitu Windows Phone,iOS dan Android. Selain itu, PhoneGap memiliki API untuk mengakses hardware yang ada pada smartphone.
Berikut adalah arsitektur dari PhoneGap.

 
PlayFramework
PlayFramework merupakan framework yang mengikuti standar model-view-controller. PlayFramework menggunakan Bahasa pemrograman Java dan Scala. Secara umum, Platform ini memiliki latiga layer, yaitu :
-	Model, merupakan domain-spesifik yang merepresentasikan informasi dimana aplikasi tersebut beroperasi. Ditempat inilah domain bekerja, missal menghitung hari ulang tahun, menghitung pajak, dsb. Dalam MVC, data access layer tidak dijelaskan karena sudah dienkapsulasi oleh Model
-	View merupakan render dari model untuk interaksi, mudahnya adalah user interface.  Dalam aplikasi web, biasanya dirender dalam bentuk “web format” seperti HTML,XML maupun JSON
-	Controller merupakan respon dari event dan proses. Controller listens HTTP request, lalu mengkstrak data dari “event” dan melakukan request dari model
Berikut adalah gambaran dari framework tersebut.












 
Untuk lebih memahami bagaimana suatu alur dari framework ini, maka gambar dibawah menjelaskan bagaimana HTTP Request bekerja.


 
Pakar Harga Architecture
Setelah melihat penjeleasan dua framework tersebut, maka aplikasi ini dapat dibuat arsitektur programnya. Program ini akan dibuat dengan menggunakan Bahasa Java dan menggunakan MongoDB. Penggunaan Java dimaksudkan karena PlayFramework hanya dapat bekerja pada Java dan Scala. Apabil menggunakan Scala, masih jarang programmer yang bias menggunakan hal tersebut. 
Penggunaan MongoDB dikarenakan oleh data yang diambil merupakan data yang unstructured, sehingga relational database akan menjadi sulit. MongoDB merupakan varian dari NoSQL. Selain penggunaan MongoDB, terdapat API-API yang akan digunakan, seperti Here Maps API, API untuk website-website yang bekerja sama dengan Pakar Harga dan API dari dari MongoDB untuk menyambungkan ke Database.
Berikut adalah gambaran dari arsitektur tersebut.


 
Ini adalah arsitektur untuk aplikasi mobile. Untuk sisi servernya, menggunakan Playframework, maka arsitekturnya dijelaskan pada gambar bawah.



 
Sequence Diagram
1.	Guest
a.	Sign Up
















 
b.	View Detail











2.	Member
a.	User Login




 
b.	Member Update Information























 
c.	Member View Item


















 
3.	Administrator
a.	Login














b.	View User

 
c.	Validate User













d.	Delete User



 
e.	View Comment













f.	Delete Comment












 
g.	View Price









h.	 Validate Price

 
i.	Delete Price


 
Class Diagram

