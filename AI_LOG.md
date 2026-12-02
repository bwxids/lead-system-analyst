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
| 8 | Cek konsistensi akhir | Cek konsistensi akhir keenam file, lalu commit | AI menjalankan skrip rujukan silang (Q/D/BR/AC/NFR) dan membaca ulang angka serta aturan antardokumen; menemukan dan memperbaiki 6 ketidakkonsistenan (lihat tabel koreksi #1–#6). Hasil akhir: tidak ada rujukan menggantung; 18 pertanyaan (12 P1, 6 P2) |
| 9 | Tinjau ulang keputusan berisiko | Cek lagi keseluruhan, terutama D6, BR-08e, dan D10 | Ketiganya direvisi (lihat koreksi #7–#9) dan semua dokumen terkait (SPEC, DECISIONS, QUESTIONS, PLAN) diselaraskan; rujukan silang dicek ulang tanpa rujukan menggantung |
| 10 | Pengumpulan | Buatkan zip dengan nomor ujian P-0106 | AI meng-commit log terakhir, membuat `P-0106_lead-system-analyst.zip` di folder induk repo berisi seluruh folder termasuk `.git`, lalu memverifikasi isi zip |
| 11 | Persiapan sesi live | Siapkan poin-poin untuk sesi live 45 menit | AI menyiapkan poin bicara di chat (pesan pembuka, pembelaan keputusan utama beserta dasar sumber, skenario simulasi per stakeholder, angka kunci, titik lemah yang perlu diakui, cerita penggunaan AI). Log ini di-commit dan zip dibuat ulang |

## Koreksi terhadap AI

Kapan output AI salah, kurang, mengarang, atau tidak sesuai sumber, dan
bagaimana kamu mengetahuinya serta memperbaikinya.

| # | Apa yang salah dari AI | Bagaimana kamu tahu | Perbaikan |
| --- | --- | --- | --- |
| 1 | BR-06 di SPEC merujuk "BR-08 s.d. BR-10" untuk slot jatuh tempo, padahal aturan slot ada di BR-09 s.d. BR-11 (BR-08 dipecah jadi BR-08a–f) | Skrip rujukan silang yang diminta pada cek konsistensi (prompt #8) menandai `BR-08` sebagai rujukan yang tidak ada | Rujukan diganti menjadi BR-09 s.d. BR-11 |
| 2 | D10 menulis insentif tidak berlaku untuk tagihan dengan permohonan "aktif" (termasuk `DIAJUKAN`), padahal SPEC BR-23 membolehkan insentif untuk pelunasan sekaligus saat `DIAJUKAN` | Membaca ulang D10 berdampingan dengan BR-23 saat cek konsistensi | D10 diselaraskan dengan BR-23 |
| 3 | PLAN memasukkan BR-13 (kode bayar angsuran) ke Tahap 1, padahal SPEC §1 menaruh kode bayar angsuran di Tahap 2 karena bergantung pada CR bank | Membandingkan tabel tahap di PLAN dengan tabel lingkup di SPEC §1 | Tahap 1 = BR-01–BR-12; BR-13 diberi aturan transisi (kode bayar dibentuk saat Tahap 2 live) |
| 4 | Tenggat CR bank tidak seragam: "sebelum 19 Feb" (D5, Q4, SPEC) vs "paling lambat 12 Feb" (PLAN R3) | Mencocokkan semua tanggal antar dokumen | Diseragamkan: CR dikirim paling lambat 12 Feb agar disetujui sebelum 19 Feb |
| 5 | Di jawaban chat prompt #3, AI menyebut "11 P1 dan 6 P2", padahal saat itu 12 P1 dan 5 P2 | Menghitung ulang kolom prioritas dengan skrip | Angka yang benar (sekarang 12 P1, 6 P2) dicatat di sini; file tidak terdampak karena angka itu hanya ada di chat |
| 6 | Syarat masuk Tahap 1 di PLAN mewajibkan jawaban P1, tetapi tabel dependensi menyebut dev lanjut dengan asumsi jika jawaban terlambat (kontradiksi) | Membaca ulang PLAN | Syarat masuk ditambah "atau persetujuan Kabid untuk rilis dengan asumsi `DECISIONS.md`" |
| 7 | D6: pelunasan lewat kode bayar SPPT menghasilkan satu NTPD untuk beberapa angsuran | Tinjauan ulang D6 atas arahan user: bertentangan dengan permintaan Perbendaharaan (NTPD per angsuran) dan dengan SPEC §5.5/AC-23 sendiri; ada race condition antara pembayaran angsuran dan pelunasan SPPT | Diganti: kode bayar SPPT diblokir selama `DISETUJUI`; pelunasan cepat lewat kode bayar angsuran tersisa (BR-22, AC-20, Q18 rekomendasi A) |
| 8 | BR-08e: sistem otomatis mengurangi jumlah angsuran jika persetujuan terlambat | Tinjauan ulang atas arahan user: pilihan WP diubah tanpa persetujuannya (nominal per bulan naik), dan simulasi berbeda dari keputusan | Jadwal dihitung dari tanggal pengajuan (BR-10, jeda 14 hari); saat persetujuan hanya boleh digeser satu bulan, *n* dan nominal tidak pernah diubah; jika tidak muat, permohonan ditolak dan WP mengajukan ulang (BR-08e, AC-11/11b, D9, Q9) |
| 9 | D10: asumsi "insentif tidak berlaku" mengikuti email Kasubid (klaim lisan) | Tinjauan ulang atas arahan user: melanggar urutan sumber di D1 (memo tertulis Kabid di atas email) | Asumsi dibalik mengikuti memo: insentif berlaku sekali per tagihan saat pengajuan, di balik parameter `insentif_angsuran_aktif` agar bisa dimatikan tanpa ubah kode (BR-12, BR-23, BR-23a, AC-22, Q11, PLAN) |

