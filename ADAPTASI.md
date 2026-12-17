# Adaptasi Pipeline Kita

- **Ilustrasi:** model gambar AI, satu gambar per shot, lembar karakter referensi tiap tokoh berulang disertakan di setiap prompt berikutnya. Prompt gaya persis di `SPEK.md` Bagian 2 ditempel di setiap prompt gambar. Minta tampilan datar secara eksplisit; model cenderung melenceng ke coklat dan arsiran lukis.
- **Render:** tidak di mesin lokal/VM. Render di GitHub Actions (chunk paralel), mesin lokal hanya menarik hasil dan finalisasi ffmpeg. Animasi kamera 2.5D parallax 3 lapis dijalankan dari jam audio supaya sinkron.
- **VO:** TTS narator kalem Bahasa Indonesia (Speko atau TTS gratis yang setara), satu take, jeda pendek sebelum twist. Timing kata dari Whisper atau deteksi jeda diam. Jangan memotong kata.
- **Caption:** 1–3 kata sekaligus, sans serif tebal membulat, kuning mustard `#f6d04d` outline gelap, tengah bagian bawah, digambar ke dalam frame (bukan overlay HTML), sinkron dengan suara.
- **Audio:** musik orkestra/piano lembut atau ambient gelap di bawah suara, SFX di aksi kunci, master -14 LUFS, true peak -2 dBTP.
- **QA:** frame tengah tiap shot diambil dan dilihat sendiri sebelum mengaku selesai; tokoh konsisten, tanpa teks nyasar, tanpa frame diam, durasi akhir ≈ durasi suara + 0,3–0,5 detik.
