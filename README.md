# React + Vite

## Deploy frontend ke cPanel

Frontend ini adalah aplikasi statis React/Vite. Jalankan `npm ci` dan `npm run build` di komputer lokal. Isi `.env` **sebelum** build: `VITE_API_BASE_URL` adalah URL backend HTTPS tanpa akhiran `/api` (contoh `https://apicmc.houselab.my.id`), sedangkan `VITE_SUPABASE_URL` dan `VITE_SUPABASE_PUBLISHABLE_KEY` adalah konfigurasi publik Supabase. Jangan gunakan service role key di frontend. Nilai `VITE_*` tertanam dalam hasil build, sehingga perubahan env memerlukan build ulang.

Di cPanel, buka **Domains** dan periksa **document root** domain atau subdomain tujuan. Upload **isi folder `dist`** (`index.html`, `assets/`, `.htaccess`, dan berkas lain), bukan folder `dist` sebagai subfolder, ke document root tersebut. Jika memakai ZIP, buat ZIP dari isi `dist`, upload dan Extract di document root. Tampilkan hidden files di File Manager untuk memastikan `.htaccess` ikut terunggah. Aktifkan HTTPS untuk domain.

Karena aplikasi memakai BrowserRouter, `.htaccess` mengarahkan URL halaman yang bukan file ke `index.html`. Aturan tersebut mengasumsikan aplikasi dipasang di **root domain/subdomain** (`/`); untuk subfolder perlu penyesuaian Vite `base`, BrowserRouter `basename`, dan rewrite.

Di Supabase Auth → URL Configuration, atur **Site URL** ke URL frontend produksi dan tambahkan Redirect URLs `https://DOMAIN-FRONTEND/auth/callback` dan `https://DOMAIN-FRONTEND/auth/reset` (ganti domain). Backend perlu mengizinkan origin frontend produksi lewat CORS, termasuk credentials untuk percobaan tamu yang memakai cookie. Periksa bahwa backend tersedia lewat HTTPS. Setelah upload, uji beranda, refresh langsung pada `/dashboard`, login Google/email, reset password, dan verifikasi tamu. Jika backend berada pada domain lain, cek cookie cross-origin dan CORS di backend.

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.
