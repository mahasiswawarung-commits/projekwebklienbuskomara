# KOMARA — Cara Deploy

Isi ZIP ini:
- `index.html` — website company profile KOMARA (single-file: foto, font Inter, GSAP, ScrollTrigger, dan Lenis smooth scroll sudah tertanam, tanpa CDN)
- `og-image.jpg` — gambar Open Graph 1200x630 untuk preview saat link dibagikan

## Deploy
Upload / drag-and-drop ZIP ini (atau kedua file di dalamnya) ke hosting statis pilihanmu, misalnya Netlify Drop, Vercel, Cloudflare Pages, atau GitHub Pages. Tidak ada proses build.

## Penting: Open Graph
Di dalam `index.html` sudah terpasang `og:title`, `og:description`, dan `og:image`.
Setelah domain hasil deploy ketahuan, ganti baris berikut di `index.html`:

```html
<meta property="og:image" content="og-image.jpg">
<meta name="twitter:image" content="og-image.jpg">
```

menjadi URL absolut, contoh:

```html
<meta property="og:image" content="https://domainkamu.com/og-image.jpg">
<meta name="twitter:image" content="https://domainkamu.com/og-image.jpg">
```

Lalu deploy ulang. Setelah itu, saat link dibagikan via WhatsApp, gambar preview website akan muncul.
Catatan: WhatsApp kadang menyimpan cache preview lama, jadi tes pakai link dengan tambahan `?v=2` di belakangnya.

## Kontak di website
- Instagram: https://www.instagram.com/studiowarungmahasiswa/
- WhatsApp: tombol Chat WhatsApp dan form Cek Ketersediaan mengarah ke nomor yang sama.

Demo company profile untuk portofolio.
