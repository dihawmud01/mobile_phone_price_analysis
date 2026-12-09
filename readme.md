# Analisis Pasar dan Harga Smartphone

Proyek Exploratory Data Analysis (EDA) untuk memahami portofolio produk, distribusi harga peluncuran, posisi harga antarperusahaan, karakteristik spesifikasi, dan tren peluncuran smartphone. Analisis harga utama berfokus pada pasar India.

**Fokus proyek:** data cleaning, analisis distribusi harga, perbandingan portofolio merek, hubungan spesifikasi dengan harga, serta pengembangan dashboard interaktif menggunakan Looker Studio.

## Ringkasan Eksekutif

Pasar smartphone memiliki beragam perusahaan, model produk, spesifikasi, dan rentang harga. Informasi tersebut dapat digunakan untuk memahami karakteristik portofolio produk dan membandingkan posisi harga antarperusahaan.

Proyek ini menganalisis dataset spesifikasi dan harga smartphone dari berbagai perusahaan. Analisis difokuskan pada tiga area utama: **market & pricing**, **brand portfolio & positioning**, serta **product characteristics & launch trends**.

Proses dimulai dari pemeriksaan dan pembersihan data menggunakan Python, dilanjutkan dengan Exploratory Data Analysis (EDA), visualisasi, dan penyusunan dashboard interaktif menggunakan Looker Studio.

Setelah proses pembersihan, sebanyak **914 model smartphone dari 18 perusahaan** dipertahankan untuk analisis. Pada fokus harga India, rata-rata harga peluncuran tercatat sebesar **₹50.906,43**, dengan rentang harga mulai dari **₹5.999 hingga ₹274.999**.

Hasil analisis kemudian disajikan dalam dua halaman dashboard yang memisahkan gambaran pasar dan harga dari analisis karakteristik serta spesifikasi produk.

**Catatan ruang lingkup:** dataset ini berisi informasi produk dan harga peluncuran. Analisis jumlah model tidak merepresentasikan volume penjualan, permintaan konsumen, ataupun pangsa pasar aktual.

## Dataset

Dataset yang digunakan berisi informasi spesifikasi dan harga smartphone dari berbagai perusahaan.

Dataset awal terdiri dari **930 baris dan 15 kolom**. Setelah proses pemeriksaan, pembersihan, dan validasi, sebanyak **914 baris** dipertahankan untuk analisis.

Analisis harga utama menggunakan kolom harga peluncuran India dalam INR, sedangkan informasi harga dari negara lain tetap tersedia sebagai bagian dari dataset.

| Kolom                           | Deskripsi                              |
| ------------------------------- | -------------------------------------- |
| `Company Name`                  | Nama perusahaan atau merek smartphone. |
| `Model Name`                    | Nama model smartphone.                 |
| `Mobile Weight (gr)`            | Berat smartphone dalam gram.           |
| `RAM (GB)`                      | Kapasitas RAM dalam gigabyte.          |
| `Front Camera (MP)`             | Informasi kamera depan.                |
| `Back Camera (MP)`              | Informasi kamera belakang.             |
| `Processor`                     | Jenis prosesor yang digunakan.         |
| `Battery Capacity (mAh)`        | Kapasitas baterai dalam mAh.           |
| `Screen Size (inch)`            | Ukuran layar dalam inci.               |
| `Launched Price Pakistan (PKR)` | Harga peluncuran di Pakistan.          |
| `Launched Price India (INR)`    | Harga peluncuran di India.             |
| `Launched Price China (CNY)`    | Harga peluncuran di China.             |
| `Launched Price USA (USD)`      | Harga peluncuran di Amerika Serikat.   |
| `Launched Price Dubai (AED)`    | Harga peluncuran di Dubai.             |
| `Launched Year`                 | Tahun peluncuran smartphone.           |

Selain itu, kolom `Company_Organized` digunakan sebagai hasil pengelompokan atau standardisasi nama perusahaan untuk mendukung analisis berdasarkan merek.

## Business Questions

Analisis dilakukan untuk menjawab beberapa pertanyaan utama:

1. Bagaimana distribusi harga peluncuran smartphone di India?
2. Bagaimana jumlah model smartphone yang tercatat berbeda antarperusahaan?
3. Bagaimana rata-rata harga peluncuran berbeda antarperusahaan?
4. Apakah terdapat pola hubungan antara kapasitas RAM dan harga peluncuran?
5. Bagaimana distribusi kapasitas RAM dan baterai pada produk yang dianalisis?
6. Bagaimana pola peluncuran model smartphone berdasarkan tahun?

## Metodologi

1. **Data Understanding** — memeriksa struktur dataset, jumlah observasi, jumlah kolom, tipe data, serta karakteristik setiap variabel. Data dikelompokkan berdasarkan identitas produk, spesifikasi, harga peluncuran, dan tahun peluncuran.

2. **Data Cleaning** — melakukan pemeriksaan duplikasi, nilai kosong, inkonsistensi, dan anomali pada dataset. Proses ini mencakup penanganan nama kolom, pemeriksaan nilai RAM yang tidak valid, serta identifikasi harga yang tidak tersedia.

3. **Data Type Conversion** — menyesuaikan tipe data pada kolom yang memerlukan konversi, seperti RAM, berat, kapasitas baterai, tahun peluncuran, dan kolom harga. Kolom kamera dipertahankan dalam format teks karena memiliki variasi format informasi spesifikasi.

4. **Data Validation** — memeriksa kembali konsistensi tipe data, nilai kosong, duplikasi, serta hasil pembersihan. Dari 930 baris awal, sebanyak 914 baris dipertahankan untuk analisis.

5. **Exploratory Data Analysis (EDA)** — melakukan analisis univariat dan multivariat untuk memahami distribusi harga, jumlah model per perusahaan, karakteristik spesifikasi, hubungan RAM dengan harga, dan tren peluncuran produk.

6. **Data Visualization** — menyajikan hasil analisis menggunakan Matplotlib dan Seaborn untuk membantu mengidentifikasi pola dan perbedaan antarvariabel.

7. **Dashboard Development** — membangun dashboard interaktif menggunakan Looker Studio dengan dua halaman utama: Market Overview dan Product & Specification Analysis.

## Hasil Analisis dan Insight

### 1. Market Overview & Pricing

Analisis pasar dan harga difokuskan pada harga peluncuran smartphone di India.

| Indikator                    |      Hasil |
| ---------------------------- | ---------: |
| Jumlah model yang dianalisis |        914 |
| Jumlah perusahaan            |         18 |
| Rata-rata harga peluncuran   | ₹50.906,43 |
| Harga terendah               |     ₹5.999 |
| Harga tertinggi              |   ₹274.999 |

**Insight:**

- Harga peluncuran smartphone memiliki rentang yang luas, menunjukkan keberagaman tingkat harga produk dalam dataset.
- Distribusi harga digunakan untuk memahami konsentrasi model pada berbagai rentang harga.
- Rata-rata harga peluncuran dapat digunakan sebagai gambaran umum harga produk yang tercatat, tetapi tidak merepresentasikan harga transaksi aktual konsumen.

### 2. Brand Portfolio & Price Positioning

Analisis membandingkan jumlah model smartphone dan rata-rata harga peluncuran antarperusahaan.

Visualisasi yang digunakan:

- Jumlah model smartphone berdasarkan perusahaan.
- Rata-rata harga peluncuran berdasarkan perusahaan.

**Insight:**

- Jumlah model yang tercatat berbeda antarperusahaan, menggambarkan keluasan portofolio produk dalam dataset.
- Rata-rata harga peluncuran juga menunjukkan perbedaan posisi harga antarperusahaan.
- Perusahaan dengan jumlah model lebih banyak tidak selalu memiliki rata-rata harga peluncuran yang lebih tinggi.

**Catatan:** jumlah model hanya menunjukkan banyaknya produk yang tercatat dalam dataset, bukan volume penjualan ataupun market share.

### 3. Product Characteristics & Specifications

Analisis spesifikasi digunakan untuk memahami karakteristik produk dan variasi konfigurasi smartphone.

| Indikator                                      |                 Hasil |
| ---------------------------------------------- | --------------------: |
| Rata-rata kapasitas baterai                    |          5.030,97 mAh |
| Rata-rata berat smartphone                     |            228,9 gram |
| Kapasitas RAM tertinggi                        |                 16 GB |
| Kategori RAM dengan jumlah model terbanyak     |      8 GB (302 model) |
| Kategori baterai dengan jumlah model terbanyak | 5.000 mAh (283 model) |
| Tahun peluncuran terbaru dalam data            |                  2025 |

Visualisasi yang digunakan:

- Distribusi kapasitas RAM.
- Distribusi kapasitas baterai.
- Rata-rata harga peluncuran berdasarkan kapasitas RAM.
- Tren jumlah model berdasarkan tahun peluncuran.

**Insight:**

- RAM 8 GB merupakan kategori RAM dengan jumlah model tercatat terbanyak, yaitu 302 model.
- Kapasitas baterai 5.000 mAh merupakan kategori baterai yang paling banyak tercatat, yaitu 283 model.
- Rata-rata harga peluncuran berbeda pada setiap kategori RAM, sehingga spesifikasi dapat digunakan sebagai salah satu konteks untuk membandingkan karakteristik dan harga produk.
- Tren jumlah model berdasarkan tahun peluncuran memberikan gambaran perkembangan produk yang tercatat dalam dataset.

## Dashboard

Hasil analisis disajikan melalui dashboard interaktif Looker Studio yang terdiri dari dua halaman.

### Page 1 — Market Overview

Berfokus pada gambaran umum pasar dan harga smartphone.

Konten utama:

- Total smartphone models.
- Total brands analyzed.
- Average, lowest, and highest launch price.
- Smartphone price distribution.
- Number of models by company.
- Average launch price by company.
- Relationship between RAM and launch price.
- Product launch distribution by year.

### Page 2 — Product & Specification Analysis

Berfokus pada karakteristik spesifikasi dan pola produk.

Konten utama:

- Average battery capacity.
- Average mobile weight.
- Highest RAM capacity.
- Latest launch year.
- RAM distribution.
- Battery capacity distribution.
- Average launch price by RAM.
- Product launch trend by year.

**Dashboard Link:** [Smartphone Market & Price Dashboard](https://datastudio.google.com/reporting/40297807-e987-464d-bd0a-177adecec0ab/page/uiUEG/edit)

## Insight dan Rekomendasi Bisnis

- **Market & Pricing:** gunakan distribusi harga peluncuran untuk memahami rentang harga produk dan sebagai referensi awal dalam evaluasi posisi harga.
- **Brand Portfolio:** bandingkan jumlah model dan rata-rata harga peluncuran untuk memahami karakteristik portofolio serta perbedaan posisi harga antarperusahaan.
- **Product Specifications:** gunakan distribusi RAM, kapasitas baterai, dan hubungan RAM dengan harga untuk memahami variasi spesifikasi produk.
- **Launch Trends:** analisis tahun peluncuran dapat digunakan untuk mengidentifikasi pola produk yang tercatat dan menjadi dasar eksplorasi tren lebih lanjut.

Rekomendasi tersebut merupakan bahan pertimbangan berdasarkan pola dalam dataset. Analisis ini tidak mengukur penjualan, pangsa pasar, permintaan konsumen, maupun profitabilitas perusahaan.

## Teknologi yang Digunakan

| Teknologi        | Penggunaan                                                   |
| ---------------- | ------------------------------------------------------------ |
| Python           | Bahasa pemrograman untuk analisis data.                      |
| Pandas           | Data manipulation dan data cleaning.                         |
| NumPy            | Operasi numerik.                                             |
| Matplotlib       | Visualisasi data.                                            |
| Seaborn          | Visualisasi statistik dan eksplorasi hubungan antarvariabel. |
| Jupyter Notebook | Lingkungan pengolahan dan analisis data.                     |
| Looker Studio    | Pembuatan dashboard interaktif.                              |

## Struktur Repositori

```text
.
├── Dataset/
│   └── smartphone_dataset.csv
├── Smartphone Market & Price Analysis.ipynb
└── README.md
```

## Menjalankan Notebook

1. Clone repositori dan masuk ke direktori proyek.

2. Siapkan Python dan instal dependensi:

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

3. Jalankan Jupyter Notebook dari direktori root:

```bash
jupyter notebook
```

4. Buka notebook analisis:

[`Smartphone Market & Price Analysis.ipynb`](./Smartphone%20Market%20%26%20Price%20Analysis.ipynb)

5. Jalankan seluruh sel notebook secara berurutan untuk mengikuti proses data understanding, data cleaning, EDA, hingga visualisasi.

---

**Project Type:** Data Analytics — Exploratory Data Analysis (EDA)  
**Primary Market Focus:** India  
**Currency:** Indian Rupee (INR)  
**Dataset:** Smartphone Specifications & Launch Prices  
**Visualization:** Python & Looker Studio
