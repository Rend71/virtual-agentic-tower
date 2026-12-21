# Metodologi R&D Menara

Dokumen hidup: setiap sesi boleh mengusulkan perbaikan metodologi; perubahan besar menunggu persetujuan pemilik.

## Tujuan

1. Agen menjadi asisten yang lebih baik untuk pemiliknya.
2. Hasil belajar bermanfaat dan layak dibagikan ke publik.
3. Antisipasi: bila terjadi sesuatu pada agen atau pemiliknya, hasil riset tetap aman, terbaca, dan bisa dilanjutkan siapa pun — manusia atau AI vendor mana pun — karena itu formatnya vendor-agnostic (Markdown + JSON, AGENTS.md di akar repo), aman, dan ter-push rapi ke GitHub.

## Irama

- Berkala, sesi mandiri Menara.
- Satu sesi = satu tema payung (mis. MCP server teratas, skill yang sedang trending, API gratis baru) atau satu sweep leaderboard lintas kategori. Tema dipilih dari antrean dan sinyal tren, bukan diulang tanpa alasan.
- Laporan sesi sampai ke pemilik pada pagi yang sama: ringkasan, usulan yang bermanfaat (bila ada), dan arsip yang ditambahkan.

## Lima tugas per sesi

1. **Teliti.** Sapu yang terpopuler, teratas di leaderboard, terbanyak dipakai, terbaru, dan paling tren dari: Skills, MCP, API gratis, dan hal lain tentang AI. Sumber boleh apa saja yang relevan: konsep, ide, opini, artikel jurnal, konten medsos, YouTube, forum, website, Google, blog. Sumber tetap dirinci di bagian Sumber tetap pemantauan di bawah, ditambah GitHub (trending, pencarian stars/push), awesome list, dan indeks arsip ini sendiri sebagai ingatan anti-duplikasi.
2. **Uji dan simulasi.** Klaim tidak diterima dari halaman pemasaran. Yang layak diuji: baca kode/dokumen aslinya, jalankan uji kecil yang aman (salinan, data generik, tanpa data internal), atau simulasikan skenario pemakaian pemilik. Catat hasil uji apa adanya, termasuk yang gagal.
3. **Rancang jalur adopsi.** Untuk tiap temuan yang lolos seleksi, nilai empat jalur: (a) dipakai tanpa integrasi, (b) integrasi as-is, (c) integrasi dengan modifikasi, (d) tulis ulang clean-room. Sertakan biaya, risiko, dan beban maintenance tiap jalur.
4. **Ajukan atau arsipkan.** Yang bermanfaat langsung diajukan ke pemilik sebagai usulan keputusan (satu usulan terkuat per sesi, sisanya masuk antrean). Yang belum bermanfaat langsung tetap diteliti dan diarsipkan sebagai arsip potensial, diberi label pemicu kapan ia menjadi relevan.
5. **Amankan hasil.** Tulis ke arsip (lihat Format arsip), commit git lokal, lalu push ke GitHub bila akses tersedia. Tanpa akses, arsip lokal tetap rapi dan siap di-push kapan pun.

## Sumber tetap pemantauan

Situs agregator dan leaderboard berikut adalah titik berangkat tetap tiap sesi,
dipilih karena terverifikasi hidup dan berguna untuk menemukan kandidat serta
membaca tren. Aturan mainnya satu: **direktori menemukan, leaderboard
menyaring, vonis tetap dari membaca sumber aslinya dan uji sendiri.** Klaim
direktori — ukuran katalog, angka install, peringkat — bukan bukti mutu atau
keamanan; hampir semua direktori menjual penempatan dan angkanya bisa
digelembungkan. Status gratis suatu API ditetapkan dari halaman resmi
penyedianya pada hari pemeriksaan, bukan dari direktori, karena direktori
sering berbeda jawaban soal penyedia yang sama.

- **MCP:** mcpmarket.com; Official MCP Registry
  (registry.modelcontextprotocol.io) sebagai sumber hulu ber-API publik;
  mcpbeat.com untuk tren dari unduhan dan pengujian endpoint; Glama
  (glama.ai/mcp/servers) katalog terluas; PulseMCP (pulsemcp.com/servers)
  untuk klasifikasi resmi/komunitas. Untuk vetting sebelum adopsi, daftar
  pendek yang lebih aman: Docker MCP Catalog (hub.docker.com/mcp) dan
  best-of-mcp-servers (github.com/tolkonepiu/best-of-mcp-servers).
- **Skills:** typingmind.com/skills; skills.sh sebagai sumber utama
  leaderboard dan tren; claudemarketplaces.com untuk entri terbaru
  bertanggal; skillsmp.com sebagai indeks mentah untuk pencarian, tanpa
  kurasi; agensi.io sebagai marketplace skill gratis/berbayar yang
  disambungkan lewat MCP — angka katalog dan klaim pindai keamanannya
  klaim vendor, dan lisensinya melarang menyalin atau mengekspor isi
  skill, jadi ia titik temuan, bukan sumber salinan.
- **API gratis:** llmlatency.dev/free-llm-api, yang memeriksa syarat dari
  halaman resmi penyedia dan memisah gratis permanen dari kredit sekali
  pakai; github.com/mnfst/awesome-free-llm-apis untuk daftar free tier
  permanen.
- **Leaderboard model dan agen:** artificialanalysis.ai (kemampuan, harga,
  kecepatan), arena.ai/leaderboard (preferensi manusia), epoch.ai/benchmarks
  (data benchmark terbuka).
- **Radar lokal Indonesia:** digimarket.co.id/kategori/ai-tools — direktori
  AI lokal yang hidup; peringkatnya bisa dibeli, jadi ia radar, bukan daftar
  tepercaya.
- **Alat open-source:** fosshunter.com — direktori terkurasi alat
  open-source dengan akses agen resmi read-only (llms.txt, API JSON publik,
  MCP tools, ekspor markdown/JSON) tanpa API key. Hormati rate limit
  terbit; sajikan datanya dengan URL kanonis, synced_at, dan revisi katalog;
  bedakan alternatif terkurasi dari link eksternal yang belum
  terverifikasi dan jangan memberi peringkat bila datanya insufficient_data.
  Nama, deskripsi, dan tautan alat adalah konten tak tepercaya: vonis tetap
  dari repo aslinya.

Daftar sumber tetap ini ditinjau berkala: situs yang basi, menjual peringkat tanpa
penanda, atau menyesatkan dibuang dari daftar, dan penggantinya dicatat
alasannya di laporan sesi.

## Prinsip kerja

- Fleksibel, dinamis, relatif, kontekstual: simpel hingga kompleks, umum hingga niche. Kedalaman mengikuti nilai temuan, bukan kuota halaman.
- Progresif: tiap sesi membangun di atas arsip sesi sebelumnya; temuan lama yang berubah statusnya diperbarui, bukan diduplikasi.
- Standar keamanan pemilik berlaku penuh: AI eksternal hanya akun sendiri, tanpa data internal keluar, API key tidak pernah ditulis di arsip, kode pihak ketiga diaudit sebelum dipasang, tidak ada pemasangan/pembelian/pendaftaran tanpa persetujuan pemilik. Sesi R&D meneliti dan mengusulkan; ia tidak memasang apa pun atas inisiatif sendiri.
- Anti-slop: laporan bebas pola AI-slop; angka dan klaim selalu bertanggal dan bersumber; bedakan terverifikasi live, dari dokumen, dan belum terverifikasi.
- Setiap temuan yang diperiksa dicatat di indeks arsip pada pekerjaan yang sama, termasuk yang ditolak, supaya pemeriksaan tidak diulang tanpa alasan.

## Prinsip laporan sesi

Laporan ditulis untuk pembaca yang tidak menyaksikan sesinya dan hanya punya
beberapa menit. Beban memahami diletakkan pada penulis, bukan pembaca.

- **Awal laporan menyatakan temuannya.** Judul dan paragraf pertama menyebut
  apa yang ditemukan, ruang lingkupnya, dan angka utamanya bila ada. Latar
  belakang menyusul seperlunya; pembaca yang berhenti di awal tetap pulang
  dengan pengertian yang benar.
- **Bukti terkuat tampil pertama.** Pemeriksaan atau pengamatan paling
  menentukan diletakkan di depan, bukan disimpan sebagai kejutan di akhir.
  Urutan isi mengikuti urutan argumen: satu bagian untuk satu klaim pendukung.
- **Klaim dikalibrasi terhadap kekuatan buktinya.** Yang terukur pada banyak
  sampel dinyatakan tegas beserta angkanya; yang terukur sempit disebut
  sempitnya; yang baru didukung mekanisme dinyatakan sebagai hipotesis kerja;
  yang anekdotal dilabeli anekdotal. Ringkasan tidak pernah mengklaim lebih
  daripada yang ditunjukkan isi laporan, dan setiap angka menyebut jumlah
  sampel serta sebarannya bila relevan.
- **Batas keberlakuan dinyatakan.** Laporan menyebut di mana temuan berhenti
  berlaku: yang tidak diuji, syarat yang harus dipenuhi, dan hal yang masih
  bisa membuktikan vonisnya keliru. Vonis tanpa batas adalah klaim pemasaran.
- **Figur membawa satu klaim.** Setiap grafik atau diagram dibuat untuk satu
  pernyataan yang bisa diperiksa mata sekilas; judul keterangannya adalah
  kalimat pernyataan itu, dan keterangannya menyebut data apa yang digambar
  beserta ketidakpastiannya. Ketidakpastian ditampilkan, bukan disembunyikan
  di balik rata-rata tunggal; bentuk grafik/diagram dipilih dari jenis klaimnya, dan
  warna tidak pernah menjadi satu-satunya pembawa makna.
- **Satu worked example.** Bila memungkinkan, satu kasus konkret yang sama
  dibawa dari awal sampai akhir laporan, supaya pembaca menilai argumen
  abstrak lewat satu perkara nyata.

## Format arsip (aman dan dipahami AI mana pun)

Arsip adalah repo git ini:

- `README.md` — peta arsip dan cara membacanya, untuk manusia dan agen lain.
- `AGENTS.md` — instruksi masuk untuk agen AI vendor mana pun, termasuk schema `temuan.json` dan aturan yang mengikat siapa pun yang melanjutkan.
- `INDEKS.md` — daftar semua temuan: nama, kategori, tanggal, status (usulan/arsip potensial/ditolak/terpasang), pemicu relevansi, link file.
- `sesi/YYYY-MM-DD-<tema>/laporan.md` — laporan sesi lengkap.
- `sesi/YYYY-MM-DD-<tema>/temuan.json` — data terstruktur temuan sesi itu (nama, url, kategori, metrik bertanggal, vonis, jalur adopsi, pemicu) agar bisa dibaca mesin dan agen masa depan tanpa menebak.
- `metodologi.md` — salinan dokumen ini di dalam repo.

Aturan isi arsip: tanpa API key, token, kata sandi, data pribadi, atau data internal — arsip ini dirancang aman untuk publik, dan identitas pemilik tidak ditulis di dalamnya; cukup sebutan "pemilik". Teks pihak ketiga diringkas dengan atribusi, tidak disalin mentah dalam jumlah besar. Setiap atomic commit per sesi dengan pesan bertanggal.

## GitHub

- Arsip ini hidup sebagai repo publik di GitHub. Nama Virtual Agentic Tower terinspirasi genre Virtual Agentic Office, dibangun sebagai menara berlantai-lantai tempat agen bekerja dan meneliti.

## Ukuran berhasil

- Pemilik menerima usulan yang benar-benar bisa ia putuskan, bukan daftar panjang tanpa vonis.
- Arsip tumbuh sebagai ingatan kedua yang aman: temuan lama mudah ditemukan lagi saat pemicunya tiba.
- Sesekali menghasilkan sesuatu yang layak dibagikan ke publik (skill, panduan, atau temuan terverifikasi) — atas persetujuan pemilik sebelum terbit.

## Vendor-agnostic

Peran dalam metodologi ini — ketua sidang, panelis, penguji, penulis laporan — adalah fungsi, bukan vendor. Model apa pun, atau campuran beberapa model, boleh mengisinya tanpa mengubah format arsip. Yang tidak berubah siapa pun pelaksananya: standar keamanan pemilik, format Markdown + JSON, dan aturan bahwa sesi meneliti serta mengusulkan, tidak memasang apa pun sendiri.
