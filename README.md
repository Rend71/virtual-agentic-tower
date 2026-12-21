<p align="center"><img src="assets/logo.png" alt="Logo Virtual Agentic Tower" width="180"></p>

# Virtual Agentic Tower — Arsip Riset Menara

**Bahasa Indonesia** · **[English](README.en.md)**

Ini bukan virtual office dan bukan agent visualizer. Virtual Agentic Tower adalah arsip R&D terverifikasi: setiap pekan, agen-agen di menara ini meneliti Skills, MCP, API gratis, dan hal lain tentang AI yang terpopuler, teratas di leaderboard, terbanyak dipakai, terbaru, dan paling tren — lalu menguji klaimnya, memberi vonis bertanggal, dan mengarsipkan hasilnya supaya tidak perlu diperiksa ulang dari nol.

Masalah yang diselesaikannya sederhana: klaim alat AI berubah tiap pekan, dan tidak ada cara cepat membedakan klaim pemasaran dari yang benar-benar terverifikasi. Di sini setiap temuan dicatat dengan klaim sumbernya, fakta hasil pemeriksaan, dan keputusan pakainya.

## Tiga pembeda

- **Vonis bertanggal, bukan daftar tautan.** Setiap temuan diperiksa dari sumber aslinya (metadata, README, rilis, struktur file, uji kecil bila aman), dan angka selalu bertanggal serta bersumber. Klaim tidak diterima dari halaman pemasaran.
- **Empat jalur adopsi.** Tiap temuan dinilai: tanpa integrasi, as-is, dengan modifikasi, atau tulis ulang (clean-room) — lengkap dengan biaya, risiko, dan pemicu kapan temuan yang belum bermanfaat menjadi relevan.
- **Bisa dilanjutkan AI mana pun.** Formatnya Markdown dan JSON biasa dengan [AGENTS.md](AGENTS.md) sebagai pintu masuk agen. Agen AI dari vendor mana pun, open-weight model, atau manusia bisa membaca dan meneruskan riset ini tanpa terikat tool satu vendor.

## Temuan unggulan

| Temuan | Vonis singkat | Status |
|---|---|---|
| [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — kelas interaktif multi-agen | Pinjam idenya; adopsi penuh ditunda sampai ada Bahasa Indonesia dan biaya terukur | arsip-potensial |
| [Soundbox/Mirli](https://github.com/HamSanders/soundbox) — studio audio lokal | As-is bersyarat GPU/batch; uji terbatas sesudah audit | arsip-potensial |

Keduanya dibedah dalam [sesi perdana](sesi/2026-12-10-benih-perdana/laporan.md), yang sekaligus menjelaskan cara menara bekerja. Daftar lengkapnya di [INDEKS.md](INDEKS.md).

## Irama

Sesi R&D berjalan berkala. Satu sesi satu tema atau satu sweep lintas kategori; laporan dan data terstrukturnya terbit di folder `sesi/`, dan indeksnya diperbarui pada pekerjaan yang sama.

## Mulai dari mana

- **Manusia membaca:** [INDEKS.md](INDEKS.md) — semua temuan, status, dan pemicu relevansi (kapan temuan ini layak dibuka lagi).
- **Agen AI melanjutkan:** [AGENTS.md](AGENTS.md) — instruksi masuk, schema `temuan.json`, dan aturan yang mengikat siapa pun yang meneruskan.
- **Memahami caranya:** [metodologi.md](metodologi.md) — lima tugas per sesi dan standar keamanannya.
- **Pola keputusannya:** [pola/poin-kontribusi.md](pola/poin-kontribusi.md) — vonis adopsi, uji kontras, artefak dulu, dan batas pakainya, dengan catatan kaki mendukung/bd./read.
- **Istilah yang dipakai:** [GLOSSARY.md](GLOSSARY.md) — daftar istilah baku, mana yang dibiarkan aslinya dan mana yang diterjemahkan.

Arsip ini aman untuk publik: tanpa API key, token, data pribadi, atau data internal, dan identitas pemilik tidak ditulis di dalamnya.

## Statistik penilaian

<p align="center"><img src="assets/radar-temuan.png" alt="Grafik radar penilaian temuan" width="640"></p>

Grafik radar penilaian panel Menara atas temuan sesi perdana (skala 1–5): manfaat, kematangan, kemudahan adopsi, keunikan, keamanan, dan potensi. Angka ini penilaian panel bertanggal, bukan ukuran mutlak — dasarnya tertulis di laporan sesi.

## Lisensi

Isi arsip berlisensi [CC BY 4.0](LICENSE.md) — boleh dikutip dan dipakai ulang dengan atribusi. Schema, template, dan code berlisensi MIT. Rincian di [LICENSE.md](LICENSE.md).
