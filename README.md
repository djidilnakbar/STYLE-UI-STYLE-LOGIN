# Koleksi Prompt UI — r0corp

Kumpulan prompt siap pakai untuk membuat tampilan HTML dengan AI (Claude, ChatGPT, atau Gemini).

## Daftar Isi

- [Cara Pakai](#cara-pakai)
- [Bagian 1 — Style UI (15 Gaya)](#bagian-1--style-ui-15-gaya)
- [Bagian 2 — Login Animasi (5 Konsep)](#bagian-2--login-animasi-5-konsep)

## Cara Pakai

> Gambar pada dokumen ini adalah ilustrasi contoh. Hasil dari AI bisa berbeda.

- **Style UI:** tekan ikon salin di kotak gaya pilihan, lalu tempel ke AI bersama permintaan tampilan yang diinginkan.
- **Login Animasi:** salin prompt utama, ganti `[KONSEP]` dengan isi salah satu kotak konsep, lalu simpan hasilnya sebagai file `.html`.

---

## Bagian 1 — Style UI (15 Gaya)

### Daftar Gaya

#### 1. Liquid Glass

```text
Liquid Glass
Kaca bening blur di atas gradasi ungu-pink
dengan blob warna bergerak, tepi putih
tipis, teks putih.
```

<p align="center">
  <img src="gaya-01.png" alt="Liquid Glass" width="280">
</p>

#### 2. Material You

```text
Material You
Latar krem-mint, kartu hijau limau sudut
sangat bulat, bar progres bergelombang,
tombol berbentuk beda-beda.
```

<p align="center">
  <img src="gaya-02.png" alt="Material You" width="280">
</p>

#### 3. Terminal

```text
Terminal
Layar CRT hitam, teks hijau menyala, font
monospace, huruf besar, bar bersegmen,
efek scanline.
```

<p align="center">
  <img src="gaya-03.png" alt="Terminal" width="280">
</p>

#### 4. Hand-drawn

```text
Hand-drawn
Kertas buku bergaris, coretan pena tidak
rata, font tulisan tangan, stabilo kuning,
catatan "hemat!".
```

<p align="center">
  <img src="gaya-04.png" alt="Hand-drawn" width="280">
</p>

#### 5. Y2K Chrome

```text
Y2K Chrome
Biru es metalik, panel krom mengkilap,
angka huruf berongga, tombol bola gel
mengkilap.
```

<p align="center">
  <img src="gaya-05.png" alt="Y2K Chrome" width="280">
</p>

#### 6. Bauhaus

```text
Bauhaus
Krem dengan merah-biru-kuning-hitam, font
geometris tebal, tombol
lingkaran/kotak/segitiga, sudut tajam.
```

<p align="center">
  <img src="gaya-06.png" alt="Bauhaus" width="280">
</p>

#### 7. Pixel Art

```text
Pixel Art
Game 8-bit, ungu gelap, font piksel,
bingkai bertangga, bar bersegmen, tombol
kotak warna-warni.
```

<p align="center">
  <img src="gaya-07.png" alt="Pixel Art" width="280">
</p>

#### 8. Aurora Gradient

```text
Aurora Gradient
Terang pastel dengan cahaya aurora buram,
kartu putih lembut, angka teks gradasi
ungu-biru-hijau.
```

<p align="center">
  <img src="gaya-08.png" alt="Aurora Gradient" width="280">
</p>

#### 9. Vaporwave

```text
Vaporwave
Langit ungu-magenta, matahari retro
bergaris, bingkai neon cyan-pink, angka
serif miring bercahaya.
```

<p align="center">
  <img src="gaya-09.png" alt="Vaporwave" width="280">
</p>

#### 10. Manga

```text
Manga
Panel komik hitam-putih, screentone titik,
bayangan keras, balon kata "HEMAT!", aksen
merah.
```

<p align="center">
  <img src="gaya-10.png" alt="Manga" width="280">
</p>

#### 11. Neumorphism

```text
Neumorphism
Soft UI satu warna abu-kebiruan, elemen
timbul/tenggelam dengan dua bayangan
lembut, satu warna aksen biru.
```

<p align="center">
  <img src="gaya-11.png" alt="Neumorphism" width="280">
</p>

#### 12. Claymorphism

```text
Claymorphism
Bentuk 3D gembul seperti tanah liat, warna
permen pastel, sudut sangat bulat,
bentuk-bentuk 3D melayang.
```

<p align="center">
  <img src="gaya-12.png" alt="Claymorphism" width="280">
</p>

#### 13. Neo-Brutalism

```text
Neo-Brutalism
Blok warna terang (kuning, pink, hijau
limau), garis hitam tebal, bayangan hitam
keras, stiker miring.
```

<p align="center">
  <img src="gaya-13.png" alt="Neo-Brutalism" width="280">
</p>

#### 14. Cyberpunk Glitch

```text
Cyberpunk Glitch
Hitam-ungu malam, kuning neon + magenta +
cyan, panel bersudut terpotong, angka
dengan efek glitch RGB.
```

<p align="center">
  <img src="gaya-14.png" alt="Cyberpunk Glitch" width="280">
</p>

#### 15. Windows 95

```text
Windows 95
Wallpaper teal, kartu berupa jendela
abu-abu ber-bevel dengan title bar biru,
progress bar blok, taskbar dengan tombol
Start.
```

<p align="center">
  <img src="gaya-15.png" alt="Windows 95" width="280">
</p>

### Pengembangan Lanjutan

Setelah jadi, lanjutkan dengan "buat semua menu bisa diklik (Top up, Bayar, Kirim, Riwayat, tab bawah) dengan bottom sheet bergaya sama" untuk versi interaktif.

---

## Bagian 2 — Login Animasi (5 Konsep)

### Prompt Utama

```text
Buatkan satu file HTML (HTML + CSS + JS dalam satu file, tanpa framework) berisi halaman LOGIN dengan animasi bertema: [KONSEP].

Tampilan:
- Mockup layar HP 390×844 di tengah layar, otomatis diperkecil (transform: scale) supaya selalu muat penuh di layar.
- Status bar "9:41" dengan ikon sinyal & baterai, logo + nama "r0corp" (angka 0 diberi garis miring supaya terbaca nol), tombol ganti tema terang/gelap.
- Bagian atas: ilustrasi besar (SVG) sesuai konsep — inilah "panggung" animasinya.
- Judul singkat + subjudul, kolom Email dan Password (ikon, tombol lihat password), "Ingat saya", "Lupa password?", tombol Login besar.
- Kotak kecil "Akun demo: email bebas · password r0corp123" dengan tombol "Isi otomatis" yang mengetik sendiri.

Animasi (WAJIB, ini fokus utamanya):
- Saat mengetik: ilustrasi bereaksi tiap huruf (bergerak, bertambah, berputar, atau melirik), dan ada indikator yang terisi sesuai kelengkapan form.
- Saat tombol Login diklik: status loading yang jadi bagian dari cerita konsep (bukan sekadar spinner).
- Berhasil (password = r0corp123): animasi puncak yang memuaskan + kartu "Selamat datang, <nama dari email>" dengan tombol "Keluar & ulangi" yang mengembalikan semua ke awal.
- Gagal: animasi gagal yang lucu/dramatis sesuai konsep, form bergetar, pesan error di bawah kolom password, password dikosongkan.
- Validasi: email harus berformat benar, password minimal 6 karakter; pesan error dalam Bahasa Indonesia.
- Gerakan halus 60fps: pakai requestAnimationFrame + fisika pegas (spring) untuk gerakan utama, canvas untuk partikel (percikan, asap, konfeti, koin, dll).

Aturan:
- Semua teks & komentar kode dalam Bahasa Indonesia.
- Font dari Google Fonts yang cocok dengan konsep; warna & bentuk tombol konsisten dengan tema.
- Ilustrasi digambar sendiri dengan SVG (tanpa gambar dari luar).
```

### Daftar Konsep

#### 1. Colokan & Stopkontak

```text
Colokan & Stopkontak
Steker maju sedikit tiap huruf diketik dan
meter "tegangan" naik. Login = steker
menancap ke stopkontak, arus kuning
mengalir di kabel dari kiri ke kanan, LED
hijau, lampu gantung menyala. Gagal =
korsleting: percikan listrik, steker
terpental, LED merah.
```

#### 2. Gembok & Kunci

```text
Gembok & Kunci
Tiap huruf password menambah satu gerigi
kunci, email terukir di gantungan kunci
yang berayun. Login = kunci masuk ke
gembok lalu diputar 90°, belenggu meloncat
terbuka dengan kilau emas & bintang. Gagal
= kunci macet, gembok bergetar, gerigi
rontok satu per satu.
```

#### 3. Maskot Imut

```text
Maskot Imut
Karakter bulat yang matanya mengikuti
posisi ketikan email (dan kursor mouse),
menutup mata dengan kedua tangan saat
password diketik, mengintip kalau password
ditampilkan, berpikir saat loading, lompat
bersorak + konfeti saat berhasil, sedih +
air mata saat gagal.
```

#### 4. Roket

```text
Roket
Indikator "bahan bakar" bersegmen terisi
saat mengetik. Login = tombol mengecil
jadi lingkaran lalu berubah jadi roket,
hitung mundur 3-2-1, roket meluncur dengan
jejak asap dan bintang melesat (warp),
lalu kartu "Orbit tercapai". Gagal = mesin
batuk-batuk, roket oleng dan jatuh
kembali.
```

#### 5. Pintu Brankas

```text
Pintu Brankas
Pintu brankas bulat dengan roda & dial
kombinasi; tiap huruf password memutar
dial bolak-balik, layar LCD menampilkan
ID. Login = sinar pemindai menyapu pintu,
roda berputar, baut mundur satu per satu,
pintu berayun terbuka 3D memperlihatkan
emas + koin berhamburan. Gagal = alarm
merah berputar, pintu tersentak; 3x salah
= brankas terkunci 10 detik.
```

### Pengembangan Lanjutan

Setelah jadi, lanjutkan dengan "tambahkan efek suara kecil (Web Audio API, tanpa file) untuk ketikan, sukses, dan gagal, plus tombol mute" supaya makin hidup.
