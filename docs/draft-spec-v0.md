# Spesifikasi Fitur Angsuran PBB-P2 (Draft v0)

Penyusun: Analis Junior, Pusdatin · 2 Februari 2027 · Status: draft untuk review

## 1. Latar Belakang

Fitur ini memungkinkan Wajib Pajak membayar PBB-P2 secara bertahap
(angsuran) melalui e-Bayar sehingga tunggakan berkurang dan kepuasan WP
meningkat. Fitur ini akan meningkatkan PAD secara signifikan.

## 2. Ruang Lingkup

- Pengajuan angsuran oleh WP.
- Pembayaran angsuran.
- Cek angsuran.
- Pengingat WhatsApp.

## 3. Aturan Bisnis

1. WP dapat mengajukan angsuran untuk semua tagihan PBB-P2 yang belum lunas.
2. Jumlah angsuran 2 sampai 12 kali sesuai pilihan WP.
3. Pengajuan langsung disetujui sistem jika data lengkap.
4. Nominal angsuran = pokok / jumlah angsuran, dibulatkan 2 desimal.
   Contoh: Rp2.500.000 / 3 = Rp833.333,33.
5. Jatuh tempo angsuran setiap tanggal 30, dihitung dari tanggal server.
6. Jika insentif dipakai, potongan diterapkan pada setiap angsuran
   (maksimal Rp500.000 per angsuran).
7. Keterlambatan dikenai denda 2% per bulan dari sisa pokok.
8. Setelah angsuran pertama dibayar, status tagihan menjadi `LUNAS` agar WP
   bisa langsung mengurus BPHTB.

## 4. API

### `POST /angsuran`

Request: `{ "nop": "...", "jumlah_angsuran": 3, "nik": "...", "no_hp": "..." }`
Response `201`: data angsuran dan jadwal.

### `GET /angsuran?nop={nop}`

Publik (tanpa login). Response:

```json
{ "nop": "317505000300300050", "nama_wp": "Budi Santoso", "nik": "3174012345670001",
  "alamat": "Jl. Contoh No. 1", "no_hp": "081234567890",
  "jadwal": [ { "ke": 1, "nominal": 833333.33, "jatuh_tempo": "2027-02-30", "status": "BELUM_BAYAR" } ] }
```

### `POST /angsuran/{id}/bayar`

Membayar angsuran berikutnya. Memakai kode bayar SPPT yang sama; bank
menerima nominal angsuran. Tidak perlu `Idempotency-Key` karena nominalnya
kecil.

## 5. Kriteria Penerimaan

- Sistem dapat membuat angsuran dengan benar.
- Denda dihitung dengan benar.
- Halaman cepat dan user-friendly.
- Sistem aman.

## 6. Non-Fungsional

- Sistem harus 100% tersedia.
- Response time harus cepat.
