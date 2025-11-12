# Direktori Aset Statis

Direktori ini berisi aset statis yang disajikan oleh aplikasi Pyramid:

## File:

  - `app.css` - Stylesheet utama dengan fitur CSS modern
  - `app.js` - Fungsionalitas JavaScript interaktif
  - `logo.png` - Gambar logo (placeholder - ganti dengan PNG asli)

## Fitur yang Ditampilkan:

  - Tata letak CSS Grid dan Flexbox
  - Animasi dan transisi CSS
  - Desain responsif dengan media queries
  - Manipulasi DOM JavaScript
  - Penanganan event (event handling)
  - Pemantauan performa
  - Pembaruan konten dinamis

## Pembuatan URL Statis:

Di dalam templat, aset statis direferensikan menggunakan:

```
{{ request.static_url('tutorial:static/filename.ext') }}
```

Ini menghasilkan URL yang tepat yang berfungsi baik di lingkungan pengembangan maupun produksi.