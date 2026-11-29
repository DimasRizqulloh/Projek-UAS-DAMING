# Analisis Perbandingan Penghapusan Outlier, Winsorization, dan Log Transformation terhadap Kualitas Clustering K-Means pada Segmentasi Pelanggan Retail

Repositori ini berisi *notebook* analisis data dan eksperimen segmentasi pelanggan ritel menggunakan algoritma **K-Means** dengan membandingkan tiga pendekatan penanganan data/pencilan (*outlier*):
1. **Baseline — Outlier Removal (IQR)**: Menghapus baris yang mengandung *outlier* berdasarkan rentang interkuartil (`IQR_K = 1.5`), menyisakan 2.095 dari 2.216 baris data bersih.
2. **Usulan 1 — Winsorization**: Membatasi (*clipping*) nilai ekstrem pada batas bawah dan atas IQR tanpa membuang baris data (mempertahankan 100% / 2.216 baris).
3. **Usulan 2 — Log Transformation**: Menerapkan transformasi $\log(1 + x)$ (`np.log1p`) pada fitur numerik untuk mengurangi kemiringan (*skewness*) distribusi sambil mempertahankan seluruh 2.216 baris data.

---

## Struktur Direktori

```text
├── Analisis_Prebandingan_Outlier_Winsorization_LogTransform.ipynb   # Notebook utama (EDA, preprocessing, eksperimen & evaluasi)
├── marketing_campaign_rapi.csv        # Dataset pelanggan ritel (2.240 baris, 29 kolom)
└── README.md                          # Dokumentasi dan panduan penggunaan proyek
```

---

## Prasyarat & Instalasi Dependensi

Pastikan **Python 3.9+** sudah terpasang (jika dijalankan secara lokal), kemudian instal *library* yang dibutuhkan:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

---

## Cara Menjalankan Proyek

Kamu dapat menjalankan *notebook* ini melalui **Google Colab** (tanpa perlu instalasi lokal) maupun secara lokal menggunakan **Jupyter Notebook / VS Code**.

### Opsi A: Menjalankan via Google Colab

1. Klik tombol di bawah ini untuk membuka *notebook* langsung di Google Colab *(ganti `<username-github>` dan `<nama-repository>` sesuai URL repositori GitHub kamu)*:

   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DimasRizqulloh/Projek-UAS-DAMING/blob/main/Analisis_Prebandingan_Outlier_Winsorization_LogTransform.ipynb)

2. Setelah terbuka di Google Colab, unggah file **`marketing_campaign_rapi.csv`** ke panel **Files** di sebelah kiri (sehingga berada di jalur `/content/marketing_campaign_rapi.csv`).
3. Klik menu **Runtime** $\rightarrow$ **Run all** untuk menjalankan seluruh sel analisis secara berurutan.

### Opsi B: Menjalankan Secara Lokal

1. **Clone Repositori**
   ```bash
   git clone https://github.com/DimasRizqulloh/Projek-UAS-DAMING.git
   cd Projek-UAS-DAMING
   ```

2. **Pastikan Dataset Berada di Lokasi yang Sesuai**
   Pada *notebook*, pencarian file data dikonfigurasi melalui `DATA_CANDIDATES`:
   - `marketing_campaign_rapi.csv`
   - `marketing_campaign_rapi_1.csv`
   - `/content/marketing_campaign_rapi.csv`

   Pastikan file `marketing_campaign_rapi.csv` berada di direktori kerja yang sama dengan file `.ipynb`.

3. **Jalankan Notebook**
   ```bash
   jupyter notebook analisis_clustering_kmeans.ipynb
   ```

---

## Ringkasan Alur Analisis & Evaluasi

1. **Pengumpulan Data & EDA**: Memuat dataset (`2240 x 29`), memeriksa tipe data, statistik deskriptif, distribusi `Education` dan `Marital_Status`, serta rentang tanggal `Dt_Customer` (`2012-07-30` s.d. `2014-06-29`).
2. **Preprocessing & Feature Engineering**:
   - Menghapus duplikat, menangani nilai hilang pada `Income` (24 baris kosong $\rightarrow$ 2.216 baris), serta membuang kolom `ID` dan kolom konstan (`Z_CostContact`, `Z_Revenue`).
   - Membentuk fitur `Age` (`2014 - Year_Birth`) dan `Total_Spending` (penjumlahan seluruh kolom `Mnt*`).
   - Menyeleksi **9 fitur utama**: `Age`, `Income`, `Recency`, `Total_Spending`, `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, dan `NumWebVisitsMonth`.
3. **Eksperimen K-Means ($K = 2\text{--}10$)**:
   - Setiap skenario distandarisasi menggunakan `StandardScaler` sebelum dilakukan pemodelan K-Means (`random_state=42`, `n_init=10`).
4. **Metrik Evaluasi Kualitas Clustering**:
   - **Elbow Method (Inertia / SSE)**: Mengukur kekompakan (*compactness*) internal klaster berdasarkan jumlah kuadrat jarak titik ke centroid terdekat untuk menentukan jumlah klaster $K$ optimal.
   - **Silhouette Score**: Mengevaluasi seberapa baik setiap titik data berada di dalam klasternya sendiri dibandingkan dengan klaster tetangga terdekat (rentang nilai $-1$ hingga $+1$; semakin mendekati $+1$ semakin baik).
   - **Davies-Bouldin Index (DBI)**: Mengukur rasio rata-rata kemiripan antara setiap klaster dengan klaster yang paling mirip dengannya (nilai lebih rendah menunjukkan pemisahan klaster yang lebih baik).
   - **Normalized Mutual Information (NMI)**: Mengukur keselarasan atau konsistensi hasil pembagian klaster antar skenario perlakuan data (rentang $0$ hingga $1$).