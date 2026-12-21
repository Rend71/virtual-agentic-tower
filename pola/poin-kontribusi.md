# Poin Kontribusi — Pola Keputusan yang Teruji

21 Desember 2026. Bab ini memuat pola keputusan di balik arsip ini: vonis
adopsi, uji kontras, artefak dulu, indeks pola, dan poin pendukungnya. Nilai
yang ditawarkan bukan kerangka baru, melainkan batas pakai yang dinyatakan
terang: kapan pola dipakai, kapan tidak, dan bukti apa yang menopangnya.

Tidak semua poin harus didukung riset. Rujukan boleh sekadar pembanding
(bd.) atau bacaan latar (read) untuk menunjukkan konteks poin, dan poin
pengalaman boleh berdiri sendiri asal dinyatakan sebagai pengalaman.

Cara membaca label bukti di dokumen ini:

- **[Riset]** = ada sumber yang benar-benar dibaca dari aslinya; catatan kaki menyebut statusnya (peer-reviewed, preprint, buku praktik, blog praktik). Label ini tidak berarti sumbernya mendukung poin kami; hubungannya ditandai terpisah, lihat penanda rujukan di bawah.
- **[Pengalaman]** = berasal dari praktik kami sendiri; bukan klaim riset. Poin pengalaman boleh berdiri tanpa dukungan riset.
- **[Hipotesis]** = masuk akal tetapi belum teruji; tidak boleh ditulis sebagai fakta di repo. Poin hipotesis juga boleh berdiri tanpa dukungan riset, asal dinyatakan sebagai hipotesis.

Penanda hubungan rujukan, ditulis di awal tiap catatan kaki:

- **Mendukung** = temuan sumber sejalan dengan poin dan dipakai sebagai dasarnya.
- **Bd.** (bandingkan; Inggris: *compare*) = sumber memberi konteks atau pembanding. Isinya bisa berbeda, bertentangan, berasal dari domain lain, atau menunjukkan batas poin kami. Rujukan bd. tidak diklaim mendukung, dan pertentangannya dinyatakan apa adanya di teks.
- **Read** = bacaan latar untuk memahami konteks poin. Poin kami tidak bergantung pada sumber ini; ia dicantumkan supaya pembaca bisa menelusuri konteksnya.

Poin yang memang pengalaman atau hipotesis kami sendiri tidak dipaksa mencari dukungan riset. Bila ada konteks yang membantu, cukup diberi bd. atau read; bila tidak ada, poin itu berdiri tanpa rujukan.

Bahasa mengikuti [daftar istilah baku](../GLOSSARY.md): kerangka kalimat Indonesia, istilah komunitas dibiarkan aslinya (open source, file, stars, API key, template, postmortem, benchmark, holdout, hash, stub, sandbox).

---

## Kesimpulan lebih dulu

Sebagian riset mendukung inti pola kita, sebagian menjadi pembanding (bd.) yang menunjukkan batasnya, dan sebagian lagi bacaan latar (read). Dari ketiganya lahir lima perubahan besar agar poin kontribusi lebih baik, lebih compact, dan lebih mudah digunakan:

1. **Vonis Adopsi (A) menjadi dua tingkat.** Template lengkap kalah dipakai; format pendek menang diadopsi, format lengkap menang menjelaskan alasan.[^2] Bawaan ringkas satu kalimat ala Y-statement, lengkap hanya untuk keputusan besar, mahal, berisiko, atau sulit dibalik.[^4]
2. **Ambang selisih tetap pada Uji Kontras (C) diganti.** Tidak ada riset yang mendukung angka universal seperti 10 poin. Penggantinya: selisih praktis minimum yang ditetapkan sebelum uji, selisih berpasangan per kasus beserta interval kepercayaannya, dan jumlah kasus direncanakan dari analisis kuasa.[^12]
3. **Kata "seri" dipecah dua.** Ekuivalen (selisih terbukti lebih kecil dari ambang praktis) adalah keputusan sah: pilih yang lebih murah atau sederhana. Belum meyakinkan (data kurang) hanya boleh diperpanjang sekali sesuai rencana, lalu status quo atau kriteria sekunder yang memutuskan.[^13]
4. **Checklist (D) dan jalur cadangan (E) ditambah syarat kejujuran.** Checklist yang hanya dicentang terbukti bisa tidak mengubah hasil; setiap butir harus menunjuk bukti dan pemeriksa berwenang menahan rilis.[^17][^18] Jalur cadangan wajib mencatat sebab kegagalan bersama, termasuk sumber data kanonis itu sendiri.[^21]
5. **Loop Bahasa (G) diturunkan klaimnya.** Bukti latihan berkala dan umpan balik korektif berasal dari pembelajaran manusia, bukan perbaikan keluaran agen.[^23][^24] Namanya menjadi loop perbaikan keluaran bahasa, wajib audit buta dan kasus uji tersembunyi, tetap urutan terakhir.

Yang tidak berubah: lima jalur vonis, kewajiban menyebut alternatif ditolak, holdout wajib, artefak+hash, postmortem blameless, daftar istilah baku, dan struktur anti-klaim-kosong. Sebagian didukung riset, sebagian pengalaman kami yang berdiri sendiri dengan bd./read sebagai konteks, dengan catatan batas di tiap poin.

---

## Poin kontribusi versi lengkap

Struktur anti-klaim-kosong tiap pola tetap: konteks dan forces yang bertentangan → alternatif yang ditolak → jalur keputusan → ambang pra-uji → hasil termasuk seri/gagal/biaya → artefak+hash → catatan kegagalan → kapan dipakai/tidak → status berjangka + tanggal evaluasi → batas klaim eksplisit.

### Indeks pola ringkas

| Pola | Pakai bila | Jangan pakai bila | Status |
|---|---|---|---|
| A. Vonis Adopsi | Memutuskan alat/skill/API dipakai atau tidak | Keputusan sepele yang tidak perlu dicatat | Terpakai di arsip ini |
| C. Uji Kontras | Dua calon bersaing dan hasilnya menentukan adopsi | Tidak ada kasus baru tersembunyi yang bisa disiapkan | Terpakai, adopsi berjangka |
| B. Artefak Dulu | Hand-off antaragen atau membangun dari sumber | Uraian lisan cukup dan risikonya nol | Terpakai |
| I. Indeks Pola | Pola bertambah dan sulit ditemukan lagi | Pola belum punya bukti artefak+hash dan log kegagalan | Format ditetapkan |
| H. Postmortem kegagalan | Kegagalan nyata dengan tindak lanjut terverifikasi | Belum ada tindak lanjut yang terbukti | Template, studi kasus belum terbit |
| D. Disiplin Bug + Checklist | Bug nyata atau rilis yang bisa merugikan | Checklist hanya dicentang tanpa bukti | Terpakai |
| F. Simulasi kode pihak ketiga | Menilai kode/demo orang lain sebelum adopsi | Kode harus menyentuh data nyata untuk dinilai | Terpakai |
| E. Jalur Cadangan | Fungsi penting tidak boleh berhenti di satu cara | Kedua jalur berbagi sebab kegagalan yang sama | Terpakai, sesudah kasus nyata |
| J. Tata kelola repo | Record keputusan mulai tersebar | Aturan menambah birokrasi tanpa pemakaian berulang | Terpakai |
| G. Loop perbaikan keluaran bahasa | Ada kasus uji tersembunyi dan audit buta | Loop menilai dirinya sendiri | Ditahan, urutan terakhir |
| K. Daftar Istilah Baku | Istilah mulai tidak konsisten antarfile | — | Terpakai, lihat GLOSSARY.md |

### A. Vonis Adopsi lima jalur

Lima jalur dipertahankan: tolak, tanpa integrasi, pakai apa adanya (as-is), modifikasi, tulis ulang clean-room. **[Pengalaman]** Jalur "tolak" dan "tanpa integrasi" adalah keputusan negatif yang jarang dicatat orang, padahal tidak terlihat dari hasil akhir sistem; riset ADR menemukan keputusan non-existence hanya sedikit dicatat dan bagian alternatif serta pendorong keputusan paling sering hilang.[^1] **[Riset]**

Perubahan karena riset — dua tingkat penulisan:

- **Tingkat ringkas (bawaan)**, untuk keputusan kecil dan mudah dibalik, satu kalimat ala Y-statement: "Dalam konteks …, menghadapi …, vonisnya … dan bukan …, untuk mencapai …, dengan menerima kerugian …. Tinjau lagi bila …." Bentuk Y-statement memaksa konteks, pilihan diambil, pilihan diabaikan, kualitas dicapai, dan kerugian diterima dalam satu kalimat.[^4] **[Riset]**
- **Tingkat lengkap**, untuk keputusan besar/mahal/berisiko/sulit dibalik: konteks dan masalah, pendorong keputusan, pilihan dipertimbangkan termasuk alternatif ditolak dan alasannya, hasil vonis, konsekuensi baik-buruk-netral, cara konfirmasi vonis dijalankan, syarat tinjau ulang, status record. **[Riset]**[^3][^4]

Alasan pemadatan: eksperimen terkendali menunjukkan template pendek unggul signifikan dalam kemudahan adopsi, sedangkan template lengkap dipuji karena alasan lebih utuh tetapi terasa menuntut; pilihan berubah menurut skala dan risiko.[^2] Studi repository open source menemukan template tersederhana paling dominan dipakai dan kebanyakan repository hanya punya satu sampai lima record, tanda konsep dicoba lalu berhenti.[^5] Risiko terbesar pola kita bukan keputusan salah, melainkan vonis tidak ditulis sama sekali. **[Riset]**

Pengaman kejujuran: alternatif ditolak boleh dijawab "tidak ada alternatif layak, karena …" agar penulis tidak mengarang alternatif demi mengisi template. **[Hipotesis]** Status record (proposed/accepted/rejected/deprecated/superseded) jangan dicampur jalur vonis: "ditolak" sebagai jalur berarti alat tidak dipakai, "rejected" sebagai status berarti usulan record tidak diterima. **[Pengalaman]** Record lama tidak dihapus; keputusan baru menggantikannya lewat status superseded, nomor tidak dipakai ulang. Bandingkan asal praktiknya pada Nygard.[^3] **Bd.**

Batas klaim: bukti ADR berasal dari tim perangkat lunak dan mahasiswa, bukan agen AI. Penerapannya ke vonis adopsi agen adalah pemindahan masuk akal, belum terbukti langsung. **[Hipotesis]**

### C. Uji Kontras dan Adopsi Berjangka

Inti dipertahankan: dua calon, kasus dan harapan sama, kasus baru tersembunyi wajib, ambang ditetapkan sebelum uji, evaluasi berkala lanjut/ubah/berhenti. **[Pengalaman]** Survei benchmark agen menemukan banyak benchmark tanpa holdout yang memadai, dan holdout harus sebanding tingkat generalitas klaimnya: kasus baru yang hanya variasi permukaan hanya membuktikan generalitas sempit.[^7] **[Riset]** Kasus yang sudah terlihat selama pengembangan bisa menggelembungkan skor belasan poin, lebih besar dari ambang yang selama ini kita pakai.[^10] **[Riset]**

Perubahan karena riset — ambang dan seri:

1. **Ambang tetap diganti tiga angka.** Tetapkan sebelum uji selisih praktis minimum (dipilih dari biaya adopsi, bukan kebiasaan), jumlah kasus, dan aturan berhenti. Laporkan selisih berpasangan per kasus, interval kepercayaan 95%, jumlah kasus, dan biaya kedua calon. Vonis unggul hanya bila interval tidak mencakup nol dan selisih melewati ambang praktis.[^12] **[Riset]** Sebagai pembanding, komunitas benchmark memakai uji berpasangan, bukan ambang poin tetap.[^8] **Bd.**
2. **Seri dipecah dua.** Ekuivalen: interval selisih seluruhnya di dalam ±ambang praktis, putuskan sekarang dengan biaya/kesederhanaan. Belum meyakinkan: data kurang, hanya boleh tambah kasus sekali sesuai rencana, sesudah itu status quo atau kriteria sekunder memutuskan.[^13] **[Riset]** Mempertahankan yang lama adalah hasil sah, juga dalam sumber pola kontras kita.[^9] **[Riset]**
3. **Paket pra-uji, bukan hanya ambang.** Yang ditetapkan di muka: calon, kasus, harapan, metrik utama, jumlah kasus, aturan berhenti, jalan keluar seri. Analisis sesudah melihat hasil dilabeli eksploratori dan tidak mengubah vonis.[^11] **[Riset]**
4. **Biaya masuk perbandingan.** Calon seri dalam akurasi tetapi jauh lebih murah adalah pemenang sah, bukan seri.[^7] **[Riset]**
5. **Harapan harus independen dan diperiksa cacatnya.** Bandingkan: penilai yang sama dengan yang dinilai tidak memberi pemeriksaan independen;[^15] **Bd.** harapan cacat bisa membalik vonis lebih besar dari selisih antarcalon.[^16] **[Riset]** Template menambah baris: klaim generalitas dan yang di-holdout; kesetaraan kesulitan kasus baru diperiksa dengan apa.

Koreksi asal pola, dinyatakan terang: bandingkan kontras pada Harness², yang adalah alat memandu suntingan tanpa verifier, bukan alat memutuskan adopsi. Pola kita lebih ketat dari sumbernya karena menuntut kasus tersembunyi dan harapan yang bisa diperiksa; tuliskan sebagai penguatan, bukan turunan persis.[^9] **Bd.** Harness² masih preprint, belum peer-reviewed.

Batas klaim: jumlah kasus minimum universal tidak ditemukan; angka sekitar seribu soal pada literatur berasal dari asumsi contoh untuk mendeteksi selisih kecil, bukan syarat umum.[^12] Bila kasus terjangkau tidak sanggup mendeteksi selisih yang dipedulikan, nyatakan sebelum uji.

### B. Artefak Dulu

Inti dipertahankan: jangan membangun di atas uraian satu kali baca; hand-off antaragen berupa artefak utuh + hash; stub uji setia semantik runtime. **[Pengalaman]** Reproduktibilitas, yaitu data dan kode tersedia untuk dijalankan ulang pihak lain, adalah standar minimum menilai klaim bila replikasi penuh tidak mungkin.[^14] **[Riset]**

Perubahan karena riset — dibuat bertingkat agar mudah dipakai:

- Tingkat 1: artefak utuh.
- Tingkat 2: artefak + hash yang diverifikasi penerima.
- Tingkat 3: artefak + hash + kode, data, dan lingkungan untuk menjalankan ulang. Kapsul reproduksi yang baik memang berisi kode, data, README, dan definisi lingkungan, bukan hanya file hasil.[^6] **[Riset]**

Hash dinyatakan jujur sebagai mekanisme integritas hasil inferensi rekayasa; tidak ditemukan riset primer yang menguji hash sebagai praktik hand-off antaragen. **[Hipotesis]** Untuk stub: urutan kesetiaan implementasi asli, lalu fake, terakhir stub/mock; stub yang lebih longgar dari runtime asli adalah sumber kegagalan klasik.[^19] **[Riset, buku praktik]** Pelunakan yang membuat pola mudah dipakai: kesetiaan dituntut pada perilaku yang menjadi tumpuan kesimpulan uji; perilaku yang sengaja tidak ditiru dicatat sebagai batas kesimpulan, dan kesesuaian stub diuji kontrak. **[Riset]**[^19]

### I. Indeks Pola kapan dipakai dan tidak dipakai

Setiap pola cukup memuat: nama, konteks, masalah dan forces bertentangan, solusi, konsekuensi, kapan dipakai, kapan tidak dipakai, bukti atau known uses, pola terkait, status dan syarat tinjau ulang. Indeks utama berupa tabel yang dapat disaring menurut masalah, konteks, dan status; kolom terpenting "pakai bila" dan "jangan pakai bila". Praktisi ADR meminta tag dan penyaringan lintas record karena record tersebar sulit ditemukan.[^20] **[Riset]** Gerbang bukti tetap: pola tanpa artefak+hash dan log kegagalan berstatus hipotetis, tidak masuk indeks. **[Pengalaman]**

Jangan menyalin template pola tiga belas bagian; itu bertentangan dengan bukti beban dokumentasi.[^2][^5] **[Riset]** Teks penuh buku pola klasik tidak terjangkau dalam penyelidikan ini, jadi repo tidak mengklaim rincian template atas nama penulisnya; yang aman ialah format konteks–masalah–solusi–konsekuensi sejalan tradisi pola; bandingkan jembatan primer yang benar-benar terbaca.[^3] **Bd.**

### H. Studi kasus kegagalan format postmortem

Format dipertahankan, bahasa diperbaiki karena riset: pakai **penyebab penyumbang**, bukan satu akar masalah tunggal dan bukan nama pelaku. Postmortem blameless mencari cerita kedua: mengapa tindakan itu tampak masuk akal saat itu, bukan berhenti pada "lebih hati-hati".[^21b] **[Riset, blog praktik]** Pemicu postmortem ditetapkan sebelum insiden, action item mempunyai jenis, pemilik, dan status, dan postmortem yang tidak direview dianggap belum selesai.[^22] **[Riset, buku praktik]**

Template compact: judul, tanggal, status, pemicu; ringkasan; dampak; timeline; trigger; apa yang dilihat, diharapkan, dan diasumsikan agen (instruksi diterima, konteks tersedia, alat dipanggil, keluaran alat, batas diketahui, titik seharusnya berhenti); mengapa tindakan tampak masuk akal; penyebab penyumbang pada sistem, instruksi, alat, proses; resolution dan detection; what went well, what went wrong, where we got lucky; action items berjenis dan berpemilik; pola yang diubah atau dibantah; hasil review. Tanpa tindak lanjut terverifikasi, studi kasus tidak terbit. **[Pengalaman]** Blameless tidak berarti tanpa akuntabilitas: pemilik tindak lanjut tetap wajib. **[Riset]**[^21b]

### D. Disiplin Bug dan Checklist Pra-Rilis

Urutan reproduksi→selidiki→perbaiki→uji ulang kasus gagal yang sama dipertahankan; kasus gagal disimpan sebagai uji regresi bila memungkinkan, dan kasus berisi beberapa bug dipisah agar lulus tidak menyembunyikan bug lain. Analisis bug-reproducing tests pada sistem nyata mendukung urutan ini secara sempit tetapi langsung.[^25] **[Riset]**

Perubahan karena riset — checklist tidak diklaim bekerja sendiri. Bandingkan bukti checklist keselamatan: hasil terkuat berasal dari paket intervensi, bukan daftar centang berdiri sendiri;[^17] penerapan besar di satu wilayah tidak berkaitan dengan penurunan hasil yang signifikan;[^18] meta-analisis menemukan kaitan hasil lebih baik dengan heterogenitas sangat tinggi.[^26] Ketiganya **bd.**, bukan dukungan bahwa checklist kami bekerja. Kepatuhan yang dilaporkan juga jauh lebih tinggi daripada kelengkapan pelaksanaan sebenarnya.[^27] **[Riset]** Karena itu: setiap butir checklist menunjuk bukti yang dapat diperiksa, butir belum diperiksa ditulis belum terverifikasi, pemeriksa berwenang menahan rilis, dan butir dibedakan penghenti rilis lawan pengingat. Checklist yang hanya dicentang tanpa bukti dihitung belum selesai. **[Pengalaman, diperkuat riset]**

Larangan angka keyakinan buatan dipertahankan dengan alasan lebih padat: masalahnya bukan angka, melainkan angka yang tidak diukur terhadap hasil nyata. Bandingkan: confidence model kadang terkalibrasi, bergantung model, cara bertanya, dan tugas.[^28] **Bd.** Angka hanya layak bila cara memperolehnya jelas dan kalibrasinya pernah diuji pada tugas sejenis.

### F. Simulasi Kode Pihak Ketiga di dummy aman

Dipertahankan dan dibuat daftar periksa compact: lingkungan terisolasi sekali pakai per tugas (VM/container), tanpa data nyata dan kredensial, jaringan mati atau daftar putih termasuk menutup sumber jawaban, batas CPU/memori/waktu, penilai terpisah dari yang dinilai, lingkungan direset dan dibuang, hanya artefak hasil yang keluar dan diperiksa sebelum dipercaya. Benchmark reproduktibilitas agen sendiri menjalankan tiap tugas di mesin virtual terisolasi, mereset lingkungan, dan menilai di mesin terpisah.[^6] **[Riset]** Sebagai bacaan latar, virtualisasi ringan memberi batas isolasi kelas VM dengan biaya jauh lebih rendah, jadi isolasi kuat tidak harus mahal.[^29] **Read.** Lisensi menentukan boleh salin atau wajib tulis ulang clean-room. **[Pengalaman]**

### E. Prinsip Jalur Cadangan

Dipertahankan dengan peringatan baru yang wajib disebut: sebab kegagalan bersama. Dua puluh tujuh versi program yang dibuat independen dari spesifikasi sama ternyata gagal bersama jauh lebih sering daripada perkiraan independensi.[^30] **[Riset]** Bandingkan literatur reliability: common-cause failure dimodelkan sebagai batas bawah risiko yang tidak hilang dengan menambah saluran serupa.[^31] **Bd.**, lewat tinjauan.

Rumusan compact: fungsi penting mempunyai lebih dari satu cara yang benar-benar bekerja dan berkala diuji, dengan satu sumber data kanonis agar hasil tidak menyimpang. Jalur cadangan tidak dianggap independen hanya karena berbeda: sebab bersama, termasuk sumber kanonis itu sendiri, dicatat dan diuji; cara membaca atau memulihkan sumber kanonis disiapkan dan diuji. Bila kedua jalur berbagi sebab sama, batas itu dinyatakan terang. **[Pengalaman, dikoreksi riset]** Poin ini tetap sesudah ada kasus nyata yang bisa dibuka anonim.

### J. Tata kelola repo

Aturan minimum yang didukung riset: satu keputusan penting satu file; nomor berurutan tidak dipakai ulang; record lama tidak dihapus, diganti lewat superseded;[^3] template ringkas bawaan, lengkap untuk dampak besar;[^2] contoh terisi tiap jenis record; indeks pusat dan tag baku;[^20] checklist review untuk alternatif, pendorong, konsekuensi buruk, tindak lanjut; pemicu pencatatan dan pemicu postmortem ditetapkan sebelum kejadian;[^22] pemeriksaan berkala mencari pola berulang dari postmortem dan vonis. Musuh utama bukan kekurangan kolom, melainkan berhenti di tengah jalan; keberhasilan terlihat dari pemakaian berulang, bukan banyaknya aturan.[^5] **[Riset]** Pemeriksaan otomatis ringan boleh menandai placeholder dan bagian kosong, jangan sampai menjadi birokrasi yang membuat orang berhenti menulis. **[Hipotesis]**

### G. Loop Perbaikan Keluaran Bahasa (urutan terakhir)

Nama dan klaim diturunkan. Bandingkan: latihan yang disebar mengalahkan latihan padat untuk ingatan verbal manusia;[^23] umpan balik korektif berpengaruh pada pembelajaran bahasa manusia, terutama prompts yang mendorong perbaikan sendiri.[^24] **Bd.** Tetapi subjeknya manusia; dalam loop agen yang berubah adalah instruksi, contoh, daftar pola, dan cara menilai, bukan bobot model. Jadi istilahnya loop perbaikan keluaran bahasa, bukan klaim model belajar permanen. **[Pengalaman]**

Pemilik bukan pengendali harian dipertahankan, tetapi loop tidak boleh menilai dirinya sendiri: automation bias menimbulkan kesalahan melewatkan dan mengikuti saran salah, pada pemula maupun ahli, dan tidak dicegah hanya dengan instruksi teliti.[^32][^33] **[Riset]** Syarat terbit: kasus uji baru tersembunyi, sampel penilaian buta, ukuran per situasi terikat tujuan nyata (pembaca paham, fakta tidak berubah, ragam sesuai, istilah konsisten), dan data ukur yang bisa dibuka anonim. Tanpa itu, poin ini klaim kosong dan tetap ditahan.

### K. Daftar Istilah Baku

Dipertahankan, dikerjakan awal karena murah dan kepatuhannya bisa dicek mekanis. Istilah teknik Inggris–Indonesia sering mempunyai beberapa padanan sehingga glosarium baku diserukan peneliti;[^34] konsistensi istilah dapat diukur dari sebaran varian, bukan dinyatakan dari niat.[^35] **[Riset]** Sebagai bacaan latar, pemakaian istilah Inggris dalam kerangka Indonesia adalah praktik nyata, tetapi alasan kuatnya ketiadaan padanan sejelas itu dan kebiasaan komunitas pembaca, bukan prestise.[^36] **Read.** Bandingkan pula: plain language membantu pemahaman, tidak menjamin tindakan benar.[^37] **Bd.**

Rumusan compact: kerangka penjelasan bahasa Indonesia yang jelas; istilah komunitas mapan dibiarkan aslinya (open source, file, stars, API key, template, postmortem, benchmark) dan dicatat dalam daftar istilah baku beserta konteks, varian dihindari, dan pengecualian. Konsistensi diperiksa dari sebaran varian pada dokumen. Jangan klaim daftar istilah menaikkan kepercayaan pembaca; itu belum terverifikasi. **[Hipotesis]** Field schema "bintang" dipertahankan supaya data lama tidak putus, dengan "stars" sebagai alias tampilan dan masa transisi bila kelak dimigrasi; lihat catatan alias di AGENTS.md.

---

## Apa yang berubah, apa yang tetap

Berubah karena riset: A dua tingkat; C ambang tetap diganti dan seri dipecah dua; B bertingkat dan hash dilabeli inferensi; H bahasa penyebab penyumbang; D checklist wajib bukti dan kewenangan menahan; E peringatan sebab bersama; G nama dan klaim diturunkan plus audit buta; K audit varian istilah; I/J mengutamakan keterlihatan dan pemicu pencatatan.

Tetap: lima jalur vonis, alternatif ditolak wajib, holdout wajib, artefak+hash, postmortem blameless, daftar istilah, struktur anti-klaim-kosong, urutan terbit, dan semua batas anonimisasi.

Pertentangan yang dinyatakan terang: template lengkap yang selama ini kita bayangkan kalah dipakai menurut riset; ambang 10 poin tidak punya dasar universal; checklist bisa gagal; jalur cadangan bisa gagal bersama; bukti loop bahasa bukan bukti agen. Kelimanya mengubah tulisan kita, bukan ditutupi.

## Batas penyelidikan

Delapan sumber awal Senat kini dibaca lebih dalam dari aslinya, ditambah riset primer pendukung. Yang masih preprint: Miccio dkk., Nogueira dkk., Siegel dkk. (CORE-Bench), Xu dkk. (Harness²), Haimes dkk., Miller. Laporan teknis bukan peer-reviewed: SWE-bench Verified. Buku/blog praktik: Nygard, Allspaw, Google SRE Book, Software Engineering at Google, Gawande. Teks penuh yang tidak dibuka: Nosek dkk. dan Agache dkk. (abstrak resmi saja), Fleming dan Hannaman asli (lewat tinjauan), Alexander dan Gamma (tidak terjangkau, tidak dikutip rinci). Belum ada bukti langsung format ini berhasil untuk agen AI, menaikkan kepercayaan pembaca, atau diadopsi komunitas; repo saat ini nol stars/fork/issue/PR, jadi klaim dampak belum punya dasar.

---

## Catatan kaki

[^1]: **Mendukung** — Miccio, Tommasel & Diaz-Pace (2026), "A Text Mining and Classification Approach for Analyzing Architecture Decision Records", arXiv:2609.07375. Preprint; teks penuh HTML dibaca. Dataset 4.316 ADR dari 547 proyek; alternatif dan pendorong paling sering hilang; keputusan non-existence sedikit. Batasan: ADR Markdown Inggris 2013–2020, klasifikasi LLM sepakat 46–66% dengan manusia, kelengkapan dinilai memakai bagian MADR.
[^2]: **Mendukung** — Nogueira, Silva & Conte (2026), "One Size Fits All? An Empirical Comparison of ADR Templates regarding Comprehension, Usability, and Ease of Adoption", arXiv:2604.27333. Preprint makalah EASE 2026; teks penuh dibaca. Template pendek unggul signifikan kemudahan adopsi pada 33 mahasiswa; template lengkap lebih menjelaskan alasan tetapi terasa menuntut.
[^3]: **Bd.** — Nygard (2011), "Documenting Architecture Decisions", cognitect.com. Blog praktik, CC0; teks penuh dibaca. Record pendek satu keputusan, status superseded, konsekuensi jujur. Template aslinya tidak punya bagian alternatif; kewajiban alternatif bukan warisan Nygard.
[^4]: **Mendukung** — Kopp, Armbruster & Zimmermann (2018), "Markdown Architectural Decision Records: Format and Tool Support", CEUR-WS Vol-2072; dan template MADR resmi adr.github.io/madr. Makalah workshop dan dokumentasi template; teks penuh dibaca. Y-statement memuat pilihan diabaikan dan kerugian diterima; MADR menyediakan bentuk minimal sampai penuh.
[^5]: **Mendukung** — Buchgeher dkk. (2023), "Using Architecture Decision Records in Open Source Projects", IEEE Access 11, DOI 10.1109/ACCESS.2023.3287654. Peer-reviewed; abstrak dan hasil utama dibaca. 921 repository, kebanyakan satu sampai lima ADR, template tersederhana dominan.
[^6]: **Mendukung** — Siegel dkk. (2024), "CORE-Bench: Fostering the Credibility of Published Research Through a Computational Reproducibility Agent Benchmark", arXiv:2409.11363. Preprint; teks penuh dibaca. 270 tugas, VM terisolasi per tugas, reset lingkungan, penilai terpisah, kapsul kode+data+lingkungan.
[^7]: **Mendukung** — Kapoor, Stroebl, Siegel, Nadgir & Narayanan (2025), "AI Agents That Matter", Transactions on Machine Learning Research, arXiv:2407.01502. Peer-reviewed; teks penuh dibaca. Holdout sering tidak ada atau tidak sebanding klaim generalitas; biaya wajib masuk perbandingan; baseline sederhana bisa menyamai agen kompleks.
[^8]: **Bd.** — Chen dkk. (2026), "BrowseComp-Plus: A Fair and Disentangled Evaluation Benchmark for Deep Search Agents", ACL 2026, DOI 10.18653/v1/2026.acl-long.1023. Peer-reviewed; PDF resmi dibaca sebagian besar. Korpus tetap terverifikasi manusia, lingkungan dibekukan, uji signifikansi berpasangan McNemar.
[^9]: **Bd.** — Xu dkk. (2026), "Harness²: Recursive Agent Harnessing for an Open World", arXiv:2610.14224. Preprint; teks penuh dibaca. Kontras memandu suntingan tanpa verifier, mempertahankan yang lama hasil sah, penulis mengakui sinyal kontras tidak menjamin kebenaran dan perpindahan ke tugas lain.
[^10]: **Mendukung** — Haimes dkk. (2024), "Benchmark Inflation: Revealing LLM Performance Gaps Using Retro-Holdouts", arXiv:2410.09247. Preprint; abstrak dan metode dibaca. Skor kasus terlihat bisa terinflasi hingga 16 poin persentase lawan retro-holdout setara.
[^11]: **Mendukung** — Nosek, Ebersole, DeHaven & Mellor (2018), "The preregistration revolution", PNAS 115(11), DOI 10.1073/pnas.1708274114. Peer-reviewed; abstrak resmi dibaca, teks penuh tidak dibuka. Tetapkan rencana sebelum melihat hasil; bedakan prediksi dan postdiksi.
[^12]: **Mendukung** — Miller (2024), "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations", arXiv:2411.00640. Preprint; teks penuh dibaca. Selisih berpasangan, standard error, analisis kuasa; ambang poin tetap tidak bermakna tanpa jumlah kasus dan korelasi.
[^13]: **Mendukung** — Lakens (2017), "Equivalence Tests: A Practical Primer for t Tests, Correlations, and Meta-Analyses", Social Psychological and Personality Science 8(4), DOI 10.1177/1948550617697177. Peer-reviewed; teks terbuka dibaca. Ekuivalen berbeda dari tidak signifikan; batas ekuivalensi dari selisih terkecil yang berarti.
[^14]: **Mendukung** — Peng (2011), "Reproducible Research in Computational Science", Science 334(6060), DOI 10.1126/science.1213847. Peer-reviewed; manuskrip terbuka penuh dibaca. Reproduktibilitas standar minimum; spektrum bergantung yang dibagikan; hash tidak dibahas.
[^15]: **Bd.** — Madaan dkk. (2023), "Self-Refine: Iterative Refinement with Self-Feedback", NeurIPS 2023, arXiv:2303.17651; dan Shinn dkk. (2023), "Reflexion", NeurIPS 2023, arXiv:2303.11366. Peer-reviewed; teks dibaca. Penilai sama dengan yang dinilai tidak memberi pemeriksaan independen; kualitas keputusan dibatasi kualitas evaluator.
[^16]: **Mendukung** — Chowdhury dkk. (2024, diperbarui 2025), "Introducing SWE-bench Verified", laporan teknis resmi. Bukan peer-reviewed; halaman resmi dibaca. 68,3% sampel tersaring karena deskripsi atau test cacat; skor model sama berubah besar pada subset terverifikasi.
[^17]: **Bd.** — Pronovost dkk. (2006), "An Intervention to Decrease Catheter-Related Bloodstream Infections in the ICU", NEJM 355(26), DOI 10.1056/NEJMoa061115. Peer-reviewed; abstrak dan hasil dibaca. Paket intervensi, bukan checklist berdiri sendiri; desain sebelum–sesudah tanpa kontrol bersamaan.
[^18]: **Bd.** — Urbach dkk. (2014), "Introduction of Surgical Safety Checklists in Ontario, Canada", NEJM 370(11), DOI 10.1056/NEJMsa1308261. Peer-reviewed; abstrak dan pembahasan dibaca. Penerapan checklist tidak berkaitan penurunan kematian/komplikasi signifikan. Bukti lawan wajib disebut.
[^19]: **Mendukung** — Winters, Manshreck & Wright (eds.) (2020), Software Engineering at Google, Bab 13 "Test Doubles". Buku praktik; bab terbuka dibaca. Fidelity test double, urutan implementasi asli, fake, stub/mock; stub menyimpang diam-diam.
[^20]: **Mendukung** — Ahmeti, Linder, Groner & Wohlrab (2024), "Architecture Decision Records in Practice: An Action Research Study", ECSA 2024, DOI 10.1007/978-3-031-70797-1_22. Peer-reviewed; teks penuh versi penulis dibaca. Praktisi meminta Considered Options dan Tags; pedoman prioritas dan tempat simpan menentukan kegunaan. Satu perusahaan, dua tim, tiga bulan.
[^21]: **Mendukung** — Knight & Leveson (1986), "An Experimental Evaluation of the Assumption of Independence in Multiversion Programming", IEEE TSE SE-12(1), DOI 10.1109/TSE.1986.6312924. Peer-reviewed; abstrak dan teks terjangkau dibaca. 27 versi independen gagal bersama jauh melebihi perkiraan independensi.
[^21b]: **Mendukung** — Allspaw (2012), "Blameless PostMortems and a Just Culture", etsy.com/codeascraft. Blog praktik; teks penuh dibaca. Cerita pertama lawan cerita kedua; blameless bukan tanpa akuntabilitas.
[^22]: **Mendukung** — Google SRE Book, Bab 15 "Postmortem Culture: Learning from Failure" dan contoh postmortem, sre.google. Buku praktik; teks penuh dibaca. Pemicu ditetapkan di muka, review formal, metadata, action item berpemilik. Contohnya buatan untuk buku.
[^23]: **Bd.** — Cepeda dkk. (2006), "Distributed Practice in Verbal Recall Tasks: A Review and Quantitative Synthesis", Psychological Bulletin 132(3), DOI 10.1037/0033-2909.132.3.354. Peer-reviewed; abstrak dan awal teks dibaca. Latihan disebar mengalahkan padat untuk ingatan verbal manusia; bukan bukti agen.
[^24]: **Bd.** — Lyster & Saito (2010), "Oral Feedback in Classroom SLA: A Meta-Analysis", Studies in Second Language Acquisition 32, DOI 10.1017/S0272263109990520; Li (2010), "The Effectiveness of Corrective Feedback in SLA: A Meta-Analysis", Language Learning 60(2). Peer-reviewed; abstrak resmi dibaca. Umpan balik korektif berpengaruh sedang dan bertahan pada manusia; keberatan Truscott dicatat soal pengertian efektif.
[^25]: **Mendukung** — Hora & Fraser (2026), "Understanding Bug-Reproducing Tests: A First Empirical Study", DOI 10.1145/3793654.3793752, versi arXiv:2602.02965. Makalah konferensi; abstrak dan hasil dibaca. 642 test dari 15 sistem Python; sebagian bug perlu beberapa test.
[^26]: **Bd.** — Abbott dkk. (2018), "The Surgical Safety Checklist and Patient Outcomes after Surgery", British Journal of Anaesthesia 120(1), DOI 10.1016/j.bja.2017.08.002. Peer-reviewed; abstrak dan teks terjangkau dibaca. Meta-analisis 11 studi, heterogenitas I² 87–89%.
[^27]: **Mendukung** — Habtie dkk. (2025), "Beyond Compliance: Examining the Completeness and Determinants of WHO Surgical Safety Checklist", BMC Health Services Research 25, PubMed 40186199. Peer-reviewed; abstrak dibaca. Kepatuhan 73%, kelengkapan pelaksanaan 51%.
[^28]: **Bd.** — Tian dkk. (2023), "Just Ask for Calibration", EMNLP 2023, DOI 10.18653/v1/2023.emnlp-main.330. Peer-reviewed; abstrak resmi dibaca. Confidence terucap kadang lebih terkalibrasi, bergantung model dan tugas.
[^29]: **Read** — Agache dkk. (2020), "Firecracker: Lightweight Virtualization for Serverless Applications", NSDI 2020. Peer-reviewed; abstrak resmi USENIX dibaca, teks penuh tidak dibuka. Isolasi kelas VM dengan overhead rendah.
[^30]: **Mendukung** — Lihat catatan kaki 21 (Knight & Leveson 1986).
[^31]: **Bd.** — Fleming & Hannaman (1976), model beta-factor common-cause failure, sebagaimana dikutip tinjauan sistematis model beta-factor (2023). Teks asli tidak terjangkau; yang dibaca tinjauannya. Bagian kegagalan bersama memberi batas bawah risiko.
[^32]: **Mendukung** — Goddard, Roudsari & Wyatt (2012), "Automation Bias: A Systematic Review of Frequency, Effect Mediators, and Mitigators", JAMIA 19(1), DOI 10.1136/amiajnl-2011-000089. Peer-reviewed; abstrak PubMed dibaca.
[^33]: **Mendukung** — Parasuraman & Manzey (2010), "Complacency and Bias in Human Use of Automation", Human Factors 52(3), DOI 10.1177/0018720810376055. Peer-reviewed; abstrak PubMed dibaca. Bias terjadi pemula dan ahli, tidak dicegah instruksi saja.
[^34]: **Mendukung** — Farahsani & Harmanto (2026), "Translating Mechanical Engineering Terminology from English into Indonesian", Loquēla 4(1), DOI 10.61276/loqula.v4i1.86. Peer-reviewed; teks penuh dibaca. 100 istilah, beberapa padanan, seruan glosarium baku.
[^35]: **Mendukung** — Itagaki, Aikawa & He (2007), "Automatic Validation of Terminology Translation Consistency with Statistical Method", MT Summit XI. Makalah konferensi; teks penuh dibaca. Indeks konsistensi istilah dari sebaran varian pada korpus 300.000 kalimat.
[^36]: **Read** — Sakulpimolrat & Nababan, "Analisis Campur Kode dan Alih Kode pada Akun Instagram 'OVERHEARDJKT'", jurnal.uns.ac.id. Artikel jurnal, tahun tidak terbaca jelas pada PDF; abstrak dan awal dibaca. Campur kode nyata; alasan kuat ketiadaan padanan dan efisiensi, bukan prestise.
[^37]: **Bd.** — Dunnett dkk. (2025), "Effectiveness and Acceptability of Interventions to Improve Readability of Patient Healthcare Materials", PubMed 40944971. Tinjauan sistematis peer-reviewed; abstrak dibaca. Bahasa sederhana membantu pemahaman, bukti perilaku campuran.
