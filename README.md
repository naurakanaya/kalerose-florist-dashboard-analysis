# Kalerose Florist: Analisis Order 2026
Proyek mengubah rekap order florist yang berantakan (PDF export Google Sheets) menjadi dataset bersih, lalu menyajikannya dalam dashboard Looker Studio.

**Dashboard:** [link Looker Studio, isi setelah dashboard selesai]
---

## Latar belakang
Kalerose Florist mencatat order harian di Google Sheets. Sheet dibuat per bulan, dengan format kolom yang berubah-ubah dan input manual, sehingga sulit dianalisis langsung. Data yang tersedia berupa PDF 54 halaman (Januari sampai awal November 2026).

**Pertanyaan bisnis yang ingin dijawab:**
- Bagaimana tren omset dan jumlah order per bulan?
- Jenis bunga apa yang paling banyak dipesan dan paling menyumbang omset?
- Lebih banyak order dikirim atau diambil ke toko? Berapa kontribusi ongkir?
- Hari dan jam berapa order paling ramai?
- Berapa persen pelanggan yang order lebih dari sekali (repeat order)?

## Ringkasan hasil pemrosesan
| Metrik | Nilai |
|---|---|
| Baris order terbaca dari PDF | 2.044 |
| Baris bermasalah (dicek manual, tidak dipakai) | 24 |
| Duplikat dibuang | 1 |
| **Order bersih** | **2.019** |
| Rentang tanggal pesan | 2 Januari sampai 6 November 2026 |
| Total omset (data bersih) | Rp871.783.835 |
| Pelanggan unik (tanpa walk-in) | 1.562 |
| Pelanggan repeat order | 247 (16%) |

## Validasi data
PDF memuat panel ringkasan "Total orderan / Omset" untuk Januari sampai April. Hasil pemrosesan dicocokkan dengan angka tersebut:

| Bulan | Order (PDF) | Order (hasil) | Omset (PDF) | Omset (hasil) |
|---|---:|---:|---:|---:|
| 2026-01 | 99 | 99 | 38.694.500 | 38.263.500 |
| 2026-02 | 198 | 194 | 91.368.500 | 89.646.500 |
| 2026-03 | 132 | 130 | 56.112.600 | 55.950.500 |
| 2026-04 | 261 | 260 | 115.690.500 | 115.200.500 |

Selisih kecil (1 sampai 4 order per bulan) berasal dari baris yang dikeluarkan karena nominalnya hilang atau rusak (lihat `rows_need_review.csv`), serta kemungkinan salah ketik di sumber. Februari memakai dua panel ringkasan yang dijumlahkan (111 + 87).

## Alur pemrosesan
Seluruh langkah ada di `notebooks/data_cleaning.ipynb` dan dijalankan berurutan:

1. **Extract**: PDF dibaca dengan `pdfplumber`. Karena tabelnya bukan tabel PDF sungguhan, baris order dikenali lewat kata kunci "Di Kirim" / "Di Ambil", lalu dipecah dengan regex menjadi tanggal, nama, no HP, jenis, nominal, pembayaran, dan status.
2. **Inspeksi**: cek tipe data, missing value, dan nilai yang tidak konsisten.
3. **Cleaning**, antara lain:
   - mengisi tanggal pesan yang kosong akibat sel gabungan di Google Sheets
   - menyeragamkan format tanggal (`dd/mm/yyyy` dan `dd/mm/yy`)
   - memperbaiki tahun yang salah ketik (12 baris tertulis 2025/2023, padahal tanggal kirimnya 2026)
   - menghitung harga, ongkir, dan total dari penulisan bebas seperti `850.000 + 850.000` atau `195.000 x 2`
   - menyeragamkan jenis bunga (misalnya `Artif`, `artificial`, `Artificial` menjadi satu kategori) dan metode pembayaran
   - membuat fitur baru: bulan, hari kirim, kategori jam, lead time (selisih hari pesan ke kirim)
   - menandai pembeli walk-in
4. **Drop**: baris dengan nominal hilang atau tidak masuk akal dipisahkan ke `rows_need_review.csv`, bukan dibuang diam-diam. Duplikat persis dibuang.
5. **Validasi** terhadap panel ringkasan di PDF (tabel di atas).
6. **Export** CSV untuk Looker Studio.

## Struktur folder
```
kalerose-florist-analysis/
├── dashboard/            # screenshot / catatan dashboard Looker Studio
├── data/
│   └── processed/        # hasil akhir (CSV)
├── docs/                 # dokumentasi tambahan
├── notebooks/
│   └── 01_data_cleaning.ipynb
└── README.md
```

File di `data/processed/`:

| File | Isi |
|---|---|
| `orders_clean.csv` | Data order bersih, satu baris per order. Dipakai di Looker Studio |
| `daily_summary.csv` | Jumlah order dan omset per hari |
| `monthly_by_jenis.csv` | Jumlah order, omset, dan rata-rata nilai order per bulan dan jenis bunga |
| `rows_need_review.csv` | Baris yang dikeluarkan untuk dicek manual |

## Cara menjalankan
1. Install Python 3.10 atau lebih baru, lalu install library:
   ```
   pip install pdfplumber pandas matplotlib ipykernel
   ```
2. Letakkan PDF sumber di `data/` dengan nama `Rekap Order KALEROSE 2026.pdf`.
3. Buka `notebooks/01_data_cleaning.ipynb` di VS Code, pilih kernel Python yang sudah terinstall library di atas, lalu **Run All**.
4. Hasil muncul di `data/processed/`.

## Privasi data
Data sumber berisi nama dan nomor HP pelanggan, sehingga **PDF mentah tidak disertakan di repositori ini**.

- `orders_clean.csv` tidak memuat nama maupun nomor HP. Pelanggan diwakili `customer_id` (hash), hanya untuk menghitung repeat order.
- `rows_need_review.csv` memuat teks asli baris dari PDF, jadi **tidak ikut dipublikasikan**.

`.gitignore` yang dipakai:
```
data/*.pdf
data/processed/rows_need_review.csv
```

## Keterbatasan
- Parsing berbasis pola teks, sehingga baris dengan penulisan sangat tidak lazim masuk ke `rows_need_review.csv` dan tidak dihitung.
- Tabel workshop (Flower Class) dan sheet persediaan belum diproses. Sheet persediaan di sumber masih kosong.
- Data yang dianalisis adalah data pesanan. Tidak ada data biaya atau modal, jadi analisis berhenti di omset, bukan laba.

## Tools
Python (pandas, pdfplumber, matplotlib), Jupyter Notebook (VS Code), Looker Studio.