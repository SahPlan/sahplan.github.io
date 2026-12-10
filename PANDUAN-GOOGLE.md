# Panduan: agar SahPlan muncul di Google

Situs ini sudah dilengkapi: judul dan deskripsi untuk hasil pencarian, data terstruktur
(Organization + pendiri, SoftwareApplication + harga, FAQ), gambar pratinjau saat link dibagikan
(og-image.png), favicon, sitemap.xml, robots.txt, dan halaman kebijakan privasi.

## 1. Ganti domain
Semua file memakai `https://sahplan.id/`. Jika domainmu berbeda, cari-ganti teks itu di:
index.html, kebijakan-privasi.html, sitemap.xml, robots.txt.

## 2. Isi CONFIG di index.html
Di bagian bawah index.html ada `const CONFIG = {...}`:
- formEndpoint : URL Formspree / Google Apps Script untuk menerima pendaftaran
- whatsapp     : sudah diisi 6285691848695 (Admin 1). Pendaftaran dikirim ke WhatsApp ini
                 selama formEndpoint kosong.
- email        : email kontak di footer
- playStore / appStore / webApp : tautan aplikasi (tombol muncul otomatis jika diisi)

## 3. Unggah ke hosting
Unggah SELURUH isi folder (termasuk folder images) ke root domain.
Pilihan gratis: Netlify (seret folder ke app.netlify.com/drop), Vercel, Cloudflare Pages,
atau GitHub Pages. Sambungkan domain dan aktifkan HTTPS.

## 4. Daftarkan ke Google Search Console
1. Buka https://search.google.com/search-console, pilih "Domain", masukkan sahplan.id.
2. Verifikasi dengan menambahkan record TXT di pengaturan DNS domain.
3. Menu Sitemaps: kirim `sitemap.xml`.
4. Menu URL Inspection: masukkan https://sahplan.id/ lalu klik "Request indexing".
Biasanya situs mulai muncul dalam beberapa hari sampai beberapa minggu.

## 5. Google Business Profile (opsional)
Daftarkan SahPlan di https://business.google.com agar muncul di pencarian dengan nama merek
dan di Google Maps (jika punya alamat kantor).

## 6. Cek hasilnya
- Data terstruktur: https://search.google.com/test/rich-results
- Pratinjau link WhatsApp/Facebook: https://developers.facebook.com/tools/debug/
- Kecepatan: https://pagespeed.web.dev
