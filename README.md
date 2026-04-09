
# 🚍 Transjakarta Capstone Project

**Demand Analysis & Fleet Optimization Strategy**

## 📌 Overview

Proyek ini bertujuan untuk menganalisis pola penggunaan layanan **Transjakarta** berdasarkan data transaksi penumpang (tap-in/tap-out). Fokus utama adalah mengidentifikasi waktu dan koridor dengan tingkat kepadatan tertinggi untuk mendukung pengambilan keputusan operasional.

Analisis dilakukan untuk menjawab kebutuhan bisnis terkait:

> **Optimalisasi penempatan armada berdasarkan demand penumpang**

---

## 🎯 Business Problem

Bagaimana menentukan prioritas penambahan armada pada:

* Jam operasional tertentu
* Koridor tertentu
* Halte dengan volume tinggi

---

## ❓ Key Questions

1. Pada jam berapa volume penumpang paling tinggi?
2. Koridor mana yang paling sibuk?
3. Halte asal mana yang paling sering digunakan?
4. Kombinasi **jam × koridor** mana yang paling kritis?

---

## 📊 Dataset

Dataset berisi data transaksi Transjakarta, dengan informasi seperti:

* Waktu tap-in (`tapInTime`)
* Koridor
* Halte asal (tap-in stop)
* Data perjalanan penumpang

---

## ⚙️ Data Processing

Tahapan preprocessing yang dilakukan:

* Data cleaning (missing value, tipe data)
* Konversi waktu ke format datetime
* Ekstraksi fitur:

  * Jam (hour)
  * Hari
* Agregasi data untuk analisis

---

## 🔍 Exploratory Data Analysis (EDA)

Analisis yang dilakukan:

### 1. Peak Hour Analysis

Mengidentifikasi jam dengan volume transaksi tertinggi

### 2. Corridor Analysis

Menentukan koridor dengan tingkat kepadatan tertinggi

### 3. Top Boarding Stops

Mengidentifikasi halte asal paling ramai

### 4. Heatmap Analysis

Visualisasi kombinasi:

* Jam × Koridor
  untuk melihat pola kepadatan secara lebih jelas

---

## 📈 Key Insights

* Terdapat **jam sibuk utama (peak hours)** di pagi dan sore hari
* Beberapa koridor menunjukkan **konsistensi volume tinggi**
* Halte tertentu menjadi **pusat mobilitas penumpang**
* Kombinasi **jam + koridor tertentu** menjadi prioritas utama untuk intervensi operasional

---

## 💡 Business Recommendations

### 1. Penambahan Armada (High Priority)

* Fokus pada jam sibuk (peak hours)
* Koridor dengan volume tertinggi

### 2. Penyesuaian Jadwal

* Optimalkan headway (interval bus)
* Tambahkan frekuensi di jam kritis

### 3. Manajemen Halte

* Tingkatkan kapasitas di halte padat
* Optimasi flow penumpang

### 4. Monitoring Berbasis Data

* Gunakan dashboard untuk pemantauan real-time
* Evaluasi performa secara berkala

---

## 📊 Dashboard (Tableau)

Dashboard dibuat untuk:

* Monitoring peak hour
* Analisis koridor
* Visualisasi heatmap demand
* Insight interaktif untuk stakeholder

---

## 🧠 Tools & Technologies

* Python (Pandas, Matplotlib, Seaborn)
* Jupyter Notebook
* Tableau (Visualization Dashboard)

---

## 📌 Project Value

Project ini membantu:

* Meningkatkan efisiensi operasional Transjakarta
* Mengurangi kepadatan penumpang
* Meningkatkan kenyamanan pengguna
* Mendukung decision-making berbasis data

---

## 🚀 Future Improvement

* Integrasi data real-time
* Prediksi demand menggunakan machine learning
* Analisis pola berdasarkan hari (weekday vs weekend)
* Optimasi rute berbasis data

