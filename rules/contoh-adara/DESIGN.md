# DESIGN.md: Adara Attire, arah A "Lookbook terang"

Dipilih Matthew 18 Nov 2026 (v3b). Menggantikan arah "Ruang Galeri" yang gelap, yang tersimpan di git sampai commit 4010fdf. Aturan: W1, W2, W3, W6, W7. Sketsa acuan: site/arah/a-lookbook.html.

## Konsep
Owner melihat katalog PDF-nya sendiri, hanya lebih rapi. Halaman terang dan lembut seperti lookbook: kertas gading, bidang blush, dan gaun yang ditampilkan lebih besar dari yang terasa wajar. Kemudahan (tanggal, ukuran, link pesanan) terasa di dalam pengalaman memilih gaun, tidak dijelaskan sebagai fitur.

## Warna (W1)
| Peran | Hex | Dipakai untuk |
|---|---|---|
| Latar | `#FBF7F2` | kertas gading, latar utama |
| Blush | `#F2E0DB` | bidang section yang kontras, label konsep |
| Biru muda | `#DFE8EE` | hover kalender, satu bidang section kedua bila perlu |
| Teks | `#2E2522` | semua teks utama |
| Teks kedua | `#6E605B` | keterangan, catatan |
| Aksen | `#7A2E3A` | hanya tombol yang ingin ditekan dan cincin fokus. Maroon dari bludru Adara. Teks tombol `#FFFFFF` |
| Garis rambut | `#E3D6CF` | pemisah, tag "contoh" |
| Tanggal dipesan | `#A99A94` dicoret | kalender |
| Tanggal lewat | `#C8BCB6` | kalender |
| Bidang gelap | `#2E2522` | satu section kontras "Setelah DP", teks `#FBF7F2` |

| Bidang kedua | `#E9D2CC` | kartu di atas bidang blush |
| Garis tegas | `#978781` | garis kalender dan kolom isian |
| Tersedia | `#4F6B45` | teks "masih tersedia" dan hasil cek ukuran yang aman |

Warna dari katalog PDF Adara (putih, blush, biru muda, sage). Sage belum dipakai, dicadangkan.

### Mode owner
Catatan owner memakai warna yang tidak muncul di website pengantin, supaya tidak tertukar: biru tinta `#1F3A5F` dengan teks `#FFFFFF`. Penanda berupa lingkaran bernomor. Huruf Instrument Sans 14 px atau lebih, tanpa serif.

## Huruf
- Judul: **Newsreader** 300, tracking -0,025em, leading 1,0. Bagian kedua judul boleh miring (italic 300). Sentence case.
- Teks, tombol, form: **Instrument Sans** 400 dan 500, minimal 16 px untuk teks, leading 1,55.
- Ukuran judul hook: clamp(2,375rem, 10,4vw, 4,25rem). Judul section: clamp(2rem, 8,4vw, 3,5rem).

## Elemen khas
- **Hook:** satu foto gaun memenuhi minimal 70% tinggi layar HP. Bagian bawah foto memudar ke kertas, dan judul muncul dari situ. Di desktop foto mengisi 7 dari 12 kolom setinggi layar dan menyentuh tepi kanan.
- **Gerakan khas (satu saja):** titik "berikutnya" di linimasa pesanan bergeser dari posisi lama ke posisi baru (Web Animations, 700 ms). Dengan prefers-reduced-motion, titik langsung pindah.
- **Kalender:** angka dalam lingkaran, tanggal dipesan dicoret, tanggal terpilih berlatar teks.
- Tidak ada animasi masuk per section.

## Komponen
- Tombol: sudut penuh, tinggi minimal 52 px, satu bentuk.
- Link kedua: teks dengan garis bawah, area sentuh 44 px.
- Foto: tanpa bingkai, tanpa sudut membulat. Keterangan kecil di bawah: "Foto dari katalog dan Instagram Adara, dipakai hanya untuk konsep ini".
- Panel (kalender, form): latar gading di atas bidang blush, sudut 20 px.
- Label konsep di bagian paling atas setiap halaman, di bidang blush.

## Ritme homepage
- Tidak ada dua section berurutan dengan layout sama.
- Minimal satu perubahan tegas terang ke gelap ("Setelah DP").
- Foto minimal 50% luas tampilan.
- Tanpa penomoran.

## Jangan
- Hitam pekat `#000`, emas foil, font script.
- Glow, bayangan pada benda diam, panel kaca. Gradien hanya untuk memudarkan foto hook ke kertas.
- Aksen di luar tombol.
- Label kecil huruf kapital di atas judul, penomoran 01 02 03.
- Logo, foto stok, testimoni, angka yang tidak ada di brand.json.
- Foto Adara hanya untuk pitch pribadi (Opsi A, 7 Nov 2026), dengan keterangan di setiap foto.
