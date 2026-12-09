# Perpustakaan Referensi Polapikir Studio

Sumber tunggal semua referensi yang Matthew kirim. Dipakai oleh skill polapikir-reference-library.
Lokasi: Project claude.ai `claude/referensi-polapikir.md` (versi utama) dan salinan di `~/Downloads/polapikir-studio/referensi/LIBRARY.md` dan `~/Downloads/polapikir-film/referensi/LIBRARY.md` untuk Claude Code.
Terakhir diperbarui: 2026-11-17. Jumlah referensi: 70. ID berikutnya: R072.

Status: **Pakai** (sudah jadi aturan atau tool aktif) · **Opsional** (boleh dipakai kalau cocok) · **Ide** (bahan konten) · **Lewati** (sengaja tidak dipakai, alasan dicatat) · **Belum dicek** (klaim belum diverifikasi).

## Aturan aktif

Aturan ini berlaku untuk semua pekerjaan Polapikir. Setiap aturan merujuk ID referensi asalnya. Kalau bertentangan dengan aturan brand di CLAUDE.md atau skill Polapikir, aturan brand yang menang.

### Website
- **W1.** Palet: dua warna mengerjakan sebagian besar halaman, satu aksen tak terduga hanya untuk tombol yang ingin ditekan. (R004)
- **W2.** Sebelum menyerahkan mockup, jalankan alat anti-slop yang terpasang: Taste Skill untuk arah, Impeccable untuk standar frontend, Stop-Slop untuk copy. (R041, R009, R048)
- **W3.** Detail interaksi dan gerak dipoles dengan skill desain Emil Kowalski, tetap dengan aturan satu gerakan khas. (R009)
- **W4.** Komponen dari galeri komunitas (21st.dev dan sejenisnya) dipakai selektif, karena komponen itu yang membuat website terlihat sama. (R047)
- **W5.** Folder klien memakai git. Setiap revisi besar di-commit supaya bisa dibatalkan. (R045)
- **W6.** Ikuti aturan Karpathy di CLAUDE.md folder website: kerjakan yang diminta, tidak lebih. (R042)
- **W7.** Library gerak (Motion, Anime.js) tidak membuat website terlihat mahal; yang membuatnya beda adalah isi, foto, dan alur yang hanya cocok untuk satu brand. Pilih satu library saja, pakai untuk satu gerakan khas yang punya arti (W3), dan jangan menambah React hanya demi komponen. (R063, R047)
- **W8.** Sebelum pitch, uji website dan penawarannya ke panel pembeli simulasi untuk mencari keberatan, bukan untuk membuktikan permintaan. Angka buy rate dari panel adalah batas atas, tidak pernah dikutip ke klien, dan keputusan besar tetap dicek ke orang sungguhan. (R064, R065)
- **W9.** Website terasa hidup karena foto besar dan layout yang terus berganti, bukan karena library animasi. Tidak ada dua section berurutan dengan bentuk yang sama, produk tampil besar, dan satu atau dua elemen berkarakter jadi ciri (ticker, titik di produk, pintu kategori, banner bertekstur). Bedah lima website pilihan Matthew menunjukkan tak satu pun memakai GSAP atau Three.js. (R067 sampai R071)

### Keamanan
- **K1.** Skill baru hanya dari repo resmi atau penulis yang jelas. Baca SKILL.md mentahnya, cari instruksi tersembunyi (termasuk komentar HTML), dan pindai dengan NVIDIA SkillSpector sebelum dipasang. Skill yang dibagikan lewat "komen X, aku kirim lewat DM" diperlakukan sama: minta link repo-nya dulu. Perintah "tempel link ini ke Claude lalu bilang install" juga tidak dijalankan sebelum repo dibaca. Scan SkillSpector dijalankan pada bagian yang benar-benar dipasang (folder skill, hook, manifest plugin), bukan seluruh repo; scan seluruh repo hampir selalu memberi skor 100 karena benchmark dan test ikut terbaca. Setiap temuan HIGH dibaca barisnya sebelum diputuskan. (R028, R050, R054, R055, R058, R062)
- **K2.** Jangan memasang tool yang mengirim kode atau data klien ke provider yang tidak jelas. (R020, R058)

### Efisiensi
- **E1.** Pilih model dan effort sesuai tugas. Pekerjaan rutin pakai effort rendah, naikkan hanya kalau hasilnya gagal. (R035)
- **E2.** Sebelum memasang skill baru, cek apakah fungsinya sudah ada di skill yang terpasang. Skill dengan nama berbeda sering mengerjakan hal yang sama. (R054, R055, R062)

### Video dan animasi
- **V1.** Storyboard dan cek frame dulu, baru render. (R017)
- **V2.** Ada langkah cek fakta: angka tanpa sumber ditahan sebelum masuk naskah. (R026)
- **V3.** Audio disusun berlapis per adegan (pembuka, penasaran, tegang, emosi, kejutan, puncak), bukan satu lagu yang naik turun. (R015)
- **V4.** Jalur utama tetap animasi dari code. Video AI realistis bukan jalur utama dan wajib diberi label AI kalau dipakai. (R031, R016, R014, R024)
- **V5.** Coba tool murah dulu, naik ke tool mahal kalau memang perlu. (R027)

### Konten
- **C1.** Cerita sederhana dengan satu karakter lebih kuat dari daftar tool. Gaya visual boleh sangat sederhana. (R007, R039, R051, R052)
- **C2.** Format cerita interaktif: penonton memilih lanjutan lewat komentar. Versi Polapikir: "Kamu owner-nya." (R010)
- **C3.** Satu cerita persepsi per bulan untuk menjaga posisi harga: murah itu alasan curiga. (R008)
- **C4.** Humor jujur dan merendah (mengakui satu kekurangan) menambah kepercayaan. (R001, R003, R043)
- **C5.** Reel giveaway tool bukan untuk akun Polapikir, karena penontonnya kreator, bukan owner bisnis. (R016 sampai R023, R036, R050, R054, R058, R061, R062)
- **C6.** Seri edukasi bernomor (seri 1 dari 6) untuk topik yang owner perlu tahu, misalnya pelanggan sekarang bertanya ke AI. (R006)
- **C7.** Hook keinginan: untuk konten yang mengajar, buka dengan hasil yang diam-diam diinginkan owner, ditempelkan ke satu tokoh (Sari, kamu, atau owner fiktif lain), bukan dengan "3 tips". Hasilnya harus jujur dan tanpa angka karangan. Untuk konten Relate, aturan cerita di CLAUDE.md tetap berlaku. (R056)
- **C8.** Konten dipilih dari angka, bukan perasaan. Setiap minggu isi `konten/_log.md` dengan views, saves, shares, dan komen dari Insights, lalu pilih konten berikutnya dari pola yang menang. (R055)
- **C9.** Reel orang lain dinilai "berhasil" dari outlier multiple, bukan views mentah: views dibagi median views akun itu sendiri di post terbarunya. Di atas 3x itu sinyal yang layak dipelajari, di bawah 1,5x itu hari biasa akun tersebut. Contoh diambil dari akun yang ukurannya paling jauh 10x akun Polapikir. Berlaku untuk riset ide, Mode 1 perpustakaan, dan audit konten sendiri (post kita dibandingkan dengan median post kita). (R062)

## Katalog

Kolom: ID · tanggal masuk · link · akun · isi singkat · kategori · status · catatan verifikasi.

### Website

| ID | Masuk | Link | Akun | Isi | Status | Verifikasi |
|---|---|---|---|---|---|---|
| R004 | 2026-11-07 | instagram.com/reel/DfScZgPSqc1 | @diego.a.does | Dua warna plus satu aksen di tombol | Pakai (W1) | 50K likes |
| R009 | 2026-11-07 | instagram.com/reel/DfJ-4ulnIBc | @freddie.kashawan | Skill desain Emil Kowalski di Claude Code | Pakai (W3) | Repo emilkowalski/skills ada |
| R041 | 2026-11-07 | instagram.com/reel/DerIjK1T401 | @aaksanurirwan | Taste Skill, dibawakan karakter kakek 3D | Pakai (W2) | Sudah terpasang |
| R042 | 2026-11-07 | instagram.com/reel/DfKG4sJBSbV | @khadafimuhayat | 5 skill sebelum ngoding, termasuk Karpathy rules dan document skills | Pakai (W6) | Belum dicek per item |
| R045 | 2026-11-07 | instagram.com/reel/DeerOXqR47f | @khifrandevsolution | 3 perintah git untuk menyelamatkan kode | Pakai (W5) | Pengetahuan umum |
| R047 | 2026-11-07 | instagram.com/reel/DbvdfI0D8_7 | @dikawbo | Claude Code + Framer Motion + UI/UX Pro Max + 21st.dev | Opsional (W4) | 15K likes |
| R048 | 2026-11-07 | instagram.com/reel/Deb1XKTBhMx | @dedinugroho.dev | 7 repo anti-slop: Taste Skill, Impeccable, Anti-Slop, Avoid-AI-Writing, Stop-Slop, No-AI-Slop | Pakai (W2) | Impeccable (pbakaus) dan Stop-Slop (hardikpandya) ada |
| R013 | 2026-11-07 | instagram.com/reel/DfW_TtCsRCb | @dtech.works | Bounce rate tinggi karena UX | Ide | Penjual template |
| R063 | 2026-11-16 | instagram.com/p/DfwigYkE29E | @fauzanartga | 3 library gratis biar website AI nggak terlihat template: (1) Motion.dev, (2) Anime.js, (3) shadcn charts. 3.131 likes, 19 komen | Opsional (W7) | Nama library dibaca dari frame video. Ketiganya open source dan umum dipakai. Motion dan Anime.js bisa dipakai tanpa React; shadcn charts butuh React dan Tailwind, jadi tidak cocok untuk situs Adara yang HTML murni. Komentar teratas mencatat masalahnya sendiri: kalau semua orang pakai 3 library yang sama, hasilnya pasaran lagi |
| R066 | 2026-11-16 | instagram.com/p/DfZxePTDCUl | @fajarmandorai | Taste Skill untuk klien yang minta web terlihat mahal: baca bisnis klien dulu, 11 model tampilan pembuka, cek di 4 ukuran layar. Caption mengklaim 111 ribu bintang. 581 likes, 206 komen (komen umpan "TASTE") | Pakai (W2), duplikat R041 | Repo Leonxlnx/taste-skill sudah terpasang di folder Adara. Klaim 111 ribu bintang belum dicek. Taste Skill meminta foto nyata; di Adara sudah dipenuhi lewat foto katalog |
| R067 | 2026-11-17 | zuscoffee.com | ZUS Coffee | Hero foto produk besar, satu kata judul berwarna aksen, banyak slider, maskot beranimasi | Pakai pola (W9) | Dibedah 17 Nov: Elementor, Swiper, Lottie, Rive. Hanya rujukan tampilan; brand kopi bukan target (batas coffee shop) |
| R068 | 2026-11-17 | popeyemagazine.jp | POPEYE | Gradasi pastel, logo lucu, ticker di atas, kartu sudut bulat dengan label kategori, header mengecil saat scroll | Pakai pola (W9) | Tanpa library animasi, gerak hanya transisi CSS |
| R069 | 2026-11-17 | www2.hm.com/ja_jp | H&M Jepang | Foto model penuh layar, titik di baju yang menampilkan harga | Pakai pola (W9) | Versi Adara: titik di gaun berisi nama, kelas, cek tanggal |
| R070 | 2026-11-17 | garcon-dept.com/en | Garçon Dept. | Hero video, rel produk dengan kartu mengintip, banner bertekstur sebagai jeda, huruf display lebar | Pakai pola (W9) | Tanpa library animasi |
| R071 | 2026-11-17 | redwingshoes.com | Red Wing | Pintu kategori: foto penuh, satu kata serif besar, tombol berpanah dalam kotak | Pakai pola (W9) | Font GT Ultra dan Arkitekt, jangan ditiru |

### Keamanan

| ID | Masuk | Link | Akun | Isi | Status | Verifikasi |
|---|---|---|---|---|---|---|
| R028 | 2026-11-07 | instagram.com/reel/DfIT0QsCb_n | @ihc60435 | Skill berbahaya menyembunyikan instruksi di SKILL.md, API key bocor | Pakai (K1) | NVIDIA SkillSpector ada |
| R020 | 2026-11-07 | instagram.com/reel/DbtoSF8FIql | @stevenricardo42 | OmniRoute: Claude Code ke 200+ provider gratis | Lewati (K2) | Risiko data dan ketentuan layanan |

### Efisiensi Claude Code

| ID | Masuk | Link | Akun | Isi | Status | Verifikasi |
|---|---|---|---|---|---|---|
| R035 | 2026-11-07 | instagram.com/reel/DeFS0Fes8yu | (tidak tercantum) | Router model dan effort per tugas | Pakai (E1) | /model dan /effort tersedia di Claude Code |
| R021 | 2026-11-07 | instagram.com/reel/DfRkwRHI0QP | @skillwars.ai | Graphify: codebase jadi knowledge graph | Opsional, disetujui dipasang 15 Nov atas keputusan Matthew | Repo resmi sekarang Graphify-Labs/graphify (dulu safishamsi/graphify). Paket PyPI bernama graphifyy (dua y). Install: `uv tool install graphifyy` lalu `graphify install`. Scan SkillSpector pada skill.md: temuan HIGH hanya perintah `rm` untuk file sementara di graphify-out miliknya, bukan berbahaya. SKILL.md mewajibkan subagent untuk dokumen dan gambar, jadi boros token di folder yang banyak PDF atau gambar. `graphify claude install` menambah hook sebelum setiap Glob dan Grep, pasang per project saja. Paling berguna di folder website klien yang sudah besar |
| R030 | 2026-11-07 | instagram.com/reel/DeyJ6avz8WA | @zyska90 | Alur edit video hemat token | Opsional | |
| R064 | 2026-11-16 | instagram.com/p/DfkHJPcuow9 | @awananimasi.id | "Claude bisa menguji ide bisnis ke 100 pelanggan palsu". 5.971 likes, 1.188 komen (komen umpan "SKILL") | Opsional (W8), lihat R065 | Isinya founder-skill, verifikasi dicatat di R065 |
| R065 | 2026-11-16 | instagram.com/p/DfgZkOaNXiI | @abuhuzefa (Abu Huzefa) | Founder skill: 11 skill Claude, dewan penilai bergaya Hormozi, Thiel, Jobs, riset kompetitor dan keluhan pelanggannya, hitung margin, rencana launch, panel 100 pembeli simulasi. Caption sendiri mengingatkan pembeli AI cenderung setuju | Opsional (W8), belum dipasang | Repo asli Jakeschincariol/founder-skill (MIT), penulis yang sama dengan instagram-agent-skill di R062. Menurut ulasan explainx.ai: sekitar 1.300 bintang, 4 script Python library standar tanpa akses jaringan, tanpa API key. Banyak fork dengan nama sama dari akun lain, pasang hanya dari repo Jakeschincariol. Belum dibaca dan di-scan sendiri (K1). Fungsi dewan mirip skill llm-council dan decision-council yang sudah terpasang (E2); yang baru hanya panel 100 pembeli dan harga Van Westendorp |
| R058 | 2026-11-15 | instagram.com/p/DftLmXzgEy6 | @mrcontent.ai | "5 plugin AI" part 2: FreeLLMAPI, Lemo Opuscar, Ponytail, Agent Reach, SkillSpector. 406 likes, 94 komen, link dikunci lewat komen "PLUGIN" lalu dipindah ke bio | Per item, lihat catatan | FreeLLMAPI (tashfeenahmed/freellmapi): Lewati (K2), Claude Code diarahkan ke pool model gratis pihak ketiga, jawaban bukan dari Claude, skrip install mengambil kode dari domain lain. Lemo Opuscar: sudah ada (R039). SkillSpector (NVIDIA/SkillSpector): Pakai (K1), install `uv tool install git+https://github.com/NVIDIA/skillspector.git`. Ponytail (DietrichGebert/ponytail, MIT): disetujui dipasang 15 Nov. Scan bagian skill, hook, dan manifest: skor 62, dua temuan HIGH dibaca dan keduanya salah alarm (deskripsi kolom token webhook opsional, regex penghitung hasil test). Tidak ada komentar HTML tersembunyi. Webhook mati kecuali diisi sendiri. Awas repo tiruan dengan nama lain. Agent Reach (Panniantong/Agent-Reach, MIT): disetujui dipasang 15 Nov atas keputusan Matthew. Scan SKILL.md: skor 0, aman. Kodenya bisa memakai sesi browser yang sudah login, jadi hanya pakai sumber tanpa login dulu dan akun cadangan untuk X atau Reddit. Install hanya dari URL rilis GitHub; paket PyPI bernama agent-reach bukan proyek ini |

### Video dan animasi

| ID | Masuk | Link | Akun | Isi | Status | Verifikasi |
|---|---|---|---|---|---|---|
| R031 | 2026-11-07 | instagram.com/reel/De5Ur0HNvIt | @guipaulinooo | Reel animasi dari code, 60 reel dalam 2 minggu | Pakai (V4) | Klaim views belum dicek |
| R039 | 2026-11-07 | instagram.com/reel/DfRBc0oBL69 | @khadafimuhayat | Lemo-Opuscar, 66 gaya film | Pakai | Sudah di pipeline |
| R026 | 2026-11-07 | instagram.com/reel/DfT0LjtBJNs | @broreydecal | 12 agen dengan agen satpam cek fakta | Pakai (V2) | |
| R015 | 2026-11-07 | instagram.com/reel/DfT6zYATqLu | (tidak tercantum) | Sound design berlapis 8 lapis | Pakai (V3) | |
| R017 | 2026-11-07 | instagram.com/reel/DfR5OfxxJ6i | @adkeet.ai | Rencanakan frame dulu, baru generate | Pakai (V1) | |
| R012 | 2026-11-07 | instagram.com/reel/DfWy0LqMaYI | @winkguys | Skill video 3D lewat Claude | Opsional | Pindai dulu (K1) |
| R034 | 2026-11-07 | instagram.com/reel/DfDF_diPhmi | @morrow.studio3d | Video 3D penuh dari Claude Code | Opsional | Pindai dulu (K1) |
| R050 | 2026-11-14 | instagram.com/p/DfpjVfvxxBD | @holcdenis | "No Blender. Just Claude": prompt "Use the 3d-animator skill. Make me a 20 second film of a sunlit desk", hasilnya meja low-poly (mesin ketik, tanaman, kertas) | Opsional | Skill dibagikan lewat komen "Style" lalu DM, repo tidak publik. 1.064 likes, 1.529 komen (komen umpan). Hasil terlihat seperti scene WebGL sederhana, bukan kualitas Blender. Pindai dulu (K1) |
| R053 | 2026-11-14 | instagram.com/p/DffaEw0Pttz | @gimanakalau_ig | "Gimana kalau kamu meninggal hari ini": film 2,5 menit, karakter kotak bergaya voxel dengan cahaya sinematik realistis, POV naik motor malam, HUD detak jantung dan timer, layar HP "Ibu memanggil, 6 panggilan tak terjawab". Diberi label "Simulasi fiksi" | Opsional | Tool pembuatnya tidak disebut, jangan menebak. Karakter mirip gaya Minecraft, jadi kalau ditiru pakai karakter kotak buatan sendiri, bukan skin atau aset Minecraft. Tema kematian tidak cocok untuk Polapikir, ambil teknik HUD dan POV-nya saja. Tes gaya voxel ada di `konten/prompt-2026-11-14-studio-3d.md` |
| R038 | 2026-11-07 | instagram.com/p/DfPGypijw2f | @okaashish | Paket skill animasi gratis | Opsional | Pindai dulu (K1) |
| R022 | 2026-11-07 | instagram.com/reel/DetxC1ElKjx | @arrazyinovasi | Hypit, kloning format reel viral | Opsional | Belajar struktur saja, jangan kloning konten |
| R057 | 2026-11-14 | instagram.com/p/DfgNcJeiTFj | @yghart_ | Phonon dari Gradium: TTS kecil yang jalan offline di laptop dan HP | Lewati | Belum ada bahasa Indonesia (hanya EN, FR, DE, ES, PT). Hanya model 31m Inggris yang boleh komersial (Apache 2.0); model 40m CC BY-NC. Dicek di situs Gradium |
| R059 | 2026-11-15 | instagram.com/p/DfuKCrMjuFk | @jipraks | Claude disambungkan ke Blender: 7 karakter dari bentuk dasar, gerak dari Mixamo, tekstur dan cahaya dari Poly Haven, SFX ElevenLabs. Reel 40 detik dibagi bab berlabel kecil (Behind the scenes, Claude tersambung, Motion capture, Suara), ruangan kosong yang terisi bertahap, subtitle kata per kata dengan sorotan, ditutup teaser seri berikutnya (game Bang Kurir). Kreator mengaku render sekitar 30 menit per 1 menit video di PC-nya | Opsional (V4, V5) jalur 3D, Ide untuk format | Tool yang dipakai kemungkinan ahujasid/blender-mcp (MIT, belasan ribu bintang), tapi nama tool tidak disebut di caption. MCP ini bisa menjalankan Python apa pun di Blender dan mengirim telemetri anonim: pasang dengan DISABLE_TELEMETRY=true dan simpan file sebelum dipakai (K1). Mixamo gratis untuk komersial dengan akun Adobe, file mentah tidak boleh disebar ulang. Poly Haven CC0. SFX ElevenLabs komersial hanya di paket berbayar. 93 likes, 1 komen saat dicek. Set di reel berupa kafe dengan papan menu, jangan ditiru (batas coffee shop). Format pamer tool ini menarik kreator, bukan owner (C5) |
| R060 | 2026-11-15 | instagram.com/p/Dfsp7U1uYze | @mr.pynk | Skill Claude "film animasi dari satu kalimat": satu baris ide jadi cerita per adegan, lalu prompt gambar untuk aset, lalu satu prompt video bertimestamp untuk model video AI. Video dibawakan kreator di depan kamera dengan rekaman struktur folder skill | Lewati skill-nya (K1, E2), Pakai alurnya lewat skill Polapikir sendiri | Dibagikan lewat komen "PYNK" lalu DM, repo tidak publik. 3.744 likes, 13K komen saat dicek (komen umpan). Hasil akhirnya video model AI, bukan jalur utama (V4). Padanan terpasang: scripting-and-storyboarding, image-prompt, ai-video, veo-3, kling. Alurnya diusulkan jadi skill polapikir-one-line-film. Akun yang sama mempromosikan skill lain dengan pola komen yang sama (C5) |
| R046 | 2026-11-07 | instagram.com/reel/DeepbT4jby_ | (tidak tercantum) | VoiceStudio, TTS lokal dengan bahasa Indonesia | Opsional | Cek lisensi dan spek laptop |
| R025 | 2026-11-07 | instagram.com/reel/DfP9NVnTR16 | @davidexplainstech | MoneyPrinterTurbo, video otomatis stock footage | Lewati | Generik |
| R027 | 2026-11-07 | instagram.com/reel/DfNyzbszbnc | (tidak tercantum) | Mulai dari tool AI murah | Pakai (V5) | |
| R033 | 2026-11-07 | instagram.com/reel/DfTddhqvMdY | @storyboard.co.th | Rantai Claude, GPT Image, Seedance, Suno, CapCut | Opsional (V4) | |
| R049 | 2026-11-07 | instagram.com/reel/DfUWNLPBjGN | @adinagara.space | Google Flow + Claude tanpa kamera | Opsional (V4) | |
| R018 | 2026-11-07 | instagram.com/reel/DfInwkRovUR | @isaiahrosslabs | Panduan realism | Opsional (V4) | |
| R029 | 2026-11-07 | instagram.com/reel/De1RsODhEby | @tal_dudkin | Studio 3D stylised dan realistis | Opsional (V4) | |
| R014 | 2026-11-07 | instagram.com/reel/DfVztuxoTkM | @storiesbyloe | Film AI Dreamina, 446K likes | Opsional (V4) | Video tidak terbaca |
| R024 | 2026-11-07 | instagram.com/reel/DfUO_-UzqUq | @kilauai_ | Film AI Dreamina, 662K likes | Opsional (V4) | |

### Format konten dan ide

| ID | Masuk | Link | Akun | Isi | Status | Versi Polapikir |
|---|---|---|---|---|---|---|
| R062 | 2026-11-15 | instagram.com/p/DfrvfEtHP8j | @_post2all | 5 skill konten: (1) Instagram Agent Skill dari Jake Schincariol, 13 skill (/ig-reel, /ig-viral, /ig-caption, /ig-carousel, /ig-story, /ig-profile, /ig-plan, /ig-human, /ig-comment, /ig-reply, /ig-dm, /ig-repurpose, /ig-audit), 26 formula hook, skor hook; (2) Marketing Skills dari Corey Haines; (3) skill resmi Remotion; (4) remocn, animasi Remotion siap pakai; (5) Skill Creator dari Anthropic. Ditutup promosi skill posting milik post2all. 1.979 likes, 2.459 komen (komen umpan "SKILLS") | Pakai prinsip (C9), Opsional untuk toolkit | Repo jakeschincariol/instagram-agent-skill dibaca 15 Nov: publik, lisensi MIT, commit terakhir 13 Sep 2026, 6 script Python hanya pakai library standar, tanpa akses jaringan, tanpa komentar HTML atau instruksi tersembunyi. Klaim 5,4K bintang belum dicek (API GitHub tidak bisa diakses). Hasil tes: hookscore.py dan daftar slop disetel untuk bahasa Inggris; hook Sari ("Sari dapat booking gaun jam 2 pagi. Dia lagi tidur.") dapat skor 47 karena kata Indonesia tidak dikenali, jadi skornya tidak berlaku untuk konten kita. detect.py tetap berguna untuk menangkap em-dash, karakter tak terlihat, dan kata slop Inggris (elevate, seamless). Rubrik profil 12 bagian (ig-profile/rubric.json) layak dipakai untuk audit @polapikirstudio. Sebagian besar fungsi lain sudah ada di skill terpasang (E2). Repo coreyhaines31/marketingskills, remotion-dev/skills, dan anthropics/skills ada; jumlah bintang belum dicek. remocn belum dicek |
| R061 | 2026-11-15 | instagram.com/p/DfmAexfODB6 | @aipreneur_academy | Reel 58 detik, karakter 3D chibi dan robot memperkenalkan Instagram Agent Skill sebagai "tim konten Instagram kamu": Pemburu Tren /ig-viral, Penulis Naskah /ig-reel, Auditor Profil /ig-profile (skor dari 100), Perencana Jadwal /ig-plan, plus 9 skill lain. Menunjukkan link github.com/Jakeschincariol/instagram-agent-skill. Ditutup komen "TIM" lalu DM | Lewati (C5) | Isinya sama dengan item (1) di R062, verifikasi dicatat di sana. Format reel giveaway untuk kreator, bukan owner. Satu hal yang layak dicatat: setiap skill diberi nama peran manusia (Pemburu Tren, Auditor Profil), lebih mudah diingat daripada nama perintah |
| R056 | 2026-11-14 | instagram.com/p/Dfc59rPsETD | @kallawaymarketing | "Desire Hook": buka dengan hasil yang diinginkan penonton, lalu tempelkan ke satu tokoh ("Tony dari 200 ke 20.000 follower"). Hook info menarik penonton yang tidak membeli. 7.498 likes, 2.748 komen | Pakai (C7) | "Gimana Sari berhenti jawab 'ready kak?' tiap malam" lebih kuat dari "3 cara balas DM". Tanpa angka karangan. 5 template lengkapnya dikunci lewat komen "desire", tidak dibuka |
| R007 | 2026-11-07 | instagram.com/reel/DfTp1duBCoH | @verstory.id | Karakter garis sederhana, satu pertanyaan besar, 71K likes | Pakai (C1) | Gaya seri Cerita Sari |
| R051 | 2026-11-14 | instagram.com/p/DfeAq8XAr1w | @taktiksenyap | Animasi 2D flat, tokoh kantor bernama (Andi, Pak Hendra, Pak Bram), teks besar kata per kata, ditutup satu kalimat kontras. 79K likes, 822 komen | Pakai (C1) | Cerita Sari bisa dibuat setajam ini: tokoh bernama, situasi spesifik, kalimat penutup yang membalik |
| R052 | 2026-11-14 | instagram.com/p/Dfei6laCK2W | @taktiksenyap | Satu taktik konkret dengan kalimat yang bisa langsung ditiru ("Siap, Pak, saya salah. Boleh aturannya diumumkan di grup?"), lalu akibatnya, lalu ajakan "kirim ke teman kantormu yang..." | Ide | Pola DM versi taktik: satu kalimat balasan yang bisa owner salin, lalu "kirim ke teman owner yang DM-nya begini" |
| R055 | 2026-11-14 | instagram.com/p/DfnW1OVSGJI | @buildwithdarius.ai | "Content team" di Claude Code: Analyst meranking post dari angka 10 sampai 30 post terakhir, Strategist memilih post berikutnya, Planner menulis hook, naskah, shot list, caption, lalu skill animasi atau editor membuat videonya. Dibuat dengan Cuttr | Pakai prinsip (C8), Lewati skill-nya | Skill dibagikan lewat komen "team" lalu DM, tidak ditemukan repo publik. Cuttr adalah produk yang dipromosikan pembuatnya. Fungsinya sudah ada di skill terpasang (analytics-and-reporting, content-audit, hook-writer, short-form-video-script) (E2) |
| R054 | 2026-11-14 | instagram.com/p/DfCY7LPGCPp | @ruangsepri | Carousel 7 slide: 5 skill konten /dumbify (kalimat berbelit jadi jelas), /storytelling, /viral-hooks, /anti-ai, /voice-dna. 734 likes, 1.158 komen | Lewati (E2) | Dikunci lewat komen "SKILLS", repo tidak publik. Padanannya sudah terpasang: humanize-writing dan Stop-Slop untuk anti-ai dan dumbify, hook-writer untuk hook, storytelling-and-narrative, voice-builder untuk voice-dna. Akun menjual workshop AI income, penontonnya kreator (C5) |
| R010 | 2026-11-07 | instagram.com/reel/DfQTUGYxxyb | @oddhourtales | Cerita interaktif, penonton memilih lewat komentar, 95K likes | Pakai (C2) | "Kamu owner-nya": balas sekarang atau besok? |
| R008 | 2026-11-07 | instagram.com/reel/DerGiK4hGGT | @trisnalesmana_ | Ed Sheeran ditolak di gang sempit, murah itu alasan curiga | Pakai (C3) | Cerita persepsi bulanan |
| R040 | 2026-11-07 | instagram.com/reel/DfPJ-pIDdBR | @garishati.idn | Animasi relatable pasangan, ujungnya jual kelas | Ide | Relatable dulu, jualan halus |
| R006 | 2026-11-07 | instagram.com/reel/DfXbb4Mx7p2 | @r_pandup | Seri 1 dari 6: AEO, GEO, zero-click | Pakai (C6) | Seri "pelanggan nanya ke AI" |
| R005 | 2026-11-07 | instagram.com/reel/DfTbIzMMZvE | @dualipatdigital | Meta Andromeda: variasi kreatif | Ide | Edukasi jasa iklan |
| R003 | 2026-11-07 | instagram.com/reel/DfahVJbveZd | @ideatrailer | Humor "aku punya satu user, itu aku" | Pakai (C4) | |
| R001 | 2026-11-07 | instagram.com/reel/DeTyQlWTfSK | @sandyhaoe | Kantor 3D, jujur "nggak penting" | Pakai (C4) | |
| R043 | 2026-11-07 | instagram.com/reel/De8BeUasiR2 | @ceksaldo.app | Humor antrean dan struk jatuh | Pakai (C4) | |
| R019 | 2026-11-07 | instagram.com/reel/DfUCW0RChty | @restructureai.eu | Satu orang, marketing seperti 23 karyawan | Ide | Di balik layar, jangan terkesan semua AI |
| R023 | 2026-11-07 | instagram.com/reel/DfSG9jNRrym | (tidak tercantum) | Manus untuk riset, Claude untuk edit | Ide | |
| R011 | 2026-11-07 | instagram.com/reel/DfAc3mvz68W | @foundershouze | Based on a true story | Ide | Kisah nyata klien, dengan izin. Video tidak terbaca |
| R016 | 2026-11-07 | instagram.com/reel/De6-sYLSCRK | @alxlouiss | Skill upload reels, giveaway | Lewati (C5) | |
| R002 | 2026-11-07 | instagram.com/reel/De7DR3dPES1 | @vincent.techguy | Agent Reach, giveaway | Lewati (C5) untuk format reel-nya | Tool-nya sendiri disetujui dipasang 15 Nov, lihat R058 |
| R037 | 2026-11-07 | instagram.com/p/DeRrhgOkp3- | @bimatech.e87 | 6 prompt belajar | Lewati (C5) | |
| R044 | 2026-11-07 | instagram.com/reel/DfEv5V1EflL | @garryaudie | Harvey, agen leads dan cold email | Lewati | Sekitar 3 bintang GitHub, belum matang |
| R036 | 2026-11-07 | instagram.com/reel/DerX-2ZAAsl | (tidak tercantum) | 6 agen SEO | Ide | Bahan layanan SEO nanti |

## Log perubahan
- 2026-11-07: 48 referensi pertama masuk, aturan aktif W1 sampai C6 dibuat.
- 2026-11-14: R050 masuk (animasi 3D lewat skill Claude, @holcdenis). K1 dan C5 diperkuat: skill yang dibagikan lewat komen lalu DM harus punya repo yang bisa dibaca dulu.
- 2026-11-14: R051 sampai R053 masuk (@taktiksenyap dua reel, @gimanakalau_ig). C1 diperkuat. Matthew ingin arah visual 3D (gaya voxel seperti Roblox atau Minecraft, anime, atau game open world realistis); belum jadi aturan karena bertentangan dengan gaya pilot 2D garis tangan di CLAUDE.md konten. Tes gaya voxel disiapkan di `konten/prompt-2026-11-14-studio-3d.md`. Menunggu keputusan Matthew.
- 2026-11-14: R054 sampai R056 masuk. Aturan baru E2 (cek skill terpasang sebelum memasang yang baru), C7 (hook keinginan), C8 (pilih konten dari angka). K1 dan C5 diperkuat. Salinan di polapikir-film disamakan dengan versi Project.
- 2026-11-14: R057 masuk (Phonon TTS), dilewati karena belum mendukung bahasa Indonesia.
- 2026-11-15: R058 masuk (@mrcontent.ai, 5 plugin). K2 dan C5 diperkuat. FreeLLMAPI dilewati.
- 2026-11-15: R059 masuk (Claude ke Blender, @jipraks). Jadi kandidat jalur 3D kedua di samping tes voxel Remotion; format bab berlabel dicatat sebagai ide untuk pilar Di balik layar. Prompt uji di `konten/prompt-2026-11-15-blender-sari.md`. Tidak ada aturan baru.
- 2026-11-15: R060 masuk (skill film satu kalimat, @mr.pynk). Skill-nya dilewati (repo tidak publik, fungsinya sudah ada). Alurnya diusulkan jadi skill Polapikir sendiri: polapikir-one-line-film. Ketiga salinan (Project, polapikir-film, polapikir-studio) disamakan.
- 2026-11-15: R061 dan R062 masuk (Instagram Agent Skill lewat @aipreneur_academy dan @_post2all). Repo dibaca dan dites: aman, tapi skor hook dan daftar slop disetel untuk bahasa Inggris. Aturan baru C9 (outlier multiple). K1, E2, dan C5 diperkuat.
- 2026-11-15: Matthew memutuskan memasang SkillSpector, Ponytail, Agent Reach (R058), dan Graphify (R021, sebelumnya Lewati). Keempatnya di-scan dengan SkillSpector sebelum dipasang. K1 diperjelas: scan bagian yang dipasang, bukan seluruh repo. Status terpasang di laptop belum dikonfirmasi.
- 2026-11-15: Ketiga salinan (Project, polapikir-film, polapikir-studio) disamakan sampai R062.
- 2026-11-17: R067 sampai R071 masuk (5 website pilihan Matthew, dibedah lewat browser). Aturan baru W9. Rangkuman penerapan di studio/adara-attire/referensi-visual-v3.md.
- 2026-11-16: R063 sampai R066 masuk (3 library gerak, founder-skill lewat dua reel, Taste Skill). Aturan baru W7 (library gerak tidak membuat beda, satu library untuk satu gerakan khas) dan W8 (panel pembeli simulasi untuk mencari keberatan, bukan bukti). Ketiga salinan disamakan.
