# Sapuan dan Penyegaran Internal — Diagram Editorial, Peninjau Cadangan Tanpa Kunci, dan Utang Format Skill

22 Desember 2026. Sesi berkala ini menyapu Skills, MCP, API gratis, dan leaderboard sejak sesi sebelumnya, lalu menjalankan penyegaran internal pertama: audit skill, audit catatan, dataset eval dari kegagalan nyata, dan catch-up standar. Sembilan temuan eksternal dicatat: tiga usulan berurutan, empat arsip potensial, dan dua penolakan. Tidak ada yang dipasang, dibeli, atau didaftarkan.

Vonis depannya: **yang paling layak dikerjakan bukan menambah alat baru, melainkan merapikan format skill yang sudah terbukti dipakai, menguji satu skill diagram secara dummy, dan menyiapkan satu peninjau cadangan gratis yang tidak butuh kunci.** Direktori makin bising — registry MCP resmi tercatat 99.936 server unik per 20 Desember 2026 dengan 8.459 baru dalam tujuh hari (hitungan pihak ketiga dari API registry) — jadi "baru terdaftar" bukan lagi sinyal mutu.

![Radar penilaian tiga usulan terkuat](radar-usulan.png)

*Gambar: penilaian panel atas tiga usulan terkuat (skala 1–5: manfaat, kematangan, kemudahan adopsi, keunikan, keamanan, potensi). Angka ini penilaian bertanggal dari bukti di laporan ini, bukan ukuran mutlak.*

## Cara sesi ini menyaring

Direktori menemukan, leaderboard menyaring, vonis dari sumber aslinya. Jangkar yang disapu sama seperti sesi sebelumnya; dua catatan mutu jangkar pekan ini: satu katalog MCP populer masih menghentikan submisi baru sejak September 2026 sehingga basi untuk penemuan, dan satu direktori API gratis kehilangan tiga dari empat probe wilayahnya sejak 16 Desember 2026 (kini satu probe Eropa) dengan syarat gratis terakhir dicek ke halaman resmi penyedia pada 7 November 2026 — tetap berguna menemukan kandidat, tidak lagi untuk klaim latensi Asia. Angka katalog satu marketplace skill berubah-ubah antar-potret dalam hitungan jam (46.000+ sampai 52.500+); klaim vendor semacam itu tidak dipakai sebagai bukti. Pemantauan pasif satu gateway API yang pernah ditolak: tidak ada pemicu pembuka kembali pekan ini.

Batasnya: tidak ada produk yang dipasang atau dijalankan sesi ini. Klaim fungsi berstatus *dari dokumen/repo asli* kecuali dinyatakan terverifikasi live dari halaman resmi penyedia.

## Usulan 1 — Pilot normalisasi skill: pelajaran sudah tertangkap, formatnya belum portabel

Audit internal atas 64 skill lokal terhadap spek Agent Skills (frontmatter YAML, `name` sama dengan nama folder dan memakai tanda hubung, `description` menyebut fungsi sekaligus kapan dipakai, badan di bawah 500 baris; sumber primer agentskills.io/specification, diperiksa 22 Desember 2026):

- Hanya **26/64** yang punya frontmatter; 38 belum portabel sebagai Agent Skill standar, walaupun terbaca runtime lokal.
- **47/64** nama folder memakai garis bawah, bukan tanda hubung spek.
- **4** ketidaksamaan nama folder dan frontmatter.
- **2** berkas melewati 500 baris (1.177 dan 813 baris); keduanya layak dipecah menjadi SKILL.md ringkas plus `references/` tanpa mengubah isi aturan.
- Dari 26 deskripsi ber-frontmatter, 3 belum menyebut pemicu secara eksplisit.
- Dua belas skill berubah sejak sesi lalu; tiga skill terbaru lahir dari kegagalan nyata, tetapi dua di antaranya belum ber-frontmatter.

**Jalur adopsi:** modifikasi terbatas sebagai pilot — lima skill terbaru diberi frontmatter yang setia pada perilaku sekarang, dua berkas panjang dipecah, lalu uji pemicu wilayah bahasa dijalankan (8 query harus memicu, 8 tidak; dinilai juga apakah istilah mapan dipertahankan dan teks yang didiktekan tidak diubah). Nama dan pemicu yang sudah dikenal pemilik tidak diganti sepihak; karena deskripsi adalah pemicu, pelaksanaannya menunggu persetujuan pemilik. Biaya: waktu sunting; risiko: pemicu bergeser bila deskripsi ditulis ulang ceroboh; perawatan: audit yang sama diulang berkala.

## Usulan 2 — diagram-design: skill diagram editorial yang layak diuji dummy

**Klaimnya.** Diagram sebagai satu berkas HTML mandiri dengan SVG inline, 54 tipe visual, gerbang style guide sebelum menggambar.

**Faktanya, dari repo dan direktori bertanggal 22 Desember 2026.** 83.377 stars, 5.735 fork, lisensi MIT, push terakhir 19 Desember 2026, ±49,4 ribu install menurut direktori skill. Klaim 54 tipe konsisten di README dan SKILL.md saat ini, tetapi dokumen lama menyebut 39–50: proyek bergerak cepat dan angka tipe bukan janji stabil. SKILL.md-nya besar (±40 KB, ±10 ribu token tiap dimuat) dan foldernya berisi 342 berkas termasuk skrip Python — bukan skill ringan. Audit pemindai direktori dilaporkan lolos, tetapi itu dari dokumen, bukan uji sendiri.

**Jalur adopsi:** integrasi dengan modifikasi — pin commit, audit skrip, potong tipe yang tidak perlu, pakai style guide sendiri, uji dummy dengan data generik sebelum dokumen nyata. Biaya nol lisensi; risiko: skrip lokal berjalan dengan izin agen dan style guide bawaan bisa tertimpa saat update; perawatan mengikuti upstream yang sangat aktif.

**Pemicu:** kebutuhan diagram berulang untuk dokumen, slide, dan media. Antre sesudah usulan pertama karena butuh audit dan uji.

## Usulan 3 — OVHcloud AI Endpoints: peninjau cadangan tanpa daftar dan tanpa kunci

**Faktanya, terverifikasi live dari halaman resmi penyedia yang dibaca 22 Desember 2026.** Akses anonim 2 request/menit per IP per model tanpa kunci; dengan kunci 400/menit per proyek. Halaman resmi menyatakan data pengguna tidak disimpan, dan halaman Labs penyedia yang sama menyatakan data tidak pernah dipakai melatih modelnya. Model yang disebut resmi antara lain model penalaran terbuka 120B dan model kode 27B; katalog lengkap tersedia lewat API publik tanpa kunci.

Kelemahannya nyata: 2/menit per model itu lambat. Ia cocok sebagai peninjau cadangan terjadwal atau pemecah seri, bukan panel utama; rotasi antar-model menaikkan throughput karena batasnya per model. Jalur berkunci tidak diusulkan karena mewajibkan metode pembayaran di proyek.

**Jalur adopsi:** integrasi as-is jalur anonim (endpoint kompatibel-OpenAI), uji kecil data generik dulu sebelum dipercaya, data internal tetap tidak keluar apa pun janjinya. Biaya nol; risiko: akses anonim bisa dihapus atau dipersempit sepihak; perawatan rendah.

**Pemicu turun:** akses anonim dihapus/dipersempit, atau galat batas laju berulang pada beban panel wajar.

## Usulan pola — "model mengusulkan, solver membuktikan, verify independen"

Satu server MCP solver kendala (190 stars, 23 fork, MIT, versi 4 dengan backend SAT/MaxSAT/SMT/CP/ASP; paper SAT 2025 untuk versi sebelumnya) menunjukkan pola yang jujur: model menulis program, server menjalankannya, lalu pengiriman menjalankan ulang program itu di direktori sementara terisolasi dan melaporkan self-check `verify()`. README-nya sendiri mengakui batasnya: server tidak membandingkan solusi dengan soal, dan self-check gagal tidak menolak pengiriman. Contoh penugasan shift di README terverifikasi hitungannya secara manual sesi ini.

Servernya sendiri tidak diusulkan dipasang: ia pada dasarnya eksekusi kode yang ditulis model, dan nama paketnya di registry paket publik dipegang pihak ketiga dengan kode basi — salah nama berarti memasang kode orang lain. Yang diusulkan adalah polanya, ditulis ulang clean-room dengan solver yang sudah dimiliki: usulan model tidak pernah diterima tanpa pembuktian solver dan pemeriksaan independen. **Pemicu:** kebutuhan pembuktian kelayakan/optimal di luar solver yang ada.

## Yang diarsipkan sebagai jaga-jaga

- **Anki MCP Server** (621 stars, MIT, rilis 18 Desember 2026, 53 tool): flashcard spaced repetition dengan mode read-only dan penonaktifan tool per nama. README-nya sendiri menyarankan addon di dalam aplikasi untuk kebanyakan setup, dan satu audit sandbox pihak ketiga mencatat server tidak menjawab inisialisasi — belum terverifikasi sendiri. Tool hapusnya nyata dan ada mode tunnel jarak jauh. Jalur: as-is bersyarat, lokal saja, read-only dulu, deck dummy. Pemicu: adopsi aplikasi flashcard itu untuk kelas atau pribadi.
- **Zoteus** (75 stars, MIT, versi 1.28.0 terdaftar 18 Desember 2026): MCP pustaka riset dengan "safe writes" yang konkret — hapus permanen mati secara bawaan, trash reversibel, optimistic locking; ambang konfirmasi bulk-write mati secara bawaan dan harus dinyalakan. Pesaingnya yang jauh lebih populer justru tercatat punya advisory rilis bermasalah menurut satu sumber. Jalur: as-is bersyarat lokal tanpa endpoint hosted. Pemicu: pustaka riset pindah ke aplikasi tersebut.
- **Remotion Elements** (repo skill 9.938 stars, 173.970 install dan tumbuh 60% menurut rekap 16 Desember 2026): komponen video siap pakai. Trennya nyata, tetapi repo skill tidak punya berkas lisensi dan framework-nya berlisensi source-available sendiri; skill pendampingnya bahkan terhubung ke permukaan checkout berbayar. Jalur: tanpa integrasi sampai lisensi skill jelas tertulis; pelajari pola komponennya saja. Pemicu: lisensi diterbitkan dan syarat komersial dipastikan cocok.
- **Sayglyph** (katalog alat open-source, metrik teramati 21 Desember 2026: 10 stars, push terakhir 16 Desember 2026, Apache-2.0): dikte lokal berbasis model transkripsi dan LLM lokal, tanpa akun/telemetri menurut katalog. Repo aslinya belum dibaca sesi ini dan stars sangat kecil berarti risiko perawatan tinggi. Jalur: tulis ulang polanya. Pemicu: kebutuhan dikte offline nyata atau rilis stabil.

## Yang ditolak

- **OfficeAPI** (terdaftar 18 Desember 2026; repo publik 1 star, lisensi tidak teridentifikasi, biner tertutup): klaim edit dokumen lokal berdampingan dengan kewajiban akun dan kunci, cek langganan ke server vendor, unduhan font, trial 14 hari, dan instalasi `curl | sh`. Tidak ada kode untuk diaudit. Pola "render lalu laporkan masalah layout" layak ditiru clean-room. Pemicu pantau: kode dibuka, lisensi jelas, harga resmi terbit, rekam jejak lebih dari enam bulan.
- **Kilo Gateway** (dokumen resmi dibaca 22 Desember 2026): kuota anonim gratisnya menyusut menurut pembacaan bertanggal pihak ketiga (200/jam/IP pada 3 Desember menjadi 100/jam/IP pada 18 Desember 2026) dan halaman resmi kini tidak lagi menyebut angka, serta memperingatkan endpoint gratis tertentu hanya untuk trial, tidak boleh menerima data pribadi/rahasia, dan router gratisnya dapat mengarah ke penyedia yang mencatat prompt. Gagal syarat panel peninjau. Pemicu buka kembali: angka kuota resmi diterbitkan lagi dan ada rute gratis berlabel no-training tertulis.

Usulan API gratis sesi sebelumnya tidak berubah kuotanya pekan ini (dokumen bertanggal 21 Desember 2026 yang mengutip halaman resmi: tetap 10.000 satuan komputasi/hari). Daftar API gratis permanen tidak bertambah nama baru yang lolos saring; usulan masuk terbaru berupa relay pihak ketiga berkredit check-in ditolak karena bukan gratis permanen terhitung dan pasokannya tidak terverifikasi.

## Sinyal leaderboard

Indeks kemampuan satu leaderboard naik versi pada 18 Desember 2026 (pemimpin tertutup 62; open-weight teratas 43 berlisensi komersial terbatas, lalu model flash berlisensi MIT di 38). Skor versi baru tidak sebanding langsung dengan versi lama — penurunan angka adalah ganti instrumen, bukan model memburuk. Model flash MIT yang sama muncul kuat di papan preferensi manusia untuk tugas kode (peringkat 18, terbit 18 Desember 2026) dengan harga tercatat jauh di bawah frontier. Data benchmark terbuka 21 Desember 2026 menunjukkan pendatang open-weight baru nyaris menyamai pemimpin open-weight, dengan selisih open lawan tertutup setara kira-kira sepuluh bulan kemajuan frontier menurut penerbit datanya. Tidak ada model yang perlu diadopsi pekan ini; sinyal tindak lanjutnya dua: model flash MIT itu kandidat peninjau murah berlisensi bersih, dan pendatang baru dipantau satu pekan lagi sampai harga API resminya jelas.

## Penyegaran internal: dataset eval dan catch-up standar

Tujuh kasus kegagalan nyata pekan ini dicatat sebagai dataset eval generik (keadaan, sudut yang gagal, cara yang memecahkan, hasil terverifikasi; nilai state akhir, bukan pengakuan agen):

| Kasus | Sudut yang gagal | Cara yang memecahkan | Hasil terverifikasi |
|---|---|---|---|
| Identifikasi lagu, 19 baris nol enam sesi | Mengulang pencarian sudut sama | Katalog kredit, penampilan pihak lain, transkripsi lirik, sidik jari audio | 12 naik, 7 ditandai sisa; sidik jari tetap nol dari 46 kueri sesudah kontrol lulus |
| Subtitle teriakan pendek di alas suara keras | Transkrip satu lintasan; segmen kosong dianggap sunyi | Periksa segmen kosong bersuara keras per potongan adegan, dua model | 7 cue terlewat ditemukan |
| Istilah teknis dipaksakan diterjemahkan | Terjemahan harfiah atas kebiasaan praktisi | Pertahankan istilah mapan; uji register pembaca | Dokumen direvisi; pola bahasa baru masuk |
| Visual hitung mundur tidak simetris | Menilai dari kesan | Ukur pusat glif dan garis secara numerik | Versi koreksi dibuat; persetujuan akhir belum tercatat |
| Bahasa agen sulit dimengerti | Kalimat terlalu pendek/kaku; beban nilai ke pemilik | Latihan berkala, ukuran kata/kalimat, keputusan pola oleh agen | Putaran tercatat bersih menurut pemeriksa; belum dinyatakan selesai |
| Simulasi pola kerja tampak lebih ringkas | Menilai dari kasus lama/kesan | Kasus baru tersembunyi, ambang selisih, seri = belum diputuskan | Seri/di bawah ambang; pola tetap bersyarat |
| Antarmuka pengaturan satu-satu | Mendesain per item | Pilihan banyak item, alur dari pemilik, saring/urut | Editor disesuaikan; pilihan akhir menunggu pemilik |

Pelajaran lintas kasus: **ketiadaan hasil bukan bukti ketiadaan benda**, dan **tampilan selesai bukan bukti state selesai**.

Catch-up standar, dari sumber primer bila tersedia: spek Agent Skills tidak berubah format pekan ini — **pakai sekarang** sebagai acuan audit, migrasi massal menunggu persetujuan karena menyentuh nama/pemicu. Spesifikasi MCP aktif dan registry-nya masih bergerak — **uji dulu**: periksa versi spek, status registry, advisory, dan izin alat tiap server baru; label direktori bukan bukti aman. Pola eval agen (nilai trajectory dan state akhir, kasus tersembunyi) — **pakai sekarang**; leaderboard sebagai bukti mutu pekerjaan pemilik — **abaikan**. Memori jangka panjang: riset Desember 2026 (arXiv:2612.06827) menunjukkan masalah utamanya membatalkan turunan lama saat fakta sumber berubah — **uji dulu** pola "fakta berubah, daftar turunan wajib diperiksa"; audit catatan sesi ini menemukan contohnya sendiri berupa angka lama yang belum ikut diperbarui di dokumen turunan. Rincian audit catatan bersifat internal dan tidak masuk arsip publik.

## Apa yang dicatat dari sesi ini

Sembilan temuan eksternal masuk [indeks](../../INDEKS.md) dan data terstrukturnya ada di `temuan.json` di folder ini. Keputusan yang menunggu pemilik hanya satu di depan: pilot normalisasi skill. Dua usulan berikutnya antre tanpa tenggat, dan tidak ada yang dipasang, dibeli, atau didaftarkan sebelum persetujuan itu.
