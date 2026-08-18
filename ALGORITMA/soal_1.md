### Soal 1 — Hak Akses User (Role Kasir mencoba buka "Riwayat Pembelian & Harga Beli")

![Flowchart alur pengecekan hak akses](ASSETS/flowchart-hak-akses.svg)

Ketika Kasir login, sistem menyimpan role-nya (`Kasir`) di session/token — bukan di sisi tampilan (client), supaya tidak bisa dimanipulasi. Begitu user mencoba mengakses menu "Riwayat Pembelian & Harga Beli", baik lewat klik menu maupun ketik URL langsung, permintaan itu tetap harus melewati satu pintu pengecekan yang sama di server, karena keduanya pada akhirnya mengirim request yang sama ke backend.

Di titik ini sistem mencocokkan role user dengan daftar izin yang dimiliki role tersebut (lihat tabel `role_permissions` di Bagian 3). Kalau izin `lihat_riwayat_pembelian` tidak ada di daftar milik role Kasir, sistem langsung menolak dengan respons semacam 403 dan tidak mengirim data apa pun ke client — bukan sekadar menyembunyikan tampilannya. Percobaan ini idealnya juga dicatat di log audit. Kalau izin ada, baru sistem melanjutkan mengambil dan menampilkan data.

Poin intinya: validasi harus di server, bukan cuma menyembunyikan tombol menu di UI — karena soal ini secara sengaja menyinggung skenario "ketik URL langsung", yang hanya bisa dicegah lewat pengecekan server-side.