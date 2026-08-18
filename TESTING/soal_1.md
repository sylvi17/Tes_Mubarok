### Soal 1 — Validasi Input Qty (asumsi stok tersedia = 20)

Saat kasir mengetik nilai di kolom Qty dan menekan Enter/pindah fokus, sistem menjalankan serangkaian pengecekan berurutan: apakah field diisi → apakah isinya angka → apakah bilangan bulat → apakah lebih dari 0 → apakah tidak melebihi stok. Skenario pengujian mengikuti tiap titik pengecekan ini:

- Input `1` → lolos semua pengecekan → **diterima**, baris ditambahkan ke keranjang.
- Input `5` → lolos semua pengecekan → **diterima**.
- Input `0` → gagal di pengecekan "lebih dari 0" → **ditolak**, "Qty minimal 1".
- Input `-3` → gagal di pengecekan yang sama → **ditolak**, "Qty tidak boleh negatif".
- Input `abc` → gagal di pengecekan "apakah angka" → **ditolak**, "Qty harus berupa angka".
- Input `2.5` → lolos pengecekan angka tapi gagal di "apakah bilangan bulat" → **ditolak**, "Qty harus bilangan bulat".
- Input `25` (stok hanya 20) → lolos semua pengecekan format, tapi gagal di pengecekan "qty vs stok" → **ditolak**, "Qty melebihi stok tersedia (20)".
- Field dikosongkan lalu submit → gagal di pengecekan paling awal → **ditolak**, "Qty wajib diisi".