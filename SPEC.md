# SPEC.md — Fitur Angsuran PBB-P2

Versi: 1.0-draft · Status: siap review tim dev/QA, dengan asumsi terbuka ·
Penyusun: Lead System Analyst, Pusdatin · 3 Februari 2027

> **Cara membaca.** Aturan bertanda **Asumsi (Qn/Dn)** belum dikonfirmasi
> stakeholder: lihat pertanyaan di `QUESTIONS.md` dan alasannya di
> `DECISIONS.md`. Bertanda **Usulan** berarti tidak ada di sumber dan diusulkan
> analis. Aturan tanpa tanda berasal langsung dari Pergub 7/2027 atau catatan
> teknis Pusdatin. Jika sumber bertentangan, urutan prioritasnya: Pergub →
> catatan teknis → memo Kabid → notulen/email (D1).
>
> **Konvensi.** Semua nominal dalam Rupiah bulat (integer). Semua aturan
> tanggal memakai **tanggal kalender WIB (UTC+7)**; server dan database tetap
> UTC, konversi dilakukan sebelum membandingkan tanggal. "Hari kerja" = Senin–
> Jumat di luar hari libur yang terdaftar di tabel kalender libur (Asumsi, Q1).
> Rentang "a–b" inklusif di kedua ujung kecuali disebut lain.

## 1. Tujuan dan lingkup

**Tujuan.** WP dapat mengajukan pembayaran PBB-P2 secara angsuran secara online
di e-Bayar, permohonan diputuskan Kepala UPPRD sesuai Pergub 7/2027 Ps. 4, dan
setiap angsuran dapat dibayar lewat kanal yang ada dengan NTPD sendiri.

**Dalam lingkup**

| Kemampuan | Tahap rilis (D7, lihat `PLAN.md`) |
| --- | --- |
| Pengajuan permohonan oleh WP tanpa login, termasuk simulasi jadwal | Tahap 1 |
| Dashboard UPPRD: verifikasi, setujui, tolak, terbitkan keputusan | Tahap 1 |
| Cek angsuran publik dengan kode bayar SPPT | Tahap 1 |
| Kode bayar per angsuran, inquiry/payment e-Bayar dan Bank Mitra, rekonsiliasi | Tahap 2 (bergantung CR bank, Q4) |
| Denda keterlambatan angsuran, blokir kode bayar SPPT selama angsuran | Tahap 2 |
| Pengingat SMS H-3 | Tahap 2 |

**Di luar lingkup** (rilis ini)

- Angsuran untuk tunggakan tahun pajak sebelumnya (2024–2026). Asumsi, Q2/D3.
- Pengingat WhatsApp (belum ada kontrak). Asumsi, Q15/D14.
- Pembatalan perjanjian otomatis karena terlambat. Asumsi, Q12/D11.
- Perubahan pada Layanan BPHTB dan Penerbitan SKL (D4).
- Pembayaran sebagian atas satu kode bayar.
- Login WP, perubahan jumlah angsuran setelah diajukan.

## 2. Aktor

| Aktor | Peran | Akses |
| --- | --- | --- |
| WP / pemohon | Mengajukan permohonan, melihat jadwal, membayar | Publik, tanpa login, memegang kode bayar SPPT |
| Pihak lain pemegang SPPT (mis. keluarga) | Melihat jadwal dan membayar angsuran | Publik, dengan kode bayar SPPT |
| Petugas UPPRD | Memeriksa kelengkapan dan identitas pemohon | Dashboard internal, login (Asumsi: mekanisme login internal baru, lihat `PLAN.md`) |
| Kepala UPPRD | Menetapkan persetujuan/penolakan (Pergub Ps. 4(2)) | Dashboard internal, login, hanya UPPRD kecamatan letak objek (Asumsi, Q17/D15) |
| Bank Mitra | Inquiry dan payment kode bayar; file setoran harian | Integrasi host-to-host yang ada |
| Bidang Perbendaharaan | Rekonsiliasi harian per NTPD | File/laporan rekonsiliasi |
| Layanan BPHTB, Penerbitan SKL | Membaca status SPPT | Kontrak yang ada, tidak berubah |
| Admin Pusdatin | Mengelola parameter (`max_angsuran`, `tanggal_mulai_jatuh_tempo`, `insentif_angsuran_aktif`, kalender libur) | Konfigurasi |

## 3. Aturan bisnis

### 3.1 Kelayakan permohonan

Pemeriksaan dilakukan saat pengajuan **berurutan BR-01 → BR-06**; error yang
dikembalikan adalah aturan pertama yang gagal. Validasi format data pemohon
(BR-07, error `DATA_TIDAK_VALID`) dijalankan lebih dulu, sebelum BR-01.

- **BR-01** Tagihan untuk kode bayar SPPT harus ada di e-Bayar. Jika tidak:
  `TAGIHAN_TIDAK_DITEMUKAN`.
- **BR-02** Tahun pajak tagihan = tahun kalender tanggal pengajuan (WIB)
  (Pergub Ps. 2(1)). Jika tidak: `BUKAN_TAHUN_BERJALAN`. Asumsi bahwa
  tunggakan lama tidak termasuk, Q2/D3.
- **BR-03** Status tagihan `BELUM_BAYAR` (jika `LUNAS`: `TAGIHAN_SUDAH_LUNAS`)
  dan tidak ada permohonan berstatus `DIAJUKAN` atau `DISETUJUI` untuk tagihan
  itu (jika ada: `PERMOHONAN_AKTIF_SUDAH_ADA`).
- **BR-04** Pokok SPPT ≥ Rp2.000.000 (inklusif), dihitung sebelum potongan apa
  pun (Pergub Ps. 2(2)). Jika tidak: `POKOK_DI_BAWAH_MINIMUM`. Asumsi soal
  "sebelum potongan", Q8.
- **BR-05** Tanggal pengajuan ≤ (jatuh tempo SPPT − 30 hari kalender),
  inklusif (Pergub Ps. 4(1)). Untuk jatuh tempo 31 Agustus 2027, pengajuan
  terakhir 1 Agustus 2027. Jika tidak: `LEWAT_BATAS_PENGAJUAN`. Asumsi soal
  cara hitung, Q10/D9.
- **BR-06** Jumlah angsuran *n* memenuhi 2 ≤ *n* ≤ `max_angsuran` **dan** *n* ≤
  jumlah slot jatuh tempo yang tersedia menurut BR-09 s.d. BR-11 dan BR-10a,
  dihitung dari tanggal pengajuan. Jika tidak:
  `JUMLAH_ANGSURAN_TIDAK_VALID`. `max_angsuran` adalah parameter, nilai awal
  **3**, tidak boleh dikonfigurasi > 6 (Pergub Ps. 3(1)). Asumsi nilai awal
  dan minimum 2, Q7/D8.
- **BR-07** Data pemohon wajib: kode bayar SPPT, NIK (16 digit angka), nama,
  nomor HP, persetujuan penggunaan nomor HP untuk SMS (boleh tidak), dan foto
  KTP (JPG/PNG, ≤ 2 MB). Kode insentif opsional (BR-23). Permohonan yang lolos BR-01–BR-07 dianggap **diterima
  lengkap** pada tanggal pengajuan. Asumsi soal isi kelengkapan, Q16/D15;
  batas 2 MB adalah Usulan.

### 3.2 Persetujuan

- **BR-08a** Permohonan dirutekan ke UPPRD kecamatan letak objek pajak
  (Asumsi, Q17/D15). Hanya Kepala UPPRD tersebut yang dapat menyetujui atau
  menolak. Petugas UPPRD dapat melihat dan memberi catatan, tidak dapat
  memutuskan. **Tidak ada persetujuan otomatis** (Pergub Ps. 4(2); Asumsi
  bentuk alur, Q1/D2).
- **BR-08b** Batas keputusan = tanggal pengajuan + 5 hari kerja (Pergub Ps.
  4(2)). Permohonan `DIAJUKAN` yang melewati batas ditandai *terlambat
  diputuskan* di dashboard; statusnya tidak berubah otomatis.
- **BR-08c** Penolakan wajib menyertakan alasan (teks, 10–500 karakter,
  Usulan).
- **BR-08d** Saat disetujui, sistem menetapkan jadwal (BR-08e) dan
  menerbitkan keputusan bernomor yang memuat jumlah angsuran, besar setiap
  angsuran, dan tanggal jatuh tempo setiap angsuran (Pergub Ps. 4(3)). Metode
  tanda tangan menunggu Hukum (Q17).
- **BR-08e** Jadwal dibentuk saat pengajuan (BR-09 s.d. BR-12) dan sama
  dengan yang ditampilkan di simulasi. Saat persetujuan, jumlah dan nominal
  angsuran **tidak pernah diubah sistem**. Jika (jatuh tempo angsuran ke-1 −
  tanggal persetujuan) < 7 hari kalender, seluruh jadwal digeser satu bulan
  dengan jumlah dan nominal tetap, asalkan angsuran terakhir masih memenuhi
  BR-11. Jika tidak memenuhi, persetujuan ditolak dengan `JADWAL_TIDAK_MUAT`
  dan Kepala UPPRD hanya dapat menolak permohonan dengan alasan; WP dapat
  mengajukan ulang dengan *n* lebih kecil. Asumsi, Q9/D9.
- **BR-08f** WP menerima SMS ketika permohonan disetujui atau ditolak, jika
  memberi persetujuan SMS. Usulan.

### 3.3 Jadwal dan nominal

- **BR-09** Tanggal jatuh tempo angsuran pada suatu bulan adalah tanggal 30;
  untuk bulan dengan kurang dari 30 hari (Februari) dipakai tanggal terakhir
  bulan itu (Asumsi, Q9/D9).
- **BR-10** Angsuran ke-1 jatuh di bulan pengajuan jika (tanggal jatuh tempo
  bulan itu − tanggal pengajuan) ≥ 14 hari kalender; jika tidak, di bulan
  berikutnya. Angka 14 = ±5 hari kerja untuk keputusan + 7 hari bagi WP untuk
  membayar. Angsuran berikutnya jatuh di bulan-bulan berurutan (Usulan,
  Q9/D9).
- **BR-10a** Jatuh tempo angsuran tidak boleh lebih awal dari parameter
  `tanggal_mulai_jatuh_tempo` (kosong = tidak berlaku). Dipakai jika Tahap 2
  (pembayaran) belum live, agar WP tidak terlambat karena kanal bayar belum
  siap. Slot sebelum tanggal ini tidak tersedia. Usulan, D7.
- **BR-11** Jatuh tempo angsuran terakhir ≤ jatuh tempo SPPT (Pergub Ps.
  3(2)). Slot yang melewati jatuh tempo SPPT tidak tersedia.
- **BR-12** Pokok diangsur = pokok − potongan insentif (BR-23; 0 jika tanpa
  insentif). Nominal angsuran ke-1 s.d. ke-(*n*−1) = floor(pokok diangsur ÷
  *n*); angsuran ke-*n* = pokok diangsur − (*n* − 1) × floor(pokok diangsur ÷
  *n*). Jumlah seluruh angsuran = pokok diangsur. Asumsi, Q13/D12.
- **BR-13** Setiap angsuran mendapat kode bayar unik 16 digit (format sama
  dengan kode bayar SPPT) yang dibentuk saat persetujuan. Untuk permohonan
  yang disetujui sebelum Tahap 2 live, kode bayar dibentuk saat Tahap 2 live.
  Asumsi, Q4/D5.
- **BR-14** Kode bayar angsuran dapat dibayar sejak keputusan terbit, dalam
  urutan apa pun (Usulan). Pembayaran harus sebesar nominal inquiry (nominal
  angsuran + denda per hari bayar); pembayaran sebagian tidak didukung.

### 3.4 Denda

- **BR-15** Angsuran yang dibayar pada atau sebelum tanggal jatuh temponya
  tidak dikenai denda.
- **BR-16** Denda angsuran = 1% × nominal angsuran × *k*, dengan *k* = jumlah
  bulan atau bagian bulan sejak tanggal jatuh tempo angsuran sampai tanggal
  bayar, maksimal 24 (Pergub Ps. 5). *k* adalah bilangan bulat terkecil
  sehingga (tanggal jatuh tempo + *k* bulan) ≥ tanggal bayar; penambahan bulan
  yang jatuh di tanggal yang tidak ada memakai tanggal terakhir bulan itu.
  Asumsi metode, Q12/D11.
- **BR-17** Hasil denda dibulatkan ke bawah ke Rupiah bulat. Asumsi, Q13.
- **BR-18** Keterlambatan tidak membatalkan perjanjian dan tidak mengubah
  jadwal angsuran lain. Asumsi, Q12/D11.

### 3.5 Status, pelunasan, dan sistem lain

- **BR-19** Status tagihan SPPT tetap hanya `BELUM_BAYAR` atau `LUNAS`. Tagihan
  menjadi `LUNAS` hanya ketika seluruh angsuran berstatus `LUNAS` (Pergub Ps.
  6). Asumsi soal tidak menambah status, Q3/D4.
- **BR-20** Setiap pembayaran angsuran menghasilkan satu NTPD dan dicatat
  sebagai penerimaan pada tanggal bayar (notulen, Perbendaharaan).
- **BR-21** Kode bayar SPPT selama permohonan `DIAJUKAN`: tetap dapat dibayar
  lunas seperti biasa; setelah pembayaran sukses, permohonan menjadi
  `DIBATALKAN`. Asumsi, Q18/D6.
- **BR-22** Kode bayar SPPT selama permohonan `DISETUJUI`: inquiry dan
  payment (e-Bayar dan bank) ditolak dengan `TAGIHAN_DALAM_ANGSURAN`, dengan
  pesan untuk memakai kode bayar angsuran. WP yang ingin lunas lebih cepat
  membayar kode bayar angsuran yang tersisa (BR-14), sehingga tetap satu NTPD
  per angsuran. Persetujuan permohonan dan pembayaran kode bayar SPPT diproses
  atomik terhadap tagihan yang sama (tidak bisa terjadi bersamaan). Asumsi,
  Q18/D6.

### 3.6 Insentif

- **BR-23** Jika parameter `insentif_angsuran_aktif` = true (nilai awal
  **true**, mengikuti memo tertulis Kabid; Asumsi, Q11/D10), WP dapat
  memasukkan satu kode insentif **saat pengajuan**. Kode divalidasi dengan
  aturan insentif yang ada (`min_pokok` terhadap pokok SPPT, masa berlaku pada
  tanggal pengajuan, kuota) memakai logika `POST /insentif/validasi`; jika
  gagal, pengajuan ditolak dengan kode error validasi insentif yang ada.
  Potongan dihitung sekali per tagihan, maksimal Rp500.000 per tagihan.
  Kuota dicadangkan saat pengajuan, dipakai saat `DISETUJUI`, dan dilepas saat
  `DITOLAK` atau `DIBATALKAN`. Jika parameter = false, kode insentif pada
  pengajuan ditolak dengan `INSENTIF_TIDAK_BERLAKU_ANGSURAN`.
- **BR-23a** Kode insentif tidak dapat dimasukkan saat membayar kode bayar
  angsuran (`INSENTIF_TIDAK_BERLAKU_ANGSURAN`). Pembayaran lunas kode bayar
  SPPT saat permohonan `DIAJUKAN` (BR-21) mengikuti aturan insentif yang ada.

### 3.7 Data pribadi dan notifikasi

- **BR-24** Cek angsuran publik memakai kode bayar SPPT, bukan NOP. Respons
  publik **tidak pernah** memuat NIK, nomor HP, atau foto KTP. Nama ditampilkan
  dimasking: setiap kata ditampilkan 2 karakter pertama, sisanya `*` (contoh:
  "Budi Santoso" → "Bu** Sa*****"). Asumsi, Q14/D13.
- **BR-25** NIK dan nomor HP disimpan terenkripsi; foto KTP hanya dapat dibuka
  petugas dan Kepala UPPRD yang berwenang atas permohonan itu; setiap akses
  dan keputusan dicatat di audit log (Pergub Ps. 7).
- **BR-26** Pengingat SMS dikirim pukul 08.00 WIB pada tanggal (jatuh tempo
  angsuran − 3 hari kalender), hanya untuk angsuran yang masih `BELUM_BAYAR`
  dan pemohon yang memberi persetujuan SMS. Maksimal satu SMS per angsuran.
  Asumsi kanal SMS, Q15/D14; jam 08.00 adalah Usulan.

## 4. Alur dan status

### 4.1 Alur utama

1. WP membuka e-Bayar, memasukkan kode bayar SPPT, memilih *n*, melihat
   simulasi jadwal (BR-06, BR-09 s.d. BR-12).
2. WP mengisi data dan mengunggah KTP, lalu mengirim. Sistem menjalankan
   BR-01 s.d. BR-07 dan membuat permohonan `DIAJUKAN` dengan batas keputusan
   (BR-08b).
3. Petugas UPPRD memeriksa identitas; Kepala UPPRD menyetujui atau menolak.
4. Jika disetujui, sistem membentuk jadwal dan kode bayar angsuran, menerbitkan
   keputusan, dan mengirim SMS (BR-08d, BR-08f).
5. WP atau pihak lain membayar setiap kode bayar angsuran di e-Bayar atau
   Bank Mitra; bank melakukan inquiry lalu payment; sistem menerbitkan NTPD.
6. Setelah angsuran terakhir dibayar, tagihan SPPT menjadi `LUNAS`; BPHTB dan
   SKL membaca status itu seperti biasa.

### 4.2 Status permohonan

```mermaid
stateDiagram-v2
    [*] --> DIAJUKAN: pengajuan lolos BR-01..BR-07
    DIAJUKAN --> DISETUJUI: Kepala UPPRD setuju
    DIAJUKAN --> DITOLAK: Kepala UPPRD tolak (alasan wajib)
    DIAJUKAN --> DIBATALKAN: kode bayar SPPT dibayar lunas (BR-21)
    DISETUJUI --> SELESAI: semua angsuran LUNAS
    DITOLAK --> [*]
    DIBATALKAN --> [*]
    SELESAI --> [*]
```

`DITOLAK` dan `DIBATALKAN` membuat tagihan kembali dapat diajukan lagi jika
masih memenuhi BR-01 s.d. BR-06.

### 4.3 Status angsuran dan tagihan

| Entitas | Status | Transisi |
| --- | --- | --- |
| Angsuran | `BELUM_BAYAR` → `LUNAS` | Pembayaran kode bayar angsuran sukses (BR-14) |
| Angsuran (turunan, bukan status tersimpan) | *terlambat* | `BELUM_BAYAR` dan tanggal hari ini (WIB) > jatuh tempo |
| Tagihan SPPT | `BELUM_BAYAR` → `LUNAS` | Tanpa angsuran: seperti sekarang. Dengan angsuran: saat angsuran terakhir `LUNAS` (BR-19) |

## 5. Kebutuhan data, API, dan integrasi

### 5.1 Data (baru)

| Tabel | Kolom utama |
| --- | --- |
| `permohonan_angsuran` | `id`, `nomor_permohonan`, `tagihan_id`, `nop`, `tahun_pajak`, `pokok`, `kode_insentif`, `potongan`, `pokok_diangsur`, `jumlah_angsuran`, `nama_pemohon`, `nik_enc`, `no_hp_enc`, `setuju_sms`, `foto_ktp_ref`, `upprd_id`, `status`, `tanggal_pengajuan` (date WIB), `batas_keputusan` (date WIB), `diputuskan_oleh`, `diputuskan_at` (timestamptz UTC), `alasan_tolak`, `nomor_keputusan`, `created_at`, `updated_at` |
| `angsuran` | `id`, `permohonan_id`, `ke`, `nominal`, `jatuh_tempo` (date WIB), `kode_bayar` (unik, 16 digit; kosong sampai dibentuk, BR-13), `status`, `ntpd`, `dibayar_at`, `denda_dibayar`, `total_dibayar`. Baris dibuat saat pengajuan (BR-08e) |
| `audit_log` | `id`, `aktor`, `aksi`, `objek`, `objek_id`, `waktu`, `detail` |
| `kalender_libur` | `tanggal`, `keterangan` |

Kolom nominal bertipe integer. Kolom tanggal aturan bisnis bertipe `date`
berisi tanggal WIB; kolom waktu bertipe `timestamptz` (UTC).

### 5.2 API publik (baru)

Semua error memakai format yang ada: `{"error": {"code": "...", "message": "..."}}`.

| Endpoint | Fungsi | Catatan |
| --- | --- | --- |
| `POST /angsuran/simulasi` | Body `{kode_bayar, jumlah_angsuran, kode_insentif?}` → jadwal yang akan diajukan (BR-10, BR-12), potongan, daftar *n* yang valid | Tidak mengubah data, tidak mencadangkan kuota. Error BR-01 s.d. BR-06, BR-23 |
| `POST /angsuran` | Multipart: `kode_bayar`, `jumlah_angsuran`, `nama`, `nik`, `no_hp`, `setuju_sms`, `foto_ktp`, `kode_insentif` (opsional) → `201 {id, nomor_permohonan, status:"DIAJUKAN", batas_keputusan, potongan, jadwal}` | Wajib `Idempotency-Key` (koneksi tidak stabil). Error: `TAGIHAN_TIDAK_DITEMUKAN` 404; `TAGIHAN_SUDAH_LUNAS`, `PERMOHONAN_AKTIF_SUDAH_ADA` 409; `BUKAN_TAHUN_BERJALAN`, `POKOK_DI_BAWAH_MINIMUM`, `LEWAT_BATAS_PENGAJUAN`, `JUMLAH_ANGSURAN_TIDAK_VALID`, `INSENTIF_TIDAK_BERLAKU_ANGSURAN`, error validasi insentif yang ada 422; `DATA_TIDAK_VALID` 400 |
| `GET /angsuran/{kode_bayar_sppt}` | Status permohonan, nama dimasking, alamat objek, dan jadwal `[{ke, nominal, jatuh_tempo, kode_bayar, status, denda_hari_ini, total_hari_ini}]` | Tanpa NIK/HP (BR-24). Kode bayar angsuran hanya tampil setelah `DISETUJUI`. Rate limit (NFR-05). Asumsi: alamat objek tersedia di data SPPT, Q6 |

### 5.3 API internal UPPRD (baru, wajib login, Tahap 1)

| Endpoint | Fungsi |
| --- | --- |
| `GET /internal/permohonan?status=&terlambat=` | Daftar permohonan untuk UPPRD pengguna |
| `GET /internal/permohonan/{id}` | Detail, termasuk NIK, HP, foto KTP (dicatat di audit log) |
| `POST /internal/permohonan/{id}/catatan` | Catatan petugas |
| `POST /internal/permohonan/{id}/setujui` | Kepala UPPRD saja. Menetapkan jadwal, membentuk kode bayar, menerbitkan keputusan (BR-08d/e). `403 BUKAN_WEWENANG` untuk UPPRD lain; `409 JADWAL_TIDAK_MUAT` (BR-08e) |
| `POST /internal/permohonan/{id}/tolak` | Kepala UPPRD saja. Body `{alasan}` wajib (BR-08c) |
| `GET /internal/permohonan/{id}/keputusan` | Dokumen keputusan (PDF) |

### 5.4 Perubahan API yang ada (Tahap 2)

| Endpoint | Perubahan |
| --- | --- |
| `GET /tagihan/{kode_bayar}` | Menerima kode bayar angsuran: mengembalikan `jenis:"ANGSURAN"`, `angsuran_ke`, nominal, denda per hari ini (BR-16), jatuh tempo, status. Untuk kode bayar SPPT dengan permohonan `DISETUJUI`: `409 TAGIHAN_DALAM_ANGSURAN` (BR-22). Field baru opsional; field lama tidak berubah |
| `POST /tagihan/{kode_bayar}/bayar` | Menerima kode bayar angsuran; tetap wajib `Idempotency-Key`; menghasilkan NTPD per angsuran; menolak kode bayar SPPT yang sedang diangsur (BR-22) |
| `POST /insentif/validasi` | Menolak kode bayar angsuran (BR-23a); logikanya dipakai ulang untuk validasi saat pengajuan (BR-23) |

### 5.5 Integrasi

- **Bank Mitra (CR, D5/D6):** kode bayar angsuran 16 digit; inquiry
  mengembalikan nominal yang sudah termasuk denda hari itu; bank membayar
  persis nominal inquiry; satu kode bayar sekali bayar; file setoran harian
  23.00 WIB satu baris per NTPD, termasuk NTPD angsuran; inquiry kode bayar
  SPPT yang sedang diangsur mengembalikan error `TAGIHAN_DALAM_ANGSURAN` yang
  perlu ditampilkan bank sebagai pesan ke WP. CR dikirim paling
  lambat 12 Februari 2027 agar disetujui sebelum antrean bank terbuka setelah
  19 Februari (`PLAN.md`).
- **Rekonsiliasi Perbendaharaan:** setiap baris file bank dicocokkan ke tepat
  satu `angsuran` (atau tagihan biasa) melalui NTPD.
- **BPHTB dan SKL:** tidak ada perubahan kontrak; tetap membaca `BELUM_BAYAR`/
  `LUNAS` (BR-19).
- **SMS gateway yang ada:** untuk BR-08f dan BR-26.

## 6. Kriteria penerimaan

Data uji kecuali disebut lain: SPPT tahun 2027, jatuh tempo SPPT 31 Agustus
2027, status `BELUM_BAYAR`, `max_angsuran` = 3, tanpa hari libur di kalender.

**Pengajuan**

- **AC-01** Pokok Rp2.000.000, diajukan Senin 15 Maret 2027 dengan *n* = 3 →
  `201`, status `DIAJUKAN`, `batas_keputusan` = 2027-03-22.
- **AC-02** Pokok Rp1.999.999 → `422 POKOK_DI_BAWAH_MINIMUM`.
- **AC-03** Tagihan tahun pajak 2026, diajukan 15 Maret 2027 →
  `422 BUKAN_TAHUN_BERJALAN`.
- **AC-04** Diajukan 2 Agustus 2027 → `422 LEWAT_BATAS_PENGAJUAN`. Diajukan 1
  Agustus 2027 dengan *n* = 2 → `422 JUMLAH_ANGSURAN_TIDAK_VALID` (hanya ada
  slot 30 Agustus).
- **AC-05** *n* = 1 atau *n* = 4 → `422 JUMLAH_ANGSURAN_TIDAK_VALID`.
- **AC-06** Tagihan sudah punya permohonan `DIAJUKAN` → `409
  PERMOHONAN_AKTIF_SUDAH_ADA`.
- **AC-07** Request `POST /angsuran` dikirim dua kali dengan `Idempotency-Key`
  dan body sama → satu permohonan, respons identik.

**Persetujuan dan jadwal**

- **AC-08** Pokok Rp2.500.000, *n* = 3, tanpa insentif, diajukan 15 Maret 2027
  dan disetujui 18 Maret 2027 → jatuh tempo
  2027-03-30, 2027-04-30, 2027-05-30; nominal 833.333, 833.333, 833.334; tiga
  kode bayar unik 16 digit; status tagihan SPPT tetap `BELUM_BAYAR`; keputusan
  bernomor memuat ketiga nominal dan tanggal.
- **AC-09** Diajukan 20 Maret 2027, *n* = 3 → jadwal di simulasi dan respons
  pengajuan 2027-04-30, 2027-05-30, 2027-06-30 (30 Maret kurang dari 14 hari).
- **AC-10** Fungsi jadwal dengan tanggal pengajuan 10 Februari 2027, *n* = 3
  → 2027-02-28, 2027-03-30, 2027-04-30.
- **AC-11** Diajukan 15 Juni 2027, *n* = 2 → jadwal 2027-06-30, 2027-07-30.
  Disetujui 25 Juni 2027 (kurang dari 7 hari sebelum angsuran ke-1) → jadwal
  digeser menjadi 2027-07-30, 2027-08-30; *n* dan nominal tetap; keputusan
  memuat jadwal hasil geser.
- **AC-11b** Diajukan 15 Juni 2027, *n* = 3 → jadwal 2027-06-30, 2027-07-30,
  2027-08-30. Disetujui 25 Juni 2027 → `409 JADWAL_TIDAK_MUAT` (geser ke 30
  September melewati jatuh tempo SPPT); *n* tidak diubah sistem; permohonan
  hanya dapat ditolak.
- **AC-12** Kepala UPPRD kecamatan lain mencoba menyetujui → `403
  BUKAN_WEWENANG`. Petugas (bukan kepala) mencoba menyetujui → `403`.
- **AC-13** Tolak tanpa alasan → `400`; dengan alasan → `DITOLAK`, SMS
  terkirim jika `setuju_sms`.
- **AC-14** Permohonan `DIAJUKAN` 15 Maret 2027 belum diputuskan pada 23 Maret
  2027 → tampil *terlambat diputuskan*; status tetap `DIAJUKAN`.

**Pembayaran dan denda**

- **AC-15** Angsuran 833.333 jatuh tempo 2027-04-30: dibayar 30 April 2027 →
  denda 0; dibayar 1 Mei 2027 → denda 8.333, inquiry 841.666; dibayar 30 Mei
  2027 → denda 8.333; dibayar 31 Mei 2027 → denda 16.666.
- **AC-16** Pembayaran 30 April 2027 pukul 23.30 WIB (16.30 UTC) → tidak
  terlambat; 1 Mei 2027 pukul 00.10 WIB (30 April 17.10 UTC) → terlambat 1
  bulan.
- **AC-17** Angsuran yang sama dibayar lebih dari 24 bulan setelah jatuh tempo
  → denda = 24% × nominal (dibulatkan ke bawah).
- **AC-18** Kode bayar angsuran yang sudah `LUNAS` dibayar lagi dengan
  `Idempotency-Key` baru → ditolak; dengan `Idempotency-Key` dan body sama →
  respons dan NTPD yang sama, tidak ada pembayaran baru.
- **AC-19** Setelah angsuran ke-1 dan ke-2 dari 3 dibayar → tagihan SPPT
  `BELUM_BAYAR` dan BPHTB tetap menolak transaksi; setelah ke-3 dibayar →
  `LUNAS`, permohonan `SELESAI`.
- **AC-20** Permohonan `DISETUJUI` (AC-08): inquiry kode bayar SPPT di
  e-Bayar atau bank → `409 TAGIHAN_DALAM_ANGSURAN`. Angsuran ke-1 dibayar,
  lalu kode bayar angsuran ke-2 dan ke-3 dibayar 20 April 2027 → tanpa denda,
  dua NTPD terpisah, tagihan `LUNAS`, permohonan `SELESAI`.
- **AC-21** Permohonan `DIAJUKAN` dengan kode insentif, kode bayar SPPT dibayar
  lunas → permohonan `DIBATALKAN`, cadangan kuota insentif dilepas.
- **AC-22** `insentif_angsuran_aktif` = true. Pokok Rp2.500.000, *n* = 3, kode
  insentif valid 10% → potongan 250.000, nominal 750.000 × 3. Kode insentif
  valid 30% → potongan dibatasi 500.000, nominal 666.666, 666.666, 666.668.
  Kode insentif dimasukkan saat membayar kode bayar angsuran → `422
  INSENTIF_TIDAK_BERLAKU_ANGSURAN`. Dengan parameter = false, kode insentif
  pada pengajuan → `422 INSENTIF_TIDAK_BERLAKU_ANGSURAN`.
- **AC-23** File setoran bank berisi 3 NTPD angsuran → ketiganya cocok ke
  tepat satu baris `angsuran` masing-masing; tidak ada selisih nominal.

**Cek angsuran dan notifikasi**

- **AC-24** `GET /angsuran/{kode_bayar_sppt}` untuk pemohon "Budi Santoso" →
  `nama` = "Bu** Sa*****"; respons tidak memuat field `nik`, `no_hp`, atau
  referensi foto KTP. Kode bayar tidak dikenal → `404`.
- **AC-25** Lebih dari batas rate limit (NFR-05) dari satu IP → `429`.
- **AC-26** Angsuran jatuh tempo 2027-04-30 masih `BELUM_BAYAR` → satu SMS pada
  27 April 2027 pukul 08.00 WIB; jika sudah dibayar sebelum itu atau
  `setuju_sms` = false → tidak ada SMS.

## 7. Kebutuhan non-fungsional

- **NFR-01 Kanal mobile.** Halaman pengajuan dan cek angsuran dapat dipakai di
  ponsel dengan lebar layar 360 px; foto KTP dikompresi di sisi klien sebelum
  unggah (Usulan).
- **NFR-02 Koneksi tidak stabil.** Semua endpoint yang mengubah data wajib
  `Idempotency-Key`; submit ulang tidak membuat data ganda.
- **NFR-03 Kinerja (Usulan, perlu disepakati).** p95 waktu respons ≤ 2 detik
  untuk `GET /tagihan`, `GET /angsuran`, dan inquiry bank pada beban puncak
  minggu terakhir sebelum 31 Agustus; uji beban sebelum 14 Agustus.
- **NFR-04 Ketersediaan (Usulan, perlu disepakati).** Target 99,5% per bulan
  di luar jadwal pemeliharaan; tidak ada deploy selama freeze 14–31 Agustus.
- **NFR-05 Keamanan endpoint publik (Usulan).** Rate limit 10 request/menit
  per IP untuk `GET /angsuran/*` dan `POST /angsuran/simulasi`; respons 404
  untuk kode bayar tidak dikenal tidak membedakan alasan.
- **NFR-06 Pelindungan data (Pergub Ps. 7).** NIK dan nomor HP dienkripsi saat
  disimpan; foto KTP di storage privat; akses hanya peran berwenang; seluruh
  akses data pribadi dan keputusan tercatat di audit log. Masa retensi
  mengikuti ketentuan Hukum/PDP (Q14).
- **NFR-07 Kompatibilitas.** Kontrak ke BPHTB, SKL, dan bank yang ada tidak
  berubah selain yang disepakati dalam CR; field baru di respons bersifat
  tambahan.
- **NFR-08 Waktu.** Semua aturan tanggal dihitung dalam WIB; diuji di sekitar
  pergantian hari 00.00 WIB (17.00 UTC).
- **NFR-09 Observabilitas.** Log terstruktur untuk pengajuan, keputusan, dan
  pembayaran angsuran; laporan harian jumlah permohonan per status per UPPRD
  dan permohonan terlambat diputuskan.
