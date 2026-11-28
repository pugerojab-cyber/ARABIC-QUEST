# Arabic Quest 2.0
Aplikasi statis HTML/CSS/JavaScript tanpa dependensi. Buka index.html di browser atau unggah seluruh folder ke repositori baru. Di Vercel pilih Framework Preset: Other, tanpa build command, output directory default/root. Untuk mengganti aplikasi lama, cadangkan repositori terlebih dahulu; kode ini adalah pengganti mandiri, bukan patch sumber lama.

Bank soal berada di app.js (vocab, sentences, dialogue, grammar). Tampilan berada di index.html. XP, level, rekor streak, serta rekor kategori disimpan di localStorage browser. XP diberikan setelah sesi selesai; pengulangan memberikan XP lagi. Tidak ada login/server. Pengguna memilih 5, 10, 15, 20 soal. Susun huruf/kata dari kanan ke kiri dengan mengetuk pilihan, lalu ketuk kembali untuk membatalkan. Jawaban kalimat mengikuti susunan target yang disediakan; variasi susunan yang juga gramatikal belum dinilai otomatis.

Uji manual: buka semua kategori, jawab benar dan salah, periksa pop-up hasil, ulangi kategori, kembali ke menu, refresh untuk memastikan progres tersimpan, dan cek tampilan ponsel. Soal disiapkan untuk tingkat dasar; tinjau kembali kesesuaian dengan kurikulum sasaran sebelum publikasi.
