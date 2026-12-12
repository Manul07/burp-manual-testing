---
name: security-audit-mandiri
description: Audit keamanan mandiri untuk situs dan aplikasi milik sendiri — daftar periksa header keamanan, TLS, cookie, kontrol akses, unggahan berkas, dan kebocoran informasi, dengan laporan temuan dan saran perbaikan. Hanya untuk aset sendiri atau yang diizinkan tertulis.
---

# Security Audit Mandiri

Memeriksa keamanan situs/aplikasi milik sendiri sebelum orang lain
menemukan celahnya. Audit ini defensif: menemukan dan memperbaiki,
bukan menyerang.

## Syarat mutlak

Hanya untuk aset milik sendiri, atau aset yang pemiliknya memberi
izin tertulis (program bug bounty resmi termasuk izin itu, dalam
scope-nya). Tanpa izin, berhenti.

## Daftar periksa

### 1. Transport dan header
- HTTPS di semua halaman, HTTP dialihkan ke HTTPS.
- HSTS aktif, sertifikat TLS berlaku dan tidak kedaluwarsa.
- Header: Content-Security-Policy, X-Content-Type-Options: nosniff,
  X-Frame-Options atau frame-ancestors, Referrer-Policy,
  Permissions-Policy.
- Versi server/framework tidak dibocorkan di header atau halaman error.

### 2. Cookie dan sesi
- Cookie sesi: HttpOnly, Secure, SameSite.
- Sesi berganti setelah masuk dan setelah ganti kata sandi.
- Keluar benar-benar membatalkan sesi di server.
- Batas waktu sesi wajar untuk aplikasi sensitif.

### 3. Autentikasi
- Kata sandi disimpan dengan hash kuat (bcrypt/argon2), bukan teks biasa.
- Pembatasan percobaan masuk (rate limit / kunci sementara).
- Token lupa kata sandi acak, sekali pakai, kedaluwarsa pendek.
- Verifikasi dua langkah tersedia untuk akun penting.

### 4. Kontrol akses
- Setiap endpoint memeriksa kepemilikan data di server, bukan hanya
  menyembunyikan tombol di tampilan (anti-IDOR).
- Fungsi admin tidak bisa dipanggil pengguna biasa.
- API memeriksa otorisasi yang sama seperti tampilan web.

### 5. Masukan dan keluaran
- Semua masukan divalidasi di server; keluaran di-escape (anti-XSS).
- Query database memakai parameter, bukan gabungan teks (anti-SQLi).
- Unggahan berkas: jenis dan ukuran dibatasi, nama diganti,
  disimpan di luar folder yang bisa dieksekusi.
- Redirect hanya ke alamat yang diizinkan (anti open redirect).
- Permintaan pengubah data dilindungi token anti-CSRF.

### 6. Kebocoran informasi
- Halaman error tidak menampilkan stack trace atau path server.
- Berkas sensitif tidak terjangkau publik: .env, .git, cadangan
  database, berkas konfigurasi.
- Direktori tidak menampilkan daftar isi.
- Data pribadi di respons API hanya yang diperlukan.

### 7. Ketergantungan
- Library dan framework diperbarui; versi lama yang diketahui
  bercelah diganti.
- Kunci API dan rahasia tidak ada di kode publik atau repositori.

## Laporan audit

Per temuan: lokasi, tingkat risiko (rendah/sedang/tinggi/kritis),
bukti secukupnya, dampak realistis, saran perbaikan konkret, dan
status setelah diperbaiki. Urutkan dari risiko tertinggi. Audit
ulang setelah perbaikan untuk memastikan celah benar-benar tertutup.

## Lisensi

MIT. Gunakan hanya pada aset sendiri atau yang diizinkan tertulis.
