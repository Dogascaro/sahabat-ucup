# Warkop Sahabat Ucup

Landing page Three.js untuk komunitas Discord **Sahabat Ucup**, disajikan sebagai diorama warkop Indonesia yang bisa kamu jelajahi sebelum bergabung ke server.

**▶️ Live demo: https://dogascaro.github.io/sahabat-ucup/**

> *A chill corner of Discord. Come as a guest, stay as a friend.*

**Gabung Discord:** https://discord.gg/MXEwKHPEuQ

## Fitur

- **Diorama warkop malam hari** dalam Three.js — seret untuk memutar kamera 360°, cubit/scroll untuk zoom
- **Banner berdiri** berisi About / Menu / Join, plus tombol logo untuk merapikan semua item kembali ke tempatnya
- **Item warkop bisa diseret dan dilempar** — bangku plastik, botol saus, galon, tabung gas, dan lain-lain, lengkap dengan fisika pantulan dan putaran
- **Item gantung elastis** — rentengan sachet bisa ditarik dan berayun seperti pendulum, tidak putus
- **Billboard belakang + TV tabung** di dalam warkop yang memutar video YouTube, lengkap dengan speaker toa masjid dan sound system hajatan
- **Ucup**, maskot komunitas, menyambut di depan counter — ketuk dia dan dia melambai
- **Dinding penuh stiker** khas warkop, banner caleg Harmoko, kalender The Panturas, dan tulisan BAHAYA LATEN di lantai tanah
- **Loading animasi** logo pixel Sahabat Ucup, langsung masuk scene tanpa tombol START

## Cara menjalankan

Situs statis, tanpa proses build. Jalankan folder ini dengan static server apa pun, contohnya:

```bash
npx serve .
```

lalu buka URL yang ditampilkan. Membuka `index.html` langsung dari disk bisa membuat pemuatan asset diblokir di sebagian browser.

## Struktur proyek

```
index.html      Halaman utama (scene Three.js)
assets/         Model 3D, tekstur, stiker, ikon game, dan font
icon.webp       Ikon situs
```

## Kredit

- Model 3D warung dan prop: [Asia 3D Assets oleh Pandhu Wibowo](https://github.com/PandhuWibowo/asia-3d-assets) (CC BY 4.0)
- Ikon game di menu adalah milik pemiliknya masing-masing (FiveM, Valorant, SAMP, PUBG, Roblox, Mobile Legends)
