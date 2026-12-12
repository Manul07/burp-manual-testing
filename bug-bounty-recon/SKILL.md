---
name: bug-bounty-recon
description: Recon bug bounty yang sopan dan dalam scope — baca scope, petakan subdomain dan teknologi target resmi, susun daftar endpoint dan prioritas permukaan serangan sebelum pengujian manual. Tanpa scanner agresif, tanpa brute force.
---

# Bug Bounty Recon

Tahap pemetaan sebelum pengujian: memahami target resmi program bug
bounty supaya pengujian manual fokus ke permukaan yang paling mungkin
bermasalah. Recon yang baik menghemat jam pengujian.

## Aturan emas

- **Scope dulu, selalu.** Baca halaman scope program, simpan salinannya,
  periksa ulang sebelum setiap sesi. Di luar scope = berhenti, sesederhana
  itu. Subdomain lain milik perusahaan yang sama tetap di luar scope
  bila tidak tertulis.
- **Pasif sebelum aktif.** Mulai dari sumber publik yang tidak menyentuh
  target: halaman program, dokumentasi, sertifikat TLS publik, arsip web.
- **Rate rendah.** Permintaan ke target seperti pengguna biasa: satu
  per satu, jeda wajar. Tanpa port scan massal, tanpa brute force
  direktori, tanpa enumerasi agresif.
- **Akun uji resmi.** Bila program menyediakan kredensial uji, tunggu
  sampai diberikan. Jangan membuat akun palsu massal atau memakai data
  orang lain.

## Yang dipetakan

1. **Aset dalam scope** — daftar persis dari halaman program: domain,
   subdomain, API, aplikasi mobile. Tandai yang memberi reward dan
   yang hanya boleh dilaporkan tanpa reward.
2. **Teknologi** — framework, server, CDN/WAF dari header respons dan
   halaman publik. Teknologi menentukan kelas bug yang masuk akal.
3. **Fitur dan alur** — daftar, masuk, lupa kata sandi, profil, unggah
   berkas, pembayaran, kupon, undangan, ekspor data. Fitur yang
   menyentuh uang, berkas, dan data orang lain adalah prioritas.
4. **Peran pengguna** — tamu, pengguna biasa, admin, dukungan.
   Perbedaan peran adalah ladang IDOR dan kontrol akses rusak.
5. **Endpoint menarik** — parameter ID berurutan, unggahan, redirect,
   pencarian, API versi lama yang masih hidup.

## Hasil recon

Satu berkas catatan berisi: scope persis, daftar aset, teknologi,
peta fitur, daftar endpoint prioritas, dan hipotesis bug per fitur
(mis. "ekspor data: cek IDOR antar akun uji"). Hipotesis inilah yang
diuji manual satu per satu — bukan menembak membabi buta.

## Batasan

- Tanpa DoS/DDoS, tanpa credential stuffing, tanpa social engineering.
- Berhenti di bukti minimum; data orang lain disamarkan, tidak diunduh
  massal, tidak diubah.
- Temuan di luar scope tidak diuji lebih jauh; laporkan sesuai aturan
  program bila diizinkan, atau tinggalkan.

## Lisensi

MIT. Gunakan hanya pada program resmi dalam scope tertulis.
