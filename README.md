# 36 Wazan Fi'il (PWA)

Semua tampilan, font, gambar, dan skrip sudah tertanam di `index.html`.
`sw.js`, `manifest.json`, dan ikon PNG sengaja terpisah karena browser mewajibkannya untuk offline dan instal.

## Deploy ke Vercel (drag & drop)
1. Buka https://vercel.com/drop
2. Tarik file ZIP ini (tidak perlu diekstrak).
3. Masuk akun, isi nama proyek, tekan **Deploy**. Tanpa akun situsnya sementara sampai Anda tekan **Claim Project**.
4. Buka link-nya di Chrome (Android) atau Safari (iPhone).

## Update
1. Ubah file, lalu naikkan `VERSION` di `sw.js` (wajib).
2. Di dashboard Vercel, buka proyek yang sama lalu tarik file baru ke sana.

## Password
Disimpan sebagai sidik SHA-256 di `index.html` (cari `const SIDIK`). Email boleh apa saja.
Huruf besar/kecil diabaikan. Pemeriksaan berjalan di HP pengguna, jadi hanya menahan pengguna biasa.

## Catatan
- `vercel.json` untuk Vercel; `netlify.toml` dan `_redirects` hanya dipakai di Netlify.
- Harus berada di akar domain.
- Skor, suara, status masuk, dan "Nanti saja" (3 hari) tersimpan di localStorage.
- Safari iPhone tidak memberi tahu apakah aplikasi sudah terpasang, jadi pop-up masih bisa muncul di sana.
