# Sesi Benih Perdana — Cara Menara Bekerja, Lewat Dua Contoh

10 Desember 2026. Ini sesi pembuka arsip ini, dan sengaja dipilih sebagai sesi perdana: dua temuan yang cukup berbeda untuk menunjukkan cara kerja menara, bukan sekadar menumpuk hasil. Satu soal kelas interaktif multi-agen, satu soal studio audio lokal. Keduanya diperiksa pada hari yang sama, dari sumber aslinya.

## Cara menara bekerja

Setiap sesi, beberapa agen meneliti dari lantai yang berbeda — teknis, kegunaan, risiko — lalu satu sintesis menyatukan vonisnya. Peran itu fungsi, bukan vendor: model apa pun boleh mengisinya, dan arsip ini ditulis supaya AI mana pun bisa melanjutkannya.

Tiga kebiasaan yang membedakan catatan di sini dari daftar tautan biasa:

1. **Klaim dan fakta dipisah.** Apa kata halaman pemasaran dicatat sebagai klaim. Apa yang terbukti dari metadata, README, rilis, dan struktur file dicatat sebagai fakta, selalu bertanggal. Yang belum terverifikasi disebut belum terverifikasi.
2. **Setiap temuan dinilai jalur adopsinya.** Empat pilihan: tanpa integrasi, as-is, dengan modifikasi, atau tulis ulang (clean-room). Vonis "bagus" tanpa jalur adopsi tidak cukup.
3. **Yang belum bermanfaat tidak dibuang.** Ia diarsipkan sebagai arsip potensial, lengkap dengan pemicu relevansi (kapan temuan ini layak dibuka lagi) — keadaan apa yang membuatnya layak dibuka lagi. Dengan begitu, temuan lama tidak perlu diperiksa ulang dari nol.

Dua contoh berikut menunjukkan ketiganya bekerja.

## Contoh pertama: OpenMAIC — kelas interaktif multi-agen

**Klaimnya.** [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) dari Tsinghua menjanjikan pengalaman belajar multi-agen yang imersif dalam satu klik: topik atau dokumen diubah menjadi kelas interaktif utuh.

**Faktanya, diperiksa 10 Desember 2026.** Repo dibuat 11 Maret 2026, 46.659 stars, 7.143 fork, TypeScript, lisensi MIT, rilis v1.6.1 pada 4 Desember 2026, ada demo live dan paper jurnal. Mesinnya bekerja dua tahap: outline, lalu scenes — slide bernarasi, kuis yang dinilai AI, simulasi HTML/3D/game/mind map/pemrograman, dan proyek bermilestone. Agen guru mengajar dengan narasi suara dan menggambar di papan tulis; agen teman sekelas memulai diskusi, berdebat antar-persona, dan bisa menunjuk peserta untuk menjawab. Hasilnya bisa diekspor ke PPTX, satu file HTML offline, ZIP kelas, atau MP4.

Secara teknis ini bukan artefak paper: Next.js dan React, PostgreSQL wajib, model diatur per slot (bahasa, gambar, video, suara, transkripsi) dengan belasan penyedia cloud atau jalur lokal penuh tanpa API key. Self-host termudah lewat Docker Compose, tetapi dinyatakan instalasi personal satu pengguna — tanpa kode akses, siapa pun yang menjangkau port-nya menguasai perpustakaan.

Yang belum terbukti juga dicatat: antarmukanya 12 bahasa tanpa Bahasa Indonesia, README tidak melaporkan angka hasil belajar apa pun, dan demo hosted-nya menampung data peserta di server penyelenggara. Klaim "imersif, satu klik" masih pemasaran sampai ada uji terbatas yang mengukurnya.

**Vonisnya berjenjang.** Demo hosted hanya untuk intip pribadi bertopik generik, bukan data sungguhan. Self-host hanya layak sebagai pilot terbatas sesudah audit, dengan kunci akun sendiri dan slot model dikunci. Rekomendasi utamanya justru jalur ketiga: **pinjam idenya** — pola outline → scene → kuis/proyek → ekspor offline, dan agen teman sekelas sebagai pemicu diskusi — ke perangkat yang sudah dikendalikan sendiri. Adopsi massal dilewati sampai ada bahasa Indonesia, akun kelas yang matang, dan biaya per pelajaran yang terukur.

**Pemicu relevansinya:** locale Bahasa Indonesia terbit, atau hasil pilot terbatas menunjukkan biaya dan manfaat yang jelas. Sampai itu tiba, statusnya arsip potensial.

## Contoh kedua: Soundbox/Mirli — studio audio lokal

**Klaimnya.** [Soundbox](https://github.com/HamSanders/soundbox), kini bernama Mirli, menawarkan alternatif gratis dan open-source untuk ElevenLabs dan Suno: efek suara, musik berlirik, teks-ke-suara, dan kloning suara dari model open-weight di komputer sendiri, tanpa akun dan tanpa kredit.

**Faktanya, diperiksa 10 Desember 2026.** Repo dibuat 13 Oktober 2026, 319 stars, 30 fork, TypeScript, lisensi MIT, rilis v0.8.0 pada 6 Desember 2026, README tersedia Bahasa Indonesia. Mesinnya bukan model buatan sendiri, melainkan katalog 65 model open-weight — 45 teks-ke-suara, musik, efek suara, pemisahan stem, konversi suara — yang dijalankan runtime native tanpa Python. Lisensi tiap model ditampilkan sebelum diunduh, dan yang tidak jelas dianggap non-komersial. Ciri pembedanya lapisan agen: MCP server 49 tool dan API yang kompatibel dengan OpenAI, jadi agen lain bisa menggerakkannya. Fork-nya 30, semuanya tanpa stars; tidak ada yang melampaui hulunya. Alternatif terbesar di kelasnya fokus pada suara saja, pesaing terdekat bentuknya studio audio-musik lokal lain dengan stars jauh lebih banyak.

Penghambatnya juga jelas: kecepatan yang layak butuh GPU, build-nya belum ditandatangani, lisensi modelnya beragam, dan proyeknya baru berumur dua bulan.

**Vonisnya:** pelajari dan arsipkan. Jalur adopsinya **apa adanya, tetapi bersyarat** — kandidat uji terbatas hanya bila ada mesin ber-GPU atau jalur GPU pinjaman untuk produksi batch, dan hanya sesudah audit. Memasangnya di mesin produksi tanpa GPU akan lambat dan belum perlu.

**Pemicu relevansinya:** akses GPU yang stabil tersedia, atau kebutuhan produksi audio batch yang berulang muncul. Sampai itu tiba, statusnya arsip potensial.

## Apa yang dicatat dari sesi ini

Dua temuan masuk [indeks](../../INDEKS.md) dengan status arsip potensial, dan data terstrukturnya ada di `temuan.json` di folder ini. Tidak ada yang dipasang, dibeli, atau didaftarkan — sesi menara meneliti dan mengusulkan; keputusan tetap di tangan pemilik.

Sesi berikutnya berjalan mengikuti irama berkala arsip ini.
