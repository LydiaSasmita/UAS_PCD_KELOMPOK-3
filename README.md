# Klasifikasi Jenis Beras dengan Support Vector Machine (SVM) Berbasis Seleksi Fitur

## Deskripsi

Berisi dan memuat kode eksperimen untuk mengklasifikasikan lima varietas beras (**Arborio**, **Basmati**, **Ipsala**, **Jasmine**, dan **Karacadag**) menggunakan ekstraksi fitur bentuk (algoritma Shoelace dan morfologi kontur) serta fitur statistik warna (RGB dan HSV). Penelitian ini juga menguji seleksi fitur menggunakan **Recursive Feature Elimination (RFE)** dan membandingkan akurasi serta efisiensi waktu komputasi antara model **Support Vector Machine (SVM)** dan **K-Nearest Neighbors (KNN)**.

## Dataset

Dataset yang digunakan diambil dari Kaggle dengan total keseluruhan **75.000 data citra** yang terbagi secara seimbang ke dalam 5 jenis beras (masing-masing **15.000 citra** per folder):

- **Tautan Dataset:** [Rice Image Dataset (Kaggle)](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset)
- **Pembagian Kelas:**
  - `Arborio` (15.000 citra)
  - `Basmati` (15.000 citra)
  - `Ipsala` (15.000 citra)
  - `Jasmine` (15.000 citra)
  - `Karacadag` (15.000 citra)

## Panduan Menjalankan

1. **Unduh Dataset**  
   Unduh dataset melalui tautan Kaggle di atas, lalu ekstrak ke dalam direktori proyek dengan struktur folder per kelas (`Arborio`, `Basmati`, `Ipsala`, `Jasmine`, `Karacadag`).

2. **Install Library**  
   Pastikan seluruh pustaka Python yang diperlukan sudah terpasang:
   ```bash
   pip install opencv-python numpy pandas matplotlib seaborn tqdm scikit-learn
   ```

3. **Sesuaikan Path Folder**  
   Buka file notebook atau skrip Python, lalu ubah variabel alamat direktori (`DATASET_DIR`) agar mengarah ke lokasi folder hasil ekstrak dataset di komputermu.

4. **Jalankan Eksperimen**  
   Jalankan seluruh sel atau skrip secara berurutan mulai dari pembacaan data, preprocessing (grayscale, HSV, Otsu thresholding, morfologi), ekstraksi 17 fitur, seleksi fitur RFE, hingga pelatihan dan evaluasi model SVM serta KNN.
