[← SailorBridge](README.md)

# Alur dan acara terjadwal

Menjalankan pemeriksaan yang sama setiap Jumat? Cari alur yang sesuai di proyek sebelum menjadwalkan pesan untuk menjalankannya.

**Detail** → **Sesuaikan Proyek** → **Alur proyek**

Alur memberi proyek Anda cara yang dapat diulang untuk melakukan tugas. Alur memiliki nama yang bisa Anda ketik di obrolan, serta langkah dan opsi yang disimpan untuk proyek itu. Acara terjadwal mengirim pesan ke obrolan proyek pada waktu pilihan Anda. Pesan itu dapat bertanya kepada pemimpin atau memulai alur.

## Temukan dan jalankan alur

Ketik `/` untuk melihat pintasan aktif seperti `/agent` dan `/write-review`. Pilih **Semua perintah** atau lanjutkan mengetik nama.

Saat Anda mengirim perintah alur latar belakang, **Pemimpin** biasanya menggunakan percakapan untuk menyusun uraian tugas dan memasukkannya ke antrean. Jika **Langsung mulai** aktif untuk alur itu, kata-kata Anda menjadi uraian dan tugas langsung mengantre. Opsi ini nonaktif secara bawaan untuk alur latar belakang bawaan. Saat pemimpin mengusulkan tugas atas inisiatifnya sendiri, pilih **Ya, Kerjakan** untuk memulainya.

| Alur bawaan | Kapan digunakan dan apa hasilnya |
| --- | --- |
| `/ask` | Perjelas keputusan. Jawab pertanyaan satu per satu untuk mendapat ringkasan kebutuhan. |
| `/plan` | Rencanakan pekerjaan yang membutuhkan beberapa tugas. Baca rencana dan kelompok tugas yang diusulkan, lalu pilih **Antrekan Semua Tugas**, **Ubah Rencana**, atau **Nanti Saja**. Perencanaan itu sendiri merupakan tugas yang bisa dipantau. |
| `/agent` | Berikan tugas mekanis atau yang menyita waktu kepada pekerja. Satu pekerja mengerjakannya dan melaporkan hasil tanpa putaran peninjauan. |
| `/write-review` | Berikan tugas implementasi kepada proyek dan jelaskan cara memeriksanya. Penulis mengerjakan tugas, pemeriksaan dijalankan, lalu penulis dan peninjau memeriksa hasilnya. |
| `/write-flow` dan `/edit-flow` | Uraikan tugas berulang untuk membuat alur, atau jelaskan bagaimana alur yang ada harus diubah. Hasilnya disimpan untuk proyek Anda. |

## Tulis & Tinjau

Untuk tinjauan independen, buka **Tulis & Tinjau** di obrolan. Pilih penulis dan peninjau terpisah yang memenuhi syarat, misalnya jendela atau keluarga model lain. Simpan jika diminta. Peran berlaku untuk seluruh proyek, termasuk di komputer berbeda.

Periksa tujuan lalu ketuk **Siapkan permintaan**. Baca permintaan sebelum mengirim karena pengiriman bisa langsung mengizinkan pekerjaan.

[Tulis & Tinjau](roles-and-rules.md)

## Tulis atau sunting alur proyek

1. `/write-flow Tampilkan hanya daftar berkas Markdown yang berubah.`
2. Jika penulis membutuhkan keputusan, jawab pertanyaan di obrolan. Setelah alur ditulis dan diperiksa, obrolan menampilkan nama yang dipakai untuk menyimpannya. Pilih **Lihat alur** untuk membaca deskripsi, langkah, dan opsinya. Nama itu kini tersedia di menu **Semua perintah**.
3. Untuk mengubah alur, pilih **Edit di Chat** atau kirim `/edit-flow <name> <change>`. Jelaskan apa yang harus diubah dan dipertahankan. Menyunting alur khusus menggantikan versi proyek itu. Menyunting alur bawaan menghasilkan alur khusus dengan nama berbeda. Baca laporan serah terima untuk melihat nilai opsi yang berlaku dan aturan langkah yang terhapus karena penyuntingan.

Anda juga bisa mengubah opsi alur di halaman detailnya. Jika alur mengikuti instruksi tersimpan, Anda bisa menyuntingnya di sana untuk pelaksanaan berikutnya. Matikan **Aktif** untuk mengeluarkan alur dari menu proyek untuk pelaksanaan baru. Tugas yang mengantre dan yang sedang berjalan dapat diselesaikan. Kedua perintah penulisan alur tetap tersedia.

## Jadwalkan pesan

1. **Detail** → **Sesuaikan Proyek** → **Acara terjadwal** → **+**

   > Ringkas tugas yang tertunda.

2. Pilih **Frekuensi**. Pilih **Sekali** untuk tanggal dan waktu lokal yang akan datang, **Setiap hari** untuk waktu setiap hari, atau **Hari kerja** untuk Senin sampai Jumat. Dengan **Setiap beberapa menit**, atur **Interval (menit)** dari 5 hingga 720. Gunakan **Dari** dan **Sampai** untuk membatasi jam pelaksanaan dalam sehari.
3. Periksa **Zona waktu**, yang awalnya mengikuti zona browser Anda, lalu simpan. Daftar menampilkan baris pertama pesan dan waktu pelaksanaan berikutnya. Membuat acara mengizinkan pengiriman pesan. Pada waktu yang ditentukan, pesan muncul atas nama Anda di obrolan dengan penanda **Terjadwal**. Setiap pemicu memakai satu giliran penuh pemimpin.

Waktu mengikuti zona pilihan. Jika perubahan waktu musim panas melewati waktu terjadwal, acara menggunakan waktu valid berikutnya. Jika jam mengulang waktu itu, acara memakai kejadian pertama. Acara berkala dengan jendela waktu melewati kejadian di luar jendela itu.

Buka acara untuk menyunting pesan atau waktunya. Menyimpan akan menghitung ulang waktu berikutnya. Nonaktifkan acara untuk menghentikan pesan mendatang, lalu aktifkan saat ingin melanjutkan. Pengaktifan kembali dimulai dari saat itu. Setelah gangguan layanan penjadwalan, hanya kejadian terbaru yang terlewat yang dikirim. Cari acara berdasarkan teks atau nomor persisnya, seperti `#6`. Gunakan **Selesai** untuk mencari acara sekali jalan yang sudah selesai.

## Jika ada masalah

- Satu proyek bisa memiliki 30 alur khusus. Saat mencapai batas, hapus alur khusus yang tidak diperlukan sebelum membuat alur lain. Jika nama sudah dipakai, sunting alur itu atau pilih nama lain. Jika penyuntingan melaporkan bahwa aturan langkah yang dihapus terlalu panjang untuk dimuat dalam laporan serah terima, pendekkan atau pindahkan aturan di halaman alur dan coba menyunting lagi.
- Satu proyek bisa memiliki hingga 20 acara terjadwal. Saat mencapai batas, hapus satu acara sebelum menambah yang baru. Jika acara sekali jalan sudah berjalan, buat yang baru untuk mengulanginya. Gunakan waktu mendatang dan interval dalam rentang di atas.
- Jika pesan terjadwal menyebut alur yang hilang atau nonaktif atau item bernomor yang tidak ada, kejadian itu sudah terpakai. Perbaiki pesan atau aktifkan alur sebelum kejadian berikutnya. Jika alur interaktif terjadwal melaporkan alur lain masih sibuk, alur menunggu pemicu berikutnya.
