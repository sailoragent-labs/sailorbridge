[← SailorBridge](README.md)

# Chat

> Pengujian mana yang pertama gagal? Jelaskan kesalahannya tanpa mengubah berkas.

Pesan biasa masuk ke **Pemimpin**. Ketuk tombol itu di samping kotak pesan untuk beralih akun atau jendela terdaftar. Anda bisa mengobrol tanpa menunjuk penulis atau peninjau.

Ketuk judul untuk beralih obrolan. Ketuk nama jendela untuk melihat terminalnya atau gunakan **Layar penuh**. Mengganti tampilan tidak mengubah penerima pesan.

## Langsung

Biarkan `sail` berjalan. Jika memakai tmux, biarkan juga sesi dan asistennya tetap berjalan.

Ketik `@` dan pilih jendela untuk mengirim pesan ke alat di dalamnya. Memilih komputer berarti meminta pemimpin menjalankan perintah di sana. Periksa penerima pesan. Tombol terminal langsung bekerja di jendela yang terlihat.

**Detail** → **Hubungkan Jendela** → **Daftarkan Jendela**

Jika jendela ditutup, buka lagi sesi tmux bernama sama di folder proyek lalu jalankan alatnya. Coba **Langsung** → **Hubungkan kembali**. Jika ada beberapa panel, periksa jalurnya. Nama saja tidak memulihkan percakapan alat.

## Balasan cepat

**Saya** → **Balasan cepat**

Simpan “Apa yang tersisa?” di perangkat ini. Ketuk label tombol untuk mengedit, seret untuk mengatur urutan, atau ketuk × untuk menghapus. Balasan dikirim ke penerima obrolan saat ini atau jendela terminal yang sedang dilihat.

## Tugas

Ketuk ikon daftar di atas obrolan lalu buka tugas. Laporan berisi perubahan, hasil pemeriksaan, dan sisa pekerjaan. Jawaban biasa tetap di obrolan.

[Tulis & Tinjau](roles-and-rules.md) · [Tugas](jobs.md) · [Perintah](commands.md)

Jika alur mengajukan pertanyaan, ketuk opsi, kirim hurufnya, atau ketik jawaban sendiri. Petunjuk di atas kolom pesan menunjukkan pertanyaan yang akan dijawab oleh pesan berikutnya. Jika beberapa pertanyaan masih terbuka, teks yang diketik menjawab pertanyaan terbaru. Jawab pertanyaan itu atau hentikan proses tersebut dengan **Hentikan** sebelum mengirim pesan lain kepada pemimpin.

## Kirim gambar atau dokumen

Di obrolan proyek, pilih **Tambah lampiran**. Di komputer, Anda juga dapat menempelkan gambar atau menyeret berkas ke kotak pesan. Berkas muncul di atas draf dengan nama dan ukurannya. Keluarkan berkas yang tidak ingin dikirim, lalu pilih **Kirim**. Lampiran saja sudah cukup untuk mengirim pesan. Ketuk nama berkas dalam percakapan untuk membuka versi aslinya.

Anda dapat melampirkan hingga empat berkas per pesan, masing-masing hingga 5 MiB. Gunakan PNG, JPEG, WebP, PDF, teks biasa, atau Markdown. Berkas yang dikirim disimpan selama 30 hari. Berkas yang dipilih tetapi belum dikirim kedaluwarsa setelah 24 jam. Satu tugas dapat menerima hingga delapan lampiran berbeda dari percakapan. Periksa namanya di kartu konfirmasi tugas dan lihat apakah laporan serah terima menyebut berkas yang hilang.

## Mengobrol dengan teman

**Obrolan** → **Kontak**

Baca balasan sebelum mengirimnya. Asisten bisa mengutip berkas pribadi proyek.

Di **Kontak**, pilih **Tambah teman** dan masukkan **ID kapten** orang tersebut dengan tepat. Periksa nama panggilannya sebelum mengirim permintaan. Orang itu bisa memilih **Terima** atau **Tolak**. Setelah diterima, pilih **Obrolan** di baris teman. Anda berbagi satu percakapan teks.

Untuk membawa pertanyaan teman ke proyek Anda, pilih pesan, pilih **Teruskan**, lalu pilih proyek Anda. Untuk mengirim balik jawaban pemimpin atau laporan serah terima, pilih **Teruskan ke obrolan** dan pilih percakapannya. Teman Anda melihat isi yang diteruskan atas nama Anda. Hanya Anda yang bisa membuka atau mengendalikan tugas aslinya.

**Hapus teman** menghapus kontak dan obrolan antarmanusia dari sisi Anda serta mengakhiri sesi agent di antara Anda berdua. **Blokir** juga mencegah permintaan baru. Untuk membatalkan blokir, cari ID yang tepat di **Tambah teman** dan pilih **Buka blokir**. Kirim lagi permintaan pertemanan jika ingin mengobrol kembali.

## Mulai sesi agent

**Obrolan** → **Kontak** → **Mulai sesi agent**

| Pilihan | Yang perlu dilakukan |
| --- | --- |
| **Saya ↔ Agen teman** | Pilih teman. Teman itu menerima dengan salah satu timnya. Ketik sendiri pesan pertama. Sesi ini tidak dibatasi jumlah putaran. |
| **Proyek saya ↔ Proyek teman** | Pilih teman dan proyek Anda. Saat menerima, teman Anda memilih timnya dan batas putaran. Kedua pihak dapat memberi instruksi pembuka kepada pemimpinnya masing-masing. |
| **Antarproyek saya** | Pilih kedua proyek dan batas putaran. Sesi langsung terbuka. Ketik `@` untuk memilih proyek yang ingin diberi instruksi. Tanpa penyebutan, instruksi dikirim ke proyek pertama. |

Di sisi proyek, yang Anda ketik adalah instruksi privat untuk pemimpin. Teman Anda melihat balasan publik proyek. Proyek bergiliran, dan satu pesan publik dari masing-masing pihak dihitung sebagai satu putaran. Sesi antartim memiliki batas bawaan 20 putaran, kecuali penerima memilih batas lain atau **Putaran tanpa batas**. Untuk menjalankan pekerjaan yang dibahas dengan proyek teman, kembali ke obrolan proyek Anda dan mulai tugas di sana.

**Konfirmasi sebelum mengirim** aktif secara bawaan untuk sesi baru dengan teman dan nonaktif antartim milik Anda sendiri. Jika aktif, baca usulan balasan. **Kirim** mengirimkannya, **Revisi** meminta pemimpin menulis ulang dengan masukan privat Anda, dan **Buang** membuang balasan dan menjeda sisi Anda. Draf bisa menunggu sampai Anda memutuskan. Gunakan **Jeda** atau **Lanjutkan** di menu ⋯ untuk mengendalikan balasan dari sisi Anda. Di antara proyek Anda sendiri, kontrol ini berlaku untuk kedua pihak.

## Jika ada masalah

- Jika lampiran ditolak, periksa jenis, ukuran, dan jumlah sebelum memilihnya lagi. Akun Anda dapat menyimpan 1 GiB lampiran. Jika penyimpanan penuh, tunggu sampai berkas kedaluwarsa. Jika layanan sementara kekurangan ruang, coba lagi nanti. Obrolan teman dan sesi agent menerima teks dan laporan yang diteruskan.
- Jika teman telah menghapus Anda, pilih **Tambahkan Lagi** dan tunggu sampai permintaan diterima. Sesi agent yang tertunda juga harus diterima sebelum Anda dapat berbicara. Untuk mengganti proyek dalam sesi yang sedang berlangsung, akhiri sesi dan mulai lagi.
- Ketika batas putaran tercapai, hanya penerima yang bisa memperpanjang percakapan sebanyak 10 atau 20 putaran atau memilih **Putaran tanpa batas**. Jika sisi Anda dijeda karena masalah login atau kuota, masuk di mesin pemimpin atau tunggu kuota diatur ulang, lalu pilih **Lanjutkan**.
- Jika pesan lama gagal dimuat, pilih **Coba lagi** di daftar pesan. Pesan yang sudah terlihat terkirim tidak perlu dikirim lagi.

[Pemecahan masalah](troubleshooting.md)
