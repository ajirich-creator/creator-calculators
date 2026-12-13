# README Batch 1 — Store #3

Batch pertama micro-utility Store #3 (ajirich.gumroad.com, display name moch Fazri), digenerate lokal pada 2026-12-12 dari 20 baris pertama `MICRO_NETWORK_500_S3.csv` (publish_day 1, cluster faceless TikTok Shop). Status: **belum live (0 situs live)**, belum dipublish ke GitHub Pages.

## Isi batch

- 20 halaman kalkulator: `SITE_FACTORY_S3/<slug>/index.html`
- 1 hub: `SITE_FACTORY_S3/index.html` (menautkan ke-20 halaman)
- `robots.txt` dan `sitemap.xml` (hub + 20 URL)
- README ini

1. `affiliate-commission-calculator-for-beauty-sellers/` — Affiliate Commission Calculator for Beauty Sellers (commission)
2. `affiliate-commission-calculator-for-skincare-brands/` — Affiliate Commission Calculator for Skincare Brands (commission)
3. `affiliate-commission-calculator-for-home-gadget-sellers/` — Affiliate Commission Calculator for Home Gadget Sellers (commission)
4. `affiliate-commission-calculator-for-fashion-shops/` — Affiliate Commission Calculator for Fashion Shops (commission)
5. `affiliate-commission-calculator-for-kitchen-product-sellers/` — Affiliate Commission Calculator for Kitchen Product Sellers (commission)
6. `views-to-sales-estimator-for-beauty-sellers/` — Views to Sales Estimator for Beauty Sellers (funnel)
7. `views-to-sales-estimator-for-skincare-brands/` — Views to Sales Estimator for Skincare Brands (funnel)
8. `views-to-sales-estimator-for-home-gadget-sellers/` — Views to Sales Estimator for Home Gadget Sellers (funnel)
9. `views-to-sales-estimator-for-fashion-shops/` — Views to Sales Estimator for Fashion Shops (funnel)
10. `views-to-sales-estimator-for-kitchen-product-sellers/` — Views to Sales Estimator for Kitchen Product Sellers (funnel)
11. `cp1k-earnings-calculator-for-beauty-sellers/` — CP1K Earnings Calculator for Beauty Sellers (commission)
12. `cp1k-earnings-calculator-for-skincare-brands/` — CP1K Earnings Calculator for Skincare Brands (commission)
13. `cp1k-earnings-calculator-for-home-gadget-sellers/` — CP1K Earnings Calculator for Home Gadget Sellers (commission)
14. `cp1k-earnings-calculator-for-fashion-shops/` — CP1K Earnings Calculator for Fashion Shops (commission)
15. `cp1k-earnings-calculator-for-kitchen-product-sellers/` — CP1K Earnings Calculator for Kitchen Product Sellers (commission)
16. `hook-click-through-estimator-for-beauty-sellers/` — Hook Click-Through Estimator for Beauty Sellers (engagement)
17. `hook-click-through-estimator-for-skincare-brands/` — Hook Click-Through Estimator for Skincare Brands (engagement)
18. `hook-click-through-estimator-for-home-gadget-sellers/` — Hook Click-Through Estimator for Home Gadget Sellers (engagement)
19. `hook-click-through-estimator-for-fashion-shops/` — Hook Click-Through Estimator for Fashion Shops (engagement)
20. `hook-click-through-estimator-for-kitchen-product-sellers/` — Hook Click-Through Estimator for Kitchen Product Sellers (engagement)

Archetype batch 1: 10 commission (5 Affiliate Commission Calculator + 5 CP1K Earnings Calculator), 5 funnel (Views to Sales Estimator), 5 engagement (Hook Click-Through Estimator). Tiap halaman: kalkulator vanilla HTML/CSS/JS inline di atas fold, copy + default unik per niche, penjelasan formula, contoh hitung, tabel skenario, FAQ, 3 locked Pro metrics, schema SoftwareApplication + FAQPage, dan 4 internal link relatif tanpa UTM.

## CTA dan katalog terverifikasi

Katalog `PRODUCT_CATALOG_S3.csv` berisi 19 produk ajirich dengan harga + URL persis, terverifikasi 2026-12-12. Seluruh `cta_url` di `MICRO_NETWORK_500_S3.csv` sudah memakai URL produk persis per cluster.

- CTA utama tiap halaman: `cta_url` persis dari CSV — Faceless TikTok Shop Affiliate Video System ($19.99), https://ajirich.gumroad.com/l/faceless-tiktok-shop-affiliate-videos dengan UTM `utm_source=<slug>`, `utm_medium=micro_site`, `utm_campaign=s3_cluster_01_faceless_tiktok_shop`, `utm_content=locked_metric_cta`.
- CTA sekunder lead magnet: FREE Sample: 10 Faceless TikTok Shop Master Prompts ($0+) — https://ajirich.gumroad.com/l/free-faceless-tiktok-prompts dengan pola UTM sama, `utm_content=free_sample_cta`.
- Upsell flagship di bagian bawah halaman dan hub: ALL-ACCESS MASTER BUNDLE ($56.97) — https://ajirich.gumroad.com/l/ai-creator-business-bundle dengan pola UTM sama, `utm_content=flagship_upsell`.
- Lead magnet utama katalog: FREE Sample: 15 AI Prompts for Small Business & Creators ($0+) — https://ajirich.gumroad.com/l/free-ai-prompts (belum dipakai di batch 1; sample faceless lebih relevan untuk cluster ini).

## Placeholder sebelum publish

Username GitHub dan nama repo belum diketahui, jadi canonical, sitemap, robots, dan schema memakai placeholder base:

`https://ajirich-creator.github.io/creator-calculators/`

Setelah repo dibuat, ganti placeholder itu sekaligus di semua file, misalnya dari folder `SITE_FACTORY_S3`:

```bash
grep -rl 'ajirich-creator.github.io/creator-calculators' . | xargs sed -i 's|ajirich-creator.github.io/creator-calculators|NAMAUSER.github.io/NAMAREPO|g'
```

Sesuaikan `NAMAUSER` dan `NAMAREPO` dengan akun/repo sebenarnya, lalu cek ulang canonical + sitemap sebelum publish. Canonical dan internal link bersih tanpa UTM; UTM hanya ada di CTA keluar ke Gumroad.

## Preview lokal

Dari folder `SITE_FACTORY_S3`:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000/` di browser. Kalkulator berjalan penuh secara lokal tanpa dependensi eksternal.

## Status dan blocker

- Live: 0 situs. Batch ini baru tergenerate lokal dan belum dipublish.
- Google Drive sudah tersambung; file Store #3 (matriks 500, katalog produk, log-log, zip) sudah terupload ke folder Drive GUMROAD_STORE3_MICRO_EMPIRE_2026: https://drive.google.com/drive/folders/1Ekn3d7BTdoHWrEDSruW8WlKbdUk-Dw30
- Batch 1 ini perlu diupload menyusul ke folder Drive yang sama setelah selesai dan terverifikasi.
- Blocker tersisa: username GitHub + login GitHub aktif dari Umi (password/OTP/CAPTCHA selalu Umi sendiri).
- Status di CSV tidak diubah: 20 baris batch 1 tetap `queued`.
