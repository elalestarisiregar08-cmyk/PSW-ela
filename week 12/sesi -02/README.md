Nama : Ela Lestari Siregar
NIM : 41426021
Prodi : DIV Teknologi Rekayasa Perangkat Lunak 

AI Use Statements:


1.Menyiapkan State 
tindakan : menambahkan data di halaman web, memeeriksa melalu devttols lalu application lalu  buka local storage.
prediksi : akan muncul data yang baru seperti data "lala"lala imut" 
Hasil : muncul data "lala" dan "lala imut" dan id yang bertambah dan di local storage berada dalam pswi.peserta.v1

-tindakan : Menghapus data yang sudah di tambahkan kehalaman tadi dan melihat perubahan
prediksi : data nya tidak menghilang karena sudah masuk ke local storage 
hasil aktual: ternyata data nya ketika di hapus dan di local storage akan terhapus dan id nya bertambah jadi seperti "lala" itu id 1 "lala imut" id 2 dan "rambut junghwan" id 3 ketika semua dihapus dia tentang tersimpan idnya di local storage walaupun di halaman sudah dihapus jadi ketika misal "lisa blackpink" ditambahkan maka itu akan bertambah id nya menjadi 4 walaupun data sebelumnya sudah di hapus. itu dilakukan agar programer tidak bingung data yang mana yang baru masuk jadi tidak harus ulang dai awal.

2. Membaca dan Memvalidasi data 

prediksi sebelum pengujian : data yang telah di tambahkan dan tersimpan di local storage kuperkirakan akan tetap muncul setelah di reload,dan ketika data sengaja di rusak atau tidak sesuai dengan format json i think program akan mendetiksi kesalahan dan menampilkan pesan dan peringatan from try and catch itu.

Tindakan: menyimpan data peserta lalu melakukan reload dan data local storage sengaja di rusak melalui console menggunakan perintah localStorage.setItem("pswi.peserta.v1", "bukan-json") after that lakukan reload lagi

hasil nyata :ketika data local storage dirusak, program berhasil mendeteksi kesalahan dan menampilkan pesan "Data lokal bermasalah. Periksa/reset key latihan." daftar peserta menjadi kosong tanpa menghentikan aplikasi. nah after itu diperbaikin lagi supaya data nya muncul lagi menggunkana localStorage.removeItem("pswi.peserta.v1");

3. ID dan update
prediksi sebelum pengujian : program diperkiran dapat menentukan id berikutnya secara otomatis dan mengubah nama peserta berdasarkan ID tanpa mengubah ID atau data peserta lainnya.

Tindakan : Menjalankan ubahnama(1, "Andi"); melalui console untuk mengubah nama rina menjadi andi. kemudain melakukan reload halaman untuk memeriksa penyimpanan data dan mengembalikan nama menjadi rina.

Hasil nyata : Nama rina berhasil diubah menjadi andi dan tetap tersimpan setelah halaman di re-load. ID peserta tetap sama dan nama berhasil dikembalikan.

6.Rusak dan Reset Terarah 
Prediksi sebelum pengujian: 
Program dapat mendeteksi data rusak dan menghapus key lataihan tanpa menggangu data lainnya.

tindakan : 
Mengubah data local storage menjadi bukan - json, dan melakukan reload, and menghapus key menggunakan remove item(). Selanjutnya menguji perubahan data melalui data tab browser.

Hasil : 
Program berhasil mendeteksi data rusak dan menampilkan pesan peringatan. setelah reset data kembali muncul dan pada pengujian 2 tab penghapusan ela di tab pertama tidak langsung memperbarui tab kedua.