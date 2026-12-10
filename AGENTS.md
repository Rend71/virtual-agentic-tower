# AGENTS.md — Virtual Agentic Tower

Instruksi untuk agen AI mana pun, atau manusia, yang masuk ke repo ini. Repo ini tidak terikat satu vendor AI.

## Apa repo ini

Arsip penelitian dan pengembangan berkala tentang Skills, MCP, API gratis, dan hal lain tentang AI: yang terpopuler, teratas di leaderboard, terbanyak dipakai, terbaru, dan paling tren — diuji, disimulasikan, dinilai jalur pakainya, lalu diarsipkan. Bahasa utama arsip: Bahasa Indonesia.

## Cara membaca

1. `README.md` — peta repo.
2. `INDEKS.md` — semua temuan, status, dan pemicu relevansinya.
3. `metodologi.md` — cara riset dijalankan; ikuti ini bila melanjutkan sesi.
4. `sesi/YYYY-MM-DD-<tema>/laporan.md` — laporan per sesi untuk manusia.
5. `sesi/YYYY-MM-DD-<tema>/temuan.json` — data terstruktur per sesi untuk mesin.

## Skema temuan.json

Array objek, satu per temuan:

```json
{
  "nama": "string",
  "url": "string",
  "kategori": "skill | mcp | api-gratis | model | alat | konsep | lainnya",
  "tanggal_diperiksa": "YYYY-MM-DD",
  "metrik": { "bintang": 0, "fork": 0, "catatan": "string, selalu bertanggal" },
  "klaim": "string — klaim sumbernya",
  "fakta": "string — hasil pemeriksaan, bedakan terverifikasi/dari dokumen/belum terverifikasi",
  "status": "usulan | arsip-potensial | ditolak | terpasang",
  "jalur_pakai": "tanpa-integrasi | as-is | modifikasi | tulis-ulang",
  "pemicu_relevansi": "string — kapan temuan ini menjadi penting",
  "risiko": "string"
}
```

## Aturan yang mengikat siapa pun yang melanjutkan

- Jangan memasang, membeli, mendaftar, atau menerbitkan apa pun atas nama pemilik tanpa persetujuan eksplisitnya. Tugas repo ini meneliti dan mengusulkan.
- AI eksternal hanya akun pemilik sendiri; data internal tidak keluar ke pihak ketiga; kunci API tidak pernah ditulis di repo ini.
- Kode pihak ketiga diaudit sebelum dipasang. Klaim pemasaran bukan bukti; uji atau tandai belum terverifikasi.
- Angka selalu bertanggal dan bersumber. Temuan lama yang berubah statusnya diperbarui di INDEKS.md, bukan diduplikasi.
- Commit atomic per sesi, pesan bertanggal. Arsip aman untuk publik: tanpa kunci, token, data pribadi, atau data internal.
- Peran dalam metodologi (ketua, panelis, penguji) adalah fungsi, bukan vendor: model apa pun yang mampu boleh mengisinya, termasuk campuran beberapa model.
