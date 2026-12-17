# Simulasi Siklus Air — Bagaimana Hujan Terbentuk?

Simulasi interaktif berbasis **HTML, CSS, dan JavaScript dalam satu file** untuk mempelajari proses terbentuknya hujan (siklus air). Pengguna dapat mengatur suhu udara dan kecepatan angin, lalu melihat langsung bagaimana laut menguap, awan menebal dan menghitam, serta hujan akhirnya turun.

## Demo

- **Online (GitHub Pages):** <https://naufallbib.github.io/simulasi-siklus-air/>
- **Lokal:** buka file [`simulasi-siklus-air.html`](./simulasi-siklus-air.html) langsung di browser — tidak perlu instalasi, build tool, atau koneksi internet.

## Fitur

- **Animasi kanvas real-time**: matahari, gelombang laut, pantulan cahaya, uap air yang naik, awan yang membesar dan menggelap, hujan miring, serta cipratan di permukaan laut.
- **Kontrol interaktif**:
  - Slider **Suhu Udara** (15–40°C) untuk mengatur laju penguapan.
  - Slider **Kecepatan Angin** (0–40 km/j) untuk mengatur pergerakan uap, awan, gelombang, dan kemiringan hujan.
  - Preset cepat **Sejuk**, **Hangat**, dan **Badai**, serta tombol **Reset**.
- **Tahap dominan otomatis**: Penguapan → Kondensasi → Presipitasi (hujan), ditampilkan pada lencana di kanvas, stepper, dan kartu penjelasan.
- **Keterangan dinamis**: deskripsi tahap dan tips pengamatan berubah mengikuti suhu, angin, ketebalan awan, dan intensitas hujan.
- **Metrik waktu nyata**: laju penguapan, ketebalan awan, dan intensitas hujan (gerimis, sedang, lebat, sangat lebat).
- **Responsif dan aksesibel**: tata letak menyesuaikan ponsel hingga desktop, kontrol dapat dioperasikan dengan keyboard, dan perubahan tahap diumumkan ke pembaca layar.

## Cara Menggunakan

1. Buka <https://naufallbib.github.io/simulasi-siklus-air/> atau file `simulasi-siklus-air.html` di browser.
2. Amati tahap awal **Penguapan**: uap air naik dari laut dan awan mulai terbentuk.
3. Geser **Suhu Udara** ke kanan untuk mempercepat penguapan. Awan akan lebih cepat menebal dan menghitam.
4. Geser **Kecepatan Angin** untuk membuat uap dan awan bergerak lebih cepat, gelombang lebih tinggi, dan hujan lebih miring.
5. Saat awan cukup jenuh, tahap berubah menjadi **Presipitasi** dan hujan turun.
6. Tekan **Sejuk** atau turunkan suhu untuk melihat hujan reda dan awan menipis. Tekan **Badai** untuk melihat hujan lebat dalam beberapa detik.

## Tahapan Simulasi

| Tahap | Yang Terjadi | Pemicu Utama |
| --- | --- | --- |
| **Penguapan** | Air laut berubah menjadi uap dan naik ke atmosfer. | Suhu tinggi dan angin kencang mempercepat penguapan. |
| **Kondensasi** | Uap mendingin dan berkumpul menjadi titik-titik air di awan; awan menebal dan menggelap. | Kelembapan awan mencapai batas kondensasi. |
| **Presipitasi** | Titik air yang terlalu berat jatuh sebagai hujan dan kembali ke laut. | Kelembapan awan melewati ambang hujan. |

## Model Fisika (Disederhanakan)

Simulasi memakai model sederhana agar mudah diamati, bukan model meteorologi presisi.

- Laju penguapan meningkat non-linear terhadap suhu dan naik seiring kecepatan angin.
- Kelembapan awan (`C`) bertambah dari penguapan, berkurang karena disipasi alami, dan berkurang saat hujan turun.
- Intensitas hujan muncul ketika kelembapan awan melewati ambang `C_RAIN`.
- Warna langit dan awan, kecepatan gelombang, kemiringan hujan, serta kepadatan partikel semuanya diturunkan dari state simulasi tersebut.
- Laju perubahan state diperlambat 25% (`PACE = 0.8`) agar setiap tahap punya durasi yang cukup untuk diamati.

## Teknologi

- HTML5 Canvas 2D untuk seluruh animasi.
- CSS murni untuk tata letak, tema gelap, dan animasi UI.
- JavaScript murni (tanpa library atau dependensi eksternal).
- Font sistem, sehingga tampilan tetap konsisten tanpa memuat aset dari internet.

## Struktur Proyek

```text
.
├── index.html                 # Pengalih otomatis ke simulasi (entri GitHub Pages)
├── simulasi-siklus-air.html   # Aplikasi simulasi (HTML + CSS + JS)
└── README.md                  # Dokumentasi ini
```

## Publikasi (GitHub Pages)

Situs dipublikasikan dari branch `main` folder root. `index.html` hanya mengalihkan pengunjung ke `simulasi-siklus-air.html`, sehingga alamat utama yang mudah diingat adalah:

<https://naufallbib.github.io/simulasi-siklus-air/>

## Kompatibilitas

Diuji pada browser Chromium modern (Chrome/Edge) dan dirancang responsif untuk lebar layar 390px hingga 1440px. Browser modern lain (Firefox, Safari) juga didukung karena hanya memakai fitur standar HTML, CSS, dan Canvas 2D.

## Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan pembelajaran.
