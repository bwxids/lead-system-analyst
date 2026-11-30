# Catatan Teknis — e-Bayar PBB-P2 Saat Ini

Disusun oleh Koordinator Pusdatin, 28 Januari 2027. Untuk bahan spesifikasi
angsuran.

## 1. Gambaran

e-Bayar adalah layanan pembayaran PBB-P2 online: API Go + PostgreSQL dan
halaman web React. WP **tidak login**; WP mencari tagihan dengan kode bayar
yang tercetak di SPPT. Sebagian besar WP memakai ponsel, sering dengan
koneksi tidak stabil. Lalu lintas tertinggi terjadi di minggu terakhir
sebelum jatuh tempo SPPT (31 Agustus).

## 2. Data dan aturan yang sudah berjalan

- Satu tagihan = satu NOP (18 digit) untuk satu tahun pajak, dengan satu
  **kode bayar** (16 digit). Status tagihan: `BELUM_BAYAR` atau `LUNAS`.
- NOP tercetak di SPPT, di papan/dokumen jual beli tanah, dan mudah ditebak
  (berurutan per blok). Kode bayar hanya tercetak di SPPT.
- Semua nominal dalam Rupiah penuh (bilangan bulat). Semua aturan tanggal
  memakai tanggal kalender WIB; server dan database berjalan dalam UTC.
- Denda keterlambatan: 1% dari pokok per bulan atau bagian bulan, maksimal
  24 bulan. Membayar tepat pada tanggal jatuh tempo tidak terlambat.
- Program insentif: potongan dari pokok (persen atau nominal), **maksimal
  Rp500.000 per tagihan** sesuai Peraturan, punya `min_pokok`, kuota sebagai
  batas keras, dan masa berlaku. Kode insentif dimasukkan WP saat membayar.
- Total bayar = pokok − potongan + denda.

## 3. API yang ada

| Endpoint | Fungsi |
| --- | --- |
| `GET /tagihan/{kode_bayar}` | Data tagihan: NOP, nama WP, tahun pajak, pokok, denda per hari ini, jatuh tempo, status |
| `POST /insentif/validasi` | Hitung potongan untuk kode insentif (tidak mengubah data) |
| `POST /tagihan/{kode_bayar}/bayar` | Bayar lunas; wajib header `Idempotency-Key`; menghasilkan NTPD |

Format error: `{"error": {"code": "KODE_ERROR", "message": "..."}}`.
Request ulang dengan `Idempotency-Key` dan body yang sama mengembalikan
response yang sama tanpa mencatat pembayaran baru.

## 4. Integrasi Bank Mitra (fiktif)

- WP juga membayar lewat teller, ATM, dan mobile banking Bank Mitra dengan
  memasukkan kode bayar. Bank memanggil inquiry ke e-Bayar, lalu payment.
- **Bank hanya menerima pembayaran sebesar nominal hasil inquiry** (tidak
  bisa bayar sebagian).
- **Satu kode bayar hanya bisa dibayar satu kali**; setelah sukses, sistem
  bank menolak kode bayar itu.
- Rekonsiliasi: Bank mengirim file setoran harian pukul 23.00 WIB, satu
  baris per NTPD.
- Perubahan di sisi bank (format kode bayar baru, pembayaran sebagian, dll.)
  harus lewat change request resmi.

## 5. Sistem lain yang bergantung pada e-Bayar

- **Layanan BPHTB** (pajak jual beli tanah/bangunan) menolak transaksi jika
  PBB-P2 objeknya belum `LUNAS`.
- **Penerbitan SKL** (Surat Keterangan Lunas) membaca status `LUNAS`.
- Keduanya hanya mengenal `BELUM_BAYAR` dan `LUNAS`; status lain akan
  dianggap error oleh kode mereka saat ini.

## 6. Tim dan jadwal

- Tim e-Bayar: 2 backend developer, 1 frontend developer, 1 QA. Sampai 26
  Februari, 1 backend developer masih dipakai 50% untuk proyek lain.
- Siklus rilis: setiap Senin. **Pembekuan perubahan (freeze) 14–31 Agustus**
  karena puncak pembayaran.
- Notifikasi: yang tersedia sekarang hanya SMS gateway (dipakai untuk SMS
  kode insentif). Belum ada kontrak penyedia WhatsApp.
