# UNYIL LIVE ASSISTANT â€” Sapa & Baca Komentar

Aplikasi web/PWA untuk:
- Menghubungkan username TikTok yang sedang LIVE (bisa diganti tanpa mengubah kode).
- Menyapa penonton yang bergabung dengan suara Bahasa Indonesia.
- Membaca komentar LIVE dengan suara otomatis.
- Menampilkan bubble bergerak selama 50 detik.
- Mengganti dan mereset background.
- Mode overlay untuk OBS: tambahkan `?overlay=1` pada URL.

## Menjalankan di komputer
1. Pasang Node.js 20 atau lebih baru.
2. Ekstrak ZIP ini.
3. Buka terminal pada folder proyek.
4. Jalankan `npm install`, lalu `npm start`.
5. Buka `http://localhost:3000`.

## Hosting
Gunakan hosting Node.js yang mendukung proses server berjalan terus dan WebSocket, misalnya Render Web Service atau Railway.
- Build command: `npm install`
- Start command: `npm start`
- Runtime: Node.js 20+
Jangan deploy sebagai static-only website. Vercel Functions tidak cocok untuk koneksi WebSocket yang harus terus hidup. Untuk project Vercel lama, frontend saja belum cukup; backend harus berjalan di layanan Node/WebSocket.

## Cara pakai
1. Buka URL aplikasi.
2. Ketik username akun TikTok yang sedang LIVE (tanpa password).
3. Tekan **Hubungkan LIVE**.
4. Izinkan suara/browser audio jika diminta. Tekan **Tes suara** sekali untuk mengaktifkan suara pada browser.
5. Aktifkan/nonaktifkan sapaan dan pembacaan komentar sesuai kebutuhan.

## Catatan
Koneksi memakai `tiktok-live-connector`, proyek pihak ketiga tidak resmi dan bukan API resmi TikTok. TikTok dapat mengubah protokol sehingga koneksi/event bisa sewaktu-waktu gagal. Hanya event yang diterima konektor yang dapat dibacakan. Jangan masukkan password, cookie, atau kode login TikTok.

