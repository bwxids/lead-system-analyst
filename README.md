# e-Bayar PBB-P2: Fitur Angsuran — Tes Take-Home Lead System Analyst

Data, nama instansi, dan peraturan di repo ini **fiktif**, dibuat untuk tes.

## Situasi

Kamu baru bergabung sebagai **Lead System Analyst** di Pusdatin. Hari ini
(dalam cerita) **Rabu, 3 Februari 2027**. Pimpinan meminta fitur
**pembayaran PBB-P2 secara angsuran** di e-Bayar, layanan pembayaran online
yang sudah berjalan. Bahan yang kamu terima ada di `brief/`:

| File | Isi |
| --- | --- |
| `brief/01-memo-kabid.md` | Permintaan Kepala Bidang Pendapatan |
| `brief/02-kutipan-pergub.md` | Kutipan peraturan tentang angsuran |
| `brief/03-notulen-rapat.md` | Notulen rapat koordinasi |
| `brief/04-catatan-teknis-pusdatin.md` | Kondisi sistem, integrasi bank, tim, dan jadwal |
| `brief/05-email.md` | Email lanjutan dari stakeholder |
| `docs/draft-spec-v0.md` | Draft spec dari analis junior, minta direview |

Seperti di dunia nyata, bahan ini **tidak lengkap dan tidak selalu
konsisten**. Stakeholder tidak bisa dihubungi selama tes: tulis
pertanyaanmu, tetapkan asumsi sementara, lalu lanjutkan.

Kamu **boleh dan diharapkan memakai AI assistant** (Claude, ChatGPT,
Copilot, Cursor, dan sejenisnya). Yang kami nilai adalah hasil akhirnya dan
cara kamu mengarahkan AI.

## Tugas

Isi file berikut (template sudah ada):

1. **`SPEC.md`** — spesifikasi fitur angsuran yang bisa dipakai tim
   developer dan QA tanpa menebak: lingkup, aktor, aturan bisnis, alur dan
   status, kebutuhan data/API dan integrasi, kriteria penerimaan, kebutuhan
   non-fungsional. Bagian yang belum pasti ditandai sebagai asumsi dan
   dirujuk ke pertanyaan di `QUESTIONS.md`.
2. **`QUESTIONS.md`** — pertanyaan untuk stakeholder yang siap dikirim:
   ditujukan ke siapa, prioritas, opsi jawaban, rekomendasimu, dan asumsi
   sementara yang kamu pakai di spec.
3. **`PLAN.md`** — rencana delivery untuk tim (maks. ±2 halaman): apakah
   target 1 Maret realistis, tahapan rilis, pembagian pekerjaan, dependensi,
   dan risiko.
4. **`REVIEW.md`** — review atas `docs/draft-spec-v0.md` untuk analis
   junior.
5. **`DECISIONS.md`** — keputusan penting yang kamu ambil beserta opsi dan
   alasannya.
6. **`AI_LOG.md`** — prompt penting dan koreksi yang kamu lakukan terhadap
   AI.

Tidak perlu menulis kode. Diagram boleh (mis. Mermaid di Markdown), tidak
wajib.

## Ketentuan

- Sumber fakta hanya `brief/` dan `docs/`. Jangan mengarang isi peraturan,
  jawaban stakeholder, atau angka. Jika kamu menambahkan sesuatu yang tidak
  ada di sumber, tandai sebagai asumsi atau usulan.
- Jangan mengubah file di `brief/` dan `docs/`.
- Tulis dalam Bahasa Indonesia. Istilah teknis (API, status, idempotency)
  boleh dalam bahasa Inggris.
- Commit secara bertahap.
- Waktu pengerjaan **3 jam**, sesuai sesi tes (Sesi I, pukul 09.00–12.00 WIB).
  Lebih baik spec yang ringkas dan tepat daripada panjang.

## Yang dinilai

Ketelitian membaca sumber, kualitas spec (bisa dibangun dan diuji),
kepemimpinan (rencana, review, komunikasi dengan stakeholder), dan proses
kerja (commit, `DECISIONS.md`, `AI_LOG.md`).

## Pengumpulan

1. Commit semua pekerjaanmu.
2. Zip **seluruh folder repo ini, termasuk folder tersembunyi `.git`** (riwayat
   commit ikut dinilai), tanpa `node_modules/` dan `.venv/`. Buka zip-nya dan
   pastikan folder `.git` ada di dalamnya.
3. Beri nama `P-xxxx_lead-system-analyst.zip` (P-xxxx = nomor ujianmu di lampiran
   pengumuman), lalu unggah lewat Google Form
   *Unggah Jawaban — Sesi I* paling lambat **12.15 WIB**. Waktu kirim di Google Form yang menjadi acuan.

Yang dinilai: keenam file di atas. Setelah itu ada sesi live 45 menit: membahas hasilmu dan simulasi singkat diskusi dengan stakeholder.
