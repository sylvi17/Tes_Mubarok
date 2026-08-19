### Soal 5 — Pengujian Fitur Cari Produk

Saat kasir mengetik di kolom pencarian, sistem mencocokkan kata kunci terhadap nama produk (case-insensitive, sebagian kata) dan kode/barcode produk secara bersamaan, lalu menampilkan hasil yang cocok, atau pesan "data tidak ditemukan" kalau kosong.

- Kata kunci `"Kecap"` → cocok dengan nama produk yang mengandung kata itu → **muncul hasil**.
- Kata kunci `"KeCaP"` → sistem menyamakan huruf ke lowercase sebelum dibandingkan → **hasil sama seperti pencarian "kecap"**.
- Kata kunci berupa barcode, misal `"8991234567890"` → dicocokkan ke kolom kode/barcode, bukan nama → **produk dengan barcode itu muncul**.
- Kata kunci `"xxzzxx"` → tidak cocok dengan nama maupun barcode manapun → sistem menampilkan **pesan "data tidak ditemukan"**, bukan halaman kosong tanpa keterangan.
- Kolom dikosongkan lalu submit → sistem tidak melakukan filter apa pun → **menampilkan seluruh daftar produk** (atau pesan ajakan mengisi kata kunci), bukan error.