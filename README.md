# dwbi-analisis-penjualan-gramedia-lazada
Proyek Data Warehouse &amp; Business Intelligence (ETL Power Query, Star Schema Power Pivot, DAX, &amp; Interactive Excel Dashboard) pada data scraping produk buku Gramedia Lazada.
# Dashboard Analisis Penjualan & Performa Produk Gramedia Lazada

Proyek **Data Warehouse & Business Intelligence (DWBI)** yang mengolah 4.120 data mentah hasil *web scraping* katalog buku Gramedia di marketplace Lazada menjadi **4.076 data bersih** siap analisis menggunakan pendekatan *End-to-End Business Intelligence* di Microsoft Excel.

## Struktur File Repository
* **`01_Data_Mentah_Scraping_Gramedia_Lazada.xlsx`** — Dataset awal hasil *web scraping* sebelum proses pembersihan data (4.120 baris).
* **`02_Dashboard_DWBI_Gramedia_Lazada.xlsx`** — Workbook utama berisi proses ETL (*Power Query*), pemodelan *Star Schema* (*Power Pivot*), rumus *DAX Measures*, *Pivot Engine*, dan *Interactive Dashboard*.
* **`03_Presentasi_Analisis_Gramedia_Lazada.pptx`** — Slide presentasi pemaparan tujuan, proses ETL, arsitektur data, hasil analisis, dan rekomendasi bisnis.

## Arsitektur & Metode yang Digunakan
1. **ETL (*Extract, Transform, Load*):** Pembersihan format harga, persentase diskon, jumlah terjual, penghapusan duplikat/data kosong, serta penambahan kolom kalkulasi estimasi omzet menggunakan **Power Query**.
2. **Data Modeling (*Star Schema*):** Menghubungkan tabel fakta (`Fact_Gramedia`) dengan 5 tabel dimensi (`Dim_Kota`, `Dim_Segmen_Harga`, `Dim_Tingkat_Diskon`, `Dim_Voucher`, dan `Dim_Pengiriman`) melalui relasi *One-to-Many* (`1:*`) di **Power Pivot**.
3. **DAX Measures & Visualisasi:** Perhitungan 6 metrik KPI utama menggunakan rumus **DAX**, 8 tabel analisis (*PivotTable*), grafik interaktif (*PivotChart*), serta 5 tombol filter dinamis (*Slicer*).

## Ringkasan Hasil Utama
* **Total Estimasi Omzet:** Rp40.079.134.230 dari **432.242 unit** terjual across **4.076 judul buku**.
* **Konsentrasi Wilayah:** Gudang **Jakarta Barat** (73,3%) dan **Jakarta Timur** (14,8%) mendominasi total omzet penjualan.
* **Efektivitas Promosi:** **Diskon Ringan (1–10%)** menyumbang 58,2% total unit terjual, dan **94,4% omzet** berasal dari produk yang menyediakan **Voucher**.
* **Potensi Pengiriman Cepat:** Produk dengan layanan **Instant Delivery** hanya mencakup **2,0%** dari total katalog namun menyumbang **35,1%** dari seluruh unit terjual.
