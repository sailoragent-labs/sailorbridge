[English](../machines.md) · [简体中文](../zh-CN/machines.md) · [日本語](../ja/machines.md) · [한국어](../ko/machines.md) · [Deutsch](../de/machines.md) · [Français](../fr/machines.md) · [Español](../es/machines.md) · [Português (BR)](../pt-BR/machines.md) · [Bahasa Indonesia](machines.md) · [हिन्दी](../hi/machines.md)

[← SailorBridge](README.md)

# Mesin

Mau berangkat? Buka **Mesin** di ponsel dan pastikan komputer yang menjalankan asisten berstatus **Daring**.

[Balasan pertama](AGENTS.md)

Pastikan komputer tetap aktif dan terhubung ke jaringan, serta `sail` tetap berjalan.

## Pasang klien dan pasangkan mesin

Git · `git --version`

1. Gunakan Mac atau komputer Linux yang Anda kendalikan dan sudah dipasangi Git. Saat [mendaftar](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-machine-guide), pilih ID Kapten berupa angka yang tersedia gratis. Masuk juga di ponsel dengan ID yang sama sebelum pergi.
2. Buka [halaman pemasangan](https://app.sailorbridge.com/hosts/pairing) di komputer. Salin perintah instalasi dan jalankan di terminal komputer itu. Masukkan delapan karakter yang muncul ke halaman tadi, lalu ketuk **Pasangkan**.
3. Periksa nama dan sistem operasi. Baca pemberitahuannya. Asisten bisa mengubah berkas dengan izin pengguna yang menjalankan `sail`. Jika cocok dan Anda setuju, ketuk **Setujui mesin**. Tunggu klien terhubung dan periksa status **Daring** di **Mesin**.

[Panduan isolasi](https://www.sailorbridge.com/isolation.html)

## Periksa koneksi atau pasangkan mesin lain

Buka mesin di **Mesin** untuk melihat nama, platform, **Terakhir Online**, **Dipasangkan pada**, dan **Versi Klien**. Anda dapat mengubah nama di sini agar mesin lebih mudah dibedakan. Di mesin itu sendiri, jalankan `sail host status` untuk memeriksa penyandingan, koneksi, dan status layanan serta menemukan log lokal.

[Komputer kedua](teams.md)

## Perbarui atau perbaiki pemasangan

Pembaruan otomatis aktif secara bawaan. Setelah memverifikasi pembaruan, layanan memulai ulang dan melanjutkan pekerjaan lokal. Langkah yang selesai disimpan. Langkah lokal yang terputus dapat dijalankan lagi. Untuk memperbarui secara manual, jalankan `sail upgrade` pada mesin. Hasilnya menunjukkan apakah pembaruan dipasang, versi sudah terbaru, atau terjadi kesalahan. Jalankan `sail --version` untuk memeriksa versi terpasang.

Jika layanan perlu dipulihkan, jalankan `sail login`. Di alamat yang sama, perintah ini memasang ulang dan memulai ulang layanan dengan kredensial yang ada. Jika kredensial ditolak dan mesin masih terdaftar, perintah memulai penyandingan untuk perbaikan. Browser menampilkan **Pasangkan ulang mesin yang ada** dan menunjukkan mesin yang akan diganti. Periksa detail dan setujui kode baru. Mesin tetap menjadi anggota timnya. Tanggal penyandingan untuk pemulihan kata sandi dihitung ulang dari saat mesin menerima kredensial baru.

## Keluarkan mesin atau hapus pemasangan

Untuk berhenti menggunakan mesin di seluruh akun, buka menu pada baris mesin di **Mesin**, pilih **Hapus**, dan konfirmasikan. Kredensial mesin dicabut. Mesin keluar dari timnya dan berhenti bekerja saat menerima pemberitahuan, langsung jika terhubung atau pada koneksi berikutnya. Salinan kerja lokalnya tetap disimpan. Untuk memakainya lagi, jalankan `sail login` di mesin itu, setujui penyandingan baru, dan tambahkan ke proyek yang membutuhkannya.

Untuk menghapus pemasangan dari komputer, simpan dahulu pekerjaan yang Anda butuhkan dari salinan kerja SailorBridge. Jalankan `sail uninstall` pada mesin itu. Perintah menghentikan layanan dan menghapus `sail`, definisi layanan, entri jalur shell yang dibuat penginstal, serta seluruh direktori `~/.sailorbridge/`. Ini mencakup kredensial, pendaftaran akun, log, catatan obrolan lokal, salinan kerja, dan salinan cadangan `sail`. Direktori proyek dan direktori login mesin AI milik Anda tetap disimpan. Untuk memasang lagi, gunakan perintah di **Pasangkan mesin baru**.

## Jika ada masalah

- Jika kode kedaluwarsa, jalankan `sail login` untuk mendapat kode baru. Jika halaman menampilkan mesin lain, periksa kode penyandingan di terminal mesin yang ingin Anda pasangkan, lalu masukkan kembali. Setelah menyetujui, Anda dapat memilih **Batalkan pemasangan** sebelum mesin mengambil kredensialnya. Jika persetujuan berhasil tetapi mesin belum tersambung dalam 10 menit, jalankan `sail host status`, lalu `sail login` untuk menyambungkannya kembali.
- Jika mesin tiba-tiba luring, periksa jaringan dan layanannya dengan `sail host status`. Batas waktu bawaan sebelum mesin dianggap luring adalah 90 detik. Pemberitahuan luring baru muncul setelah mesin luring selama 10 menit dan hilang saat mesin kembali.
- Jika pembaruan gagal, buka mesin untuk membaca alasannya dan jalankan perintah perbaikan yang ditampilkan sebagai pengguna yang memasang `sail`. Jika cadangan lokal tidak dapat digunakan, jalankan perintah pemasangan dari halaman penyandingan.
- Jika mesin melaporkan perubahan identitas server, mesin menolak koneksi. Gunakan `sail host status --trust` untuk melihat sidik jari yang tersimpan di mesin. Jika perubahan memang diharapkan, jalankan `sail login`, periksa sidik jari baru di terminal, dan setujui penyandingan baru.
- Jika `sail login` melaporkan `origin_mismatch`, ikuti prosedur penghapusan pemasangan di atas sebelum mengganti alamat. Lalu salin perintah pemasangan dari halaman **Mesin** di aplikasi yang dituju. Kredensial penyandingan lokal yang tidak terbaca juga mengharuskan Anda menghapus pemasangan dan menyandingkan ulang.
- Jika `sail uninstall` melaporkan bahwa layanan tidak dapat mengonfirmasi pengeluaran mesin, berkas lokal sudah dihapus. Buka **Mesin** dan keluarkan mesin dari daftar di sana.
