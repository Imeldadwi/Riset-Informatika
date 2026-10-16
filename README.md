# Prediksi Harga Penutupan Saham PT Vale Indonesia Tbk (INCO) Menggunakan Model Hybrid ARIMA–XGBoost

Repository ini memuat rencana riset kecil untuk memprediksi harga penutupan saham INCO satu hari perdagangan berikutnya menggunakan model hybrid ARIMA–XGBoost.

## 1. Formulasi Masalah

Pergerakan harga saham bersifat dinamis dan dapat mengandung pola linier maupun nonlinier. Pada perusahaan pertambangan seperti PT Vale Indonesia Tbk (INCO), data historis saham dan harga nikel dapat digunakan sebagai informasi dalam pemodelan prediksi.

Penelitian ini menggunakan ARIMA untuk menghasilkan prediksi awal dan XGBoost untuk mempelajari residual atau kesalahan prediksi ARIMA. Prediksi akhir hybrid merupakan penjumlahan prediksi ARIMA dan prediksi residual XGBoost.

Rumusan masalah penelitian ini adalah:

1. Bagaimana menerapkan model hybrid ARIMA–XGBoost untuk memprediksi harga penutupan saham INCO satu hari perdagangan berikutnya menggunakan data historis saham dan harga nikel?
2. Bagaimana perbandingan kinerja hybrid ARIMA–XGBoost dengan ARIMA dan XGBoost mandiri berdasarkan MAE, RMSE, MAPE, dan R²?
3. Bagaimana membangun aplikasi berbasis web untuk memprediksi harga penutupan saham INCO menggunakan model terbaik dari hasil perbandingan ketiga model?

## 2. Research Gap

Somkunwar, Pimpalkar, dan Srivastava (2024) membahas integrasi ARIMA dan XGBoost untuk prediksi saham Google menggunakan data Yahoo Finance. Penelitian tersebut menjadi acuan penggunaan gabungan metode statistik dan pembelajaran mesin pada prediksi saham.

Penelitian ini mengadaptasi pendekatan tersebut pada saham INCO dengan informasi tambahan harga nikel. Mekanisme hybrid diperjelas melalui pemodelan residual dengan mengacu pada penelitian Odhiambo dkk. (2024).

| Aspek | Penelitian Acuan Somkunwar dkk. (2024) | Rencana Penelitian |
|---|---|---|
| Objek | Saham Google | Saham INCO |
| Sumber data saham | Yahoo Finance | Investing.com |
| Informasi nikel | Tidak dijelaskan sebagai variabel masukan | Harga nikel berjangka |
| Mekanisme hybrid | Integrasi ARIMA dan XGBoost; mekanisme residual tidak diperinci | XGBoost memprediksi residual ARIMA |
| Fokus evaluasi | Kinerja pendekatan terintegrasi pada objek penelitian acuan | Perbandingan ARIMA, XGBoost mandiri, dan hybrid pada periode yang sama |

**Gap penelitian:**

> Kemampuan hybrid ARIMA–XGBoost berbasis koreksi residual untuk memprediksi harga penutupan saham INCO dengan informasi harga nikel belum terjawab oleh penelitian acuan tersebut. Penelitian ini menguji apakah penggabungan model memberikan peningkatan kinerja dibandingkan kedua model mandiri.

## 3. Tujuan Penelitian

1. Menerapkan hybrid ARIMA–XGBoost untuk memprediksi harga penutupan saham INCO satu hari perdagangan berikutnya.
2. Membandingkan kinerja hybrid dengan ARIMA dan XGBoost mandiri.
3. Mengimplementasikan model terpilih dalam aplikasi berbasis web.

## 4. Dataset Rencana Riset

| Komponen | Keterangan |
|---|---|
| Objek penelitian | PT Vale Indonesia Tbk (INCO) |
| Data utama | Data historis harian saham INCO |
| Data eksternal | Harga nikel berjangka |
| Periode | Januari 2018–Juli 2026 |
| Target | Harga penutupan INCO satu hari perdagangan berikutnya (`t+1`) |
| Fitur turunan | Fitur historis INCO, seperti lag, return, dan moving average |

### A. Data Historis Saham INCO

- **Sumber:** Investing.com.
- **Kolom:** Tanggal, Open, High, Low, Close, Volume, dan perubahan harga.
- **Tautan:** [Data historis saham INCO](https://id.investing.com/equities/vale-indonesia-historical-data).

### B. Data Harga Nikel Berjangka

- **Sumber:** Investing.com.
- **Kolom yang digunakan:** Tanggal, Open, High, Low, Close, dan perubahan harga.
- **Tautan:** [Data historis nikel](https://id.investing.com/commodities/nickel-historical-data).

Data digabungkan dengan memperhatikan waktu ketersediaan informasi nikel agar model tidak menggunakan informasi masa depan. Nilai nikel yang tidak tersedia dipertahankan sebagai missing value untuk ditangani oleh XGBoost.

## 5. Metode Penelitian

### Skenario Pemodelan

| Model | Target dan Peran |
|---|---|
| ARIMA | Memprediksi harga penutupan berdasarkan seri historis Close INCO |
| XGBoost mandiri | Memprediksi harga penutupan secara langsung menggunakan fitur saham dan nikel |
| Hybrid ARIMA–XGBoost | Mengoreksi prediksi ARIMA menggunakan prediksi residual XGBoost |

### Mekanisme Hybrid

Residual dihitung sebagai selisih antara harga aktual dan prediksi ARIMA:

$$
e_{t+1} = y_{t+1} - \hat{y}^{ARIMA}_{t+1}
$$

XGBoost dilatih untuk memprediksi residual menggunakan informasi yang tersedia pada waktu prediksi. Prediksi akhir dihitung sebagai:

$$
\hat{y}^{Hybrid}_{t+1}
=
\hat{y}^{ARIMA}_{t+1}
+
\hat{e}^{XGBoost}_{t+1}
$$

### Tahapan Penelitian

1. Mengumpulkan data historis INCO dan harga nikel.
2. Melakukan preprocessing setiap sumber secara terpisah.
3. Menggabungkan data berdasarkan waktu ketersediaan informasi.
4. Membentuk fitur historis dan target harga penutupan `t+1`.
5. Membagi data secara kronologis menjadi data latih, validasi, dan uji.
6. Menguji stasioneritas Close INCO pada data latih menggunakan ADF untuk membantu menentukan kebutuhan differencing ARIMA.
7. Melatih ARIMA dan membentuk residual untuk pelatihan XGBoost.
8. Melatih XGBoost mandiri dan XGBoost pemodel residual.
9. Membandingkan hasil prediksi ketiga model.
10. Mengimplementasikan model terpilih dalam aplikasi berbasis web.

Penelitian ini tidak menggunakan Optuna, seleksi fitur, maupun variabel USD/IDR.

## 6. Research Mind Map

```mermaid
mindmap
  root((Prediksi Close INCO<br/>Hybrid ARIMA–XGBoost))
    Masalah penelitian
      Harga saham berfluktuasi
      Pola linier dan nonlinier
      Kebutuhan prediksi berbasis data
    Dataset
      Historis saham INCO
      Harga nikel berjangka
      Januari 2018–Juli 2026
    Research gap
      Pengujian pada INCO dan nikel
      Manfaat koreksi residual
      Perbandingan model mandiri dan hybrid
    Persiapan data
      Preprocessing terpisah
      Merge berdasarkan ketersediaan informasi
      Feature engineering
      Split kronologis
    Metode
      ADF pada data latih untuk ARIMA
      ARIMA
      XGBoost mandiri
      Hybrid dengan koreksi residual
    Evaluasi
      MAE
      RMSE
      MAPE
      R²
    Luaran
      Prediksi satu hari perdagangan berikutnya
      Perbandingan kinerja model
      Aplikasi berbasis web
```

## 7. Referensi Utama

### 1. Integrasi ARIMA dan XGBoost untuk Prediksi Saham

Somkunwar, R. K., Pimpalkar, A., & Srivastava, V. (2024).

**A Novel Approach for Accurate Stock Market Forecasting by Integrating ARIMA and XGBoost.**

*2024 IEEE International Students’ Conference on Electrical, Electronics and Computer Science (SCEECS).*

[DOI: 10.1109/SCEECS61402.2024.10481891](https://doi.org/10.1109/SCEECS61402.2024.10481891)

**Peran:** Acuan pendekatan integrasi ARIMA dan XGBoost untuk prediksi saham. Publikasi ini merupakan paper prosiding konferensi.

### 2. Hybrid Berbasis Pemodelan Residual

Odhiambo, S. O., Cornelious, N. O., & Waititu, H. (2024).

**Developing a Hybrid ARIMA-XGBOOST Model for Analysing Mobile Money Transaction Data in Kenya.**

*Asian Journal of Probability and Statistics, 26*(10), 108–126.

[DOI: 10.9734/ajpas/2024/v26i10662](https://doi.org/10.9734/ajpas/2024/v26i10662)

**Peran:** Acuan mekanisme XGBoost untuk mempelajari residual ARIMA. Objek penelitian tersebut berbeda dari saham.

## 8. Rencana Evaluation Metrics

Evaluasi menggunakan metrik regresi karena target penelitian berupa nilai harga penutupan.

| Metrik | Tujuan Pengukuran | Kriteria |
|---|---|---|
| MAE | Mengukur rata-rata kesalahan absolut dalam rupiah | Lebih kecil lebih baik |
| RMSE | Mengukur kesalahan dengan penalti lebih besar terhadap kesalahan besar | Lebih kecil lebih baik |
| MAPE | Mengukur rata-rata kesalahan absolut dalam persentase | Lebih kecil lebih baik |
| R² | Mengukur kesesuaian prediksi terhadap variasi harga aktual | Lebih mendekati 1 lebih baik |

RMSE digunakan sebagai metrik utama. MAE, MAPE, dan R² digunakan sebagai metrik pendukung. Data validasi digunakan untuk pemilihan konfigurasi, sedangkan data uji digunakan untuk evaluasi akhir.

### Rencana Tabel Evaluasi

| Subset | Model | MAE | RMSE | MAPE (%) | R² |
|---|---|---:|---:|---:|---:|
| Validasi | ARIMA | — | — | — | — |
| Validasi | XGBoost mandiri | — | — | — | — |
| Validasi | Hybrid ARIMA–XGBoost | — | — | — | — |
| Uji | ARIMA | — | — | — | — |
| Uji | XGBoost mandiri | — | — | — | — |
| Uji | Hybrid ARIMA–XGBoost | — | — | — | — |

### Rencana Visualisasi

- Grafik harga aktual dan prediksi pada tanggal target yang sama.
- Grafik kesalahan prediksi.
- Grafik perbandingan metrik ketiga model.
- Tabel prediksi harga penutupan satu hari perdagangan berikutnya.

Prediksi di luar periode dataset ditampilkan secara terpisah dan baru dapat dievaluasi setelah harga aktual tersedia.

## 9. Proposal Skripsi

📄 [Buka Proposal Skripsi] https://1drv.ms/w/c/7ea25604335cdd0e/IQBW3NWNzXWERZOmHOPyYCCYAQxGGaWaPGFOmeuTR1XFHVM?e=nI8sh6
