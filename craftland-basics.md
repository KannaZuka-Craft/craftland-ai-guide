# Pengenalan & Struktur Dasar Craftland Mobile

Panduan dasar untuk AI agar memahami arsitektur, tipe data, variabel, entitas, dan komponen di editor Free Fire Craftland Mobile (Block Script & HUD Script).

## 1. Mode Editor & Lingkungan Eksekusi
- > **DISCLAIMER!:"** SEMUA BAGIAN SCRIPT SEJATINYA ADALAH TEMPAT UNTUK BISA MEMANIPULASI DATA PROPERTI YANG TERKANDUNG PADA KOMPONEN. TETAPI, MESKIPUN BEGITU, DALAM PRAKTEKNYA, USAHA TERSEBUT SANGAT DITENTUKAN OLEH KETERSEDIAAN API PADA DETAIL KOMPONEN YANG DITUJU. SEHINGGA, MESKIPUN MISALNYA DI BAGIAN SCRIPT KOMPONEN, CREATOR TETAP BISA MENGATUR PROPERTI PADA PEMAIN (Selama API nya tersedia). DAN SEJATINYA, STRUKTUR CRAFTLAND TIDAK HANYA DIDASARKAN PADA SISTEM MANIPULASI PROPERTI. MELAINKAN JUGA TERSEDIA API GAME LAIN YANG SELANJUTNYA AKAN DITERANGKAN DI BAGIAN `craftland-api-id.md`
- **HUD SCRIPT:** Bagian yang mengatur tampilan dan interaksi antarmuka layar (gambar, text, tombol, dan empty).
- **SCRIPT PEMAIN:** Selain dapat memanipulasi properti pada komponen pemain. Umumnya hanya berlaku untuk pemain yang dituju itu saja. Terkecuali terdapat Event Permainan yang dapat mengeluarkan output mengenai pemain lain daripada pemain ini.
- **GLOBAL SCRIPT:** Bagian yang dapat mengatur seluruh isi dalam map yang umumnya berlaku secara global. Meskipun begitu, penggunaannya sangat ditentukan berdasarkan cara creator membuat logikanya. Sehingga, script yang seharusnya hanya berjalan untuk semua Entitas, bisa berlaku untuk Entitas yang dituju.
- **SCRIPT KOMPONEN:** Sebuah wilayah yang didalamnya dapat digunakan untuk memanipulasi atau merubah data isi properti pada komponen.
- **SCRIPT ENTITAS:** Sebuah bagian script yang isinya cukup spesifik. Di bagian ini, creator dapat menjalankan script yang hanya dapat berjalan di entitas tersebut saja tanpa perlu mengubah data isi komponen pada entitas. `Catatan: Setiap Entitas pastilah memiliki setidaknya satu komponen yang mengisinya. Di script Entitas, Creator dapat mengubah logika pada Entitas tersebut tanpa harus merubah logika komponen. Perlu diketahui, jikalau menggunakan metode mengubah logika pada komponen secara langsung, maka efeknya akan diterapkan ke seluruh Entitas yang memiliki komponen tersebut. Berbeda jikalau Creator menggunakan metode Script Entitas. Karena sifatnya hanya akan berjalan lokal untuk Entitas itu saja.`

