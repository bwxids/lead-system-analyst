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

## Koreksi terhadap AI

Kapan output AI salah, kurang, mengarang, atau tidak sesuai sumber, dan
bagaimana kamu mengetahuinya serta memperbaikinya.

| # | Apa yang salah dari AI | Bagaimana kamu tahu | Perbaikan |
| --- | --- | --- | --- |
| 1 | | | |
