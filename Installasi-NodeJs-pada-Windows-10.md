Installasi NodeJs pada Windows 10!

**1. Ulasan Mengenai NodeJs?** 

NodeJs adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka NodeJs ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. 

NodeJs dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. NodeJs memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

Untuk mengeksekusi Javascript sebagai bahasa server diperlukan engine yang cepat dan mempunyai performansi yang bagus. Engine Javascript dari Google bernama V8-lah yang dipakai oleh NodeJs yang juga merupakan engine yang dipakai oleh browser Google Chrome.

NodeJs, alih-alih mengalokasikan thread untuk setiap poin, dia hanya akan membuat thread hanya apabila ada event yang membutuhkan hal tersebut. Contohnya untuk kasus di atas, ketika program mengambil data dari database, program hanya akan membuat thread atau dengan kata lain mulai memproses poin ketiga hanya apabila data dari database sudah diterima, menggunakan callback. Selain itu, bila ada proses lain yang tidak tergantung pada data tadi, maka proses tersebut akan dijalankan tanpa harus menunggu pengambilan data selesai.

* Kelebihan Memakai NodeJs : 

a. NodeJs menggunakan bahasa pemrograman JavaScript yang diklaim sebagai bahasa pemrograman yang paling populer dan banyak dikenal oleh masyarakat luas

b. NodeJs mampu menangani ribuan koneksi bersamaan dengan penggunaan resource minimum untuk setiap prosesnya

c. NodeJs sangat diandalkan terutama untuk membuat aplikasi real-time

d. NodeJs adalah project open source, sehingga siapapun dapat melihat struktur kode dan juga dapat berkontribusi untuk pengembangannya

e. Penggunaan JavaScript di sisi server dan juga client meminimalisir ketidakcocokan antar dua sisi lingkungan pemrograman, seperti terkait komunikasi data yang mana menggunakan struktur JSON yang sama di kedua sisi, validasi form yang sama yang dapat dijalankan di sisi server dan client, dan sebagainya.

f. Database NoSQL seperti MongoDB dan CouchDB mendukung langsung Javascript sehingga interfacing dengan database ini akan jauh lebih mudah.

g. NodeJs memakai V8 yang selalu mengikuti perkembangan standar ECMAScript (nama standar resmi dari JavaScript, Namun JavaScript yang lebih dikenal dalam implementasinya), sehingga tidak perlu ada kekhawatiran bahwa browser tidak mendukung fitur-fitur di NodeJs.

**2. Ekosistem Sistem Operasi  pada Perangkat Anda?**

Sistem operasi versi Windows 10 Pro 64 Bit

![Screenshot (270)](https://user-images.githubusercontent.com/62319796/76926640-6fd6de80-690f-11ea-9673-782059e4e5e2.png)

**3. Langkah-Langkah Untuk Melakukan Installasi NodeJs Pada sistem Operasi Komputer Anda?** 

a. Download NodeJs pada website resmi.

b. ikuti instruksi install aplikasi seperti biasa.

c. pilih destinasi NodeJs Ditempatkan.

d. pilih add to path pada custom setup.

e. Tunggu installasi selesai dan dapat info bahwa NodeJs sudah terinstall.

f. setelah itu tulis lagi di command prompt node -v dan ketik lagi dibawahnya setelah di enter dengan tulisan npm -v maka akan muncul versi dari NodeJs itu sendiri.

**4. Cantumkan Hasil Installasi Berupa Screenshoot Versi NodeJs dan npm yang Berhasil Dipasang?**

![1](https://user-images.githubusercontent.com/62319796/76926551-40c06d00-690f-11ea-9b66-a2fb0fc54dd5.png)

![Screenshot (266)](https://user-images.githubusercontent.com/62319796/76926620-664d7680-690f-11ea-8119-b7369623636f.png)

![Screenshot (267)](https://user-images.githubusercontent.com/62319796/76926631-6b122a80-690f-11ea-8578-19101f0a3bc0.png)

![Screenshot (269)](https://user-images.githubusercontent.com/62319796/76926635-6e0d1b00-690f-11ea-978d-0d3d146142b4.png)


