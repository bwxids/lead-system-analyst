# PLAN.md — Rencana Delivery

Lead System Analyst · 3 Februari 2027 · Rujukan: `SPEC.md`, `DECISIONS.md` (D*n*),
`QUESTIONS.md` (Q*n*). Angka bertanda **[hitungan]** dihitung dari sumber
dengan asumsi tidak ada hari libur di Februari–Maret 2027; perlu dicek ke
kalender resmi.

## Penilaian target 1 Maret 2027

**Realistis sebagian.** Yang bisa dirilis Senin, 1 Maret: pengajuan,
persetujuan Kepala UPPRD, keputusan, dan cek angsuran (Tahap 1). Yang
**tidak** bisa: pembayaran angsuran lewat Bank Mitra.

| Fakta (sumber) | Akibat |
| --- | --- |
| Antrean CR bank penuh sampai 19 Feb; 10 hari kerja pengembangan + 5 hari kerja UAT (email bank) | Kanal bank paling cepat siap Jumat 12 Maret **[hitungan]**, rilis Senin 15 Maret |
| Satu kode bayar hanya bisa dibayar sekali, sebesar nominal inquiry (catatan teknis §4) | Pembayaran angsuran butuh kode bayar baru, berarti CR (D5) |
| Tim: 2 BE (1 BE hanya 50% s.d. 26 Feb), 1 FE, 1 QA; rilis tiap Senin | ±17 hari kerja (4–26 Feb) dengan kapasitas BE 1,5 orang sebelum 1 Maret **[hitungan]** |
| SPPT 2027 dibagikan pertengahan Maret; hanya SPPT tahun berjalan yang boleh diangsur (Pergub Ps. 2) | Pembayaran angsuran pertama paling cepat jatuh 30 Maret (BR-10). Tahap 2 di pertengahan Maret tidak merugikan WP |
| Persetujuan wajib oleh Kepala UPPRD (Pergub Ps. 4(2)) | Ada pekerjaan dashboard internal yang tidak ada di memo |

Pesan ke Kabid: **1 Maret pengajuan dibuka; pembayaran angsuran aktif sebelum
jatuh tempo angsuran pertama (30 Maret)**. Batas mundur yang masih aman untuk
Tahap 1 adalah Senin 8 Maret, karena SPPT baru dibagikan pertengahan Maret.

## Tahapan rilis

| Tahap | Tanggal rilis | Isi (rujukan SPEC) | Syarat masuk |
| --- | --- | --- | --- |
| **0. Persiapan** | 3–12 Feb | Kirim QUESTIONS (P1) dan memo lingkup ke Kabid; drafting CR bank; kickoff dev pakai asumsi | — |
| **1. Pengajuan & persetujuan** | Senin 1 Mar (cadangan 8 Mar) | `POST /angsuran/simulasi`, `POST /angsuran`, `GET /angsuran/{kode}`, dashboard dan API internal UPPRD, keputusan, audit log, enkripsi data pribadi, SMS keputusan, kode insentif saat pengajuan (BR-01–BR-12, BR-19, BR-23, BR-24, BR-25; kode bayar BR-13 dibentuk saat Tahap 2 live) | Jawaban P1 Q1, Q2, Q7, Q9, Q11, Q14, atau persetujuan Kabid untuk rilis dengan asumsi `DECISIONS.md`; login internal UPPRD tersedia; data SPPT 2027 ada (Q6); format keputusan dari Hukum (Q17) |
| **2. Pembayaran** | Senin 15 Mar **[hitungan]**, paling lambat Senin 22 Mar | Kode bayar angsuran di inquiry/payment, denda, blokir kode bayar SPPT selama angsuran, penolakan insentif saat bayar angsuran, rekonsiliasi, pengingat SMS (BR-14–BR-22, BR-23a, BR-26) | CR disetujui bank sebelum 19 Feb; UAT bank lulus; jawaban Q4, Q11, Q12, Q13, Q18 |
| **3. Penyempurnaan** | April–Juli (sebelum freeze 14 Agt) | WhatsApp (jika kontrak ada, Q15), uji beban puncak (NFR-03) | Keputusan stakeholder; kontrak WhatsApp |

**Pengaman jadwal:** parameter `tanggal_mulai_jatuh_tempo` (usulan). Selama
Tahap 2 belum live, jadwal angsuran tidak boleh jatuh tempo sebelum tanggal
ini (nilai awal 30 April 2027 jika Tahap 2 meleset dari 22 Maret). WP tidak
akan terlambat karena kanal bayar belum siap.

## Pembagian pekerjaan

| Minggu | BE-1 (100%) | BE-2 (50% s.d. 26 Feb) | FE | QA | Lead SA |
| --- | --- | --- | --- | --- | --- |
| 4–5 Feb | Desain skema & migrasi (§5.1) | Login internal, peran UPPRD | Wireframe pengajuan mobile | Rencana uji dari AC-01–AC-26 | Kirim QUESTIONS, memo Kabid, briefing tim |
| 8–12 Feb | Aturan kelayakan, mesin jadwal & nominal (termasuk potongan insentif), `POST /angsuran` + idempotency | API internal setujui/tolak, audit log | Halaman simulasi & pengajuan | Data uji, kasus batas tanggal & nominal | Final CR bank, kirim ke bank via Koordinator Pusdatin |
| 15–19 Feb | `GET /angsuran` + masking, rate limit, upload KTP | Dokumen keputusan, SMS keputusan | Dashboard UPPRD | Uji Tahap 1 berjalan | Format keputusan dengan Hukum; koordinasi BPHTB/SKL |
| 22–26 Feb | Perbaikan, kode bayar angsuran (persiapan Tahap 2) | Perbaikan Tahap 1 | Cek angsuran, perbaikan | Regresi, UAT dengan 1–2 UPPRD | Pelatihan Kepala UPPRD, materi WP |
| 1–12 Mar | Inquiry/payment kode bayar angsuran, blokir kode bayar SPPT (BR-22) | Denda, rekonsiliasi, SMS H-3 (100% mulai 1 Mar) | Tampilan bayar angsuran | UAT bersama bank 8–12 Mar | Monitoring Tahap 1, laporan ke Kabid |

**Pemotongan bila Tahap 1 terancam** (urutan dipotong lebih dulu): simulasi
digabung ke form pengajuan → catatan petugas → SMS keputusan → dokumen
keputusan dibuat dari template manual oleh UPPRD. Yang **tidak** dipotong:
validasi Pergub, persetujuan oleh Kepala UPPRD, masking data, idempotency.

## Dependensi

| Dependensi | Pemilik | Dibutuhkan paling lambat | Jika terlambat |
| --- | --- | --- | --- |
| Jawaban P1 (Q1–Q7, Q9, Q11, Q12, Q14, Q16) | Kabid, UPPRD/Hukum, Perbendaharaan | 12 Feb | Dev lanjut dengan asumsi DECISIONS; perubahan dibayar di Tahap 2/3 |
| CR Bank Mitra disetujui | Koordinator Pusdatin, Bank Mitra | 19 Feb | Tahap 2 mundur 1:1; aktifkan `tanggal_mulai_jatuh_tempo` |
| Mekanisme login internal UPPRD | Pusdatin (asumsi: belum ada di e-Bayar) | 10 Feb | Dashboard Tahap 1 mundur; pakai cadangan 8 Mar |
| Data SPPT 2027 di e-Bayar (Q6) | Pusdatin | 26 Feb | Tahap 1 rilis tetapi belum ada tagihan yang layak |
| Format keputusan & tanda tangan (Q17) | UPPRD/Hukum | 19 Feb | Pakai dokumen bernomor tanpa tanda tangan elektronik; tanda tangan basah sementara |
| Konfirmasi BPHTB/SKL tidak terdampak (Q3) | Koordinator Pusdatin | 19 Feb | Regresi tambahan; risiko objek lolos BPHTB |

## Risiko dan mitigasi

| # | Risiko | Dampak | Mitigasi |
| --- | --- | --- | --- |
| R1 | Kabid tetap menginginkan persetujuan otomatis dan semua isi memo | Spec berubah setelah dev mulai | Memo singkat ke Kabid 4 Feb dengan dasar Pergub Ps. 2, 4(2), 6, 7; minta keputusan tertulis |
| R2 | Ekspektasi "tunggakan turun 30%" tidak tercapai karena Pergub hanya untuk tahun berjalan (Q2) | Fitur dinilai gagal | Sampaikan sejak awal; usulkan program tunggakan terpisah |
| R3 | CR bank terlambat atau ditolak | Tahap 2 mundur, WP tidak bisa bayar | Kirim CR paling lambat 12 Feb; parameter `tanggal_mulai_jatuh_tempo`; jika bank menolak, bayar angsuran hanya lewat e-Bayar (Q4 opsi C) |
| R4 | Kapasitas BE 1,5 orang sebelum 1 Maret tidak cukup | Tahap 1 meleset | Daftar pemotongan di atas; cadangan 8 Maret |
| R5 | Lonjakan permohonan setelah SPPT dibagikan; UPPRD hanya ±2 petugas sambil melayani loket | SLA 5 hari kerja dilanggar | Sistem sudah memeriksa semua aturan otomatis; dashboard menandai permohonan terlambat; laporan harian per UPPRD (NFR-09) |
| R6 | Keputusan insentif atau denda berubah (Q11, Q12) | Perhitungan dan uji diulang | Insentif di balik parameter `insentif_angsuran_aktif` (D10); logika denda terpusat di satu modul; AC disiapkan untuk kedua opsi |
| R7 | Kebocoran data (KTP, NIK) atau enumerasi kode bayar | Pelanggaran Pergub Ps. 7 / PDP | Masking, enkripsi, storage privat, rate limit, audit log; review keamanan sebelum Tahap 1 |
| R8 | Bug di sekitar puncak pembayaran Agustus | Tidak bisa diperbaiki saat freeze 14–31 Agt | Uji beban dan perbaikan selesai sebelum 14 Agt; batas pengajuan BR-05 sudah lewat sebelum puncak |
