# Sapuan Lintas Kategori — Satu API Gratis Permanen yang Lolos Saring Privasi, Satu MCP Spreadsheet yang Bisa Dikunci, dan Tambang Pola Skill Pendidikan

15 Desember 2026. Sesi berkala pertama sesudah sesi benih menyapu tiga kategori sekaligus — Skills, MCP, dan API gratis — ditambah leaderboard model sebagai penyaring. Hasilnya sembilan temuan yang dicatat: tiga usulan berurutan, lima arsip potensial, dan satu penolakan karena status gratisnya berubah. Tidak ada yang dipasang, dibeli, atau didaftarkan; sesi ini meneliti dan mengusulkan.

Vonis depannya satu kalimat: **kapasitas gratis yang masih bisa dipercaya menyempit ke sedikit penyedia besar, jadi yang layak dikejar bukan daftar terpanjang, melainkan satu jalur permanen yang tidak melatih dari prompt, satu alat lokal yang pagarnya bisa dikunci, dan pola kerja yang bisa ditulis ulang tanpa memasang apa pun.**

![Radar penilaian tiga usulan terkuat](radar-usulan.png)

*Gambar: penilaian panel atas tiga usulan terkuat (skala 1–5: manfaat, kematangan, kemudahan adopsi, keunikan, keamanan, potensi). Angka ini penilaian bertanggal dari bukti di laporan ini, bukan ukuran mutlak; keamanan Excel MCP dinilai dalam mode baca-saja terkurung, bukan mode bawaannya.*

## Cara sesi ini menyaring

Direktori menemukan, leaderboard menyaring, vonis dari sumber aslinya. Jangkar yang disapu: direktori dan leaderboard skill, registry dan katalog MCP, daftar API gratis, serta leaderboard model dan radar produk lokal. Setiap kandidat yang lolos dibuka di repo atau halaman resmi penyedianya pada hari yang sama; angka di bawah bertanggal 15 Desember 2026 kecuali disebut lain. Status gratis ditetapkan dari halaman resmi penyedia, bukan direktori — dan aturan itu terbukti perlu, karena dua direktori yang disapu sudah basi sebulan dan salah soal sekurang-kurangnya dua penyedia (lihat Cerebras di bawah).

Tiga uji kecil aman dijalankan dengan data generik, tanpa memasang apa pun:

1. **Hitungan kuota.** Dari tarif resmi per model, satu panggilan panelis tipikal (±2.000 token masuk, 1.000 keluar) dihitung biayanya terhadap jatah gratis harian penyedia usulan utama. Hasilnya di bagian pertama.
2. **Simulasi audit spreadsheet baca-saja.** Workbook generik berisi dua skor, satu rumus rata-rata, dan satu rumus jaringan berbahaya dibuat lalu diaudit baca-saja: rumus terbaca apa adanya, nilai cache rumus kosong karena berkas belum pernah dibuka aplikasi spreadsheet, dan hash berkas tidak berubah sesudah audit. Ini menguji skenario pemakaiannya, bukan produk MCP-nya; produknya sendiri belum diuji live.
3. **Simulasi audit "pena merah".** Pola audit mandiri dari temuan skill pendidikan diterapkan ke rancangan pelajaran generik yang sengaja cacat (tanpa contoh terkerja di awal, alokasi waktu melebihi jam pelajaran, kunci soal ganda yang salah, klaim gaya belajar). Keempat cacat tertangkap oleh daftar periksanya. Ini membuktikan polanya bisa dipindahkan, bukan membuktikan mutu paket aslinya.

Batasnya jelas: tidak ada produk yang dipasang atau dijalankan sesi ini, jadi klaim fungsi di bawah berstatus *dari dokumen/repo asli* kecuali uji di atas. Yang belum terverifikasi disebut belum terverifikasi.

## Usulan 1 — Cloudflare Workers AI: gratis permanen yang tidak melatih dari prompt

**Klaimnya.** Direktori menyebut puluhan model gratis tanpa kartu.

**Faktanya, dari halaman resmi penyedia yang diperbarui 14 Desember 2026.** Yang gratis adalah jatah harian **10.000 Neurons** (satuan komputasi GPU penyedia), reset tiap tengah malam UTC; kelebihan jatah berujung galat, bukan tagihan, pada paket gratis. Semua model sebenarnya berbayar per Neuron, dan model frontier terkuat justru dikecualikan dari paket gratis sejak pertengahan 2026. Katalognya memuat model terbuka kelas menengah yang relevan untuk panel peninjau: model penalaran 120B, model multimodal 26B, model bahasa Asia Tenggara 27B, dan beberapa model kecil cepat.

Hitungan sesi ini dari tarif resmi: panggilan tipikal 2.000 token masuk + 1.000 keluar berharga ±132 Neurons di model 120B (**±75 panggilan/hari**), ±46 Neurons di model 26B (**±219/hari**), dan ±47 Neurons di model flash kecil (**±210/hari**). Cukup untuk panel peninjau harian, tidak cukup untuk produksi massal — dan memang bukan untuk itu.

Yang membuatnya lolos saring adalah privasinya. Dokumen resmi penyedia menyatakan tidak melatih dari konten pelanggan dan retensi nol untuk inferensi standar (pengecualian: pencatatan gateway dan batch, yang tidak perlu dipakai). Di antara kandidat gratis permanen yang diperiksa sesi ini, hanya jalur ini yang menggabungkan permanen, kuota terhitung, dan janji tanpa-latih tertulis. Syarat kartu belum terverifikasi dari halaman resmi; direktori menyebut tanpa kartu, dan itu dicek saat pendaftaran, bukan diasumsikan.

**Jalur pakai:** integrasi as-is lewat konektor custom berendpoint kompatibel-OpenAI, kunci disimpan di brankas, data internal tetap tidak keluar apa pun janjinya. Biaya: nol selama di dalam jatah; risiko: jatah dan katalog bisa berubah sepihak; perawatan: rendah, satu konektor.

**Keputusan yang diajukan:** setujui pendaftaran akun pemilik dan pembuatan kunci lewat brankas, lalu uji satu panggilan panelis generik untuk membuktikan kuota dan latensinya sebelum dipakai rutin.

## Usulan 2 — Excel MCP Server: alat spreadsheet lokal yang pagarnya nyata

**Klaimnya.** Server MCP yang membiarkan agen membuat dan menyunting berkas Excel — grafik, PivotTable, rumus — tanpa aplikasi Excel.

**Faktanya, dari repo aslinya 15 Desember 2026.** 4.421 bintang, 509 fork, lisensi MIT, 42 rilis, dibangun di atas pustaka spreadsheet Python yang sama dengan yang sudah dipakai pemilik untuk bedah berkas. Pagar keamanannya terbukti sebagian di dokumentasi asli: flag folder membatasi berkas yang boleh dibuka, mode baca-saja hanya menawarkan tool baca, rumus jaringan dan rujukan workbook lain ditolak, penyimpanan atomik, penulisan makro mati kecuali diizinkan eksplisit, dan makro tidak pernah dijalankan. Mesin rumusnya mengklaim 479 fungsi yang dicocokkan ke puluhan ribu rumus Excel asli — klaim penulis, belum diuji sesi ini, tetapi persis menjawab lubang yang terlihat di simulasi sesi ini: berkas yang belum pernah dibuka aplikasi spreadsheet tidak punya nilai cache, jadi audit rumus selama ini membaca rumus tanpa hasil.

Kelemahannya juga tertulis: tanpa flag folder, semua berkas spreadsheet yang terjangkau pengguna terbuka; mode baca-saja dan pengurungan bersifat pilihan, bukan bawaan. Tool tulis dan hapusnya nyata (tulis rentang, hapus sheet/baris), jadi isi sel dari workbook luar adalah permukaan injeksi prompt yang harus diperlakukan sebagai data tak tepercaya. Prasyaratnya juga belum ada di mesin pemilik: server dijalankan lewat pengelola paket Python yang belum terpasang, jadi adopsi berarti memasang dua hal, bukan satu.

**Jalur pakai:** integrasi as-is terbatas, berurutan — audit kode dulu, lalu mode baca-saja terkurung pada folder salinan berkas untuk audit leger dan nilai; mode tulis hanya pada salinan kerja dengan persetujuan per panggilan, penulisan makro tetap mati. Biaya: nol; risiko: injeksi dari isi sel dan permukaan tool yang besar memakan konteks; perawatan: sedang, mengikuti rilis hulunya.

**Pemicu:** bedah atau audit berkas spreadsheet berulang yang sekarang dikerjakan skrip sekali pakai. Antre di belakang usulan pertama karena butuh pemasangan dan audit, bukan karena manfaatnya kecil.

## Usulan 3 — education-agent-skills: tambang pola, bukan paket untuk dipasang utuh

**Klaimnya.** 165 skill pendidikan berbasis bukti dalam 20 domain, menang 10/10 uji buta dua keluarga model menurut penulisnya.

**Faktanya, dari repo aslinya 15 Desember 2026.** 1.148 bintang, 156 fork, rilis v3.2.0. Arsitekturnya yang berharga: 152 skill pendidik dilayani lewat 8 router ringan (±520 token awal) yang hanya membaca panduan lengkap saat dibutuhkan, audit mandiri "pena merah" yang menolak memuji rancangan cacat, peringkat bukti empat tingkat di tiap skill (kuat/sedang/awal/orisinal, dengan yang orisinal dilabeli jujur bukan tervalidasi riset), dan penolakan eksplisit terhadap pseudosains pendidikan seperti gaya belajar. README-nya sendiri menyatakan draf AI bukan intervensi tervalidasi empiris. Klaim 10/10 adalah klaim penulis, belum terverifikasi mandiri; simulasi sesi ini hanya membuktikan pola auditnya menangkap cacat yang sengaja ditanam.

Dua penghalang adopsi utuh: lisensinya CC BY-SA 4.0, jadi menyalin teksnya ke skill pemilik mewajibkan share-alike dan atribusi; dan konteksnya kurikulum internasional, bukan kurikulum nasional pemilik — isi tidak bisa menggantikan dokumen resmi.

**Jalur pakai:** tanpa integrasi dulu, lalu tulis ulang clean-room tiga unsurnya ke skill perangkat ajar pemilik: router hemat konteks, audit pena merah sebelum serah, dan label peringkat bukti pada saran pedagogis. Biaya: waktu menulis ulang; risiko: rendah bila clean-room disiplin; perawatan: menyatu dengan skill yang ada.

**Pemicu:** revisi skill perangkat ajar berikutnya. Ini usulan tanpa pemasangan dan tanpa pendaftaran — yang diminta hanya persetujuan membaca polanya sebagai bahan.

## Yang diarsipkan sebagai jaga-jaga

- **k12-teacher-skills** (repo resmi vendor, 697 bintang, Apache-2.0): empat skill guru yang bergantung pada basis standar negara lain, jadi isinya tidak relevan; folder `evals/`-nya yang berharga — rubrik eval terukur untuk menguji skill perangkat ajar, bukan sekadar uji rasa. Jalur: tulis ulang pola evalnya. Pemicu: kebutuhan eval terukur.
- **hyperframes** (103.932 bintang, Apache-2.0, ±1,9 juta install skill menurut daftar 14 Desember 2026): kerangka video HTML-ke-MP4 dengan alur explainer tanpa wajah, lisensi lebih bebas daripada pesaing sekelasnya. Prasyarat runtime dan pengolah videonya sudah tersedia di mesin pemilik (terverifikasi sesi ini), tetapi permukaan kodenya besar dan mutu hasilnya belum diuji. Jalur: uji as-is satu klip pendek generik sesudah audit. Pemicu: kebutuhan klip explainer vertikal berulang.
- **citation-verification** (280 bintang): satu skill kecil yang memeriksa sitasi ke basis data akademik dan menandai sitasi karangan; benchmark penulisnya bersampel kecil (4/4 karangan tertangkap) dan lisensi per berkasnya belum bersih. Jalur: modifikasi polanya jadi gerbang verifikasi register sumber. Pemicu: laporan riset berikutnya yang memuat daftar pustaka.
- **Playwright MCP** (41.027 bintang, resmi, ±12,6 juta install/minggu menurut pengukur pihak ketiga): otomasi browser lewat snapshot aksesibilitas, mutu dan adopsinya tertinggi di kelasnya, tetapi dokumentasinya sendiri memperingatkan ia bukan batas keamanan, dan tool eksekusi kodenya setara shell. Nilai tambahnya bagi pemilik adalah verifikasi UI berulang yang terprogram, bukan kemampuan baru. Jalur: as-is terbatas, profil terisolasi. Pemicu: skenario uji UI tetap.
- **Google Workspace MCP Server** (3.661 bintang, 120+ tool): kemampuan terbesar di daftar ini dan permukaan risiko terbesar — bawaan tanpa flag meminta scope tulis seluruh akun, termasuk kirim email, berbagi publik, dan menjalankan skrip; audit pihak ketiga memberinya 5,4/10 karena bawaan longgar itu. Konektor resmi yang sudah terhubung menutup kebutuhan harian, jadi ini duplikasi berisiko. Jalur: tanpa integrasi; bila kelak ada celah nyata, modifikasi dengan akun terbatas dan scope sempit. Pemicu: celah konkret yang tidak bisa ditutup jalur resmi.

## Yang ditolak: Cerebras bukan lagi gratis permanen

Direktori lama masih menulis kuota gratis harian besar untuk penyedia ini. Dokumen resminya yang diperbarui 11 Desember 2026 menyatakan sebaliknya: kredit sekali pakai yang kedaluwarsa dalam 30 hari, wajib metode pembayaran terverifikasi, dan tegas tidak ada tier gratis permanen. Temuan ini dicatat sebagai ditolak supaya arsip tidak basi dan pemeriksaan tidak diulang dari direktori yang salah. Pola yang sama terlihat di kandidat lain sesi ini: beberapa "gratis" ternyata trial bulanan, promosi peluncuran yang berakhir, atau beta tanpa tanggal akhir — semuanya dicatat di data terstruktur sesi ini sebagai konteks, bukan usulan.

## Sinyal leaderboard

Leaderboard model pekan ini (angka sekunder bertanggal 14 Desember 2026; tabel resmi satu leaderboard tidak terbaca dari teks halamannya) menunjukkan frontier terkunci berbayar: indeks kemampuan teratas ±65 dengan biaya per tugas di atas $26, sementara kelas murah-cepat berada di indeks ±41 dengan biaya di bawah $0,08 per tugas, dan model terbuka teratas di indeks ±47. Tidak ada model papan atas yang gratis permanen. Kesimpulan praktisnya bukan mengejar frontier, melainkan memastikan panel peninjau punya cukup suara kelas menengah yang permanen dan bersih — persis celah usulan pertama. Di sisi ekosistem, registry MCP resmi melewati 92 ribu server dan bertambah ratusan per hari, sementara satu katalog populer praktis berhenti diperbarui sejak September 2026; leaderboard bintang dan posisi direktori makin tidak bisa dipercaya sebagai bukti mutu, dan saringan yang tersisa adalah repo asli, daftar vetting terkurasi, dan uji sendiri.

## Apa yang dicatat dari sesi ini

Sembilan temuan masuk [indeks](../../INDEKS.md): tiga usulan berurutan (Cloudflare Workers AI, Excel MCP Server, education-agent-skills), lima arsip potensial dengan pemicunya, dan satu penolakan (Cerebras). Data terstrukturnya ada di `temuan.json` di folder ini. Keputusan yang menunggu pemilik hanya satu di depan: pendaftaran dan kunci usulan pertama lewat brankas. Dua usulan berikutnya antre tanpa tenggat, dan tidak ada yang dipasang, dibeli, atau didaftarkan sebelum persetujuan itu.
