# DECISIONS.md

Keputusan penting yang diambil Lead System Analyst selama menyusun spec,
per Rabu, 3 Februari 2027. Hampir semua keputusan di bawah adalah **asumsi
sementara** sampai pertanyaan terkait di `QUESTIONS.md` dijawab. Setiap
keputusan dirujuk dengan ID-nya (D*n*) di `SPEC.md` dan `PLAN.md`.

Status: **Final** (tidak bergantung jawaban stakeholder) atau **Sementara**
(dapat berubah setelah pertanyaan terkait dijawab).

---

### D1 — Urutan prioritas sumber saat bertentangan

- **Masalah:** Memo Kabid, notulen, email, catatan teknis, Pergub, dan draft
  v0 saling bertentangan di banyak titik (persetujuan, jumlah angsuran,
  denda, insentif, status).
- **Opsi:** (a) ikuti permintaan pimpinan (memo); (b) ikuti Pergub sebagai
  aturan hukum, catatan teknis sebagai fakta sistem; (c) putuskan kasus per
  kasus tanpa aturan.
- **Keputusan:** (b). Urutan: Pergub 7/2027 → catatan teknis Pusdatin (fakta
  sistem dan integrasi) → memo tertulis Kabid → notulen dan email. Draft v0
  bukan sumber aturan, hanya objek review (`REVIEW.md`). Setiap pertentangan
  tetap dicatat di `QUESTIONS.md`, tidak dipilih diam-diam.
- **Alasan:** Spec yang bertentangan dengan Pergub tidak bisa dipertahankan
  secara hukum, dan spec yang bertentangan dengan kondisi sistem tidak bisa
  dibangun. Permintaan memo tetap dipakai sejauh tidak bertentangan dengan
  keduanya.
- **Status:** Final.

### D2 — Persetujuan oleh Kepala UPPRD, bukan otomatis

- **Masalah:** Memo poin 1 meminta pengajuan langsung disetujui sistem; Pergub
  Ps. 4(2) mewajibkan keputusan Kepala UPPRD paling lama 5 hari kerja; UPPRD
  Tebet melaporkan permohonan atas nama orang lain. (Q1)
- **Opsi:** otomatis penuh; sistem memeriksa dan menghitung, Kepala UPPRD
  memutuskan; manual penuh di UPPRD.
- **Keputusan:** Sistem memeriksa kelayakan dan membuat draft jadwal; Kepala
  UPPRD menyetujui atau menolak lewat dashboard; sistem menerbitkan keputusan.
  Tercermin di SPEC (alur dan status permohonan) dan PLAN (dashboard UPPRD).
- **Alasan:** Satu-satunya opsi yang sesuai Pergub dan tetap meringankan
  beban petugas (±2 petugas per UPPRD) karena pemeriksaan aturan dilakukan
  sistem. Risiko: memo tidak terpenuhi; perlu disampaikan ke Kabid dengan
  dasar Ps. 4(2).
- **Status:** Sementara (Q1).

### D3 — Kelayakan: hanya SPPT tahun berjalan dengan pokok ≥ Rp2.000.000

- **Masalah:** Memo menyasar tunggakan 2024–2026 dan memberi contoh pokok
  Rp1.200.000; Pergub Ps. 2 membatasi pada SPPT tahun pajak berjalan dengan
  pokok paling sedikit Rp2.000.000; draft v0 membuka semua tagihan belum
  lunas. (Q2, Q8)
- **Opsi:** ikuti memo; ikuti Pergub.
- **Keputusan:** Layak jika SPPT tahun pajak berjalan, status `BELUM_BAYAR`,
  belum punya permohonan aktif, dan pokok SPPT ≥ Rp2.000.000 (inklusif,
  sebelum potongan apa pun).
- **Alasan:** Dasar hukum fitur hanya Pergub 7/2027. Konsekuensinya, target
  "tunggakan turun 30%" pada memo tidak dapat dicapai lewat fitur ini saja;
  hal ini disampaikan ke Kabid di Q2 dan risiko di PLAN.
- **Status:** Sementara (Q2, Q8).

### D4 — Status SPPT tetap `BELUM_BAYAR`/`LUNAS`; angsuran di entitas terpisah

- **Masalah:** Draft v0 menandai `LUNAS` setelah angsuran pertama; Pergub Ps.
  6 menyatakan lunas setelah seluruh angsuran dibayar; BPHTB dan SKL hanya
  mengenal dua status dan menganggap status lain error. (Q3)
- **Opsi:** tambah status baru di tagihan SPPT; simpan status angsuran di
  entitas baru tanpa mengubah status tagihan SPPT.
- **Keputusan:** Status tagihan SPPT tidak bertambah. Status permohonan dan
  status tiap angsuran disimpan di entitas baru. Tagihan SPPT menjadi `LUNAS`
  hanya ketika angsuran terakhir dibayar.
- **Alasan:** Sesuai Pergub Ps. 6 dan tidak memerlukan perubahan di BPHTB/SKL
  dalam jadwal yang sempit. Mencegah objek yang belum lunas lolos ke BPHTB.
- **Status:** Sementara (Q3), tetapi aturan "LUNAS setelah angsuran terakhir"
  Final karena berasal dari Pergub.

### D5 — Kode bayar baru per angsuran

- **Masalah:** Draft v0 memakai kode bayar SPPT yang sama dengan nominal
  angsuran, padahal bank hanya menerima nominal hasil inquiry dan satu kode
  bayar hanya bisa dibayar sekali; Perbendaharaan meminta NTPD per angsuran.
  (Q4)
- **Opsi:** kode bayar baru per angsuran; pembayaran sebagian atas kode bayar
  SPPT; angsuran hanya lewat e-Bayar.
- **Keputusan:** Setiap angsuran mendapat kode bayar sendiri (16 digit,
  format sama), nominal tetap, sekali bayar, dan menghasilkan NTPD sendiri.
  Pembayaran angsuran memakai `Idempotency-Key` seperti pembayaran yang ada.
  CR ke Bank Mitra dikirim paling lambat 12 Februari 2027 agar disetujui
  sebelum antrean bank terbuka setelah 19 Februari.
- **Alasan:** Paling sesuai aturan bank yang berjalan dan kebutuhan
  rekonsiliasi harian per NTPD. Perlu konfirmasi bank apakah kode bayar baru
  dengan format sama tetap memerlukan perubahan di sisi bank.
- **Status:** Sementara (Q4).

### D6 — Kode bayar SPPT diblokir selama angsuran disetujui *(usulan)*

- **Masalah:** Tidak diatur di sumber. Jika kode bayar SPPT tetap bisa
  dibayar penuh setelah permohonan disetujui, WP bisa membayar ganda atau
  nominal inquiry tidak sesuai sisa kewajiban. (Q18)
- **Opsi:** (a) kode bayar SPPT diblokir selama permohonan `DISETUJUI`; (b)
  inquiry kode bayar SPPT mengembalikan total sisa angsuran sebagai pelunasan
  sekaligus.
- **Keputusan:** (a). Selama `DISETUJUI`, inquiry dan payment kode bayar SPPT
  ditolak dengan `TAGIHAN_DALAM_ANGSURAN`. WP yang ingin lunas lebih cepat
  membayar kode bayar angsuran tersisa, yang memang boleh dibayar kapan saja
  (SPEC BR-14). Selama `DIAJUKAN`, kode bayar SPPT tetap bisa dibayar lunas dan
  permohonan otomatis dibatalkan (SPEC BR-21, BR-22).
- **Alasan:** Versi awal memilih (b), tetapi saat ditinjau ulang (b)
  menghasilkan satu NTPD untuk beberapa angsuran, padahal Perbendaharaan
  meminta NTPD per angsuran. (b) juga membuka race condition (angsuran dibayar
  di antara inquiry dan payment SPPT) dan menambah perubahan di bank (nominal
  SPPT dinamis). (a) mencapai tujuan yang sama tanpa mekanisme baru. Bank perlu
  menampilkan error inquiry sebagai pesan ke WP (masuk CR, Q4).
- **Status:** Sementara (Q18, terkait Q4).

### D7 — Rilis bertahap

- **Masalah:** Memo menargetkan 1 Maret 2027; kanal bank paling cepat siap
  ±12 Maret **[hitungan]**; 1 backend developer 50% sampai 26 Feb; SPPT 2027
  baru dibagikan pertengahan Maret. (Q5, Q6)
- **Opsi:** rilis bertahap; satu rilis penuh setelah UAT bank; paksa 1 Maret
  penuh.
- **Keputusan:** Tahap 1 (Senin, 1 Maret): pengajuan, dashboard persetujuan
  UPPRD, keputusan, dan cek angsuran. Tahap 2 (setelah UAT bank): pembayaran
  angsuran lewat kode bayar per angsuran dan pengingat. Detail di PLAN.
- **Alasan:** Angsuran pertama baru dibutuhkan setelah SPPT dibagikan dan
  permohonan disetujui (≤5 hari kerja), sehingga tahap 2 tidak terlambat bagi
  WP. Bergantung pada Q6: jika data SPPT 2027 belum ada di e-Bayar pada 1
  Maret, tahap 1 belum berdampak.
  Pengaman: parameter `tanggal_mulai_jatuh_tempo` (SPEC BR-10a, usulan)
  mencegah jatuh tempo angsuran sebelum kanal bayar siap jika Tahap 2 meleset.
- **Status:** Sementara (Q5, Q6).

### D8 — Jumlah angsuran sebagai parameter

- **Masalah:** Memo maksimal 3 kali, Pergub paling banyak 6 kali, draft v0
  2–12 kali. (Q7)
- **Opsi:** kunci 3; kunci 6; parameter.
- **Keputusan:** WP memilih 2 sampai `max_angsuran` kali; `max_angsuran`
  dapat dikonfigurasi dengan nilai awal 3 dan batas atas 6. Pilihan juga
  dibatasi agar angsuran terakhir ≤ jatuh tempo SPPT (D9). Minimum 2 adalah
  asumsi.
- **Alasan:** Kebijakan Kabid (3) sah karena di bawah batas Pergub; parameter
  menghindari perubahan kode jika kebijakan berubah.
- **Status:** Sementara (Q7).

### D9 — Aturan tanggal jatuh tempo dan batas pengajuan

- **Masalah:** Memo menetapkan tanggal 30 mulai bulan persetujuan (Februari
  tidak punya tanggal 30; persetujuan tanggal 29 membuat jatuh tempo esok
  hari); Pergub Ps. 3(2) mewajibkan angsuran terakhir ≤ jatuh tempo SPPT dan
  Ps. 4(1) mewajibkan permohonan ≥30 hari sebelum jatuh tempo SPPT; draft v0
  memakai tanggal server (UTC). (Q9, Q10)
- **Opsi:** (a) jadwal dihitung dari tanggal persetujuan (sesuai memo); (b)
  jadwal dihitung dari tanggal pengajuan dengan jeda yang cukup untuk
  keputusan dan pembayaran.
- **Keputusan:** (b). Semua tanggal dihitung dalam WIB. Jatuh tempo tanggal 30
  setiap bulan, untuk Februari tanggal terakhir bulan. Angsuran ke-1 jatuh di
  bulan pengajuan jika jatuh tempo bulan itu ≥14 hari kalender setelah tanggal
  pengajuan, selain itu di bulan berikutnya *(usulan)*. Jadwal di simulasi =
  jadwal di keputusan. Sistem tidak pernah mengubah jumlah atau nominal
  angsuran. Jika keputusan terbit kurang dari 7 hari sebelum angsuran ke-1,
  seluruh jadwal digeser satu bulan bila masih ≤ jatuh tempo SPPT; jika tidak
  muat, permohonan hanya dapat ditolak dan WP mengajukan ulang (SPEC BR-08e,
  BR-10). Membayar tepat pada tanggal jatuh tempo tidak terlambat. Permohonan
  diterima jika tanggal pengajuan ≤ jatuh tempo SPPT − 30 hari kalender
  (inklusif).
- **Alasan:** Versi awal menghitung jadwal dari tanggal persetujuan dan
  mengurangi jumlah angsuran secara otomatis bila persetujuan terlambat. Saat
  ditinjau ulang, cara itu mengubah pilihan WP tanpa persetujuannya (nominal
  per bulan naik) dan membuat simulasi berbeda dari keputusan. Konsekuensi
  yang perlu disampaikan ke Kabid: dengan minimum 2 angsuran dan jatuh tempo
  SPPT 31 Agustus, pengajuan terakhir yang masih layak adalah 16 Juli 2027
  **[hitungan]**, lebih awal dari batas Pergub 1 Agustus. Angka 14 dan 7 hari
  tidak ada di sumber dan perlu disetujui Kabid.
- **Status:** Sementara (Q9, Q10).

### D10 — Insentif tetap berlaku (sesuai memo), sekali per tagihan, di balik parameter

- **Masalah:** Memo tertulis Kabid menyatakan insentif tetap berlaku; email
  Kasubid Penagihan menyatakan hanya untuk pelunasan sekaligus dengan klaim
  persetujuan lisan Kabid; notulen menyebut belum ada keputusan; draft v0
  memberi potongan per angsuran hingga Rp500.000 (melebihi batas per
  tagihan). (Q11)
- **Opsi:** tidak berlaku; berlaku sekali per tagihan (maks Rp500.000)
  mengurangi pokok yang diangsur; berlaku per angsuran.
- **Keputusan:** Berlaku sekali per tagihan: kode insentif dimasukkan saat
  pengajuan, divalidasi dengan aturan insentif yang ada, potongan maks
  Rp500.000 mengurangi pokok sebelum dibagi, kuota dicadangkan sejak
  pengajuan. Semua di balik parameter `insentif_angsuran_aktif` (nilai awal
  true); jika Kabid mengonfirmasi posisi Kasubid, parameter dimatikan tanpa
  perubahan kode (SPEC BR-12, BR-23, BR-23a). Opsi per angsuran ditolak
  karena melanggar batas Rp500.000 per tagihan.
- **Alasan:** Versi awal memilih "tidak berlaku" berdasarkan email Kasubid.
  Saat ditinjau ulang, itu bertentangan dengan D1: memo tertulis Kabid
  berada di atas email, dan klaim persetujuan lisan belum terverifikasi.
  Parameter membuat kedua kemungkinan murah untuk dijalankan. Risiko: jika
  insentif sempat berlaku lalu dimatikan, perlakuan WP berbeda. Karena itu Q11
  harus dijawab tertulis sebelum Tahap 1 live; tanpa jawaban, mengikuti memo.
- **Status:** Sementara (Q11).

### D11 — Denda mengikuti Pergub Ps. 5; perjanjian tidak batal otomatis

- **Masalah:** Empat versi: Pergub (1% per bulan atau bagian bulan dari
  angsuran yang terlambat, maks 24 bulan), sistem saat ini (1% dari pokok),
  draft v0 (2% dari sisa pokok), usul Perbendaharaan (batal dan denda sejak
  jatuh tempo SPPT). (Q12)
- **Opsi:** Pergub Ps. 5; usul Perbendaharaan.
- **Keputusan:** Denda = 1% × nominal angsuran yang terlambat × jumlah bulan
  atau bagian bulan sejak jatuh tempo angsuran, maks 24 bulan. Perjanjian
  tidak batal otomatis.
- **Alasan:** Satu-satunya versi yang punya dasar di Pergub. Usul pembatalan
  memerlukan dasar hukum yang tidak ada di kutipan; ditanyakan ke Hukum.
- **Status:** Sementara (Q12).

### D12 — Pembulatan nominal angsuran

- **Masalah:** Nominal sistem dalam Rupiah bulat; contoh memo (833.334 × 3 =
  2.500.002) tidak sama dengan totalnya; draft v0 memakai 2 desimal. (Q13)
- **Opsi:** sisa ke angsuran terakhir; sisa ke angsuran pertama; bulatkan ke
  ribuan.
- **Keputusan:** Nominal = floor(pokok ÷ n); angsuran terakhir = pokok − (n −
  1) × nominal. Contoh: Rp2.500.000 dalam 3 kali = 833.333 + 833.333 +
  833.334.
- **Alasan:** Total selalu sama dengan pokok dan mudah diuji.
- **Status:** Sementara (Q13).

### D13 — Cek angsuran memakai kode bayar SPPT dan data dimasking

- **Masalah:** Memo meminta cek tanpa login hanya dengan NOP, menampilkan
  nama, NIK, alamat; NOP mudah ditebak; Pergub Ps. 7 mewajibkan kerahasiaan
  data dan PDP; draft v0 bahkan menampilkan nomor HP. (Q14)
- **Opsi:** NOP saja dengan data lengkap; kode bayar SPPT dengan data
  dimasking; NOP + kode bayar.
- **Keputusan:** Kunci akses kode bayar SPPT. Ditampilkan: nama dimasking,
  alamat objek, jadwal, nominal, kode bayar angsuran, dan status. Tidak
  ditampilkan: NIK, nomor HP.
- **Alasan:** Keluarga yang memegang SPPT tetap bisa membantu membayar
  (tujuan memo), tanpa membuka data pribadi kepada siapa pun yang mengetahui
  NOP. Konsisten dengan cara WP mencari tagihan saat ini (kode bayar).
- **Status:** Sementara (Q14).

### D14 — Pengingat lewat SMS gateway

- **Masalah:** Memo meminta WhatsApp H-3; belum ada kontrak penyedia
  WhatsApp, hanya SMS gateway. (Q15)
- **Opsi:** SMS sekarang dan WhatsApp menyusul; tunggu WhatsApp; tanpa
  pengingat.
- **Keputusan:** SMS 3 hari kalender sebelum jatuh tempo angsuran (WIB) ke
  nomor HP yang diisi dan disetujui WP saat pengajuan, di tahap 2. WhatsApp di
  luar lingkup sampai ada kontrak.
- **Alasan:** Memakai kanal yang sudah tersedia tanpa pengadaan baru.
- **Status:** Sementara (Q15).

### D15 — Verifikasi pemohon dan routing UPPRD

- **Masalah:** Pergub menghitung 5 hari kerja sejak permohonan lengkap, tetapi
  kelengkapan tidak didefinisikan; ada riwayat permohonan atas nama orang
  lain; UPPRD yang berwenang dan format keputusan belum ditetapkan (notulen:
  PIC "?"). (Q16, Q17)
- **Opsi:** lihat Q16 dan Q17.
- **Keputusan:** Pengajuan memerlukan kode bayar SPPT, NIK, nama, nomor HP,
  dan unggahan foto KTP. Permohonan dirutekan ke UPPRD kecamatan letak objek
  pajak. Keputusan diterbitkan sistem sebagai dokumen bernomor yang memuat isi
  Ps. 4(3); metode tanda tangan menunggu Hukum.
- **Alasan:** Unggahan KTP memberi petugas bahan memeriksa identitas tanpa
  pemohon datang ke loket. Routing per kecamatan sesuai definisi UPPRD
  (Pergub Ps. 1 angka 3).
- **Status:** Sementara (Q16, Q17).
