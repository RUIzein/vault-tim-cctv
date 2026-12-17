# Vault Tim CCTV

Web vault tim: siapa pun yang login dengan ID + password tim yang benar bisa melihat dan menambahkan data yang sama.

## Database
Database-nya file `vault.json` terenkripsi (AES-GCM + PBKDF2) di folder yang sama dengan `index.html`. File itu dibuat dari halaman web saat pertama kali dibuka (menu Buat Database Tim), lalu diupload ke repo ini. Isi vault.json hanya ID tim, salt, IV, dan ciphertext - tidak ada password plaintext.

## Cara pakai
1. Buka halaman GitHub Pages repo ini.
2. Pertama kali: buat ID + password tim (panjang dan kuat), unduh `vault.json`, upload file itu ke repo ini.
3. Anggota tim login dengan ID + password tim untuk melihat/menambah data, termasuk import Excel CCTV.
4. Setelah mengubah data, klik Simpan Database lalu upload/replace `vault.json` di repo agar anggota lain melihat perubahan (atau pakai opsi simpan langsung ke GitHub dengan token sendiri).

Jangan bagikan ID + password tim ke orang luar. Siapa pun yang tahu keduanya bisa melihat dan mengubah semua data.

## Realtime (Supabase)
Web ini terhubung ke Supabase lewat `supabase-config.json` di repo ini (Project URL + anon/publishable key publik). Database realtime-nya tabel `vault_store` berisi payload terenkripsi yang sama seperti `vault.json`; setelah anggota import/menambah data, anggota lain yang login langsung melihatnya tanpa refresh. Isi data tetap hanya bisa dibaca dengan ID + password tim.
