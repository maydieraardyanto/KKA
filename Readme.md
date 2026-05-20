Tugas Analisis 1 : Yang terjadi ketika saya mengubah hero1.hp menjadi 500 setelah baris hero1 = Hero... adalah hasil output hero1.hp adalah 500.

Tugas Analisis 2 : Parameter ini penting karena yang di lawan bukan hanya namanya saja, tetapi karakternya.

Tugas Analisis 3 : Error yang muncul saat saya mencoba melihat info Eudora (eudora.info()) adalah "'Mage' object has no attribute 'name'." Karena atributnya tidak benar-benar disimpan ke dalam objek Mage. Peran fungsi super() dalam menghubungkan data dari class anak ke class induk adalah untuk memanggil method class induk dari dalam class anak.

Tugas Analisis 4 :  1. Nilai HP muncul. Python masih mengizinkan akses konsep name mangling, karena Name mangling dibuat bukan
                    untuk keamanan, melainkan untuk perlindungan dan fleksibilitas pemrograman. Kita tetap tidak boleh melakukannya dalam standar pemrograman yang baik karena melanggar prinsip enkapsulasi.

                    2. Yang terjadi pada data HP hero adalah perubahan HP menjadi -100. Keberadaan method setter sangat penting untuk menjaga integritas data dalam game karena setter berfungsi sebagai penjaga aturan terhadap data karakter.

Tugas Analisis 5 :  1. Error yang muncul adalah "'Mage' object has no attribute 'serang'. Did you mean: 'diserang'?." Arti pesan
                    error "Can't instantiate abstract class Hero with abstract method" adalah percobaan membuat objek dari class Hero, padahal Hero adalah abstract class dan masih memiliki method abstrak yang belum di implementasikan. Konsekuensinya jika kita lupa membuat method yang sudah dijanjikan di interface adalah program akan error dan class tidak bisa di gunakan.
                    
                    2. Game unit dilarang dibuat menjadi objek karena game unit adalah abstract class. Walaupun class game unit tidak bisa dibuat menjadi objek nyata, class tersebut tetap berguna karena berperan sebagai kerangka dan pengatur aturan dasar dalam game.

Tugas Analisis 6 :  1. Ya, programnya berjalan lancar. Keuntungan polimorfisme bagi programmer adalah saat harus meng-update game
                    dengan karakter baru di masa depan, kode jadi fleksibel, rapi, dan mudah dikembangkan tanpa merusak sistem yang sudah ada.
                    2. Yang terjadi adalah output tidak keluar di terminal. Karena pemanggilan method dilakukan berdasarkan antarmuka (interface) yang sama, bukan berdasarkan tipe objek aslinya.