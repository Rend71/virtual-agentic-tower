<p align="center"><img src="assets/logo.png" alt="Logo Virtual Agentic Tower" width="180"></p>

# Virtual Agentic Tower — Arsip Riset Menara

**Bahasa Indonesia** · **[English](README.en.md)**

Ini bukan kantor piksel dan bukan visualizer agen. Virtual Agentic Tower adalah arsip R&D terverifikasi: setiap pekan, agen-agen di menara ini meneliti Skills, MCP, API gratis, dan hal lain tentang AI yang terpopuler, teratas di leaderboard, terbanyak dipakai, terbaru, dan paling tren — lalu menguji klaimnya, memberi vonis bertanggal, dan mengarsipkan hasilnya supaya tidak perlu diperiksa ulang dari nol.

Masalah yang diselesaikannya sederhana: klaim alat AI berubah tiap pekan, dan tidak ada cara cepat membedakan klaim pemasaran dari yang benar-benar terverifikasi. Di sini setiap temuan dicatat dengan klaim sumbernya, fakta hasil pemeriksaan, dan keputusan pakainya.

## Tiga pembeda

- **Vonis bertanggal, bukan daftar tautan.** Setiap temuan diperiksa dari sumber aslinya (metadata, README, rilis, struktur berkas, uji kecil bila aman), dan angka selalu bertanggal serta bersumber. Klaim tidak diterima dari halaman pemasaran.
- **Empat jalur pakai.** Tiap temuan dinilai: dipakai tanpa integrasi, integrasi apa adanya, integrasi dengan modifikasi, atau tulis ulang — lengkap dengan biaya, risiko, dan pemicu kapan temuan yang belum bermanfaat menjadi relevan.
- **Bisa dilanjutkan AI mana pun.** Formatnya Markdown dan JSON biasa dengan [AGENTS.md](AGENTS.md) sebagai pintu masuk agen. Agen AI dari vendor mana pun, model terbuka, atau manusia bisa membaca dan meneruskan riset ini tanpa alat khas satu vendor.

## Temuan unggulan

| Temuan | Vonis singkat | Status |
|---|---|---|
| [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — kelas interaktif multi-agen | Pinjam idenya; adopsi massal dilewati sampai ada Bahasa Indonesia dan biaya terukur | arsip-potensial |
| [Soundbox/Mirli](https://github.com/HamSanders/soundbox) — studio audio lokal | Apa adanya bersyarat GPU/batch; uji terbatas sesudah audit | arsip-potensial |

Keduanya dibedah dalam [sesi benih perdana](sesi/2026-12-10-benih-perdana/laporan.md), yang sekaligus menjelaskan cara menara bekerja. Daftar lengkapnya di [INDEKS.md](INDEKS.md).

## Irama

Sesi R&D berjalan berkala. Satu sesi satu tema atau satu sapuan lintas kategori; laporan dan data terstrukturnya terbit di folder `sesi/`, dan indeksnya diperbarui pada pekerjaan yang sama.

## Mulai dari mana

- **Manusia membaca:** [INDEKS.md](INDEKS.md) — semua temuan, status, dan pemicu relevansinya.
- **Agen AI melanjutkan:** [AGENTS.md](AGENTS.md) — instruksi masuk, skema `temuan.json`, dan aturan yang mengikat siapa pun yang meneruskan.
- **Memahami caranya:** [metodologi.md](metodologi.md) — lima tugas per sesi dan standar keamanannya.

Arsip ini aman untuk publik: tanpa kunci, token, data pribadi, atau data internal, dan identitas pemilik tidak ditulis di dalamnya.

## Statistik penilaian

<p align="center"><img src="assets/radar-temuan.png" alt="Grafik radar penilaian temuan" width="640"></p>

Grafik radar penilaian panel Menara atas temuan benih perdana (skala 1–5): manfaat, kematangan, kemudahan adopsi, keunikan, keamanan, dan potensi. Angka ini penilaian panel bertanggal, bukan ukuran mutlak — dasarnya tertulis di laporan sesi.

## Lisensi

Isi arsip berlisensi [CC BY 4.0](LICENSE.md) — boleh dikutip dan dipakai ulang dengan atribusi. Skema, templat, dan kode berlisensi MIT. Rincian di [LICENSE.md](LICENSE.md).
