# Kamus Pemecahan Masalah yang ditemukan di Craftland
File ini disusun berdasarkan pengalaman penulis. Jikalau terdapat interaksi yang ditemukan tidak sesuai dengan hal yang terjadi dilapangan, maka tolong beritahu hasil interaksi tersebut kepada Penulis untuk diverifikasi dan direvisi.

---

## Notifikasi Error saat berusaha mengupdate map.
Error yang dimaksud disini adalah error yang ditemukan ketika berusaha mengupdate map, tapi gagal karena adanya alasan tertentu.Deskripsi mengenai error tersebut adalah; `Map ini masih memiliki masalah yang belum terselesaikan, silakan edit dan coba lagi`. Error ini sendiri biasanya terjadi bagian enum `string` karena adanya kata-kata yang dilarang. Tapi, disisi lain, trigger error ini juga bisa ditemukan saat di bagian script tertentu dan atau lebih jarang lagi terjadi di Asset yang pemain unduh dari toko asset. Untuk cara mengatasinya, terbagi menjadi dua hal;

> ### Error saat update, tetapi error tersebut tercetak di bagian *Output Log*.
> Untuk mengatasi masalah ini, sebenarnya sangat mudah. Yakni Creator bisa langsung pergi ke bagian *Output Log*. Lalu, menekan tulisan `Edit` yang bergaris bawah emas. Saat menekannya, Creator akan dibawa menuju tempat masalah tersebut. Coba hapus bagian script tersebut dan coba kembali upload. Harusnya masalah tersebut akan langsung teratasi.
 
> ### Error saat update, tapi sama sekali tidak adanya petunjuk memgenai dimana error tersebut di *Output Log*.
>  Untuk masalah ini lebih sulit diatasi. Karena kita sebagai Creator tidak memiliki jalan pilihan lain saat berusaha memperbaikinya. Adapun cara yang digunakan oleh Penulis, yakni cara yang menurut komunitas coder sebagai teknik *Brute-Force* karena kita akan langsung menembak semua kemungkinan hingga akhirnya error tersebut ditemukan. Mengenai caranya, berikut adalah teknik *Brute-Force* untuk mengatasi masalah ini.
> 1. Pergi ke pengaturan, cari menu ubah mode permainan. Jangan ubah modenya, langsung tekan *Pilih* saja. Setelah ditekan, map tersebut akan tersalin ke draft baru tanpa kita harus menggunakan cara kotor tersebut di map yang asli.
> 2. Buka draft map tersebut. Buka menu script, seharusnya disaat itu Creator akan membuka menu bagan `Global Script`. Lalu, tanpa pikir panjang lagi, langsung hapus seluruh script yang ada di `Global Script` dengan menekan lama bagian kosong kanvas, lalu pilih *Hapus*. Creator akan mendapatkan peringatan sebelum menghapus, tapi abaikan saja. Langsung tekan *Hapus* saja. Karena, ini hanyalah draft 'tumbal'.
