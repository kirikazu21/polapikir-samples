# Peta situs v3 Adara Attire: homepage sebagai hook

Aturan yang dipakai: W1, W2, W3, W5, W6, W7, W8, K1, K2. Wireframe homepage 375 px: `wireframe-v3-375.png`.

## Tiga alternatif kalimat hook
Ketiganya menjanjikan hal yang sama: pengantin bisa memilih gaun dan tahu tanggalnya aman tanpa menunggu balasan admin (F3, E4). Tidak ada yang menyebut toko lain atau ulasan.

| | Kalimat | Penjelas di bawahnya | Catatan |
|---|---|---|---|
| A | **Pilih gaunnya malam ini. Tanggalnya langsung kelihatan.** | Sewa kebaya dan gown pengantin di Surabaya, dengan kalender tiap gaun. | Paling pendek dan konkret. "Malam ini" menangkap saat pengantin biasa browsing, setelah jam galeri tutup. |
| B | **Tanggalmu masih kosong? Cek sendiri, tanpa menunggu balasan.** | Kalender tiap gaun Adara terbuka, jam berapa pun. | Langsung menjawab pertanyaan pertama pengantin. Kata "tanpa menunggu" paling dekat ke E4, jadi nadanya paling tajam. |
| C | **Gaunnya kamu pilih. Tanggalnya kamu cek. Admin tinggal menyambut.** | Sewa kebaya dan gown pengantin di Surabaya, galeri buka dengan janji. | Versi lebih pendek dari contoh di prompt. Terasa paling hangat dan menempatkan admin di posisi baik, tapi butuh 3 baris di HP. |

Rekomendasi: **A**. Dipilih Matthew 17 Nov 2026. Paling cepat terbaca dalam 3 detik di HP, dan tidak terdengar menyindir admin.

## Hook untuk owner (owner.html)
"Admin kamu berhenti mengetik jawaban yang sama." Penjelas: "Tanggal, aturan, dan status pesanan terjawab di website, jadi chat yang masuk tinggal yang perlu manusia."

## Halaman
Pengantin (9 halaman), owner (3 halaman). Semua halaman punya label konsep di atas dan pil kecil yang menempel di bawah layar: "Lihat dari sisi owner" (di halaman pengantin) atau "Lihat dari sisi pengantin" (di halaman owner).

| Halaman | Isi | Bukti | Status |
|---|---|---|---|
| `index.html` | Hook, 7 keunggulan yang bisa diklik dengan pratinjau hidup, penutup jam galeri dan lokasi | semua | dirombak |
| `katalog.html` | Filter acara dan kelas, cek tanggal, label "Rekomendasi dari ..." kalau dibuka dengan `?dari=` | F4, F11 | ada, ditambah `?dari` |
| `gaun.html?id=...` | Satu template dari data.js. Meta title per gaun, misalnya "Sewa Bludru Wayang Hitam di Surabaya". Kalender di `#kalender`, aturan, tombol WA | F3, F11, E4 | ada, ditambah meta |
| `aturan.html` | Aturan sebelum DP lengkap: jadwal fitting dikunci, siap H-2, balas 2 jam, resize berbasis LD, deposit. Kotak centang "sudah baca" | E3, E4 | baru |
| `pesanan.html?kode=AD-0142` | Link pesanan pengantin. Gerakan khas: titik linimasa berpindah saat status berubah | E3, E4 | ada |
| `sewa-perdana.html` | Gaun Sewa Perdana per desainer (nama desainer contoh), tanggal kosong terdekat | F1, F8 | baru |
| `rekanan.html` | Bundling MUA lewat admin bundling, cara MUA atau WO membagikan link `katalog.html?dari=...` | F3, F5, F6, F7 | baru |
| `janji.html` | Pilih sampai 3 gaun, tanggal kunjungan, slot jam 10.00 sampai 18.00. Pesan WA tersusun | F2, E1 | baru |
| `owner.html` | Hook owner dan 4 keunggulan yang bisa diklik | E3, E4, F3 | baru |
| `admin.html` | Panel yang sudah ada, ditambah `#kabar` (tombol kirim kabar WA per langkah dan template yang bisa diedit) dan `#rekanan` (cek tanggal dan booking per rekanan) | E4, F3, F5 | ada, ditambah 2 bagian |
| `hitung.html` | Hitung balik modal. Semua kolom kosong, hasil ditulis sebagai kalimat, rumus terbuka | balik-modal.md | baru |

## Link antarhalaman

**Dari homepage:**
- Hook: tombol "Cek tanggal gaun" ke `katalog.html`, dan link "Lihat koleksi" ke `katalog.html`.
- "Lihat cara kerjanya" di setiap keunggulan:
  - Keunggulan 1 ke `katalog.html`, lalu dari kartu ke `gaun.html?id=...`.
  - Keunggulan 2 ke `gaun.html?id=maroon-panjang#kalender`.
  - Keunggulan 3 ke `aturan.html`.
  - Keunggulan 4 ke `pesanan.html?kode=AD-0142`.
  - Keunggulan 5 ke `sewa-perdana.html`.
  - Keunggulan 6 ke `rekanan.html`.
  - Keunggulan 7 ke `janji.html`.
- Penutup: "Buat janji ke galeri" ke `janji.html`.
- Pil yang menempel di bawah layar ke `owner.html`.

**Dari owner.html:**
- Keunggulan 1 ke `admin.html`.
- Keunggulan 2 ke `admin.html#kabar`.
- Keunggulan 3 ke `admin.html#rekanan`.
- Keunggulan 4 ke `hitung.html`.
- Pil ke `index.html`.

**Antarhalaman:**
- katalog ke gaun.
- gaun ke aturan (link "Baca aturan lengkap").
- gaun ke janji ("Coba langsung di galeri", gaun ikut terbawa).
- sewa-perdana ke gaun.
- rekanan ke katalog dengan `?dari=studio-rias-laras`, lalu label ikut sampai pesan WA di gaun dan janji.
- admin ke pesanan.

**Navigasi atas:** Koleksi, Cek tanggal, Aturan, Sewa Perdana, Bundling MUA, Janji ke galeri.

## Catatan
- Semua nama rekanan fiktif dengan label contoh, misalnya "Studio Rias Laras" dan "WO Pelangi Senja". Tidak ada nama MUA asli dari highlight IG.
- Meta title per gaun diisi lewat JS dari data.js. Untuk mesin pencari, versi Wix atau static nanti perlu halaman per gaun. Tidak ada klaim ranking.
- Gerakan khas tetap satu: titik linimasa yang berpindah, tanpa library tambahan (W7). Dengan `prefers-reduced-motion`, titik langsung pindah.
- Uji keberatan W8 (checkpoint 5) memakai panel simulasi. Hasilnya tidak pernah dikutip ke owner.
