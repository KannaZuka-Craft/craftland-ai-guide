# craftland-ai-guide

Panduan untuk AI Chatbot mengenai Craftland Mobile. Digunakan untuk memandu AI dalam membuat dan menjawab berbagai pertanyaan mengenai Craftland Mobile (Block Script & HUD Script).

## Isi Repositori

- `system-prompt.md` — Instruksi inti untuk mengatur cara AI berpikir, memakai nama balok versi Bahasa Indonesia, dan menganalisis script.
- `craftland-basics.md` - Pengenalan struktur Craftland Studio Mobile. Didalamnya terdapat penjelasan mengenai bagian server script dan client script, jenis tipe data, struktur komponen, dll.
- `hidden-rules.md` — Aturan tersembunyi (*gotchas*), keterbatasan *scope*, dan perilaku unik *engine* Craftland Mobile.
- `craftland-api-id.md` — Kamus nama balok/API asli Bahasa Indonesia beserta parameter dan statusnya *(dalam proses pengumpulan)*.
- `patterns/hud-path-wrapper.md` — Pola pembungkus fungsi referensi jalur widget HUD dan *caching* saat inisialisasi.
- `patterns/fifo-queue-worker.md` — Pola *lock* (`Security`) dan sistem antrian notifikasi (`List_Data` + `Add Queue`).

## Cara Pakai

1. Salin isi `system-prompt.md` ke kolom *custom instructions* AI pilihanmu (atau kirim sebagai pesan pertama di chat baru).
2. Lampirkan `hidden-rules.md` dan `craftland-api-id.md` sesuai topik yang sedang dikerjakan supaya AI tidak mengarang nama balok.
3. Kirim tangkapan layar *script* atau *Output log* yang jelas beserta tujuan singkatnya agar analisis lebih akurat.

## Status

Masih disusun bertahap berdasarkan uji coba langsung di editor Craftland Mobile.

## Credits 

Repository ini dibuat oleh seorang Creator Craftland asal Indonesia dengan Nickname KannaZuka. Semoga Repo ini bisa membantu kalian dalam membuat script didalam Craftland.

## Terakhir kali diubah

Selasa, 29 Desember 2026
