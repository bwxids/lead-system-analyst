# AI_LOG.md

Ringkasan cara kamu bekerja dengan AI. Tidak perlu menyalin semua percakapan;
cukup bagian yang penting.

## Tools yang dipakai

- Claude Code (ekstensi VS Code), model Claude Opus 5.5 (`claude-opus-5-5`)

## Prompt penting

| # | Tujuan | Ringkasan prompt | Hasil |
| --- | --- | --- | --- |
| 1 | Orientasi & aturan kerja | Baca `README.md`; setiap prompt dicatat ke `AI_LOG.md` | AI membaca README (6 deliverable, aturan sumber fakta, batas 3 jam); mulai mencatat log prompt di tabel ini |
| 2 | Analisis sumber | Baca semua file `brief/` dan `docs/` (tanpa mengubah), daftar ketidakkonsistenan antarsumber sebagai bahan `QUESTIONS.md` | AI mendaftar 16 temuan (persetujuan otomatis vs Pergub, jumlah angsuran 3/6/12, tunggakan vs tahun berjalan, insentif, denda, status LUNAS vs BPHTB/SKL, kode bayar bank, privasi cek NOP, WhatsApp, jadwal 1 Maret, dll.) beserta sumber yang bertentangan dan calon penerima pertanyaan |
| 3 | Menyusun `QUESTIONS.md` | Ubah daftar inkonsistensi jadi tabel `QUESTIONS.md` lengkap (prioritas, opsi, rekomendasi, asumsi sementara, dampak), lalu commit | AI menulis Q1–Q17 dengan ringkasan per penerima dan definisi P1/P2. Temuan Idempotency-Key dikeluarkan karena masalah internal (masuk `REVIEW.md`). Angka hasil hitungan AI diberi label [hitungan], tenggat 12 Feb diberi label usulan |
| 4 | Menyusun `DECISIONS.md` | Lanjut susun `DECISIONS.md`, lalu commit | AI menulis D1–D15 (urutan prioritas sumber, persetujuan UPPRD, kelayakan, status SPPT, kode bayar per angsuran, rilis bertahap, insentif, denda, dll.), masing-masing berstatus Final/Sementara dan merujuk Q-ID. D6 (perlakuan kode bayar SPPT) belum punya pertanyaan, jadi ditambahkan Q18 ke `QUESTIONS.md` sesuai aturan AGENTS.md |
| 5 | Menyusun `SPEC.md` | Lanjut susun `SPEC.md`, lalu commit | AI menulis spec: lingkup per tahap, 8 aktor, 26 aturan bisnis (BR-01–BR-26) dengan urutan validasi dan kode error, diagram status, model data, API baru dan perubahan API lama, 26 kriteria penerimaan dengan tanggal dan nominal konkret, 9 NFR. Setiap asumsi merujuk Q/D-ID. AI menghitung ulang semua contoh tanggal dan denda di AC dan menambah sub-pertanyaan pembulatan denda ke Q13 karena BR-17 belum punya rujukan |
| 6 | Menyusun `PLAN.md` | Lanjut susun `PLAN.md`, lalu commit | AI menulis penilaian 1 Maret (realistis sebagian: Tahap 1 pengajuan dan persetujuan 1 Mar, Tahap 2 pembayaran ±15 Mar [hitungan]), tahapan rilis dengan syarat masuk, pembagian kerja per minggu per peran, daftar pemotongan scope, tabel dependensi dan 8 risiko. Parameter usulan `tanggal_mulai_jatuh_tempo` disinkronkan ke SPEC (BR-10a) dan D7 supaya dokumen konsisten |
| 7 | Menyusun `REVIEW.md` | Lanjut susun `REVIEW.md`, lalu commit | AI menulis review untuk analis junior: ringkasan (draft belum layak kirim, ada hal yang sudah baik), 17 temuan berprioritas (8 Kritis) masing-masing dengan rujukan sumber dan nomor aturan di SPEC, serta 5 catatan belajar termasuk cara mengenali angka karangan AI (12 kali, 2%, Rp500.000 per angsuran) |

## Koreksi terhadap AI

Kapan output AI salah, kurang, mengarang, atau tidak sesuai sumber, dan
bagaimana kamu mengetahuinya serta memperbaikinya.

| # | Apa yang salah dari AI | Bagaimana kamu tahu | Perbaikan |
| --- | --- | --- | --- |
| 1 | | | |
