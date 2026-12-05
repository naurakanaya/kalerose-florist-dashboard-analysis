# Kalerose Florist: Analisis Order 2026

Proyek pengolahan data order Kalerose Florist dari PDF export Google Sheets menjadi dataset terstruktur dan bersih untuk analisis bisnis serta visualisasi menggunakan Looker Studio.

**Dashboard:** https://datastudio.google.com/reporting/854db792-4e25-477c-923c-0e09974a86d9

---

## 1. Latar Belakang

Kalerose Florist mencatat order harian melalui Google Sheets. Karena sheet dibuat per bulan dengan format kolom yang berubah-ubah dan input manual, data tidak dapat langsung digunakan untuk analisis.

Data sumber berupa PDF export Google Sheets sebanyak **54 halaman**, mencakup periode Januari hingga awal November 2026.

**Pertanyaan bisnis yang ingin dijawab:**

- Bagaimana tren omzet dan jumlah order setiap bulan?
- Jenis bunga apa yang paling banyak dipesan dan memiliki kontribusi omzet terbesar?
- Bagaimana perbandingan order delivery dan pickup serta kontribusi ongkir?
- Hari dan jam berapa order paling ramai?
- Berapa persentase pelanggan yang melakukan repeat order?

## 2. Ringkasan Hasil Pemrosesan

Berdasarkan file `orders_clean.csv` yang saat ini tersedia:

| Metrik | Hasil |
|---|---:|
| Total baris hasil ekstraksi | 2.044 |
| Order bersih | **1.876** |
| Baris perlu review manual | 168 |
| Total omzet data bersih | **Rp784.025.000** |
| Periode tanggal pesan | 2 Januari – 6 November 2026 |
| Pelanggan unik (tanpa walk-in) | 1.469 |
| Pelanggan repeat order | 218 (14,8%) |

> **Catatan:** Angka tersebut merupakan snapshot dari CSV yang tersedia, bukan hasil final. Angka akan diperbarui setelah notebook dijalankan ulang menggunakan aturan validasi terbaru dan hasilnya direkonsiliasi dengan PDF sumber.

Kandidat duplikat disimpan secara terpisah untuk pemeriksaan manual. Transaksi yang terindikasi duplikat tidak otomatis dihapus.

## 3. Alur Pemrosesan Data

Seluruh proses dilakukan menggunakan Jupyter Notebook di `notebooks/data_cleaning.ipynb`.

| Tahap | Proses | Keterangan |
|:---:|---|---|
| 01 | **Extraction** | Membaca PDF menggunakan `pdfplumber` dan mengenali baris order menggunakan kata kunci serta regex. |
| 02 | **Inspection** | Memeriksa jumlah data, tipe data, missing values, format tanggal, dan konsistensi nominal. |
| 03 | **Cleaning** | Menyeragamkan tanggal, jenis bunga, metode pembayaran, status pembayaran, dan nominal transaksi. |
| 04 | **Feature Engineering** | Membuat fitur bulan, hari kirim, kategori jam, lead time, status walk-in, dan `customer_id` anonim. |
| 05 | **Validation** | Memeriksa kelengkapan dan konsistensi data serta memisahkan transaksi yang perlu direview. |
| 06 | **Duplicate Review** | Mengidentifikasi kandidat duplikat tanpa menghapus transaksi secara otomatis. |
| 07 | **Export** | Menyimpan dataset hasil pemrosesan dalam format CSV untuk analisis dan dashboard. |

### Cleaning dan Standardisasi

Beberapa proses utama yang dilakukan:

- Mengisi tanggal pesan kosong akibat merged cells menggunakan forward fill.
- Mengubah format tanggal menjadi datetime.
- Menandai tahun tanggal pesan selain 2026 untuk pemeriksaan manual, bukan mengoreksinya otomatis.
- Mengidentifikasi harga bunga, ongkir, dan total berdasarkan nominal yang terbaca.
- Memvalidasi hubungan harga bunga + ongkir = total.
- Memisahkan nominal yang tidak standar atau tidak konsisten.
- Menyeragamkan kategori jenis bunga, metode pembayaran, dan status pembayaran.
- Membuat `customer_id` anonim untuk analisis repeat order.

### Validasi dan Review

Transaksi dibagi menjadi dua kelompok:

| Dataset | Keterangan |
|---|---|
| `df_ok` | Transaksi yang lolos aturan validasi notebook. |
| `df_review` | Transaksi yang memiliki masalah atau memerlukan pemeriksaan manual. |

Kondisi yang dapat menyebabkan transaksi masuk ke kelompok review:

- Total, harga bunga, atau ongkir kosong.
- Total atau harga bunga nol/negatif.
- Ongkir negatif.
- Tanggal pesan kosong.
- Tanggal kirim lebih awal daripada tanggal pesan.
- Format nominal tidak valid.
- Tahun tanggal pesan bukan 2026.

**Tanggal kirim kosong tidak otomatis membuat transaksi menjadi tidak valid**, selama transaksi memenuhi aturan validasi lainnya.

Tidak ada nominal atau tanggal yang ditebak dan diubah otomatis tanpa pemeriksaan terhadap PDF sumber.

### Pemeriksaan Duplikat

Kandidat duplikat diidentifikasi berdasarkan kombinasi tanggal pesan, customer ID, tanggal kirim, jam kirim, jenis bunga, dan total transaksi.

Hasilnya disimpan terpisah untuk diverifikasi karena dua transaksi yang memiliki informasi serupa belum tentu merupakan transaksi yang sama.

### Validasi Omzet

Omzet dihitung berdasarkan transaksi yang lolos validasi, kemudian dibandingkan dengan panel ringkasan order dan omzet pada PDF sumber.

Perbandingan dilakukan berdasarkan:
- Jumlah order per bulan.
- Total omzet per bulan.
- Selisih antara ringkasan PDF dan hasil agregasi dataset.

Hasil rekonsiliasi bulanan akan diperbarui setelah proses cleaning selesai.

## 4. Output Dataset

Hasil pemrosesan disimpan dalam format CSV di folder `data/processed/`.

| File | Keterangan |
|---|---|
| `orders_clean.csv` | Transaksi yang lolos validasi. |
| `daily_summary.csv` | Jumlah order dan omzet per tanggal pesan. |
| `monthly_by_jenis.csv` | Jumlah order, omzet, dan rata-rata nilai order per bulan dan jenis bunga. |
| `rows_need_review.csv` | Transaksi yang perlu diperiksa secara manual. |
| `possible_duplicates_review.csv` | Kandidat transaksi duplikat untuk diverifikasi. |

Dataset bersih digunakan sebagai dasar analisis lanjutan dan visualisasi di Looker Studio.

## 5. Struktur Folder

```text
kalerose-florist-analysis/
│
├── dashboard/                 # Screenshot dan catatan dashboard
├── data/
│   └── processed/             # Dataset hasil pemrosesan
├── docs/                      # Dokumentasi tambahan
├── notebooks/
│   └── data_cleaning.ipynb    # Proses ekstraksi dan cleaning
└── README.md
```

PDF sumber disimpan secara terpisah dan tidak disertakan dalam repositori publik karena mengandung informasi pelanggan.

## 6. Cara Menjalankan

**Persyaratan:** Python 3.10 atau lebih baru dan Visual Studio Code dengan ekstensi Jupyter.

1. Install library yang dibutuhkan:

   ```bash
   pip install pdfplumber pandas matplotlib ipykernel
   ```

2. Letakkan PDF sumber di folder `data/` dengan nama `Rekap Order KALEROSE 2026.pdf`.

3. Buka `notebooks/data_cleaning.ipynb` menggunakan VS Code.

4. Pilih kernel Python yang sudah memiliki library yang dibutuhkan.

5. Jalankan seluruh cell menggunakan **Restart Kernel and Run All Cells**.

6. Hasil pemrosesan akan tersimpan di `data/processed/`.

## 7. Privasi Data

Data sumber mengandung nama dan nomor HP pelanggan, sehingga perlu dilindungi.

- PDF mentah tidak disertakan dalam repositori publik.
- `orders_clean.csv` menggunakan `customer_id` anonim dan tidak memuat nama maupun nomor HP.
- `rows_need_review.csv` dapat memuat teks asli transaksi dan informasi pelanggan.
- `possible_duplicates_review.csv` juga perlu diperiksa sebelum dibagikan.

File yang perlu dikecualikan dari Git:

```gitignore
data/*.pdf
data/processed/rows_need_review.csv
data/processed/possible_duplicates_review.csv
```

## 8. Keterbatasan

- Ekstraksi PDF menggunakan pola teks dan regex, sehingga format yang tidak standar dapat memerlukan pemeriksaan manual.
- Data bersih tetap perlu direkonsiliasi dengan ringkasan pada PDF sumber.
- Kandidat duplikat memerlukan konfirmasi manual.
- Data workshop Flower Class dan sheet persediaan belum dianalisis sebagai dataset tersendiri.
- Data yang tersedia merupakan data pesanan dan tidak mencakup biaya atau modal. Oleh karena itu, analisis berfokus pada omzet, bukan laba.

## 9. Tools & Technologies

| Tools | Penggunaan |
|---|---|
| Python | Pengolahan data |
| Pandas | Data cleaning dan analisis |
| pdfplumber | Ekstraksi teks PDF |
| Matplotlib | Visualisasi data |
| Jupyter Notebook (VS Code) | Dokumentasi dan eksekusi proses |
| Looker Studio | Visualisasi dan dashboard interaktif |

---

**Kalerose Florist — Analisis Order 2026**

*Turning raw order records into structured data and meaningful business insights.*