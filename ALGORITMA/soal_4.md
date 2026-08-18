### Soal 4 — Pembayaran Gabungan (Split Payment, tagihan Rp 250.000)

Setiap kali kasir menambahkan satu input metode pembayaran, sistem menjumlahkan nominal itu ke total yang sudah dibayar sejauh ini, lalu membandingkannya dengan total tagihan. Selama total dibayar masih kurang dari tagihan, status tetap "belum lunas" dan sistem menampilkan sisa yang masih harus dibayar.

Untuk kasus di soal: input tunai Rp 100.000 → sisa Rp 150.000 (belum lunas). Input kartu Rp 100.000 → sisa Rp 50.000 (belum lunas). Input tunai terakhir Rp 60.000 → total dibayar jadi Rp 260.000, melebihi tagihan Rp 250.000, sehingga status berubah jadi "lunas".

Begitu total dibayar melebihi tagihan, sistem menghitung selisihnya (Rp 10.000) dan secara otomatis mengklasifikasikannya sebagai uang kembalian, bukan menambah ke metode manapun. Nominal Rp 60.000 yang benar-benar diinput kasir tetap dicatat apa adanya untuk keperluan rekonsiliasi kas fisik di laci, tapi nilai yang dianggap "melunasi tagihan" dibatasi maksimal sebesar tagihan itu sendiri — sisanya otomatis masuk field kembalian di struk.