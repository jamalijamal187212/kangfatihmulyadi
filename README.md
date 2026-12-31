# SAMPULIH
Aplikasi web SAMPULIH menggunakan React, Vite, dan Supabase Auth.

## Menjalankan lokal
1. Salin `.env.example` menjadi `.env`.
2. Isi `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` dari Supabase Project Settings → API.
3. Jalankan `npm install`, lalu `npm run dev`.

Jangan pernah memasukkan Supabase service_role key ke aplikasi browser. Pendaftaran akun menggunakan email dan kata sandi; role Admin tidak boleh diberikan lewat pendaftaran publik. Pastikan kebijakan RLS dan trigger profil pada database Supabase tetap aktif.
