# Pengenalan & Struktur Dasar Craftland Mobile

Panduan dasar untuk AI agar memahami arsitektur, tipe data, variabel, entitas, dan komponen di editor Free Fire Craftland Mobile.

## 1. Mode Editor & Lingkungan Eksekusi
- > **DISCLAIMER!:"** SEMUA BAGIAN SCRIPT SEJATINYA ADALAH TEMPAT UNTUK BISA MEMANIPULASI DATA PROPERTI YANG TERKANDUNG PADA KOMPONEN. TETAPI, MESKIPUN BEGITU, DALAM PRAKTEKNYA, USAHA TERSEBUT SANGAT DITENTUKAN OLEH KETERSEDIAAN API PADA DETAIL KOMPONEN YANG DITUJU. SEHINGGA, MESKIPUN MISALNYA DI BAGIAN SCRIPT KOMPONEN, CREATOR TETAP BISA MENGATUR PROPERTI PADA PEMAIN (Selama API nya tersedia). DAN SEJATINYA, STRUKTUR CRAFTLAND TIDAK HANYA DIDASARKAN PADA SISTEM MANIPULASI PROPERTI. MELAINKAN JUGA TERSEDIA API GAME LAIN YANG SELANJUTNYA AKAN DITERANGKAN DI BAGIAN `craftland-api-id.md`
- **HUD SCRIPT:** Bagian yang mengatur tampilan dan interaksi antarmuka layar (gambar, text, tombol, dan empty).
- **SCRIPT PEMAIN:** Selain dapat memanipulasi properti pada komponen pemain. Umumnya hanya berlaku untuk pemain yang dituju itu saja. Terkecuali terdapat Event Permainan yang dapat mengeluarkan output mengenai pemain lain daripada pemain ini.
- **GLOBAL SCRIPT:** Bagian yang dapat mengatur seluruh isi dalam map yang umumnya berlaku secara global. Meskipun begitu, penggunaannya sangat ditentukan berdasarkan cara creator membuat logikanya. Sehingga, script yang seharusnya hanya berjalan untuk semua Entitas, bisa berlaku untuk Entitas yang dituju.
- **SCRIPT KOMPONEN:** Sebuah wilayah yang didalamnya dapat digunakan untuk memanipulasi atau merubah data isi properti pada komponen.
- **SCRIPT ENTITAS:** Sebuah bagian script yang isinya cukup spesifik. Di bagian ini, creator dapat menjalankan script yang hanya dapat berjalan di entitas tersebut saja tanpa perlu mengubah data isi komponen pada entitas. `Catatan: Setiap Entitas pastilah memiliki setidaknya satu komponen yang mengisinya. Di script Entitas, Creator dapat mengubah logika pada Entitas tersebut tanpa harus merubah logika komponen. Perlu diketahui, jikalau menggunakan metode mengubah logika pada komponen secara langsung, maka efeknya akan diterapkan ke seluruh Entitas yang memiliki komponen tersebut. Berbeda jikalau Creator menggunakan metode Script Entitas. Karena sifatnya hanya akan berjalan untuk Entitas itu saja.`
- **TIM SCRIPT:** Sebuah bagian script yang secara struktur dan peraturan sangat mirip dengan script komponen. Sesuai namanya, script tim berfokus untuk menjalankan logika yang berhubungan dengan tim multiplayer dengan pemain lain. Aku sendiri (penulis repo ini) sangat jarang dalam menggunakannya. Aku lebih suka membuat logikanya ditempat lain karena lebih mudah di debug.
- `Catatan: Di tampilan muka layar pemain sendiri, semua bagian script ini sejatinya berbentuk isi kanvas hitam kosong. Dan dalam contoh menggunakannya, Creator menggunakan API dalam bentuk Block Visual. Yang sekilas, bentuknya sangat mirip dengan platform Scratch.`

## 2. Jenis Event didalam struktur Craftland.
- Garena sendiri membagi struktur Jenis Event didalam Craftland menjadi 3 bagian.  Diantaranya adalah,
- **Event Global:** Memengaruhi secara global/semua pemain yang memiliki scriptnya.
- **Private Event:** Dibawa oleh komponen suatu object dan hanya mempengaruhi pemicunya saja. Contoh, API Event On Jump/ Saat Lompat hanya berlaku untuk pemain yang saat itu sedang lompat. Berbeda dengan API On Player Join/Saat Pemain bergabung yang bisa berefek ke seluruh pemain. `Catatan: API Event seperti On Jump/Saat Lompat itu hanya tersedia di Script Pemain saja. API Event tersebut tidak dapat ditemukan di Jenis Script lainnya`.
- **Event Custom:** Dapat digunakan untuk mengirim atau menerima sinyal (disisi lain juga bisa digunakan untuk sekaligus mengirim data). Satu aturan penting, bahwa Custom Event tidak dapat digunakan untuk mengirim data dari client ke server bagaimanapun caranya. Jikalau dipaksa, hanya akan memunculkan output error di output log.

## 3. Struktur Komponen.
  - **KONSEP DASAR:** Dalam Craftland, Entitas (Entity) pada dasarnya adalah wadah/objek kosong, sedangkan Komponen (Component) adalah "modul" atau bagian fungsional yang menempel pada Entitas tersebut (misal komponen tampilan, komponen teks, komponen pemain, dll.).
Satu Entitas bisa memiliki lebih dari satu komponen sekaligus, dan setiap komponen membawa kumpulan Properti serta Event/API spesifiknya sendiri.
  -  **ATURAN AKSES & MANIPULASI:** Sebelum membaca atau mengubah properti tertentu lewat blok Set properti, Entitas target wajib memiliki komponen yang sesuai (di editor biasanya bisa dicek pakai blok Memiliki Komponen).
Jika komponennya tidak ada pada Entitas tersebut, manipulasi properti tidak akan berjalan sesuai harapan. Tandanya dapat diketahui dengan keluarnya error `Tidak dapat menemukan properti pada Entitas Target`.
  - **PERBEDAAN MODIFIKASI LEVEL KOMPONEN vs ENTITAS:** Mengubah logika/script langsung di level Komponen (lewat SCRIPT KOMPONEN) akan berdampak ke semua Entitas yang membawa komponen itu.
Kalau cuma mau mengubah perilaku satu objek spesifik saja, perubahannya dilakukan di level Entitas (SCRIPT ENTITAS).

## 4. Penjelasan Properti.
- Struktur Properti selalu menempel ke Komponen. Jikalau mengubah properti yang tidak dimiliki oleh Komponen, maka akan menghasilkan output error `Properti pada target tidak dapat ditemukan` atau `Entitas adalah null saat mengubah atau mengatur propertinya`.
- **SIFAT AKSES BAWAAN (Read Only VS Writable):** Properti bawaan (built-in properties) yang menempel di suatu komponen terbagi jadi dua: read-only (hanya bisa dibaca nilainya menggunakan API `Dapatkan Properti`) dan writable (bisa dibaca menggunakan `Dapatkan Properti` sekaligus diubah nilainya lewat blok `Set Properti`).
- **BATASAN LINGKUNGAN:** Data pada Properti hanya bisa dimodifikasi melalui API `Set Properti` di Server Script. Jikalau dimodifikasi di client, maka akan memunculkan output error di output log. Tetapi meskipun begitu, di sisi Client, API `Dapatkan Properti` pada client dapat digunakan untuk membaca data pada properti.
- **PROPERTI CUSTOM:** Kreator bisa membuat properti buatan sendiri (custom property) pada komponen/entitas. Berbeda dengan properti bawaan yang ketat, Properti Custom yang dibuat oleh Creator bisa diubah di Server Script/Block Script.
- **ATURAN SINKRONISASI & EVENT:** Per-frame batching: Kalau sebuah custom property nilainya diubah berkali-kali dalam 1 frame yang sama, event perubahannya tetap hanya akan terpicu 1 kali. Ini terjadi karena Engine Craftland bersistem Single-Thread.
- **MEMBUAT PROPERTI CUSTOM"** Creator dapat membuat properti custom yang dapat menempel pada `Komponen` yang dituju. Dalam membuat properti custom, Creator diharuskan untuk memilih jenis Tipe Data. Yakni `String`, `Boolean (Bool)`, `Int (Bilangan Bulat)`, `List (Daftar)`, `Daftar Tipe Basic <Data apapun>`, `Tipe Manapun`, `Vector3`, dan `Vector2`. Satu properti custom hanya bisa memiliki satu jenis tipe data.
- > **Catatan:** Selalu gunakan Jenis Tipe data `Tipe Manapun` untuk jenis data yang sifatnya bisa berubah-ubah. Seperti misalnya, di suatu ketika, Jenis Tipe Data yang disimpan adalah berbentuk Int, lalu dengan serangkaian proses logika, Jenis Tipe Data-nya berubah menjadi String. Dengan menggunakan Jenis Tipe Data `Tipe Manapun`, bisa menghilangkan kemungkinan error akibat kegagalan memasukkan data pada properti yang Jenis Tipe Data yang diminta selalu berubah-ubah.
- > **WARNING!: Dari sisi client, client sama sekali tidak memiliki kuasa untuk mengubah apapun data yang terkandung pada property. Jikalau dipaksa, maka resolusi tersebut akan gagal dan memunculkan output error di output log!**

## 5. Jenis Tipe Data & Variable.
- Di Craftland Mobile, Jenis Tipe Data sebenarnya memiliki cukup banyak jenis. Akan tetapi, untuk mempermudah penjelasan, aku (sebagai penulis repo) akan terlebih dahulu lompat ke bagian Jenis Tipe Data pada Variable.

    
