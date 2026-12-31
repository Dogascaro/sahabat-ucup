<div align="center">

<img src="assets/maskot.gif" alt="Logo Sahabat Ucup" width="320" />

# Warkop Sahabat Ucup

**Landing page Three.js untuk komunitas Discord Sahabat Ucup, disajikan sebagai diorama warkop Indonesia yang bisa kamu jelajahi sebelum bergabung.**

[![Live Demo](https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_Live_Demo-dogascaro.github.io-2ea44f?style=for-the-badge)](https://dogascaro.github.io/sahabat-ucup/)
[![Discord](https://img.shields.io/badge/Gabung_Discord-Sahabat_Ucup-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/MXEwKHPEuQ)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-black?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)

*A chill corner of Discord. Come as a guest, stay as a friend.*

</div>

---

## 📸 Preview

<div align="center">

<img src="assets/preview-1.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 1">
<img src="assets/preview-2.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 2">
<img src="assets/preview-3.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 3">
<img src="assets/preview-4.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 4">
<img src="assets/preview-5.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 5">
<img src="assets/preview-6.jpg" width="100%" alt="Preview Warkop Sahabat Ucup 6">




</div>

## 📑 Daftar Isi

- [Preview](#-preview)
- [Tentang](#-tentang)
- [Fitur](#-fitur)
- [Cara Menjalankan](#-cara-menjalankan)
- [Struktur Proyek](#-struktur-proyek)
- [Teknologi](#-teknologi)
- [Kredit](#-kredit)

## ☕ Tentang

Sahabat Ucup adalah komunitas Discord tempat nongkrong santai. Daripada halaman "join server" yang biasa saja, landing page ini mengajak pengunjung mampir dulu ke **warkop 3D di malam hari** — putar kameranya, lempar-lempar bangku plastiknya, intip TV tabungnya — baru gabung ke Discord lewat banner berdiri di samping warkop.

## ✨ Fitur

- 🌙 **Diorama warkop malam hari** dalam Three.js — seret untuk memutar kamera 360°, cubit/scroll untuk zoom
- 🚩 **Banner berdiri** berisi About / Menu / Join, plus tombol logo untuk merapikan semua item kembali ke tempatnya
- 🪑 **Item warkop bisa diseret dan dilempar** — bangku plastik, botol saus, galon, tabung gas, dan lain-lain, lengkap dengan fisika pantulan dan putaran
- 🍜 **Item gantung elastis** — rentengan sachet bisa ditarik dan berayun seperti pendulum, tidak putus
- 📺 **Billboard belakang + TV tabung** di dalam warkop yang memutar video YouTube, lengkap dengan speaker toa masjid dan sound system hajatan
- 👋 **Ucup**, maskot komunitas, menyambut di depan counter — ketuk dia dan dia melambai
- 🏷️ **Dinding penuh stiker** khas warkop, banner caleg Harmoko, kalender The Panturas, dan tulisan BAHAYA LATEN di lantai tanah
- 🎮 **Menu game** komunitas: FiveM, Valorant, SAMP, PUBG, Roblox, dan Mobile Legends
- ⏳ **Loading animasi** logo pixel Sahabat Ucup, langsung masuk scene tanpa tombol START

## 🚀 Cara Menjalankan

Situs statis, tanpa proses build. Jalankan folder ini dengan static server apa pun, contohnya:

```bash
npx serve .
```

lalu buka URL yang ditampilkan. Membuka `index.html` langsung dari disk bisa membuat pemuatan asset diblokir di sebagian browser.

> Mau langsung lihat hasilnya? Buka saja **[dogascaro.github.io/sahabat-ucup](https://dogascaro.github.io/sahabat-ucup/)** 🎉

## 🗂️ Struktur Proyek

```
sahabat-ucup/
├── index.html      # Halaman utama (scene Three.js)
├── icon.webp       # Ikon situs
└── assets/         # Model 3D, tekstur, stiker, ikon game, dan font
    ├── icons/      # Ikon game untuk menu
    ├── props/      # Model 3D prop warkop
    └── stickers/   # Stiker dinding warkop
```

## 🛠️ Teknologi

| Teknologi | Kegunaan |
|---|---|
| [Three.js](https://threejs.org/) | Scene 3D diorama warkop |
| WebGL | Rendering di browser, termasuk HP |
| GitHub Pages | Hosting live demo |

## 🙏 Kredit

- Model 3D warung dan prop: [Asia 3D Assets oleh Pandhu Wibowo](https://github.com/PandhuWibowo/asia-3d-assets) (CC BY 4.0)
- Ikon game di menu adalah milik pemiliknya masing-masing (FiveM, Valorant, SAMP, PUBG, Roblox, Mobile Legends)

---

<div align="center">

**Datang sebagai tamu, pulang jadi sahabat.** ☕

[▶️ Live Demo](https://dogascaro.github.io/sahabat-ucup/) · [💬 Gabung Discord](https://discord.gg/MXEwKHPEuQ)

</div>
