### Soal 4 — Pengujian Promo Berbasis Periode Waktu (promo tanggal 1–7)

Sistem mengecek promo dengan membandingkan tanggal transaksi terhadap tanggal mulai dan selesai promo yang tersimpan, memakai kondisi "tanggal transaksi berada di antara tanggal mulai dan tanggal selesai (kedua batas ikut dihitung)". Skenario pengujiannya mengikuti titik-titik batas ini:

- Transaksi tanggal 4 → berada di tengah rentang 1–7 → diskon **berlaku**.
- Transaksi tanggal 7 → tepat di batas akhir, tapi batas akhir ikut dihitung (inklusif) → diskon **tetap berlaku**.
- Transaksi tanggal 8 → sudah lewat dari batas akhir → diskon **tidak berlaku**, sistem otomatis kembali ke harga normal tanpa perlu ada yang mematikan promo secara manual.
- Transaksi tanggal 30/31 bulan sebelumnya → belum masuk rentang tanggal mulai → diskon **tidak berlaku**.