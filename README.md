# Segmentasi Pelanggan E-Commerce dengan EDA dan Analisis RFM

Segmentasi pelanggan pada dataset **Online Retail II** menggunakan *Exploratory Data Analysis* (EDA) dan analisis **Recency, Frequency, Monetary (RFM)** dengan Python.

## Isi Repositori

```
.
├── notebooks/
│   ├── RFM_UK_OnlineRetail_II.ipynb        # Analisis pelanggan United Kingdom
│   └── RFM_Germany_OnlineRetail_II.ipynb   # Analisis pelanggan Germany
├── data/                                    # Letakkan dataset di sini (tidak ikut di-commit)
├── requirements.txt
└── README.md
```

## Dataset

**Online Retail II** (transaksi e-commerce berbasis UK, Desember 2009 – Desember 2011), diunduh dari [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci).

Data asli berasal dari UCI Machine Learning Repository: Chen, D. (2012). *Online Retail II* [Dataset]. https://doi.org/10.24432/C5CG6D (lisensi CC BY 4.0).

Notebook membaca file `online_retail_II.xlsx` yang memiliki dua sheet:

| Sheet | Variabel di notebook | Periode |
|---|---|---|
| `Year 2009-2010` | `df1` | 2009–2010 |
| `Year 2010-2011` | `df2` | 2010–2011 |

Kolom: `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

> Dataset **tidak disertakan** di repo ini. Unduh sendiri lalu simpan sebagai `data/online_retail_II.xlsx`.

## Alur Analisis

1. **Data Understanding** – `info()`, rentang tanggal, sebaran negara.
2. **Data Preprocessing** – filter negara, hapus *missing value*, hapus invoice batal (diawali huruf `C`), hapus anomali (mis. nilai negatif/nol).
3. **Data Formatting** – ubah `CustomerID` dari float ke integer.
4. **Data Visualization** – *boxplot* untuk melihat *outlier*.
5. **RFM**
   - *Recency*: selisih waktu transaksi terakhir dengan tanggal acuan
   - *Frequency*: jumlah transaksi (invoice) per pelanggan
   - *Monetary*: total `Quantity × UnitPrice` per pelanggan
6. **Segmentasi** – skor R/F/M dipetakan ke 11 segmen.

## 11 Segmen Pelanggan

| Segmen | Recency | Frequency | Monetary |
|---|---|---|---|
| Champions | 4–5 | 3–5 | 4–5 |
| Loyal Customer | 4–5 | 3–5 | 1–3 |
| Promising Customer | 4–5 | 1–2 | 4–5 |
| New Customer | 4–5 | 1–2 | 1–3 |
| Need Attention | 3 | 3–5 | 1–5 |
| At Risk | 3 | 1–2 | 1–5 |
| Potential | 2 | 3–5 | 1–5 |
| About to Sleep | 2 | 1–2 | 1–5 |
| Old Potential | 1 | 3–5 | 3–5 |
| Hibernating | 1 | 1–5 | 1–2 |
| Lost | 1 | 1–2 | 1–5 |

## Hasil Ringkas (United Kingdom)

Jumlah pelanggan per segmen:

| Segmen | 2009–2010 | 2010–2011 |
|---|---:|---:|
| Champions | 918 | 937 |
| Loyal Customer | 329 | 357 |
| Promising Customer | 23 | 20 |
| New Customer | 301 | 259 |
| Need Attention | 477 | 454 |
| At Risk | 320 | 320 |
| Potential | 435 | 403 |
| About to Sleep | 344 | 360 |
| Old Potential | 126 | 101 |
| Hibernating | 70 | 80 |
| Lost | 583 | 596 |

## Cara Menjalankan

**Lokal**
```bash
git clone https://github.com/gabriellaaan/rfm-customer-segmentation-online-retail.git
cd rfm-customer-segmentation-online-retail
pip install -r requirements.txt
# taruh online_retail_II.xlsx di folder data/
jupyter notebook
```
Lalu ubah `DATA_PATH` di sel pemuatan data menjadi `'../data/online_retail_II.xlsx'` dan hapus sel `drive.mount`.

**Google Colab**: upload notebook ke Colab, letakkan `online_retail_II.xlsx` di Google Drive, lalu sesuaikan `DATA_PATH` dengan lokasi file di Drive Anda.

## Penulis

Gabriella Mustika Anugraheni, Raditio Ananto Hargiyanto
S1 Sains Data, Universitas Logistik dan Bisnis Internasional (ULBI)

## Lisensi

Tambahkan lisensi pilihan Anda (mis. MIT).
