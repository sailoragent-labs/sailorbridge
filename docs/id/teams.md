[← SailorBridge](README.md)

# Proyek

Buka proyek yang sudah ada dari **Obrolan**. Untuk membuat proyek baru, ketuk **+** di atas daftar.

[Balasan pertama](AGENTS.md)

Ketuk **Mulai proyek**. Jika OpenCode atau alat baris perintah lain sudah berjalan di tmux, pilih jendelanya untuk memakai alat dan folder yang sama.

Untuk akses langsung, pilih **Mulai dari folder** dengan akun Claude Code, Codex, atau Antigravity CLI (AGY) yang sudah masuk di komputer tersebut. Pilih folder yang baru dipakai atau masukkan jalur lengkap yang ditampilkan `pwd` di folder itu.

## Komputer kedua

Di obrolan yang sama, buka **Detail** → **Tambahkan komputer ke proyek ini**. Pilih atau pasangkan komputer kedua, pilih jendela aktif, periksa folder, lalu konfirmasikan. Jika memakai **Tambahkan tanpa jendela**, periksa jalur lokalnya.

Jendela baru awalnya dipakai secara manual lewat `@`. Siapkan berkas dan akses Git di setiap komputer. Berbagi obrolan tidak otomatis mengkloning repositori atau menyinkronkan berkas dan versi.

[Mesin](machines.md)

## Tujuan

**Detail** → **Sesuaikan Proyek** → **Tujuan**

Formulir proyek baru memilih **Cabang** secara bawaan. Periksa dan gabungkan cabang tiap tugas sendiri. **Gabung otomatis** mencoba memperbarui cabang utama jarak jauh. Lihat cabang atau commit lokal yang sebenarnya di laporan.

Perubahan berlaku mulai tugas berikutnya yang diambil. Jika pengiriman gagal, hasil tetap di komputer itu. Baca laporan sebelum mencoba lagi.

**Tugas** → **Laporan serah terima**

[Tugas](jobs.md) · [Tulis & Tinjau](roles-and-rules.md) · [Obrolan · tmux](chat.md)

## Pembagian

**Detail** → **Sesuaikan Proyek** → **Peran Proyek**

- Di **Peran Proyek**, **Pembagian** mengendalikan pekerjaan baru. Pilih **Dijeda** untuk menahan tugas dalam antrean sementara tugas yang sudah berjalan tetap dilanjutkan. Pilih **Normal** agar mesin kembali mengambil tugas dari antrean.

**Sesuaikan pengaturan tugas**

- **Pekerjaan bersamaan** menggunakan **Tanpa batas** secara bawaan, sehingga batas jumlah agent yang bisa berjalan bersamaan pada akun Anda berlaku. Pilih **Atur jumlah** untuk membatasi jumlah tugas proyek yang berjalan. Penurunan angka berlaku saat tugas yang berjalan selesai.
