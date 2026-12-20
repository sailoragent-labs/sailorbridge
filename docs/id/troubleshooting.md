[English](../troubleshooting.md) · [简体中文](../zh-CN/troubleshooting.md) · [日本語](../ja/troubleshooting.md) · [한국어](../ko/troubleshooting.md) · [Deutsch](../de/troubleshooting.md) · [Français](../fr/troubleshooting.md) · [Español](../es/troubleshooting.md) · [Português (BR)](../pt-BR/troubleshooting.md) · [Bahasa Indonesia](troubleshooting.md) · [हिन्दी](../hi/troubleshooting.md)

[← SailorBridge](README.md)

# Pemecahan masalah

Kode kedaluwarsa? Jalankan `sail login`. Jika komputer luring, periksa koneksinya dengan `sail host status`.

Periksa komputer dan folder dalam balasan di obrolan yang sama. Balasan pertama menandakan jendela tmux terhubung. Jika belum ada balasan, periksa permintaan izin di **Langsung**. Setujui hanya tindakan yang Anda pahami.

Jika jendela ditutup, buka lagi sesi tmux bernama sama di folder proyek lalu jalankan alatnya. Coba **Langsung** → **Hubungkan kembali**. Jika ada beberapa panel, periksa jalurnya. Nama saja tidak memulihkan percakapan alat.

Asisten tidak muncul? Masuk di komputer itu dan periksa akun dengan `sail account list`. Untuk OpenCode, jalankan di tmux dan segarkan daftar jendela.

**Obrolan** → **Kuota**

Periksa akun, komputer, batas jangka pendek dan mingguan, waktu pembacaan, dan jadwal pengaturan ulang. Akun aktif bisa saja kehabisan kuota.

[Balasan pertama](AGENTS.md) · [Mesin](machines.md) · [Kuota dan Akun](engine-accounts-and-pacing.md)

## Dapatkan kembali akses ke akun

| Yang terlihat | Yang perlu dilakukan |
| --- | --- |
| ID Kapten sudah diambil atau pendaftaran hari ini penuh | Coba ID lain yang tersedia. Jika batas harian pendaftaran gratis tercapai, kembali besok. Untuk ID berbayar, gunakan **Tautan penukaran** awal untuk menyelesaikan pendaftaran. |
| **Konfirmasi bahwa ini Anda** setelah memasukkan kata sandi | Gunakan autentikator, jalankan `sail confirm` di mesin yang telah disandingkan lalu masukkan kodenya, atau cocokkan angka yang ditampilkan di browser yang dikenal jika pilihan itu tersedia. Gunakan permintaan masuk terbaru. Jika kedaluwarsa, masuk lagi. |
| Terlalu banyak kegagalan masuk atau kode autentikator dipakai ulang | Setelah 5 kegagalan dalam 15 menit, penguncian bawaan berlangsung 15 menit. Tunggu selama waktu yang ditampilkan. Jika kode autentikator sudah dipakai, tunggu kode berikutnya. |
| Lupa kata sandi atau kode pemulihan kedaluwarsa | Jalankan `sail recover` di terminal mesin yang telah disandingkan. Pilih **Lupa kata sandi?** lalu masukkan ID Kapten dan kode 8 karakter yang ditampilkan. Kode berlaku 10 menit dan dapat dipakai sekali. Kode baru dari mesin itu menggantikan yang lama. Jika kredensial mesin ditolak, coba mesin lain yang telah disandingkan. Tanpa mesin tersanding yang dapat digunakan, Anda perlu mendaftarkan ID baru. |
| **Pemulihan akun menunggu berlaku** | Mesin yang disandingkan kurang dari 72 jam lalu mengharuskan masa tunggu 72 jam, termasuk setelah perbaikan yang mengganti kredensialnya. Untuk penyandingan yang lebih lama, verifikasi dua langkah yang aktif setidaknya 72 jam memerlukan kode autentikator untuk pemulihan langsung. Tanpa kode itu, ajukan permintaan 72 jam. Tunggu sampai waktu yang ditampilkan. Jika Anda tidak meminta pemulihan, pilih **Batalkan pemulihan ini** di perangkat yang masih masuk. |

## Mesin

- Jika kode penyandingan kedaluwarsa, jalankan `sail login` untuk membuat kode baru. Masukkan kode di **Pasangkan mesin baru**, pilih **Pasangkan**, lalu periksa nama dan detail mesin yang ditampilkan. Saat pertama kali menyandingkan mesin, baca dan setujui pemberitahuan, lalu pilih **Setujui mesin** dan tunggu hingga mesin tersambung.
- Jika mesin belum terhubung dalam 10 menit, jalankan `sail host status`. Perintah ini menampilkan status layanan dan jalur log. Di alamat yang sama, jalankan `sail login` untuk memulihkan layanan. Untuk `origin_mismatch`, jika ingin berganti alamat, `sail uninstall` menghapus data lokal SailorBridge, termasuk salinan kerja tugas. Lalu jalankan perintah pemasangan dari halaman **Mesin** aplikasi yang dituju dan pasangkan lagi.
- Jika pembaruan gagal, buka mesin di **Mesin** dan ikuti keterangan penyebab serta perintah perbaikan yang ditampilkan. Jika unduhan gagal, coba lagi nanti dengan `sail upgrade`. Jika penulisan gagal, periksa ruang disk dan gunakan akun yang memasang `sail`.

## Dapatkan jawaban di obrolan

- Jika mesin **Pemimpin** luring, obrolan proyek menyimpan pesan Anda dan mengirimkannya saat mesin terhubung kembali. Jika proyek tidak memiliki mesin yang dapat dipakai, tambahkan mesin dan kirim ulang pesan.
- Jika mesin AI memerlukan login, masuk di mesin yang disebutkan. Jika semua akun yang dapat dipakai **Pemimpin** kehabisan kuota, kirim ulang pesan setelah waktu pengaturan ulang. Jika model ditolak, ikuti petunjuk pembaruan mesin AI dan coba lagi, atau pilih akun serta model yang tersedia. [Akun mesin AI dan laju kerja](engine-accounts-and-pacing.md)
- Jika pesan masuk sebagai jawaban atas pertanyaan dan tidak sampai ke **Pemimpin**, jawab pertanyaan terbuka atau pilih **Hentikan** pada kartunya. Lalu kirim pesan. Jika kartu konfirmasi telah diganti atau dijawab, periksa kartu terbaru atau tugas sebelum bertindak.
- Jika berkas ditolak, gunakan obrolan proyek dan kirim paling banyak 4 lampiran per pesan, masing-masing hingga 5 MiB. Jenis yang didukung adalah PNG, JPEG, WebP, PDF, teks biasa, dan Markdown. Pilih ulang lampiran yang tidak tersedia. Unggahan yang belum dikirim kedaluwarsa setelah 24 jam. Saat akun menyentuh batas 1 GiB, tunggu ruang kosong ketika berkas terkirim kedaluwarsa setelah 30 hari. Untuk pesan yang terlalu besar, bagi teks menjadi beberapa pesan berukuran paling banyak 64 KiB.
- Dalam sesi agent, jika akun membutuhkan login atau kuota, tangani dahulu lalu pilih **Lanjutkan**. Jika sesi antartim mencapai batas putaran, penerima dapat memperpanjangnya 10 atau 20 putaran atau memilih **Putaran tanpa batas**. Pemrakarsa menunggu penerima. [Chat](chat.md)

## Cari tahu mengapa tugas menunggu

Buka tugas di **Daftar tugas**. Baca **Kenapa belum berjalan** sebelum memutuskan apakah perlu memulai ulang sesuatu.

| Yang menahan tugas | Yang perlu dilakukan |
| --- | --- |
| Pengiriman tugas dijeda atau tugas ini dijeda | Gunakan **Lanjutkan pembagian** untuk proyek atau **Lanjutkan** untuk tugas itu saja. |
| Mesin sibuk, proyek mencapai batas tugas, atau paket mencapai batas agent | Pekerjaan dimulai saat slot tersedia. Periksa **Pekerjaan bersamaan** untuk proyek atau **Batas paralel** di **Langganan** untuk akun Anda. |
| Tulis & Tinjau | Untuk tinjauan independen, buka **Tulis & Tinjau** di obrolan. Pilih penulis dan peninjau terpisah yang memenuhi syarat, misalnya jendela atau keluarga model lain. Simpan jika diminta. Peran berlaku untuk seluruh proyek, termasuk di komputer berbeda. |
| Mesin mencapai batas laju atau kehabisan kuota | Tunggu perkiraan waktu yang ditampilkan. Jika menunggu karena laju, **Beralih ke Tanpa Batas** mengubah pengaturan laju semua proyek setelah konfirmasi. Jika kuota habis, tugas memeriksa lagi dan dilanjutkan di mesin yang sama saat kuota kembali. |
| Tugas membutuhkan jawaban atau prasyarat | Pilih **Jawab** jika pertanyaan ditujukan kepada Anda. Setelah 5 menit menunggu jawaban, tugas melepaskan slot. Setelah dijawab, tugas berlanjut saat mesin asalnya kosong. Jika ada prasyarat, buka nomor tugas yang ditampilkan dan periksa hasilnya. |
| Mesin menolak tugas atau berhenti melapor | Baca alasan di bawah tugas. Mesin lain yang memenuhi syarat bisa mengambil tugas yang ditolak. Jika semua kandidat menolak, buka **Catatan mesin** untuk melihat alasannya. Jika mesin yang sedang bekerja kehilangan koneksi, mesin itu dapat melanjutkan jika kembali lebih dahulu. Setelah 30 menit tanpa pembaruan klaim, mesin lain dapat memulai dari awal. |
| **Belum Selesai** atau **Gagal** | Buka **Laporan serah terima** untuk melihat langkah terakhir, alasan, dan pekerjaan yang disimpan. Perbaiki masalah yang dilaporkan. Gunakan **Lanjutkan** jika tersedia untuk meneruskan tugas yang sama dari pekerjaan yang disimpan, atau **Ulangi** untuk memulai lagi. Jika push gagal, laporan mencantumkan cabang, commit, dan perintah push untuk pekerjaan yang tersimpan secara lokal. |

## Perbaiki perintah, jadwal, atau entri memori

Ketik `/` untuk melihat pintasan aktif seperti `/agent` dan `/write-review`. Pilih **Semua perintah** atau lanjutkan mengetik nama.

[Perintah](commands.md) · [Memori proyek](team-memory.md) · [Alur dan acara terjadwal](flows-and-scheduled-events.md)

- Jika acara terjadwal ditolak, pilih waktu mendatang untuk acara sekali jalan, atau interval 5–720 menit untuk acara berulang. Satu proyek bisa memiliki hingga 20 acara. Hapus acara yang tidak dibutuhkan untuk menyediakan ruang. Acara sekali jalan yang sudah selesai harus dibuat lagi agar berjalan lagi. Jika acara merujuk ke alur nonaktif atau nomor yang tidak ada, perbaiki pesan untuk pelaksanaan berikutnya. [Alur dan acara terjadwal](flows-and-scheduled-events.md)
- Jika perubahan memori ditolak, buka **Memori proyek**. Di sana Anda dapat mengubah entri terkunci. Jika orang lain mengubahnya lebih dulu, baca isi terbaru sebelum menyimpan. Jika ruang untuk sematan penuh, lepaskan sematan atau pendekkan entri sebelum menyematkan entri lain. [Memori proyek](team-memory.md)

## Periksa pembayaran yang belum berhasil

Jika pembayaran tertunda, kembali ke pembelian awal dan periksa statusnya sebelum membayar lagi. Jika langganan menampilkan **Pembayaran gagal**, **Perbarui Metode Pembayaran dan Bayar Tunggakan** membuka halaman pembayaran untuk melunasi saldo terutang. [Paket dan penagihan](plans-and-billing.md)

## Bantuan

Laporan bersifat publik. Jangan cantumkan rahasia, kode pemasangan, detail pembayaran, atau kode pribadi. Untuk akun dan pembayaran, hubungi dukungan secara pribadi.

[Laporan bug dalam bahasa Inggris](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report.yml) · [Laporan bug dalam bahasa Mandarin sederhana](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report_zh.yml) · [Saran dalam bahasa apa pun](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=suggestion.yml)

[Laporkan masalah keamanan secara privat](../../SECURITY.md) · [Hubungi dukungan secara privat tentang akun atau pembayaran](https://www.sailorbridge.com/contact)
