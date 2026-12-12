---
name: bug-bounty-report
description: Menulis laporan bug bounty profesional yang cepat diterima triager — judul jelas, ringkasan dampak, langkah reproduksi persis, PoC minimum, bukti tersamar, dan saran perbaikan. Untuk program resmi dalam scope.
---

# Bug Bounty Report

Laporan yang baik membuat triager bisa mereproduksi temuan dalam
beberapa menit tanpa bertanya balik. Itu yang membedakan laporan
diterima dan laporan ditutup sebagai tidak jelas.

## Struktur laporan

1. **Judul** — kelas bug + lokasi + dampak, satu baris.
   Contoh: "IDOR pada ekspor faktur memungkinkan pengguna membaca
   faktur pengguna lain".
2. **Ringkasan** — dua-tiga kalimat: apa yang rusak, siapa yang
   terdampak, seberapa parah. Tanpa drama, tanpa melebih-lebihkan.
3. **Aset dan scope** — URL/endpoint persis yang ada di scope program.
4. **Langkah reproduksi** — bernomor, dari keadaan awal yang jelas
   (akun uji A, akun uji B), setiap klik dan permintaan ditulis.
   Triager tidak boleh menebak.
5. **PoC minimum** — bukti terkecil yang membuktikan bug: satu
   permintaan dan respons, tangkapan layar dengan data tersamar.
   Berhenti di sini; jangan mengunduh data massal untuk "memperkuat".
6. **Dampak** — apa yang bisa dilakukan penyerang secara realistis,
   dan apa yang tidak bisa. Kejujuran soal batas dampak menaikkan
   kepercayaan triager.
7. **Saran perbaikan** — konkret dan searah dengan penyebab:
   cek kepemilikan di server, validasi di sisi server, token
   anti-CSRF, dan sebagainya.

## Aturan bukti

- Samarkan data orang lain: nama, email, nomor, isi dokumen.
- Gunakan hanya akun uji milik sendiri untuk demonstrasi.
- Jangan mengubah, menghapus, atau memindahkan data siapa pun.
- Sertakan waktu, zona waktu, dan versi aplikasi bila relevan.
- Satu bug per laporan. Rantai bug dijelaskan sebagai satu laporan
  dengan langkah yang runtut.

## Sebelum kirim

- Periksa ulang scope: aset ini benar-benar tertulis?
- Reproduksi sekali lagi dari awal dengan langkah yang tertulis.
- Baca ulang judul dan ringkasan: apakah triager paham dalam
  30 detik?
- Tidak ada pengungkapan publik sebelum program mengizinkan.

## Lisensi

MIT. Gunakan hanya untuk program resmi dalam scope tertulis.
