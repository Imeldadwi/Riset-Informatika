# Riset Kecil: Prediksi Harga Saham PT Vale Indonesia Tbk (INCO) Menggunakan XGBoost

## 1. Formulasi Masalah

Pergerakan harga saham sulit diprediksi karena dipengaruhi oleh berbagai faktor internal maupun eksternal. Pada perusahaan pertambangan nikel seperti PT Vale Indonesia Tbk (INCO), selain data historis saham, harga nikel dan nilai tukar USD/IDR dapat digunakan sebagai variabel eksternal yang berkaitan dengan kondisi pasar.

Penelitian ini berfokus pada penerapan **XGBoost** untuk memprediksi harga penutupan saham INCO pada hari berikutnya menggunakan data historis saham, harga nikel, dan USD/IDR.

Permasalahan yang ingin dikaji adalah:

1. Bagaimana penerapan XGBoost untuk memprediksi harga penutupan saham INCO?
2. Apakah optimasi hyperparameter menggunakan **Optuna** dapat meningkatkan performa XGBoost?
3. Apakah **feature selection** setelah optimasi hyperparameter dapat meningkatkan performa prediksi?

---

## 2. Research Gap

Penelitian terdahulu telah menerapkan machine learning untuk prediksi harga saham dengan menggunakan data historis saham dan variabel eksternal seperti komoditas dan nilai tukar.

Salah satu penelitian pada saham ADRO menggunakan data historis saham, harga batu bara, dan USD/IDR dengan metode XGBoost. Penelitian tersebut memperoleh nilai MAPE sebesar 2,60% pada model XGBoost.

Namun, penelitian tersebut menggunakan objek saham ADRO dan komoditas batu bara. Penelitian ini mengembangkan pendekatan tersebut pada saham **PT Vale Indonesia Tbk (INCO)** dengan menggunakan **harga nikel dan USD/IDR** sebagai variabel eksternal.

Selain itu, penelitian ini tidak hanya menggunakan XGBoost standar, tetapi menambahkan **optimasi hyperparameter menggunakan Optuna** dan **feature selection** untuk mengetahui pengaruh optimasi terhadap performa model.

Dengan demikian, gap penelitian yang diangkat adalah:

> **Belum dikaji penerapan XGBoost yang dioptimasi menggunakan Optuna dan dilanjutkan dengan feature selection untuk prediksi harga saham INCO menggunakan kombinasi data historis saham, harga nikel, dan USD/IDR pada penelitian yang menjadi acuan.**

---

## 3. Peluang Pengembangan

Penelitian ini memiliki peluang pengembangan pada beberapa aspek:

- Menggunakan saham **INCO** sebagai objek penelitian yang berkaitan langsung dengan komoditas nikel.
- Menggunakan **harga nikel** sebagai variabel eksternal yang relevan dengan sektor usaha INCO.
- Menggunakan **USD/IDR** sebagai variabel makroekonomi.
- Melakukan optimasi hyperparameter XGBoost menggunakan **Optuna**.
- Menerapkan **feature selection** untuk mengetahui fitur yang paling berkontribusi terhadap prediksi.
- Membandingkan XGBoost sebelum dan sesudah optimasi berdasarkan MAE, RMSE, MAPE, dan R².

---

## 4. Rencana Topik

### Judul

**Prediksi Harga Saham PT Vale Indonesia Tbk (INCO) Menggunakan XGBoost dengan Optimasi Hyperparameter dan Feature Selection**

### Variabel

**Data input:**
- Data historis saham INCO
- Harga nikel
- USD/IDR

**Target:**
- Harga penutupan saham INCO pada hari berikutnya (t+1)

### Metode

Tahapan penelitian yang direncanakan:

1. Pengumpulan data
2. Preprocessing data
3. Penggabungan data berdasarkan tanggal
4. Feature engineering
5. Pembentukan target harga INCO t+1
6. Pembagian data training dan testing berdasarkan urutan waktu
7. Pemodelan XGBoost
8. Optimasi hyperparameter menggunakan Optuna
9. Feature selection
10. Evaluasi model

### Skenario Pengujian

| Skenario | Keterangan |
|---|---|
| XGBoost | Model dasar |
| XGBoost + Optuna | XGBoost dengan optimasi hyperparameter |
| XGBoost + Optuna + Feature Selection | Model setelah optimasi dan seleksi fitur |
| Naive | Baseline pembanding |

### Metrik Evaluasi

- MAE (Mean Absolute Error)
- RMSE (Root Mean Square Error)
- MAPE (Mean Absolute Percentage Error)
- R² (Coefficient of Determination)

---

## 5. Sumber Dataset

### A. Data Historis Saham INCO

**Nama sumber:** Investing.com – Historical Data PT Vale Indonesia Tbk

**Alamat:**

https://id.investing.com/equities/vale-indonesia-historical-data

Data yang digunakan meliputi data historis harga saham seperti Open, High, Low, Close, dan Volume.

---

### B. Data Harga Nikel

**Nama sumber:** Investing.com – Historical Data Nickel

**Alamat:**

https://id.investing.com/commodities/nickel-historical-data

Data harga nikel digunakan sebagai variabel eksternal yang berkaitan dengan sektor pertambangan dan pengolahan nikel.

---

### C. Data USD/IDR

**Nama sumber:** Investing.com – USD/IDR Historical Data

**Alamat:**

https://id.investing.com/currencies/usd-idr-historical-data

Data USD/IDR digunakan sebagai variabel eksternal berupa nilai tukar.

---

## 6. Referensi Jurnal

### Referensi 1 – Pemilihan XGBoost

Suprihadi, E., Danila, N., & Ali, Z. (2025).

**"Enhancing financial product forecasting accuracy using EMD and feature selection with ensemble models."**

Journal of Open Innovation: Technology, Market, and Complexity, 11(2), 100531.

DOI:
https://doi.org/10.1016/j.joitmc.2025.100531

Penelitian ini membandingkan beberapa model ensemble, yaitu Random Forest, XGBoost, LightGBM, AdaBoost, CatBoost, Bagging, dan ExtraTrees. Hasil penelitian menunjukkan bahwa kombinasi EMD dan RFE meningkatkan performa prediksi dan **XGBoost memberikan hasil terbaik**. 

Sumber jurnal:
https://www.sciencedirect.com/science/article/pii/S2199853125000666

---

### Referensi 2 – Feature Selection pada Prediksi Saham

Gunawan, G., Andriani, W., Anandianskha, S., Murtopo, A. A., Nugroho, B. I., & Naja, N. N. P. W. (2024).

**"Optimization Selection on Deep Learning Algorithm for Stock Price Prediction in Indonesia Companies."**

Scientific Journal of Informatics, 11(1), 61–68.

DOI:
https://doi.org/10.15294/sji.v11i1.47935

Penelitian ini membahas penggunaan **input variable selection** pada prediksi harga saham perusahaan Indonesia. Penelitian tersebut menunjukkan bahwa pemilihan kombinasi variabel dapat digunakan untuk memperoleh performa prediksi yang lebih optimal.

Sumber jurnal:
https://journal.unnes.ac.id/nju/sji/article/view/47935

---

## 7. Posisi Penelitian

Penelitian terdahulu menunjukkan bahwa XGBoost dapat digunakan untuk melakukan prediksi pada data finansial dan performanya dapat ditingkatkan melalui teknik preprocessing maupun feature selection.

Penelitian ini mengambil pengembangan pada objek **INCO** dengan menggunakan kombinasi:

**Data historis INCO + Harga Nikel + USD/IDR**

Kemudian model dikembangkan melalui:

**XGBoost → Optuna → Feature Selection**

Sehingga penelitian tidak hanya menguji kemampuan XGBoost dalam melakukan prediksi, tetapi juga mengevaluasi pengaruh optimasi hyperparameter dan pemilihan fitur terhadap hasil prediksi.

---

## 8. Alur Penelitian

```text
Data Historis INCO
        +
    Harga Nikel
        +
      USD/IDR
        ↓
   Preprocessing
        ↓
 Feature Engineering
        ↓
 Pembentukan Target
      INCO t+1
        ↓
   XGBoost Dasar
        ↓
   Optimasi Optuna
        ↓
   Feature Selection
        ↓
     Evaluasi
        ↓
 MAE | RMSE | MAPE | R²
