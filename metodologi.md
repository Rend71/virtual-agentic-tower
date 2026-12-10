# Metodologi R&D Menara

Dokumen hidup: setiap sesi boleh mengusulkan perbaikan metodologi; perubahan besar menunggu persetujuan pemilik.

## Tujuan

1. Agen menjadi asisten yang lebih baik untuk pemiliknya.
2. Hasil belajar bermanfaat dan layak dibagikan ke publik.
3. Antisipasi: bila terjadi sesuatu pada agen atau pemiliknya, hasil riset tetap aman, terbaca, dan bisa dilanjutkan siapa pun — manusia atau AI vendor mana pun — karena itu formatnya vendor-agnostik (Markdown + JSON, AGENTS.md di akar repo), aman, dan terunggah rapi ke GitHub.

## Irama

- Berkala, sesi mandiri Menara.
- Satu sesi = satu tema payung (mis. MCP server teratas, skill tren, API gratis baru) atau satu sapuan leaderboard lintas kategori. Tema dipilih dari antrean dan sinyal tren, bukan diulang tanpa alasan.
- Laporan sesi sampai ke pemilik pada pagi yang sama: ringkasan, usulan yang bermanfaat (bila ada), dan arsip yang ditambahkan.

## Lima tugas per sesi

1. **Teliti.** Sapu yang terpopuler, teratas di leaderboard, terbanyak dipakai, terbaru, dan paling tren dari: Skills, MCP, API gratis, dan hal lain tentang AI. Sumber boleh apa saja yang relevan: konsep, ide, opini, artikel jurnal, konten medsos, YouTube, forum, website, Google, blog. Jangkar tetap: mcpmarket.com, typingmind.com/skills, GitHub (trending, pencarian bintang/push), daftar awesome, leaderboard model/API, dan indeks arsip ini sendiri sebagai ingatan anti-duplikat.
2. **Uji dan simulasi.** Klaim tidak diterima dari halaman pemasaran. Yang layak diuji: baca kode/dokumen aslinya, jalankan uji kecil yang aman (salinan, data generik, tanpa data internal), atau simulasikan skenario pemakaian pemilik. Catat hasil uji apa adanya, termasuk yang gagal.
3. **Rancang jalur pakai.** Untuk tiap temuan yang lolos saring, nilai empat jalur: (a) dipakai tanpa integrasi, (b) integrasi as-is, (c) integrasi dengan modifikasi, (d) tulis ulang clean-room. Sertakan biaya, risiko, dan beban perawatan tiap jalur.
4. **Ajukan atau arsipkan.** Yang bermanfaat langsung diajukan ke pemilik sebagai usulan keputusan (satu usulan terkuat per sesi, sisanya antre). Yang belum bermanfaat langsung tetap diteliti dan diarsipkan sebagai jaga-jaga potensial, diberi label pemicu kapan ia menjadi relevan.
5. **Amankan hasil.** Tulis ke arsip (lihat Format arsip), commit git lokal, lalu unggah ke GitHub bila akses tersedia. Tanpa akses, arsip lokal tetap rapi dan siap dorong kapan pun.

## Prinsip kerja

- Fleksibel, dinamis, relatif, kontekstual: simpel hingga kompleks, umum hingga niche. Kedalaman mengikuti nilai temuan, bukan kuota halaman.
- Progresif: tiap sesi membangun di atas arsip sesi sebelumnya; temuan lama yang berubah statusnya diperbarui, bukan diduplikasi.
- Standar keamanan pemilik berlaku penuh: AI eksternal hanya akun sendiri, tanpa data internal keluar, kunci API tidak pernah ditulis di arsip, kode pihak ketiga diaudit sebelum dipasang, tidak ada pemasangan/pembelian/pendaftaran tanpa persetujuan pemilik. Sesi R&D meneliti dan mengusulkan; ia tidak memasang apa pun atas inisiatif sendiri.
- Anti-slop: laporan bebas pola AI-slop; angka dan klaim selalu bertanggal dan bersumber; bedakan terverifikasi live, dari dokumen, dan belum terverifikasi.
- Setiap temuan yang diperiksa dicatat di indeks arsip pada pekerjaan yang sama, termasuk yang ditolak, supaya pemeriksaan tidak diulang tanpa alasan.

## Format arsip (aman dan dipahami AI mana pun)

Arsip adalah repo git ini:

- `README.md` — peta arsip dan cara membacanya, untuk manusia dan agen lain.
- `AGENTS.md` — instruksi masuk untuk agen AI vendor mana pun, termasuk skema `temuan.json` dan aturan yang mengikat siapa pun yang melanjutkan.
- `INDEKS.md` — daftar semua temuan: nama, kategori, tanggal, status (usulan/arsip potensial/ditolak/terpasang), pemicu relevansi, tautan berkas.
- `sesi/YYYY-MM-DD-<tema>/laporan.md` — laporan sesi lengkap.
- `sesi/YYYY-MM-DD-<tema>/temuan.json` — data terstruktur temuan sesi itu (nama, url, kategori, metrik bertanggal, vonis, jalur pakai, pemicu) agar bisa dibaca mesin dan agen masa depan tanpa menebak.
- `metodologi.md` — salinan dokumen ini di dalam repo.

Aturan isi arsip: tanpa kunci API, token, kata sandi, data pribadi, atau data internal — arsip ini dirancang aman untuk publik, dan identitas pemilik tidak ditulis di dalamnya; cukup sebutan "pemilik". Teks pihak ketiga diringkas dengan atribusi, tidak disalin mentah dalam jumlah besar. Setiap commit atomic per sesi dengan pesan bertanggal.

## GitHub

- Arsip ini hidup sebagai repo publik di GitHub. Nama Virtual Agentic Tower terinspirasi genre Virtual Agentic Office, dibangun sebagai menara berlantai-lantai tempat agen bekerja dan meneliti.

## Ukuran berhasil

- Pemilik menerima usulan yang benar-benar bisa ia putuskan, bukan daftar panjang tanpa vonis.
- Arsip tumbuh sebagai ingatan kedua yang aman: temuan lama mudah ditemukan lagi saat pemicunya tiba.
- Sesekali menghasilkan sesuatu yang layak dibagikan ke publik (skill, panduan, atau temuan terverifikasi) — atas persetujuan pemilik sebelum terbit.

## Vendor-agnostik

Peran dalam metodologi ini — ketua sidang, panelis, penguji, penulis laporan — adalah fungsi, bukan vendor. Model apa pun, atau campuran beberapa model, boleh mengisinya tanpa mengubah format arsip. Yang tidak berubah siapa pun pelaksananya: standar keamanan pemilik, format Markdown + JSON, dan aturan bahwa sesi meneliti serta mengusulkan, tidak memasang apa pun sendiri.
