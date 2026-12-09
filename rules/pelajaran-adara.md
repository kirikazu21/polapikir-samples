# Pelajaran dari proyek Adara Attire (7 sampai 18 Nov 2026)

Diringkas dari log kerja di Claude Code. Angka bisnis Adara sengaja tidak disalin.

1. Probe satu layar ditolak. Untuk harga mulai Rp10 juta, sampel harus menjual satu sistem (alur dari lihat sampai pesan), bukan satu fitur.
2. Masalah klien sering bukan "tidak ditemukan", tapi "tidak ada tempat untuk memilih dan memesan". Cari masalah yang sebenarnya dari bukti.
3. Uji ganti nama: aturan atau copy yang generik gagal. Setiap section harus menjawab bukti spesifik brand.
4. Homepage v3 dinilai Matthew "masih biasa saja" walau lolos kritik. Reset arah visual dengan 3 sketsa berbeda, Matthew memilih yang memakai warna katalog brand sendiri. Pelajaran: lolos rubrik belum tentu terasa bagus; tunjukkan 2 sampai 3 arah yang benar-benar berbeda.
5. Kritik subagent dengan konteks segar menemukan masalah yang tidak terlihat pembuat (skor naik dari gagal ke lolos dalam dua putaran).
6. Panel pembeli simulasi (W8): owner ingat foto produk, tapi tidak menangkap kemudahan cek tanggal. Keberatan teratas: tidak ada angka, dan sumber pemasukan baru muncul di ujung halaman. Pelajaran: alasan bernilai Rp10 juta harus terlihat di layar pertama, bukan di ujung.
7. Satu gerakan khas (titik linimasa bergeser, Web Animations tanpa library), tanpa animasi masuk per section.
8. Cek Playwright di 375 dan 1280: error, scroll samping, dash, kata terlarang, link mati, target sentuh. Wajib sebelum kritik.
9. Taste Skill dipakai sebagai bahan arah saja; palet dan foto stoknya tidak dipakai.
