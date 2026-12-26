<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Grand Design Rahman" width="100%" />
</p>

<h1 align="center">Grand Design Rahman</h1>

<p align="center">
  <strong>Dokumen grand design versi web untuk kaderisasi HIMAKOM ULM.</strong><br>
  <em>Halaman statis satu dokumen, tanpa JavaScript dan tanpa build step.</em>
</p>

<p align="center">
  <a href="https://granddesign-rahman.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

Grand Design Rahman adalah website tugas mandiri untuk kaderisasi HIMAKOM ULM. Isi utamanya satu dokumen grand design yang disajikan sebagai halaman web statis, jadi pembaca cukup membuka demo dan menggulir isinya dari awal sampai akhir tanpa login atau instalasi.

Demo publik berjalan di [granddesign-rahman.vercel.app](https://granddesign-rahman.vercel.app/).

## Visualisasi

![Tampilan Hero Dokumen](docs/readme/01-hero-dokumen.svg)

*Hero Dokumen dari demo publik.*

![Tampilan Isi Utama](docs/readme/02-isi-utama.svg)

*Isi Utama dari demo publik.*

![Tampilan Penutup](docs/readme/03-penutup.svg)

*Penutup dari demo publik.*

![Tampilan Mobile](docs/readme/04-mobile.svg)

*Mobile dari demo publik.*

Screenshot asli dari demo publik, diurutkan dari layar utama ke layar pendukung.

## Fitur Utama

### 1. Satu Dokumen Grand Design

- Halaman utama adalah `grand-design.html`, rute dokumen kanonis repo ini.
- Root demo menyajikan dokumen yang sama lewat rewrite Vercel.

### 2. Statis Sepenuhnya

- Hanya HTML, CSS, dan aset gambar lokal.
- Tidak ada JavaScript, build step, atau instalasi package yang dibutuhkan.

## Cara Memakai

1. Buka live demo.
2. Baca dokumen dari bagian pembuka sampai penutup dengan menggulir halaman.
3. Untuk versi lokal, buka `grand-design.html` langsung di browser.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Halaman | HTML statis | grand-design.html dan index.html |
| Tampilan | CSS | Folder css |
| Aset | Gambar lokal | Folder assets |
| Deployment | Vercel | Rewrite root di vercel.json |

## Arsitektur

Situs statis satu dokumen. `vercel.json` mengarahkan root ke `grand-design.html`, CSS ada di folder `css/`, dan gambar pendukung di `assets/`. Tidak ada backend, database, atau JavaScript.

## Struktur Direktori

```text
granddesign-rahman/
├── grand-design.html   # Dokumen utama
├── index.html          # Halaman root repo
├── vercel.json         # Rewrite root ke dokumen
├── css/                # Style halaman
└── assets/             # Gambar lokal
```

## Menjalankan Lokal

```bash
git clone https://github.com/RahmannCH/granddesign-rahman.git
cd granddesign-rahman
```

Buka `grand-design.html` di browser. Tidak ada instalasi dan tidak ada environment variable.

## Status dan Batasan

- Status: arsip tugas kaderisasi HIMAKOM ULM dalam bentuk website statis.
- Isi dokumen adalah grand design pada masa tugas itu dibuat, bukan dokumen organisasi yang berlaku sekarang.
- Lisensi belum ditetapkan karena ini dokumen tugas organisasi, bukan produk portfolio umum.

## Lisensi

Belum ditetapkan. Isi dokumen adalah tugas kaderisasi, jadi jangan memakai ulang isinya tanpa izin penulis dan konteks organisasinya.
