### Soal 2 — Pengujian Alur Retur Barang

**(a) Retur normal** — kasir memilih transaksi asal, memilih produk "Sabun Cuci Piring" dengan qty beli 3, lalu memasukkan qty retur 1 dan menandai kondisi barang "baik". Sistem menjalankan alur retur standar: cek qty retur ≤ qty beli (lolos) → proses pengembalian uang sejumlah harga 1 pcs ke pembeli → karena kondisi "baik", sistem menambah stok gudang produk itu sebanyak 1. Hasil yang diharapkan: uang kembali dan stok bertambah.

**(b) Retur barang rusak** — kasir memilih produk "Gelas Kaca", qty beli 2, qty retur 1, kondisi ditandai "rusak, tidak layak jual ulang". Alurnya sama sampai tahap pengembalian uang (tetap diproses), tapi di titik "update stok" sistem mengecek flag kondisi barang: karena rusak, stok tidak ditambah, dan sistem malah mencatat 1 pcs sebagai kerugian toko di laporan terpisah.

**(c) Retur melebihi qty beli** — kasir memilih "Minyak Goreng 1L" dengan qty beli 2, tapi memasukkan qty retur 5. Di langkah pengecekan pertama (qty retur ≤ qty beli), sistem langsung gagal dan menolak seluruh proses — tidak ada uang yang keluar, tidak ada stok yang berubah, muncul pesan "Qty retur (5) melebihi qty pembelian (2)".