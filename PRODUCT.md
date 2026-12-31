# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML, CSS, and vanilla JavaScript (plain static site ready for Vercel `.vercel.app` deployment, no build framework required).

## Users

Warga Kota Salatiga dan sekitarnya (termasuk pengguna dengan tingkat literasi membaca dan literasi digital yang rendah, mengakses lewat HP) yang membutuhkan WiFi rumah atau tempat usaha yang murah, cepat, dan mudah didaftarkan tanpa harus mengisi formulir rumit atau membaca peta teknis.

## Product Purpose

Website promosi statis untuk **Internet Rakyat Salatiga (IRA Salatiga)** yang difokuskan pada dua hal utama:
1. **SEO lokal Google:** Muncul di peringkat atas untuk pencarian seperti "internet rakyat", "Internet Rakyat", "IRA", "internet rakyat salatiga", dan "pasang wifi salatiga".
2. **Konversi instan ke WhatsApp:** Pengunjung langsung paham promo utama pada tampilan pertama dan langsung bisa menekan tombol WhatsApp untuk cek lokasi tanpa kebingungan.

## Positioning

Layanan internet rumah dan tempat usaha berbasis wireless **5G FWA hingga 100 Mbps Unlimited tanpa FUP** seharga **Rp100.000/bulan** di Salatiga — tanpa tarik kabel, gratis peminjaman modem Wi-Fi 6, gratis biaya pasang tanpa biaya tambahan (bensin, jasa, kopi, dll), siap pakai cepat (20 menit siap pakai / garansi maksimal 2x24 jam nyala), plus gratis **Vidio Basic** selama berlangganan — dengan pengecekan jangkauan lokasi yang dibantu langsung oleh admin via WhatsApp (tidak menyuruh pengguna mencari titik sendiri di Google Earth).

## Operating Context

- Pengunjung datang dari pencarian Google atau media sosial (Instagram `@internet_rakyat_salatiga`) menggunakan ponsel.
- Pengunjung melihat promo utama seketika halaman terbuka, mencocokkan nama wilayah/kecamatan mereka pada gambar peta cakupan statis & daftar area Salatiga, lalu menekan tombol WhatsApp.
- Tautan WhatsApp mengarah ke `https://wa.me/6282260527943` dengan pesan otomatis `"permisi kak, saya mau cek lokasi"` sehingga pengunjung langsung masuk ke ruang obrolan dan tinggal menekan tombol kirim.

## Capabilities and Constraints

- **Stack statis:** HTML, CSS, dan JS murni agar super ringan, skor Core Web Vitals tinggi, mudah di-crawl Google, dan langsung siap deploy ke `.vercel.app`.
- **Ramah minim literasi:** Bahasa Indonesia sehari-hari yang sangat singkat, jelas, kontras tinggi, tombol besar, tanpa istilah teknis rumit atau alur bercabang.
- **Tanpa lempar ke Google Earth:** Google Earth/MyMaps membingungkan dan berat untuk audiens target; digantikan dengan gambar peta cakupan statis + daftar area Salatiga yang jelas + tombol tanya admin via WhatsApp.
- **SEO & Deploy:** Menyertakan `meta` SEO, Open Graph, JSON-LD (`LocalBusiness` / `InternetService` / `FAQPage`), `sitemap.xml`, dan `robots.txt` dengan URL kanonik `.vercel.app` yang mudah disesuaikan setelah nama subdomain final ditentukan.
- **Kejujuran klaim:** Tidak mengarang testimoni, harga, atau jangkauan palsu. Peta jangkauan ditegaskan sebagai perkiraan cakupan sebelum pengecekan koordinat oleh admin.

## Brand Commitments

- **Nama:** Internet Rakyat Salatiga (IRA Salatiga)
- **WhatsApp Admin:** `0822-6052-7943` (`https://wa.me/6282260527943`)
- **Instagram:** `@internet_rakyat_salatiga`
- **Penyelenggara Layanan:** Internet Rakyat (PT. Telemedia Komunikasi Pratama) — mitra area Salatiga.
- **Aset & Materi Bawaan:** Materi visual dan info layanan resmi IRA serta materi promosi mitra Salatiga di folder `assests/`.

## Evidence on Hand

- `assests/salatiga.txt` & `assests/image copy 6.png`: 200++ client di seluruh Salatiga, 5G FWA up to 100 Mbps unlimited tanpa FUP, Rp100.000/bulan, gratis peminjaman modem Wi-Fi 6, gratis jasa pasang tanpa biaya tambahan (bensin, jasa, kopi, dll), 20 menit siap pakai, free konsultasi + cek jangkauan lokasi. Cocok untuk rumah, masjid, gereja, sekolah, klinik, perpus, kost, laundry, toko/warung, warmindo, cafe, taman.
- `assests/text.txt` & `assests/image.png`, `assests/image copy.png`, `assests/image copy 2.png`, `assests/image copy 3.png`, `assests/image copy 5.png`: Paket tunggal Rp100.000/30 hari, gratis Vidio Basic selama berlangganan (senilai Rp39.000/bulan), garansi nyala 2x24 jam setelah pembayaran, alur cek lokasi -> cek jangkauan -> bayar -> aktivasi, FAQ resmi, kontak pusat `cs@internetrakyat.id` / `+6281110689111`.
- `kondisi google.txt` & `assests/image copy 4.png` (serta gambar peta cakupan dari pengguna): Cakupan indikatif di area Sidorejo, Sidorejo Kidul, sekitar UKSW, Pattimura, Salatiga Kota Timur, Kauman, Sukowati, Sidomukti, Tegalrejo, Argomulyo, Yudistira, Tingkir, Candirejo, dan Tuntang.
- **Yang belum ada / perlu dilengkapi terpisah saat deploy:** Subdomain `.vercel.app` final dan verifikasi Google Search Console setelah live.

## Product Principles

1. **Langsung Paham dalam 3 Detik:** Layar pertama wajib langsung memperlihatkan harga Rp100.000/bulan, kecepatan 100 Mbps Unlimited, gratis pasang & modem, dan tombol WhatsApp besar.
2. **Satu Tujuan, Nol Kebingungan:** Tidak ada menu rumit, form panjang, atau tautan keluar ke Google Earth yang membingungkan pengguna minim literasi.
3. **Alur Chat Tanpa Hambatan:** Setiap tombol aksi utama membuka WhatsApp dengan pesan siap kirim `"permisi kak, saya mau cek lokasi"`.
4. **SEO Lokal Salatiga yang Kuat dan Jujur:** Kata kunci pencarian lokal hadir alami di judul, deskripsi, daftar area, dan FAQ agar mudah ditemukan warga Salatiga di Google.

## Accessibility & Inclusion

- Dirancang khusus untuk audiens dengan literasi rendah dan pengguna HP layar kecil: ukuran huruf besar dan jelas, kontras warna tinggi, paragraf sangat pendek (maksimal 1–2 baris per poin), serta tombol WhatsApp berjarak aman dengan ukuran ketuk besar.

