# Data Cleaning Assignment

Proyek ini merupakan tugas praktik **Data Cleaning** menggunakan Python dan Google Colab. Dataset yang digunakan mencakup tiga sumber data berbeda, dengan setiap dataset digunakan untuk mempraktikkan teknik pembersihan data yang berbeda.

---

## Struktur Proyek

```
data cleaning assignment/
├── cleaning_code.ipynb         # Notebook utama (Google Colab)
├── company.csv                 # Dataset perusahaan
├── california_dataset.csv      # Dataset perumahan California
└── Telco-Customer-Churn.csv    # Dataset pelanggan Telco
```

---

## Dataset

### 1. `company.csv`
Dataset berisi data keuangan perusahaan dengan 5 kolom:
| Kolom | Deskripsi |
|---|---|
| R&D Spend | Pengeluaran riset dan pengembangan |
| Administration | Pengeluaran administrasi |
| Marketing Spend | Pengeluaran pemasaran |
| State | Lokasi/negara bagian perusahaan |
| Profit | Profit perusahaan |

Digunakan untuk: **Handling Duplicate** dan **Missing Value Handling** (kolom `Headquarters`).

---

### 2. `california_dataset.csv`
Dataset perumahan California dengan 10 kolom:
| Kolom | Deskripsi |
|---|---|
| longitude | Koordinat bujur |
| latitude | Koordinat lintang |
| housing_median_age | Usia rata-rata rumah |
| total_rooms | Total jumlah ruangan |
| total_bedrooms | Total jumlah kamar tidur |
| population | Jumlah populasi |
| households | Jumlah rumah tangga |
| median_income | Pendapatan median |
| median_house_value | Nilai median rumah |
| ocean_proximity | Jarak ke lautan |

Digunakan untuk: **Outlier Handling** menggunakan metode IQR.

---

### 3. `Telco-Customer-Churn.csv`
Dataset pelanggan layanan telekomunikasi dengan 21 kolom, mencakup informasi demografis pelanggan, layanan yang digunakan, dan status churn.

Digunakan untuk: **Encoding** (One Hot Encoding dan Label Encoding).

---

## Alur Pengerjaan

### A. Handling Duplicate
- Mengecek duplikat pada seluruh dataset menggunakan `.duplicated().sum()`
- Menghapus baris duplikat pada `company_df`
- Memverifikasi hasil setelah penghapusan

### B. Outlier Handling (IQR Method)
- Memvisualisasikan distribusi data dan outlier menggunakan **histogram** dan **boxplot** untuk kolom: `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `AveOccup`
- Menentukan nilai Q1, Q3, dan IQR
- Memfilter data di luar batas `[Q1 - 1.5*IQR, Q3 + 1.5*IQR]`
- Kolom yang di-handle: `HouseAge`

### C. Missing Value Handling
**Aturan:**
- Kolom **numerik** → diisi dengan **median**
- Kolom **kategorikal/object** → diisi dengan **modus**
- Kolom dengan missing value **> 20%** → di-drop

Fokus: Kolom `Headquarters` pada `company.csv`

### D. Encoding
1. **One Hot Encoding (OHE)** – diterapkan pada kolom `gender`
2. **Label Encoding** – diterapkan pada kolom bertipe Yes/No:
   - `Partner`, `Dependents`, `PhoneService`, `PaperlessBilling`, `Churn`, dll.
   - Nilai `No internet service` / `No phone service` dinormalisasi menjadi `No` sebelum encoding

---

## Cara Menjalankan

1. Upload folder `data cleaning assignment/` ke **Google Drive**
2. Buka `cleaning_code.ipynb` di **Google Colab**
3. Mount Google Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
4. Sesuaikan path dataset jika diperlukan
5. Jalankan sel secara berurutan dari atas ke bawah

---

## Library yang Digunakan

| Library | Kegunaan |
|---|---|
| `pandas` | Manipulasi dan analisis data |
| `numpy` | Operasi numerik |
| `matplotlib` | Visualisasi data |
| `seaborn` | Visualisasi statistik |
| `scipy` | Plot Q-Q untuk analisis distribusi |
| `sklearn` | Label Encoding (`LabelEncoder`) |

---

## Catatan

- Notebook ini dirancang untuk dijalankan di **Google Colab**
- Pastikan struktur folder di Google Drive sesuai dengan path yang ada di notebook
- Baca setiap instruksi dan komentar di dalam notebook dengan saksama sebelum mengerjakan setiap assignment
