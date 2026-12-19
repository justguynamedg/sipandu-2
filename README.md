# SIPANDU 3D World

Sistem Informasi Pertukaran Antar-skill Terpadu: website 3D untuk pertukaran keterampilan berbasis kredit waktu, mitra Bimbel Utari. Prototipe PKM-PI.

Seluruh website ada di satu file `index.html` (HTML + CSS + JavaScript). Tidak perlu proses build.

---

## 1. Isi folder

```
sipandu-website/
├── index.html              ← seluruh website (tampilan, 3D, logika, Ibunda, ML)
├── README.md               ← dokumen ini
└── vendor/
    ├── three.min.js        ← mesin 3D Three.js r128 (offline)
    └── LICENSE-three.txt   ← lisensi MIT Three.js
```

Kalau `vendor/three.min.js` tidak ditemukan, halaman otomatis memuat Three.js dari CDN (butuh internet).
Font Google (Cinzel, Plus Jakarta Sans) dimuat dari internet; tanpa internet, browser memakai font cadangan.

---

## 2. Cara menjalankan

### Cara cepat (tanpa suara)
Klik dua kali `index.html`. Semua fitur jalan, kecuali mikrofon Ibunda yang biasanya diblokir browser untuk file lokal. Ibunda tetap bisa diajak lewat kotak ketik.

### Cara yang disarankan (dengan suara Ibunda)
Mikrofon hanya diizinkan browser di `localhost` atau `https`. Jalankan server lokal dari dalam folder ini:

**Windows / Mac / Linux dengan Python**
```bash
cd sipandu-website
python -m http.server 8000
```
**Atau dengan Node.js**
```bash
cd sipandu-website
npx serve .
```
Lalu buka **http://localhost:8000** (atau alamat yang ditampilkan `serve`) di **Google Chrome** atau **Microsoft Edge**.

### Online-kan gratis
Upload folder ini apa adanya ke salah satu:
- **Netlify Drop**: seret folder ke https://app.netlify.com/drop
- **Vercel**: `npx vercel` di dalam folder
- **GitHub Pages**: push ke repo, aktifkan Pages di Settings

Semuanya memakai https, jadi suara Ibunda juga jalan.

---

## 3. Penjelasan fitur

### 3.1 Halaman awal (Gerbang)
- Sang **Pandu** 3D bersikap anjali (Om Swastiastu) dan membungkuk berulang di depan **candi bentar** saat senja, dengan penjor, kelopak kamboja, dan kunang-kunang.
- Klik Pandu → balon "Om Swastiastu 🙏" dan percikan cahaya.
- Tiga perintah: **Mulai Petualangan**, **Jelajahi Dunia 3D**, **Pelajari Mekanisme Kredit Waktu**.
- Gulir ke bawah: Empat Pilar, contoh buku kredit, alur kerja.

### 3.2 Registrasi & Skill Mapping
- Isi nama, peran, warna avatar, skill yang dikuasai, dan skill yang ingin dipelajari. Tombol **Isi contoh** untuk mengisi cepat.
- Skill yang dikuasai menjadi **kristal** yang mengitari avatar. Skill yang dicari menjadi slot kosong dengan progres jam belajar.
- Belajar total **2 jam** pada satu skill → kristal baru terbentuk (skill pindah ke daftar yang bisa diajarkan).

### 3.3 Dunia 3D SwapSkill
- **Alun-Alun Pandu** di tengah (patung Pandu + Jam Pasir Kredit Waktu raksasa) dan lima pulau melayang:
  | Pulau | Landmark | Skill |
  |---|---|---|
  | Kode | menara layar kode | Python, Web Dev |
  | Bahasa | buku & huruf melayang | B. Inggris, B. Jepang |
  | Seni & Musik | gong gamelan | Gitar, Tari Bali |
  | Akademik | pura meru | Matematika, Fisika |
  | Desain | prisma pelangi | Desain Grafis, Video Editing |
- Kontrol: **WASD/panah** atau **klik tanah** untuk berjalan, **seret** untuk memutar kamera, **scroll** untuk zoom, **E** untuk bertukar, **I/M/H/L** untuk Skill Map/Matching/Riwayat/Pustaka.
- Avatar mencari jalan sendiri lewat jembatan (pathfinding) dan menghindari pohon serta landmark.
- 10 pelajar contoh (simulasi) berjalan di pulaunya masing-masing.
- Peta mini di kiri bawah.

### 3.4 Skill Matching (Kompas Ajaib)
- Content-based filtering dengan **cosine similarity** dua arah:
  `skor = ½ · [cos(Dicari_kamu, Dikuasai_dia) + cos(Dicari_dia, Dikuasai_kamu)]`
- Pasangan **timbal balik** selalu diurutkan di atas pasangan searah.
- **Benang cahaya emas** di dunia 3D menuntun ke pasangan yang dipilih.

### 3.5 Skill Exchange
- Mode: **Tukar timbal balik** (kredit ±0), **Mengajar saja** (+kredit), **Belajar pakai kredit** (−kredit).
- Pilih skill dan durasi (1 atau 2 jam) → pasangan menerima → masuk Ruang Pertukaran.

### 3.6 Ruang Pertukaran (video call simulasi)
- **Pratinjau panggilan**: cek kamera/mikrofon, agenda fase dan topik.
- Dua ubin video avatar beranimasi (berkedip, mulut bergerak saat bicara, bingkai hijau saat bicara).
- Papan materi 3 topik per skill, transkrip percakapan, tombol mikrofon/kamera/percepat/akhiri.
- Saat **mengajar**: Jelaskan, Beri contoh, Cek pemahaman, Topik berikutnya, Jawab pertanyaan (8 detik).
- Saat **belajar**: Bertanya, Paham, Belum paham, dan kuis dari pengajar (12 detik).
- Tukar timbal balik = dua fase, peran bergantian.
- Diakhiri lebih awal → kredit tidak dihitung.

### 3.7 Penilaian Machine Learning
- Dua model **regresi logistik** (pengajar & pembelajar), dilatih di browser saat halaman dibuka pada 700 data sesi sintetis (80% latih, 20% validasi).
- Fitur pengajar: Penjelasan, Contoh, Cek pemahaman, Respons pertanyaan, Cakupan materi, Keseimbangan bicara.
- Fitur pembelajar: Keaktifan bertanya, Akurasi kuis, Kecepatan respons, Fokus, Umpan balik.
- Skor 0–100 tampil langsung untuk kedua peserta. Di akhir: rapor (skor per peran, kekuatan, saran), saran rating bintang, dan **Reputasi ML**.
- Kredit tetap 1 jam = 1 kredit; skor ML hanya untuk umpan balik dan reputasi.

### 3.8 Kredit Waktu
- Bonus sambutan +1. Mengajar 1 jam = +1. Belajar 1 jam = −1.
- Jam pasir di HUD dan jam pasir raksasa di alun-alun terisi sesuai saldo.
- Semua sesi tercatat di **Riwayat** beserta rating.

### 3.9 Perpustakaan Lontar
- 3 bab bacaan untuk setiap skill, filter per pulau, tanda "selesai dibaca".

### 3.10 Ibunda, asisten suara
- Bola pendamping beraksen biru muda di pojok kanan bawah. **Ketuk sekali** untuk menyalakan mikrofon, lalu panggil dengan **"Ibunda"** atau **"Ibunda Kunti"**. Panggilan **"Kunti"** saja tidak diterima.
- **Tur pemandu** untuk pengguna baru dengan sorotan cahaya (spotlight) pada tiap bagian.
- Sifatnya **cerewet & perhatian**: setiap 1 menit menyapa (tanya mau belajar apa, menyemangati, ajak ngobrol, ingatkan minum, dll.) lalu menunggu jawaban tanpa perlu wake word.
- Perintah suara: "pandu aku", "buka matching", "antar aku ke Citra", "pergi ke pulau kode", "ajukan pertukaran", "berapa kreditku", "buka pustaka Python", "diam dulu", dan perintah di ruang panggilan ("jelaskan", "beri contoh", "bertanya", "paham", ...).
- Di dalam Claude: suara lewat dikte Claude dan obrolan bebas dijawab Claude.
- **Di luar Claude (file unduhan ini)**: suara memakai **Web Speech API** browser (Chrome/Edge, bahasa `id-ID`). Obrolan bebas memakai **jawaban offline** sederhana, karena tidak ada koneksi ke Claude. Lihat bagian 6 untuk menyambungkan ke AI.

---

## 4. Penjelasan fungsi di `index.html`

Kode dikelompokkan dengan penanda komentar `/* ---------------- NAMA ---------------- */`. Cari penanda itu (Ctrl+F) untuk melompat.

### DATA
| Nama | Fungsi |
|---|---|
| `ISLANDS` | Daftar pulau (id, nama, warna). Posisi dihitung otomatis melingkar. |
| `SKILLS` | Daftar skill dan pulaunya. |
| `NPCS` | Pelajar contoh: nama, skill dikuasai (`offers`), dicari (`wants`), pulau, warna baju, warna kulit. |
| `COLORS` | Pilihan warna avatar. |
| `profile`, `save()` | Profil pengguna di `localStorage` dan fungsi menyimpannya. |
| `store.get/set/del` | Pembungkus `localStorage` yang aman dari error. |

### HELPERS (pembantu 3D)
| Nama | Fungsi |
|---|---|
| `canvasTex()` | Membuat tekstur dari gambar kanvas 2D. |
| `glowTex()`, `sprite()` | Tekstur dan sprite cahaya berpendar. |
| `gradBg()` | Latar langit bergradasi. |
| `textSprite()`, `charSprite()` | Papan nama dan huruf melayang. |
| `std()` | Material standar (otomatis memakai env map untuk logam). |
| `mesh()`, `sph()` | Membuat objek 3D dengan bayangan. |
| `limb()`, `band()` | Silinder di antara dua titik (lengan/kaki) dan gelang. |
| `ENV` | Peta lingkungan agar emas berkilau. |
| `M` | Kumpulan material (kulit, emas, kain poleng, bata, batu, kayu, ...). |

### PANDU
| Nama | Fungsi |
|---|---|
| `makePandu()` | Membangun tokoh Pandu: kaki, kain poleng & kampuh, badan, tangan anjali, kalung, selempang, prabha (lingkaran cahaya), kepala, mahkota. |
| `animPandu()` | Animasi membungkuk, napas, dan cahaya di tangan. |

### LANDING SCENE
| Nama | Fungsi |
|---|---|
| `buildLanding()` | Membangun adegan gerbang: lantai, panggung mandala, candi bentar, penjor, gunung, matahari, Pandu, partikel. |
| `landingCam()` | Posisi kamera untuk layar lebar dan HP. |
| `greet()` | Balon salam dan percikan saat Pandu diklik. |
| `updateLanding()` | Animasi tiap frame: kamera ikut mouse dan scroll, partikel, balon. |

### WORLD SCENE
| Nama | Fungsi |
|---|---|
| `makeAvatar()` | Avatar chibi (kaki, lengan, badan, kepala, rambut, bayangan). |
| `animWalk()` | Animasi berjalan. |
| `jitter()` | Mengacak titik batuan agar tampak alami. |
| `tree()` | Pohon low-poly (opsional bunga kamboja). |
| `buildWorld()` | Membangun langit, lautan awan, alun-alun, jam pasir, pulau & landmark, jembatan, pohon, benang kompas. |
| `island()` | Satu pulau melayang (rumput, tanah, batu, lingkar cahaya). |
| `walkable()` | Cek apakah titik bisa dipijak (pulau/jembatan, bukan rintangan). |
| `regionOf()`, `planPath()`, `plazaLeg()` | Pathfinding: menentukan rute lewat jembatan dan memutari patung. |
| `setGoal()` | Menetapkan tujuan jalan avatar (titik atau NPC). |
| `randIn()` | Titik acak yang bisa dipijak di sebuah pulau (untuk NPC). |
| `buildMe()` | Membuat avatar pengguna, cincin emas, dan kristal skill. |

### MATCHING
| Nama | Fungsi |
|---|---|
| `vec()`, `cosim()` | Vektor skill biner dan cosine similarity. |
| `score(n)` | Skor kecocokan dua arah dengan NPC `n`. |
| `ranked()` | Semua NPC diurutkan (timbal balik dulu). |

### UI: HUD & PANEL
| Nama | Fungsi |
|---|---|
| `toast()` | Notifikasi singkat di atas layar. |
| `hud()` | Memperbarui nama, peran, dan jam pasir kredit. |
| `openPanel()`, `renderPanel()` | Panel kanan: Skill Map, Matching, Riwayat. |

### MODALS
| Nama | Fungsi |
|---|---|
| `showModal()`, `closeModal()` | Membuka/menutup jendela dialog. |
| `openCredit()` | Penjelasan mekanisme kredit waktu. |
| `openRegister(edit)` | Formulir daftar / ubah Skill Map. |
| `openExchange(n)` | Formulir pengajuan pertukaran dengan NPC `n`. |
| `finishSession(n,st,rep)` | Menghitung kredit, kristal baru, riwayat, reputasi, dan menampilkan rapor ML. |

### LIBRARY
| Nama | Fungsi |
|---|---|
| `LIB` | Isi bacaan per skill (bab, paragraf). |
| `openLib()`, `readLib()` | Rak buku dan halaman bacaan. |

### VIDEO CALL + MACHINE LEARNING
| Nama | Fungsi |
|---|---|
| `TOPICS`, `QUIZ` | Topik papan materi dan soal kuis per skill. |
| `TN`, `LN`, `TS`, `LS` | Nama fitur dan saran untuk pengajar/pembelajar. |
| `trainLR()` | Melatih regresi logistik (gradient descent + regularisasi L2) dan mengukur akurasi validasi. |
| `MT`, `MLm` | Model pengajar dan pembelajar hasil pelatihan. |
| `scoreOf()` | Skor 0–100 dari model. |
| `featsT()`, `featsL()` | Mengubah aktivitas sesi menjadi fitur 0–1. |
| `why()` | Mencari kekuatan utama dan saran terpenting. |
| `persona()` | Karakter NPC (kualitas mengajar/belajar) dari namanya. |
| `startSession()` | Membuka ruang pratinjau panggilan. |
| `act(a)` | Menjalankan tombol aksi (jelaskan, contoh, cek, bertanya, mic, akhiri, ...). |
| `say()`, `sys()`, `line()` | Menulis transkrip dan menghitung waktu bicara. |
| `openQuiz()`, `answerQuiz()` | Kuis untuk pembelajar. |
| `tickCall(dt)` | Detak sesi: perilaku NPC, checkpoint kuis, pergantian fase, akhir sesi. |
| `drawFace()`, `drawTiles()` | Menggambar wajah video beranimasi. |
| `renderBoard()`, `renderML()`, `renderCtrl()` | Papan materi, panel skor ML, tombol kontrol. |
| `endCall(early)`, `closeCall()` | Menyusun rapor ML dan menutup ruang panggilan. |

### MODE SWITCH & INPUT
| Nama | Fungsi |
|---|---|
| `fadeTo()` | Transisi layar gelap. |
| `enterWorld()`, `enterLanding()` | Pindah ke dunia 3D / kembali ke gerbang. |
| `updateNav()`, `go` | Tombol Masuk/Lanjutkan. |
| Event `keydown`, `pointerup`, `wheel` | Keyboard, klik untuk berjalan/memilih NPC, zoom. |

### WORLD UPDATE
| Nama | Fungsi |
|---|---|
| `updateWorld()` | Tiap frame: gerak avatar & NPC, label nama, prompt pertukaran, kompas, animasi landmark, kamera, peta mini. |
| `islandAt()` | Nama lokasi sekarang. |
| `project()` | Menempatkan label HTML di atas objek 3D. |

### CAPRI
| Nama | Fungsi |
|---|---|
| `webSpeech()` | Adaptor Web Speech API untuk dipakai di luar Claude. |
| `WAKE` | Pola panggilan ("Ibunda" atau "Ibunda Kunti"). |
| `cSay()` | Balon bicara Ibunda (dengan tombol / kotak ketik). |
| `cIdle()` | Status bola Ibunda (tidur, mendengar, berpikir). |
| `listenFor()` | Membuka jendela jawaban tanpa wake word. |
| `heard()` | Memproses ucapan: wake word, jawaban, perintah langsung. |
| `handleInput()` | Memproses ketikan. |
| `command()` | Mengenali perintah (navigasi, panel, pertukaran, panggilan, tur, diam, dll.). |
| `learnReply()` | Menjawab "mau belajar apa" dengan menyarankan NPC dan menawarkan antar. |
| `goNpc()` | Mengantar avatar ke NPC. |
| `OFFLINE` | Jawaban obrolan sederhana saat tidak terhubung ke Claude. |
| `chat()` | Obrolan bebas (Claude jika ada, offline jika tidak). |
| `nudge()` | Sapaan otomatis setiap 60 detik sesuai konteks. |
| `TOUR`, `startTour()`, `nextTour()`, `endTour()` | Tur pemandu dengan sorotan cahaya. |

### LOOP
| Nama | Fungsi |
|---|---|
| `loop()` | Perulangan animasi utama: landing, dunia, atau ruang panggilan. |

---

## 5. Cara mengedit yang sering dibutuhkan

**Menambah skill**: tambahkan di `SKILLS` (pilih `isl` yang sudah ada), lalu tambahkan juga di `TOPICS`, `QUIZ`, dan `LIB` dengan id yang sama.

**Menambah pelajar contoh**: tambahkan objek di `NPCS`:
```js
{name:'Wayan',offers:['gitar','python'],wants:['jepang'],isl:'seni',c:'#0ea5e9',skin:0xa46a44}
```

**Mengganti nama mitra**: cari teks `Bimbel Utari` dan ganti.

**Mengubah warna tema**: ubah variabel CSS di `:root` (`--gold`, `--gold2`, `--deep`, ...).

**Mengubah lama sesi**: di `startSession()`, `L:24*st.h` = 24 detik simulasi per jam.

**Mengubah jeda sapaan Ibunda**: di baris `setInterval(()=>{if(nowMs()-CP.lastNudge>60000)...`, ganti `60000` (milidetik).

**Mengganti Pandu dengan model 3D asli (.glb)**: tambahkan `GLTFLoader` dari Three.js r128, muat model, lalu ganti `makePandu()` di `buildLanding()` dengan model tersebut. Model gratis bisa dicari di Sketchfab; animasi di Mixamo.

**Menghapus data uji**: di browser, buka DevTools → Application → Local Storage → hapus kunci `sipandu.profile`, `sipandu.rep`, `sipandu.lib`, `sipandu.tour`. Atau tombol **Hapus data** di Skill Map.

---

## 6. Menyambungkan Ibunda ke AI di luar Claude (opsional)

Di dalam Claude, Ibunda memakai fasilitas `window.claude`. Di luar Claude, fasilitas itu tidak ada, sehingga Ibunda hanya memakai jawaban offline.

Untuk obrolan AI sungguhan, buat **backend kecil** (misalnya Node.js/Express atau Python/FastAPI) yang menyimpan API key di server dan meneruskan pertanyaan ke API Claude, lalu ubah `chat()` agar memanggil backend itu dengan `fetch('/api/ibunda', ...)`. **Jangan pernah menaruh API key di `index.html`**, karena siapa pun yang membuka halaman bisa melihatnya.

---

## 7. Batasan prototipe

- Data hanya tersimpan di browser yang dipakai (`localStorage`). Untuk banyak pengguna sungguhan perlu database (Supabase, Firebase, PostgreSQL).
- 10 pelajar di dunia 3D adalah simulasi; video call memakai avatar, bukan kamera asli.
- Model ML dilatih pada data sintetis; untuk versi nyata, latih ulang dengan data sesi asli (transkrip suara, log interaksi, hasil kuis).
- Suara Ibunda di luar Claude hanya di Chrome/Edge (Web Speech API).

---

## 8. Lisensi pihak ketiga

- Three.js r128, lisensi MIT (lihat `vendor/LICENSE-three.txt`).
- Font Cinzel, Cinzel Decorative, Plus Jakarta Sans dari Google Fonts (SIL Open Font License).


### Catatan pembaruan tampilan
- Beranda memakai komposisi close-up setengah badan untuk tokoh Pandu; kamera diarahkan ke wajah hingga pinggang.
- Palet utama menggunakan Grape Purple `#5D1451` dan Light Blue `#ADD8E6`, dengan emas hangat sebagai aksen.
- Asisten suara bernama **Ibunda Kunti** dan dapat dipanggil dengan **“Ibunda”** atau **“Ibunda Kunti”**. Panggilan “Kunti” saja akan dikoreksi dengan sopan tetapi tegas.
- Ibunda menegur kata-kata kasar/jorok dan tetap mengarahkan percakapan dengan baik hati.
