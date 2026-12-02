# REVIEW.md — Review `docs/draft-spec-v0.md`

Untuk: Analis Junior, Pusdatin · Dari: Lead System Analyst · 3 Februari 2027

## Ringkasan

Terima kasih sudah bergerak cepat. Draft ini punya kerangka yang baik
(latar belakang, lingkup, aturan, API, kriteria, NFR), ringkas, dan sudah
memikirkan kebutuhan keluarga WP ikut membayar. Itu modal yang bagus.

Namun draft ini **belum bisa dikirim ke tim dev Kamis ini**. Ada 8 temuan
**Kritis**: beberapa aturan bertentangan dengan Pergub 7/2027 atau dengan
kondisi sistem dan bank di catatan teknis, sehingga kalau dibangun apa
adanya, fitur bisa melanggar aturan, membuka data pribadi, atau tidak bisa
dibayar lewat bank. Beberapa angka (2–12 kali, denda 2%, potongan Rp500.000
per angsuran) tidak ada di sumber mana pun; kemungkinan berasal dari AI.

Untuk Kamis, tim dev akan menerima `SPEC.md` v1.0 yang sudah memperbaiki
temuan di bawah. Mohon pelajari selisihnya dengan draft ini; kita bahas
bersama di sesi 30 menit (usulan: Jumat, 5 Februari).

Prioritas: **Kritis** = salah secara hukum/teknis atau berisiko data;
**Tinggi** = membuat dev/QA harus menebak; **Sedang/Rendah** = kualitas.

## Temuan

| # | Bagian | Temuan | Kenapa penting | Saran perbaikan | Prioritas |
| --- | --- | --- | --- | --- | --- |
| 1 | §3 aturan 1 | "Semua tagihan PBB-P2 yang belum lunas" bisa diangsur. | Pergub Ps. 2 membatasi pada SPPT **tahun pajak berjalan** dengan pokok **≥ Rp2.000.000**. Memo memang menyasar tunggakan 2024–2026, tetapi itu bertentangan dengan Pergub dan harus ditanyakan, bukan diikuti diam-diam. | Tulis syarat kelayakan sesuai Pergub (SPEC BR-02, BR-04) dan catat konflik dengan memo sebagai pertanyaan (Q2). | Kritis |
| 2 | §3 aturan 2 | Jumlah angsuran 2–12 kali. | Pergub Ps. 3(1) paling banyak **6**; memo meminta maksimal **3**. Angka 12 tidak ada di sumber. | Batasi sesuai Pergub, nilai awal 3 sebagai parameter (SPEC BR-06, D8, Q7). | Kritis |
| 3 | §3 aturan 3 | Pengajuan langsung disetujui sistem. | Pergub Ps. 4(2): persetujuan **ditetapkan Kepala UPPRD** dalam bentuk keputusan, ≤5 hari kerja. Notulen juga mencatat kasus permohonan atas nama orang lain. Permintaan memo tidak bisa mengalahkan Pergub. | Sistem memeriksa dan menghitung, Kepala UPPRD memutuskan (SPEC BR-08a–e, D2). Tandai konflik dengan memo di Q1. | Kritis |
| 4 | §3 aturan 7 | Denda 2% per bulan dari sisa pokok. | Pergub Ps. 5: **1%** per bulan atau bagian bulan dari **angsuran yang terlambat**, maks 24 bulan. Tarif dan dasar hitung keduanya salah, dan angka 2% tidak ada di sumber. | Ikuti Pergub dan beri contoh angka (SPEC BR-15–BR-18, AC-15). | Kritis |
| 5 | §3 aturan 8 | Status `LUNAS` setelah angsuran pertama "agar WP bisa langsung mengurus BPHTB". | Pergub Ps. 6: lunas **setelah seluruh angsuran dibayar**. Aturan ini membuat BPHTB dan SKL meloloskan objek yang belum lunas. | Status SPPT tetap `BELUM_BAYAR` sampai angsuran terakhir; status angsuran di entitas terpisah (SPEC BR-19, D4). | Kritis |
| 6 | §4 `GET /angsuran?nop=` | Endpoint publik dengan NOP menampilkan nama lengkap, NIK, alamat, **dan nomor HP**. | NOP tercetak di dokumen jual beli dan mudah ditebak (berurutan per blok), jadi siapa pun bisa memanen NIK dan HP. Melanggar Pergub Ps. 7. Nomor HP bahkan tidak diminta memo. | Kunci akses kode bayar SPPT, nama dimasking, tanpa NIK/HP, rate limit (SPEC BR-24, NFR-05, Q14). | Kritis |
| 7 | §4 `POST /angsuran/{id}/bayar` | Memakai kode bayar SPPT yang sama; bank menerima nominal angsuran. | Catatan teknis §4: bank hanya menerima **nominal hasil inquiry** dan **satu kode bayar hanya bisa dibayar sekali**. Setelah angsuran pertama, bank menolak kode itu. Perbendaharaan juga butuh NTPD per angsuran. | Kode bayar baru per angsuran lewat CR resmi ke bank (SPEC BR-13, §5.5, D5, Q4). | Kritis |
| 8 | §4 `POST /angsuran/{id}/bayar` | "Tidak perlu `Idempotency-Key` karena nominalnya kecil." | API bayar yang ada **wajib** `Idempotency-Key`. Gunanya mencegah pembayaran ganda saat request diulang (WP sering memakai koneksi tidak stabil), bukan soal besar kecil nominal. | Wajibkan `Idempotency-Key` di semua endpoint yang mengubah data (SPEC NFR-02, AC-07, AC-18). | Kritis |
| 9 | §3 aturan 4, §4 contoh JSON | Nominal dibulatkan 2 desimal (Rp833.333,33); JSON memakai angka pecahan. | Semua nominal sistem dalam **Rupiah bulat**. Desimal menyebabkan selisih rekonsiliasi; contoh di memo pun tidak menjumlah ke pokok. | Rumus integer: floor(pokok ÷ n), sisa ke angsuran terakhir (SPEC BR-12, Q13). | Tinggi |
| 10 | §3 aturan 5, §4 contoh JSON | Jatuh tempo tanggal 30 "dihitung dari tanggal server"; contoh `"2027-02-30"`. | Februari tidak punya tanggal 30; server berjalan dalam **UTC**, sedangkan aturan tanggal memakai **WIB**. Tidak ada aturan angsuran terakhir ≤ jatuh tempo SPPT (Pergub Ps. 3(2)) dan batas pengajuan 30 hari (Ps. 4(1)). | Aturan tanggal lengkap dalam WIB beserta kasus batas (SPEC BR-05, BR-09–BR-11, AC-10, AC-16, Q9). | Tinggi |
| 11 | §3 aturan 6 | Potongan insentif per angsuran, maks Rp500.000 per angsuran. | Catatan teknis: insentif maks Rp500.000 **per tagihan**; dengan 3 angsuran potongan bisa jadi Rp1.500.000. Selain itu, apakah insentif berlaku untuk angsuran masih **diperdebatkan** (memo vs email Kasubid vs notulen). | Jangan memutuskan sendiri; catat sebagai pertanyaan dan asumsi (SPEC BR-23, D10, Q11). | Tinggi |
| 12 | §4 `POST /angsuran` | Request hanya NOP, NIK, nomor HP; tidak ada kode bayar, validasi, kode error, atau isi respons. | Siapa pun yang tahu NOP bisa mengajukan atas nama orang lain. Dev harus menebak validasi dan error. | Tambahkan kode bayar SPPT, foto KTP, urutan validasi, dan daftar kode error (SPEC BR-01–BR-07, §5.2). | Tinggi |
| 13 | §2 Ruang lingkup | Ada pengingat WhatsApp; tidak ada dashboard UPPRD, keputusan, rekonsiliasi, atau dampak ke BPHTB/SKL. | Belum ada kontrak WhatsApp (hanya SMS gateway). Bagian yang wajib menurut Pergub dan Perbendaharaan justru tidak ada. | Lingkup per tahap dan daftar "di luar lingkup" (SPEC §1, D14). | Tinggi |
| 14 | §5 Kriteria penerimaan | "Dengan benar", "cepat dan user-friendly", "aman". | Tidak bisa diuji: QA tidak tahu nilai yang diharapkan. | Tulis kriteria dengan data uji dan hasil pasti, mis. "pokok Rp2.500.000, 3 kali, disetujui 15 Maret 2027 → 833.333/833.333/833.334, jatuh tempo 30 Mar/30 Apr/30 Mei" (SPEC §6). | Tinggi |
| 15 | Keseluruhan | Tidak ada aktor, alur/status, asumsi, atau daftar pertanyaan; tidak ada rujukan ke sumber. Konflik antarsumber tidak disebut. | Pembaca tidak bisa membedakan aturan dari Pergub, permintaan memo, atau tebakan. Konflik yang tidak ditulis akan meledak saat UAT. | Setiap aturan diberi rujukan sumber; konflik masuk `QUESTIONS.md`, asumsi di `DECISIONS.md`. | Tinggi |
| 16 | §6 Non-fungsional | "100% tersedia", "response time cepat". | 100% tidak mungkin dijanjikan; "cepat" tidak terukur. Tidak menyebut puncak beban Agustus, freeze 14–31 Agustus, atau koneksi mobile tidak stabil. | Target terukur dan ditandai usulan bila tidak ada di sumber (SPEC NFR-01–NFR-09). | Sedang |
| 17 | §1 Latar belakang | "Akan meningkatkan PAD secara signifikan." | Klaim tanpa data. Target di memo adalah tunggakan turun 30%, dan itu pun sulit dicapai karena Pergub hanya untuk tahun berjalan. | Kutip tujuan dari memo apa adanya dan sebut keterbatasannya. | Rendah |

## Catatan untuk belajar

1. **Setiap aturan harus bisa ditunjuk sumbernya.** Biasakan menulis
   "(Pergub Ps. 3(1))" atau "(memo poin 2)" di samping aturan. Kalau tidak
   bisa menunjuk sumbernya, tandai sebagai *asumsi* atau *usulan*.
2. **Saat sumber bertentangan, jangan memilih diam-diam.** Urutannya: aturan
   hukum (Pergub) → fakta sistem (catatan teknis) → permintaan stakeholder.
   Konflik ditulis sebagai pertanyaan dengan opsi dan rekomendasi.
3. **Periksa output AI terhadap sumber.** Tanda bahaya di draft ini: angka
   yang tidak ada di dokumen mana pun (12 kali, 2%, Rp500.000 per angsuran)
   dan alasan yang terdengar masuk akal tapi keliru ("nominal kecil, jadi
   tidak perlu idempotency"). Minta AI menyebut rujukan pasal untuk setiap
   aturan, lalu cocokkan sendiri.
4. **Uji contoh kamu sendiri.** Tanggal `2027-02-30` dan Rp833.333,33 akan
   ketahuan kalau contoh dihitung ulang sebelum dikirim.
5. **Pikirkan sistem di sekitarnya.** BPHTB, SKL, bank, rekonsiliasi, dan
   petugas UPPRD semuanya terdampak oleh satu aturan status atau kode bayar.

**Tindak lanjut:** baca `SPEC.md`, `QUESTIONS.md`, dan `DECISIONS.md`;
siapkan 3 hal yang menurutmu masih kurang di SPEC v1.0 untuk dibahas di sesi
kita. Kontribusi yang bagus akan masuk ke versi berikutnya atas namamu.
