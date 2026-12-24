# Menerima balasan pertama di ponsel

Sebelum berangkat, pastikan pesan dari ponsel sampai ke proyek yang benar. Cukup satu komputer. Anda bisa mengobrol tanpa mengatur peran atau alur kerja.

[SailorBridge](README.md) · [Pasang di ponsel](install-the-app.md) · [Jika macet](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Hubungkan mesin

1. Gunakan Mac atau komputer Linux yang Anda kendalikan dan sudah dipasangi Git. Saat [mendaftar](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide), pilih ID Kapten berupa angka yang tersedia gratis. Masuk juga di ponsel dengan ID yang sama sebelum pergi.
2. Buka [halaman pemasangan](https://app.sailorbridge.com/hosts/pairing) di komputer. Salin perintah instalasi dan jalankan di terminal komputer itu. Masukkan delapan karakter yang muncul ke halaman tadi, lalu ketuk **Pasangkan**.
3. Periksa nama dan sistem operasi. Baca pemberitahuannya. Asisten bisa mengubah berkas dengan izin pengguna yang menjalankan `sail`. Jika cocok dan Anda setuju, ketuk **Setujui mesin**. Tunggu klien terhubung dan periksa status **Daring** di **Mesin**.

Pastikan komputer tetap aktif dan terhubung ke jaringan, serta `sail` tetap berjalan.

## Mulai proyek

Ketuk **Mulai proyek** dan pilih salah satu cara berikut di komputer itu.

- Pilih jendela tmux dengan Codex, Claude Code, Antigravity CLI, OpenCode, atau GitHub Copilot CLI di panel aktif. SailorBridge memakai sesi tersebut tanpa memilih model atau memeriksa kuota. Untuk sesi baru, jalankan `tmux new -s shop` di folder proyek, buka OpenCode atau alat lain di dalamnya, lalu segarkan daftar.
  Periksa panel aktif dan foldernya. Biarkan tmux dan asisten tetap berjalan.
- Untuk akses langsung, pilih **Mulai dari folder** dengan akun Claude Code, Codex, atau Antigravity CLI (AGY) yang sudah masuk di komputer tersebut. Pilih folder yang baru dipakai atau masukkan jalur lengkap yang ditampilkan `pwd` di folder itu.

## Balasan pertama

Periksa nama proyek dan ketuk **Mulai mengobrol**. Di ponsel, buka proyek di **Obrolan** dan kirim pesan biasa.

> Kamu sedang memakai komputer dan folder mana? Tolong jangan ubah apa pun.

Cocokkan nama komputer dalam balasan dengan daftar di **Mesin** dan jalurnya dengan keluaran `pwd` di folder tujuan. Jika berbeda, periksa penerima dan folder sebelum memberi tugas.

Jika memilih jendela tmux, balasan pertama menandakan jendela itu terhubung. Jika belum ada balasan, periksa permintaan izin di **Langsung**. Setujui hanya tindakan yang Anda pahami.

## Jika macet

Kode kedaluwarsa? Jalankan `sail login`. Jika komputer luring, periksa koneksinya dengan `sail host status`.

[Mesin](machines.md) · [Obrolan · tmux](chat.md) · [Pemecahan masalah](troubleshooting.md)
