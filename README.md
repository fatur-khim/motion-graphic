# Motion Graphic

Skill untuk Claude yang membuat video motion graphic berdurasi panjang (explainer, storytelling, edukasi, promo) murni lewat kode. Tanpa aplikasi editing, tanpa AI pembuat video. Hasil akhirnya file MP4 30 fps, rasio 16:9 atau 9:16.

Skill ini ditulis dalam bahasa Indonesia dan menghasilkan konten berbahasa Indonesia.

## Apa yang dilakukan

Kamu kasih topik atau naskah, Claude yang menjalankan alurnya:

1. **10 ide.** Sepuluh sudut pandang atau topik, lengkap dengan hook satu kalimat. Kamu pilih satu.
2. **Naskah dan paket produksi.** Naskah voiceover siap tempel ke TTS (lengkap dengan tag ekspresi), perkiraan durasi, gaya suara, daftar aset, dan arah gaya visual.
3. **Audio VO.** Kamu buat audionya (misalnya di Google AI Studio) lalu unggah ke chat. Durasi video mengikuti durasi audio ini.
4. **Bangun video lewat kode.** Subtitle 3-5 kata yang disinkronkan per kata, timeline visual, render frame demi frame dengan `render(t)` yang deterministik, musik dengan ducking, lalu digabung dengan ffmpeg.
5. **Pemeriksaan.** Cek fps, resolusi, codec, durasi, frame sampel, sinkronisasi subtitle, dan level audio sebelum dinyatakan selesai.
6. **Serah terima.** MP4 final plus ringkasan jujur soal apa yang dipakai dan apa yang dikompromikan.

## Gaya visual

Tidak ada gaya default. Gaya ditentukan dengan urutan prioritas:

1. Referensi dari kamu (video, gambar, atau deskripsi gaya)
2. Permintaan gaya eksplisit darimu
3. Karakter topik dan mood naskah

Video referensi hanya jadi inspirasi (warna, ritme, tipografi, transisi). Frame, aset, dan layout persisnya tidak disalin.

## Aturan utama

- Durasi video mengikuti durasi voiceover. Suara tidak dipotong, dipercepat, atau diubah pitch-nya.
- Gambar yang kamu berikan wajib dipakai di bagian naskah yang relevan.
- Kalau tidak ada gambar, grafis dibuat lewat kode (ikon, bagan, tipografi kinetik).
- Video tidak dinyatakan selesai sebelum MP4 benar-benar jadi dan lolos pemeriksaan.

## Instalasi

Struktur repo:

```
.
├── README.md
├── LICENSE
└── motion-graphic/
    └── SKILL.md
```

**Claude.ai / aplikasi Claude**

1. Unduh repo ini (Code > Download ZIP) atau clone.
2. Kompres folder `motion-graphic` menjadi ZIP, pastikan `SKILL.md` ada di dalam folder itu.
3. Unggah lewat halaman pengelolaan skill di akun Claude kamu.

**Claude Code**

Salin folder `motion-graphic` ke direktori skill pribadi kamu:

```bash
cp -r motion-graphic ~/.claude/skills/
```

## Cara pakai

Cukup minta dengan bahasa biasa, misalnya:

- "Buatkan video motion graphic tentang sejarah kopi Nusantara, 16:9."
- "Ini naskah dan audio VO gue, jadiin video penjelasan."
- "Bikin motion graphic horor 10 menit, gaya seperti video referensi ini."

Skill akan aktif sendiri saat permintaanmu menyangkut video motion graphic, video penjelasan, atau video dari naskah.

## Kebutuhan lingkungan

Skill ini bergantung pada alat yang tersedia di lingkungan tempat Claude bekerja:

- `ffmpeg` dan `ffprobe` (wajib)
- Python 3 dengan library umum seperti `numpy` dan `Pillow`
- Chromium lewat Playwright untuk render HTML per frame (alternatif: Pillow atau cairo)
- `whisper` atau `faster-whisper` untuk waktu per kata (opsional, ada fallback `ffmpeg silencedetect`)

Kalau ada yang tidak bisa dipasang di lingkunganmu, skill punya jalur cadangan, tapi presisi sinkronisasi subtitle bisa menurun.

## Batasan

- Video panjang berarti ribuan frame. Render butuh waktu dan sumber daya, dan bisa terhambat batas waktu eksekusi di lingkungan tertentu.
- Kualitas suara bergantung pada TTS yang kamu pakai. Skill hanya menyiapkan naskah dan arahan gayanya.
- Skill hanya mendukung bahasa Indonesia.

## Kontribusi

Issue dan pull request terbuka untuk siapa saja. Beberapa hal yang membantu:

- Sertakan prompt yang kamu pakai dan hasil yang kamu harapkan kalau melaporkan masalah.
- Untuk perubahan di `SKILL.md`, jelaskan apa yang berubah dan kenapa.
- Jaga `SKILL.md` tetap ringkas. Detail panjang sebaiknya dipisah ke folder `references/`.

## Lisensi

Dirilis di bawah lisensi MIT. Lihat berkas [LICENSE](LICENSE).
