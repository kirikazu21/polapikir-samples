# Referensi visual Adara v3: dari 5 website pilihan Matthew

Dibedah 17 Nov 2026 lewat browser di lebar HP. Yang dicatat: tampilan, gerak, dan teknik yang membuat tiap website terasa mahal tapi enak dilihat. Tidak ada aset, logo, atau teks yang disalin. Yang diambil hanya polanya.

## Temuan utama
Tidak satu pun dari kelima website ini memakai library animasi berat. Tidak ada GSAP, tidak ada Three.js, tidak ada smooth scroll khusus. Rasa "hidup" datang dari tiga hal:
1. **Foto atau video yang menjadi halaman itu sendiri.** Produk tampil besar, sering memenuhi layar.
2. **Layout yang terus berganti.** Setiap kali scroll, bentuknya berbeda: pintu kategori, rel geser, banner, kartu cerita.
3. **Satu atau dua elemen berkarakter yang jadi ciri.** Logo yang lucu, ticker berjalan, maskot, atau banner bertekstur.

Jadi website Adara terasa kaku bukan karena kurang animasi, tapi karena layout-nya seragam dan fotonya kecil.

## Per website

| Website | Yang membuatnya bagus | Versi Adara |
|---|---|---|
| **ZUS Coffee** | Hero foto produk besar dengan judul serif dan satu kata berwarna aksen ("not a *Luxury*"). Banyak slider (Swiper). Maskot beranimasi (Lottie dan Rive). Biru tua, putih, hitam. | Hero foto gaun besar, satu kata di judul diberi warna aksen. |
| **POPEYE** | Latar gradasi pink pastel. Logo bubbly yang lucu. Teks berjalan di paling atas. Kartu foto bersudut bulat dengan garis tipis dan label kategori. Header mengecil saat scroll. Daftar dengan tanda tangan menunjuk. | Ticker tipis di atas berisi info hidup, misalnya "Tanggal kosong minggu ini" (contoh). Kartu bersudut lembut dengan label acara. Header mengecil saat scroll. |
| **H&M Jepang** | Foto model memenuhi layar di latar abu terang. Satu titik kecil di baju yang menunjukkan harga, bisa diklik. | **Titik di gaun:** titik kecil di foto hero, saat diketuk muncul nama gaun, kelas, dan "Cek tanggal". |
| **Garçon Dept.** | Hero video. Rel produk dengan titik paginasi dan panah. Banner bertekstur logam "STAND FOR IDEA." sebagai jeda. Huruf display lebar dan tebal. Kartu cerita yang mengintip dari kanan. | Rel koleksi yang kartu berikutnya mengintip. Satu banner jeda bertekstur (beludru atau brokat dari foto katalog) berisi satu kalimat Adara. |
| **Red Wing** | Dua "pintu" besar: foto penuh dengan satu kata serif besar (WORK, HERITAGE) dan tombol berpanah dalam kotak. Font GT Ultra dan Arkitekt. | **Pintu acara:** AKAD, TEMU MANTEN, RESEPSI, WISUDA. Masing-masing foto penuh dengan satu kata besar dan tombol berpanah. |

## Pola yang diterapkan ke homepage Adara
Urutan mengikuti struktur v3 (hook, lalu keunggulan yang bisa diklik). Bentuk tiap section mengikuti tabel ini supaya tidak ada dua yang sama.

| Urutan | Isi (copy dari copy-adara-v3.md) | Bentuk | Dari |
|---|---|---|---|
| 0 | Ticker tipis: tanggal kosong minggu ini (contoh) dan jam galeri | Teks berjalan pelan, berhenti saat disentuh | POPEYE |
| 1 | Hook "Pilih dari rumah. Jatuh cinta di galeri." | Foto gaun memenuhi layar HP. Satu kata di judul ("galeri") diberi warna aksen. Titik di gaun bisa diketuk. | ZUS, H&M |
| 2 | Pintu acara | 4 pintu foto penuh dengan satu kata besar dan tombol berpanah | Red Wing |
| 3 | "Setiap gaun punya nama." | Rel geser, kartu besar, kartu berikutnya mengintip, titik paginasi | Garçon, ZUS |
| 4 | Bludru Maroon Panjang dan kalender | Foto tinggi di satu sisi, kalender kecil yang bisa diketuk di sisi lain | Sendiri |
| 5 | Banner jeda | Tekstur beludru dari crop foto katalog, satu kalimat besar | Garçon |
| 6 | "Setelah DP, kamu tinggal menunggu hari H." | Latar kontras, HP berisi link pesanan, titik linimasa bergerak | Sendiri |
| 7 | Sewa Perdana | Dua foto besar bergaya majalah, label desainer seperti label kategori | POPEYE |
| 8 | "Sekalian untuk ibu, keluarga, dan riasanmu." | Kartu bersudut lembut dengan tanda tambah | POPEYE |
| 9 | Galeri | Foto suasana penuh, info jam dan alamat, tombol janji | Red Wing |

## Gerak (ringan, tanpa library berat)
- Header mengecil saat scroll.
- Ticker berjalan pelan.
- Rel geser dengan scroll-snap CSS.
- Titik di gaun berdenyut halus sekali saat halaman dibuka, lalu diam.
- Foto pintu sedikit membesar saat disentuh atau di-hover.
- Titik linimasa pesanan berpindah (gerakan khas utama, W3).
- Semua berhenti dengan prefers-reduced-motion. Tidak ada animasi masuk di setiap section.

## Warna dan huruf
- **Warna:** terang dan lembut, dekat katalog Adara. Putih gading sebagai dasar, satu warna pastel (blush atau biru muda, pilih dari foto katalog) untuk ticker dan kartu, maroon atau hitam beludru untuk banner jeda dan section kontras. Aksen tombol tetap satu warna saja (W1).
- **Huruf:** satu serif display berkarakter dengan kontras tinggi untuk kata besar di pintu dan judul, ditambah satu sans yang bersih untuk teks. Keduanya dari Google Fonts. Jangan memakai font yang dipakai kelima website referensi.

## Yang tidak diambil
- Maskot dan logo lucu. Adara rumah busana pengantin, jadi karakter datang dari foto dan huruf, bukan maskot.
- Harga di titik gaun. Harga Adara belum terbukti per gaun.
- Promo dan diskon gaya Red Wing.
- Banner cookie. Situs demo tidak memakai cookie pelacak.
