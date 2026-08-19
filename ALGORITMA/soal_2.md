### Soal 2 — Diskon Berjenjang + Voucher (Rp 480.000, voucher Rp 30.000)

Alur sistemnya: begitu transaksi selesai diinput, sistem pertama-tama mengecek apakah pembeli memakai voucher/kupon. Ini pengecekan yang menentukan cabang mana yang dijalankan, karena aturan toko bilang diskon berjenjang **tidak berlaku bersamaan** dengan voucher terpisah.

Karena di kasus ini pembeli memakai voucher Rp 30.000, sistem melewati perhitungan diskon berjenjang sepenuhnya — walaupun total belanja Rp 480.000 sebenarnya masuk rentang 300.000–499.999 yang biasanya dapat diskon 10%. Sistem langsung mengurangkan nilai voucher dari total belanja: Rp 480.000 − Rp 30.000 = **Rp 450.000**, dan itulah yang ditagihkan ke pembeli.

Kalau seandainya pembeli tidak pakai voucher, barulah sistem masuk ke cabang lain: mengecek total belanja terhadap 4 rentang diskon berjenjang, lalu menghitung potongannya dari situ.