# TUGAS

Buat satu YouTube Short animasi gaya Zelva Studio (@ZelvaStudio) dari nol sampai file MP4 jadi. Format 1080x1920 (9:16), 30 fps, 85–105 detik, narasi Bahasa Indonesia. Cerita dan alur kamu tentukan sendiri. Hasil akhirnya file video yang sudah kamu render dan periksa sendiri.

## SYARAT ALAT

Gaya ini butuh model gambar AI untuk ilustrasinya. Kode hanya untuk menggerakkan, memberi caption, dan merakit. Kalau kamu tidak punya generator gambar, berhenti dan bilang terus terang, jangan diganti gambar vektor buatan kode.

## REFERENSI GAYA

https://raw.githubusercontent.com/Itsme23476/viral-3d-styles-kit/main/skills/copy-3d-style/references/styles/zelva.md

Salinan lokalnya ada di `referensi/zelva.md` (MIT, kredit di README). Tiru gayanya saja. Cerita, tokoh, dan gambar harus buatan sendiri.

====================================================================
## BAGIAN 1 — CERITA DAN NASKAH
====================================================================

- Satu kisah nyata dari sejarah yang terdokumentasi baik dan jarang diketahui orang, dengan twist di akhir. Orang nyata, kejadian nyata.
- Jangan mengarang nama, tanggal, atau angka. Yang tidak pasti dibuang.
- 200–295 kata, narator kalem ±160 kata/menit (±2,7 kata per detik), present tense.
- Alur:
  1. Hook kalimat pertama: aksi ekstrem/paradoks momen paling gila dari cerita, alasannya disembunyikan. Tanpa pembuka tanggal/tempat — tanggal dan konteks masuk sesudah hook.
  2. Mundur ke awal: siapa, di mana, apa taruhannya, dalam dua kalimat pendek.
  3. Keadaan memburuk selangkah demi selangkah.
  4. Kembali ke momen hook, lalu twist. Berhenti di situ, tanpa CTA.
- Kalimat terakhir harus menohok: twist berupa inversi/moral satu kalimat.

====================================================================
## BAGIAN 2 — TAMPILAN
====================================================================

Ilustrasi:
- Kartun 2D komik Eropa gambar tangan. Tokoh flat cel dengan outline tinta hitam tebal yang sedikit tidak rata, plus tekstur tinta ciri khas: garis tick pendek, arsiran, dan stippling untuk keriput, janggut, dan bayangan. Latar belakang dilukis penuh seperti komik, kaya dan gelap, bukan flat polos. Bukan render 3D, bukan anime, bukan foto, bukan pastel.
- Tokoh: kepala besar, hidung besar, tangan ekspresif, pipi merah, keriput, janggut tipis, gigi tidak rata. Emosi ekstrem dan terbaca.
- Kulit rose pink rata bernuansa hangat (kisaran #EB949E). Warna kaya dan gelap, tidak pastel.
- Baju dan warna tiap tokoh sama persis di semua shot.

Palet:
- Salmon/coral pink, biru kobalt/navy dalam, kuning emas, hijau teal, krem. Terbatas per lokasi/adegan.
- Satu palet per lokasi. Wajah hangat di depan latar biru atau teal.
- Pink senja untuk adegan hangat, kobalt untuk malam, emas untuk momen tenang dan harta, merah-oranye untuk bahaya.

Cahaya:
- Bentuk cahaya kuat: bayangan jatuh yang tegas, berkas cahaya lewat jendela, sinar bulan, lingkaran cahaya lampu.

Kedalaman (2.5D):
- Tiap adegan 3 lapis: properti latar depan, tokoh, latar belakang lukis dengan kabut atau debu.
- Lapisan bergeser dengan kecepatan berbeda saat kamera bergerak.

Prompt gaya untuk model gambar (tempel di setiap prompt gambar):
"Hand-drawn European comic 2D cartoon illustration for an animated story: bold slightly uneven black ink outlines, flat cel characters with short ink tick hatching and stippling for wrinkles, stubble and shadows, fully painted rich dark comic background, rose pink skin, big expressive caricature features, saturated palette of salmon pink, coral, deep cobalt navy, golden yellow, teal green and cream, strong cinematic light shapes, vertical 9:16, keep the lower quarter calm and simple, no text, no letters."

====================================================================
## BAGIAN 3 — KAMERA DAN GERAK
====================================================================

- Pola kamera asli: diam (hold) → satu gerakan cepat → diam. Bukan drift pelan terus-menerus; drift pelan tanpa henti terbaca AI generik. Gerak tokoh/klip di dalam shot nyaris tidak pernah berhenti, yang hold adalah kameranya.
- Komposisi baru tiap ±1,8–3 detik. Transisi sering whip, bukan hard cut saja.
- Dominan medium shot eye level; close-up untuk emosi atau properti kunci.
- Tiap gerakan cepat punya satu tugas:
  - push-in cepat ke wajah lalu hold: ketegangan atau keputusan
  - pull-back cepat dari detail lalu hold: menunjukkan skala
  - pan/whip parallax menyamping di shot lebar: reveal
  - sudut rendah: melihat ke atas ke yang berkuasa
  - sudut tinggi: melihat ke bawah ke yang terjebak
- Selang-seling close-up (wajah, tangan) dengan shot lebar (kota, lanskap).
- Gerak tokoh halus: kedip, napas, gestur kecil.
- Partikel: debu emas, bara, debu di berkas cahaya, kedip lilin.
- Guncangan dan kilatan putih hanya saat benturan.
- Vignette yang menyempit di momen tegang.
- Grade ringan: coral di atas, kobalt di bawah.

### Image-to-video AI (wajib bila agent bisa)

Kalau agent memang bisa generate video AI dari image-to-video, maka lakukan. Jangan berhenti di gambar diam + gerak kamera kode saja padahal alatnya tersedia, dan jangan menawarkannya sebagai pilihan ragu-ragu.

**Urutan wajib:** image-to-video dulu bila agent bisa. Opsi generate image buat multiscene (satu gambar per shot) + parallax kode **hanya** kalau agent-nya nggak bisa bikin image-to-video — itu jalur cadangan bila image-to-video tidak tersedia atau gagal, bukan pilihan yang setara dan bukan jalur utama.

- Prompt video tiap klip **wajib nyambung ke jalan cerita**. Tiap prompt harus menyebut, untuk shot itu sendiri: (1) aksi tokoh yang persis sedang terjadi di beat cerita itu, (2) emosi tokoh, (3) gerakan kamera shot itu mengikuti pola asli diam → satu gerakan cepat → diam (push-in, pull-back, pan/whip parallax, sudut rendah/tinggi), dan (4) beat cerita shot itu — kalimat narasi / momen alur yang sedang diceritakan, supaya klipnya melanjutkan alur, bukan gerakan generik yang lepas dari cerita.
- Contoh pola prompt: "[Tokoh, baju dan warna persis lembar karakter] [aksi beat ini] dengan emosi [emosi], di [lokasi shot], kamera hold, lalu [gerakan kamera shot ini] cepat, lalu hold lagi, gaya komik tinta berarsiran tick yang sama, tanpa teks."
- Tokoh, baju, dan warna wajib konsisten dari lembar karakter referensi di semua klip; gambar awal tiap klip adalah gambar shot itu sendiri, bukan gambar baru yang beda tokoh.
- Klip tidak boleh mengubah alur: tidak ada aksi, tokoh, atau benda baru yang tidak ada di naskah/shot list. Kalau hasil klip melenceng dari beat cerita atau tokohnya berubah, generate ulang atau buang klip itu dan kembali ke animasi lapisan kode untuk shot tersebut — laporkan terus terang di laporan akhir.
- Caption tetap digambar dengan kode ke dalam frame, sinkron suara. Jangan minta model video menggambar caption atau teks apa pun.

====================================================================
## BAGIAN 4 — CAPTION DAN AUDIO
====================================================================

Caption:
- 1–3 kata sekaligus, sans serif tebal membulat, kuning terang (#F2D600) dengan outline gelap tipis, di tengah pada ±78–80% tinggi frame.
- Seperempat bawah gambar dibuat tenang/sederhana supaya caption terbaca.

Audio:
- Satu narator kalem ±160 kata/menit, tidak terburu-buru, jeda pendek sebelum twist.
- Musik: orkestra/piano lembut atau ambient gelap yang pelan, selalu di bawah suara dan tidak pernah senyap total.
- SFX di aksi kunci.
- Master ±-16 LUFS, true peak -2 dBTP. Jangan memotong kata.

====================================================================
## BAGIAN 5 — PIPELINE
====================================================================

1. RISET: pilih cerita, cek faktanya, catat sumbernya.
2. NASKAH: tulis sesuai Bagian 1. Hitung jumlah kata.
3. SUARA: buat narasi TTS. Cek durasi, target 85–105 detik.
4. TIMING: dapatkan waktu tiap kata (Whisper atau deteksi jeda diam).
5. SHOT LIST: satu baris per shot, komposisi baru tiap ±1,8–3 detik. Kolom: waktu, kalimat narasi, lokasi, tokoh + emosi, skala shot, gerakan kamera, cahaya, partikel, SFX.
6. LEMBAR KARAKTER: buat tiap tokoh berulang SEKALI sebagai lembar referensi (depan, tiga perempat, samping, belakang). Sertakan lembar itu sebagai referensi di setiap gambar berikutnya.
7. GAMBAR: satu gambar per shot sebagai gambar awal tiap shot. Minta area kosong di gambar kalau kode perlu menggambar di atasnya. Minta arsiran tick/stippling tinta dan latar dilukis penuh gelap kaya secara eksplisit: model gambar cenderung melenceng ke coklat, pastel, atau flat polos.
8. ANIMASI — URUTAN WAJIB: **image-to-video dulu bila agent bisa.** Kalau agent memang bisa generate video AI image-to-video, maka lakukan untuk menghidupkan shot, dengan aturan prompt di Bagian 3. Generate image multiscene + parallax kode (pisahkan gambar jadi latar depan, tokoh, latar belakang, gerakkan kamera lewat lapisan; untuk akting kecil buat sepasang gambar a/b lalu dissolve) **hanya jalur cadangan** bila agent nggak bisa bikin image-to-video, atau image-to-video tidak tersedia/gagal untuk shot itu. Tambah berkas cahaya, debu, kedip, guncangan, vignette di kedua jalur.
9. RAKIT: caption digambar ke dalam frame, sinkron dengan suara. Gabungkan suara, musik, SFX.
10. FINISHING (ffmpeg): H.264, yuv420p, loudnorm I=-16:TP=-2.

====================================================================
## BAGIAN 6 — CEK SEBELUM SELESAI
====================================================================

- Hook aksi ekstrem di kalimat pertama tanpa pembuka tanggal; kalimat terakhir adalah twist inversi/moral satu kalimat.
- Semua fakta punya sumber.
- Tokoh konsisten di semua shot (wajah, baju, warna).
- Tidak ada gambar yang melenceng ke coklat, pastel, flat polos, atau 3D; arsiran tick/stippling dan latar dilukis penuh gelap kaya hadir.
- Tidak ada teks atau huruf nyasar di dalam gambar.
- Kamera berpola diam → satu gerakan cepat → diam (bukan drift pelan terus); komposisi baru tiap ±1,8–3 detik, whip dipakai sebagai transisi.
- Satu frame dari tengah SETIAP shot sudah diambil dan dilihat.
- Caption terbaca dan sinkron.
- Bila image-to-video tersedia, sudah dipakai; tiap klip nyambung beat ceritanya (aksi, emosi, gerakan kamera sesuai shot list) dan tokoh/baju/warna konsisten.
- Durasi akhir ≈ durasi suara + 0,3–0,5 detik.

## LAPORAN AKHIR

Sebutkan: judul, path MP4, durasi, sumber fakta, model gambar yang dipakai, lisensi musik, dan hasil tiap poin cek. Kalau ada langkah yang gagal atau dilewati, tulis terus terang.
