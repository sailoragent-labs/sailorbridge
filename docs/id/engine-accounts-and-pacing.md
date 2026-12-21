[← SailorBridge](README.md)

# Kuota dan Akun

Ingin menyisihkan kuota langganan untuk dipakai sendiri malam ini? Buka **Obrolan** → **Kuota** untuk membandingkan akun.

Periksa akun, komputer, batas jangka pendek dan mingguan, waktu pembacaan, dan jadwal pengaturan ulang. Akun aktif bisa saja kehabisan kuota.

Hanya akun headless yang didukung yang dapat menampilkan sisa kuota, waktu pengaturan ulang, dan **Batas cadangan**. Tetapkan cadangan pada akun yang ingin Anda gunakan. Kuota tidak bisa digabung atau dipindahkan antar akun.

Jendela tmux terdaftar memakai alat dan akun yang sudah masuk di panel aktif. SailorBridge tidak memilih model atau memeriksa kuotanya. Periksa pemakaian di alat tersebut.

## Temukan atau tambahkan akun

Asisten tidak muncul? Masuk di komputer itu dan periksa akun dengan `sail account list`. Untuk OpenCode, jalankan di tmux dan segarkan daftar jendela.

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

Untuk menambah login lain, masuk ke mesin AI menggunakan direktori akun terpisah. Jalankan `sail account add <name> <directory>` dengan direktori itu dan nama sepanjang 1–64 karakter yang unik di mesin, tanpa spasi atau garis miring. Sebagai contoh, jika login kedua berada di sana, jalankan `sail account add work "$HOME/codex-work"`. Pemeriksaan kuota berikutnya akan mendeteksinya tanpa perlu memulai ulang.

## Gunakan endpoint yang kompatibel dengan Claude

Untuk penyedia seperti DeepSeek atau GLM, siapkan direktori akun Claude Code terpisah di mesin Anda. Di `settings.json` dalam direktori itu, tetapkan URL dasar penyedia di `env.ANTHROPIC_BASE_URL` dan kredensialnya di `env.ANTHROPIC_API_KEY` atau `env.ANTHROPIC_AUTH_TOKEN`. Tetapkan `ANTHROPIC_MODEL` dalam objek `env` yang sama ke nama model dari penyedia. Anda dapat memetakan keluarga Opus, Sonnet, dan Haiku secara terpisah dengan `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, dan `ANTHROPIC_DEFAULT_HAIKU_MODEL`.

Jalankan `sail account add <name> <directory>` di sana dengan nama dan jalur yang Anda pilih. Akun berjalan melalui Claude Code. Buka **Model yang tersedia** untuk melihat nama model yang dibaca dari direktori. Model endpoint memakai pemetaan tersebut dan tidak punya pengaturan tingkat upaya. Detail tugas menampilkan model yang benar-benar dijalankan.

## Siapkan akun GLM, DeepSeek, atau Kimi dari templat

`sail account create` menulis berkas pengaturan Claude Code lokal dengan endpoint penyedia, usulan model untuk tingkat atas, menengah, dan bawah, serta teks pengganti kunci. Perintah ini tidak meminta, membaca, atau mengirim kunci Anda dan tidak mendaftarkan akun.

Untuk menyiapkan GLM, jalankan perintah ini di mesin tempat akun akan dipakai.

```sh
sail account create glm
```

Buka berkas di penyunting teks seperti `nano`.

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

Ganti `REPLACE_WITH_YOUR_API_KEY` dengan kunci GLM Anda sendiri, pertahankan tanda kutip, lalu simpan berkas. Daftarkan direktori dengan nama pilihan Anda. Contoh ini menggunakan `glm`. Nama harus unik di mesin ini, sepanjang 1–64 karakter, tanpa spasi atau `/`.

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

Untuk DeepSeek atau Kimi, mulai dengan perintah penyedia Anda. Buka `settings.json` di jalur yang ditampilkan dan ganti teks pengganti dengan kunci penyedia. Gunakan perintah `sail account add` yang ditampilkan dengan nama pilihan Anda, lalu periksa `sail account list`.

| Perintah templat | Endpoint di berkas | Usulan model yang ditampilkan |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | Tingkat atas memakai `deepseek-v4-pro`. Tingkat menengah dan bawah sama-sama memakai `deepseek-flash`. |
| `sail account create kimi` | `https://api.kimi.com/coding/` | Gunakan kunci Kimi Coding Plan. Ketiga tingkat memakai `k3.1-pro[1m]`. |

MiniMax memerlukan `--region international` atau `--region china`. GLM, DeepSeek, dan Kimi menolak `--region`.

## Baca kuota dan sisihkan sebagian untuk Anda

Buka akun di **Akun**. Periksa **Kuota**, **Reset**, dan **Dibaca** bersama-sama. Pembacaan langganan dapat menampilkan periode lima jam, periode mingguan, atau jatah mingguan untuk model tertentu. Codex melaporkan jatah mingguan standarnya. Pemeriksaan kuota tidak memakai token model. Jika pembacaan baru gagal, hasil pembacaan yang berhasil hingga satu jam sebelumnya masih bisa tampil, dengan penanda bahwa datanya lama. Jika hasil pembacaan tidak tersedia, alasannya ditampilkan dan akun masih mungkin memenuhi syarat untuk bekerja.

- **Bisa digunakan** mengendalikan penugasan baru ke akun ini di semua proyek Anda. Menonaktifkannya tetap memungkinkan pekerjaan yang sedang berjalan selesai.
- **Batas cadangan** menyisihkan persentase untuk pemakaian Anda sendiri. Atur dari 0% hingga 100% dengan kenaikan 5. Jika sisa kuota untuk periode yang lebih panjang dari satu hari sama dengan atau di bawah persentase ini, pekerja dan **Pemimpin** berhenti memakai akun. Periode pendek memakai seluruh jatahnya.
- Untuk akun yang diukur berdasarkan pengeluaran, atur **Batas bulanan** ke jumlah maksimum yang boleh dipakai mesin selama satu bulan kalender. Ini berlaku untuk DeepSeek, misalnya. GLM menyediakan pembacaan kuotanya sendiri. Setelah batas tercapai, pekerjaan baru menunggu hingga tengah malam UTC pada tanggal pertama bulan berikutnya, kecuali Anda menaikkan batas. Langkah yang sedang berjalan dapat selesai meski melewati batas. Jika akun yang sama didaftarkan di beberapa mesin, masing-masing mengukur pengeluarannya sendiri. Jika muncul **Biaya Tidak Tersedia**, Anda melihat jumlah token dan batas tidak dapat diterapkan.
- **Kredit Reset** muncul saat Claude atau Codex melaporkannya. Buka kredit, periksa apa yang diatur ulang dan kapan kedaluwarsa, lalu pilih **Tukar** dan konfirmasikan. **Tukar Reset** di daftar akun menggunakan kredit yang memenuhi syarat dan paling cepat kedaluwarsa. Mesin yang menyimpan akun melakukan pengaturan ulang. Periksa hasilnya sebelum memakai kredit lain.

## Peran Proyek

**Detail** → **Sesuaikan Proyek** → **Peran Proyek**

Pesan biasa masuk ke **Pemimpin**. Ketuk tombol itu di samping kotak pesan untuk beralih akun atau jendela terdaftar. Anda bisa mengobrol tanpa menunjuk penulis atau peninjau.

[Tulis & Tinjau](roles-and-rules.md)

## Atur laju pekerjaan baru

**Saya** → **Mode Laju**

**Sesuai Kuota** — Menunggu saat akun mencapai batas lajunya.

Pilih **Tanpa Batas** agar semua proyek dapat mengambil tugas baru tanpa menunggu batas laju itu. Cadangan akun dan batas kuota yang habis tetap berlaku. Jika akun dipilih untuk **Pemimpin** di salah satu proyek dan kuota tersisa kurang dari 10% pada periode yang berlaku untuk seluruh akun, pekerja menyisakan akun itu untuk obrolan. Anda dapat kembali ke **Sesuai Kuota** di halaman yang sama.

## Jika ada masalah

- Jika berkas templat sudah ada, perintah menolak menimpanya dan menampilkan jalurnya. Sunting berkas tersebut dan daftarkan direktorinya.
- Jika perintah menolak direktori, periksa jalur yang ditampilkan. Direktori harus dimiliki pengguna Anda dan memiliki mode `0700` agar hanya Anda yang dapat mengaksesnya. Setelah pemilik dan izin benar, jalankan perintah templat lagi.
- `sail uninstall` menghapus `~/.sailorbridge/`, termasuk berkas pengaturan ini, jadi simpan salinan kunci Anda di tempat lain juga.
- Jika pendaftaran gagal, ikuti perintah login dari terminal untuk direktori yang Anda berikan. Direktori itu harus mengidentifikasi satu mesin AI. Gunakan `sail account list` untuk memeriksa nama. Untuk menghapus pendaftaran atau mengabaikan login bawaan, jalankan `sail account remove <name>`. Kredensial lokal tetap disimpan. Untuk mengenali kembali login bawaan, jalankan `sail account restore claude` atau `sail account restore codex`, atau buka **Login yang diabaikan** pada mesin dan pilih **Pulihkan**.
- Untuk **Login Kedaluwarsa**, masuk lagi pada mesin yang disebutkan. Untuk **Login Perlu Diperbarui**, mesin mencoba memperbarui login. Untuk **Jaringan Tidak Tersedia**, periksa koneksi mesin itu. Penyedia yang terkena pembatasan laju atau tidak tersedia dicoba lagi setelah jeda. Jika akun menampilkan **Model Belum Terbaca** di pemilih model, tunggu pembacaan atau pilih akun dengan model yang terdeteksi.
- Buka **Daftar tugas** dan baca **Kenapa belum berjalan**. Jika menunggu karena pengaturan laju, perkiraan waktu ditampilkan. Anda dapat menunggu atau mengonfirmasi **Beralih ke Tanpa Batas** untuk semua proyek. Tugas yang sudah kehabisan akun yang bisa digunakan menunggu di mesin yang sama dan memeriksa lagi pada waktu yang ditampilkan. Masuk atau mendapat kuota kembali memungkinkan tugas dilanjutkan otomatis.
