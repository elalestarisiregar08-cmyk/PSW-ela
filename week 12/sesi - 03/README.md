Nama : Ela Lestari Siregar 
NIM : 41426021
prodi : D4 trpl

Ai use statements 
saya menggunakan ai untuk mencari tau bagaiman breakpoint itu sebenarnya dan apa yang terjadi jika breakpoint dilakukan  dan cara mengetahui apa yang salah di auditor light house sehingga dapat memperbaiki nya.

1. Regresi dengan Debugger
prediksi sebelum pengujian :
Fitur tambah, update, dan hapus dapat diperkirakan dapat mengubah data peserta berdasarkan ID.Program juga diharapkan menolak nama kosong dan tetap berjalan ketika array tidak memiliki data.

tindakan : 
Memasang breakpoint pada  baris peserta.push() dan peserta.filter() untuk memeriksa  peruban array.Selanjutnya, menguji fungsi ubahNama(1, "Dewi"), memasukkan nama yang hanya berisi spasi , serta mengosongkan array melalui console.

hasil nyata : 
Proses tambah berhasil memasukkkan Budi dengan ID 4, sedangkan proses berhasil menghilangkan peserta dengan ID 2 tanpa menghapus peserta lainnya. fungsi update berhasil mengubah Rina menjadi dewi dengan ID tetap 1. Nama yang hanya berisi spasi ditolak dengan hasil false, dan array kosong dapat ditampilkan tanpa error.

2. Keamanan dan Aksesibilitas
- pastikan tidak menjadi elemen html 
tindakan : Mengetik <b>Rina</b> pada kolom nama
prediksi : nama rina tampil dengan <b>Rina</b> tidak menjadi huruf tebal
hasil : rina tampil dengan apa adanya tidak menjadi tebal.

- uji tab
tab dapat berpindah ke depan dan ketika mundur itu shift+tab. enter pada kolom dan tombol hapus 

- Label terhubung dengan input, fokus terlihat, heading berurutan, tidak ada gambar (alt tidak diperlukan), dan kontras tombol di atas 4.5:1, sehingga halaman cukup aksesibel.

3. Baseline kualitas
Hasil Lighthouse
Sebelum: Performance 100, Accessibility 100, Best Practices 96, SEO 90.
Sesudah: Performance 100, Accessibility 100, Best Practices 100, SEO [angka].

Masalah yang ditemukan
1. SEO 90 karena halaman tidak punya meta description.
2. Best Practices 96 karena ada error di console: favicon.ico tidak ditemukan (404).

Perbaikan
1. Menambahkan meta description di bagian head index.html, supaya halaman punya ringkasan untuk mesin pencari.
2. Menambahkan link icon kosong di bagian head index.html, supaya browser tidak mencari favicon.ico yang tidak ada.
hasil :Best Practices naik dari 96 ke 100 dan SEO naik dari 90 ke 
TBT adalah hasil ukur di laptop (lab), berbeda dengan INP dari pengguna sungguhan. INP tidak tersedia untuk halaman lokal.

4. Kesiapan Demployment
HTTPS: Pengujian memakai http di server lokal. Jika di-hosting, situs akan memakai https.
Path: Semua alamat file di index.html memakai path relatif (contoh: css/..., main.js), tidak memakai alamat komputer.
Case: Nama file di HTML sama persis dengan nama file di folder (huruf besar/kecil).
Module: tidak dipakai karena hanya <script src="main.js"
Storage origin: localStorage terpisah untuk tiap origin. Data di 127.0.0.1:5500 tidak sama dengan data di localhost:5500 maupun di domain hosting, jadi daftar peserta di hosting akan mulai dari kosong.