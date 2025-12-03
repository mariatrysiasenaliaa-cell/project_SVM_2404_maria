# Prediksi Kelulusan Mahasiswa Menggunakan Support Vector Machine (SVM)

## Deskripsi Proyek
Proyek ini merupakan implementasi algoritma **Support Vector Machine (SVM)** untuk melakukan **klasifikasi prediksi kelulusan mahasiswa**. Dataset yang digunakan berisi berbagai atribut mahasiswa seperti IPK, jumlah SKS, umur, lama studi, status kehadiran, dan label kelulusan (Lulus / Tidak Lulus).

Proyek ini dikerjakan menggunakan **Python** dengan bantuan **Google Colab / Jupyter Notebook** sebagai media pemrograman.

---

## Studi Kasus
Studi kasus yang digunakan adalah **prediksi kelulusan mahasiswa** berdasarkan data akademik dan aktivitas mahasiswa. Tujuan utama proyek ini adalah untuk membantu memprediksi apakah seorang mahasiswa berpotensi **lulus atau tidak lulus** menggunakan model klasifikasi SVM.

---

## Dataset
- Nama File: `datakelulusanmahasiswa.csv`
- Sumber Dataset: Google Spreadsheet
- Contoh Fitur:
  - IPK
  - Total SKS
  - Umur
  - Status Kehadiran
  - Lama Studi
  - Keaktifan Organisasi
  - Nilai Mata Kuliah Tertentu
  - Label: Lulus / Tidak Lulus

---

## Tools & Library
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn (untuk visualisasi)
- Google Colab / Jupyter Notebook

---

## Langkah Pengerjaan Proyek

### 1. Setup & Loading Dataset
- Import library yang dibutuhkan
- Load dataset menggunakan pandas
- Menampilkan 5 data pertama
- Mengecek missing values

### 2. Exploratory Data Analysis (EDA)
- Statistik deskriptif (mean, std, min, max)
- Visualisasi data:
  - Histogram IPK
  - Perbandingan mahasiswa lulus dan tidak lulus
- Analisis distribusi data

### 3. Preprocessing Data
- Menangani missing value
- Encoding data kategorikal
- Feature scaling menggunakan StandardScaler
- Pembagian data train dan test dengan beberapa rasio:
  - 60:40
  - 75:25
  - 80:20
  - 90:10

### 4. Training Model SVM
- Melatih dua model:
  - SVM Linear
  - SVM Kernel RBF
- Hyperparameter tuning:
  - C = {0.1, 1, 10}
  - gamma = {‘scale’, 0.1, 1}
- Evaluasi menggunakan:
  - Confusion Matrix
  - Classification Report
  - Accuracy, Precision, Recall, F1-Score

### 5. Interpretasi Model
- Menentukan fitur yang paling berpengaruh
- Analisis hubungan IPK terhadap kelulusan
- Menarik kesimpulan dari hasil prediksi

### 6. Deployment Sederhana
- Membuat fungsi prediksi:
```python
predict_status(ipk, sks, umur, lama_studi, ...)
