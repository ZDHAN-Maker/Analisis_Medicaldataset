# Analisis Kinerja K-Nearest Neighbors pada Diagnosis Data Medis dan Interpretasi Hasil Menggunakan IBM Granite

# Project Overview
Proyek ini bertujuan untuk melakukan analisis pada dataset medis menggunakan algoritma **K-Nearest Neighbors (KNN)**.  
Latar belakang permasalahan adalah kebutuhan untuk mengklasifikasikan kondisi medis pasien berdasarkan fitur tertentu.  
Permasalahan ini relevan karena hasil klasifikasi dapat membantu dalam pengambilan keputusan medis secara cepat dan akurat.  

# Dataset Link
Saya menggambil dataset dari kaggle 
https://www.kaggle.com/datasets/fatemehmohammadinia/heart-attack-dataset-tarik-a-rashid

# Insight & Findings
Dari hasil evaluasi model KNN dengan akurasi 71%, diperoleh beberapa temuan penting:

Performa Kelas Positif (precision 0.78, recall 0.74, f1-score 0.76)
→ Model cukup baik dalam mengenali kasus positif, artinya sebagian besar pasien dengan kondisi positif berhasil diklasifikasikan dengan benar.

Performa Kelas Negatif (precision 0.61, recall 0.66, f1-score 0.64)
→ Model lebih lemah dalam mengklasifikasikan kelas negatif. Masih ada cukup banyak pasien negatif yang salah diprediksi.

Macro vs Weighted Average
→ Nilai macro avg (0.70) dan weighted avg (0.71) relatif seimbang, artinya distribusi prediksi cukup stabil meskipun ada kecenderungan model lebih optimal di kelas positif.

Insight ini menunjukkan adanya kemungkinan ketidakseimbangan data antara kelas positif dan negatif, sehingga model lebih mudah belajar dari data mayoritas.


# **AI Support Explanation**

Dalam proyek ini, selain menggunakan KNN sebagai metode klasifikasi, Saya juga digunakan **IBM Granite** melalui API **replicate.com**.  
IBM Granite berguna untuk:
- Membuat **penjelasan otomatis** dari hasil evaluasi model.  
- Menyusun insight dengan bahasa yang lebih mudah dipahami.  
- Memberikan **rekomendasi tambahan** untuk peningkatan model.

Dengan bantuan IBM Granite, hasil evaluasi KNN tidak hanya berhenti pada angka, tetapi menjadi insight yang lebih **interpretatif, aplikatif, dan bermanfaat untuk pengambilan keputusan medis**.  
Granite berperan sebagai *“AI Analyst”* yang menjembatani hasil teknis machine learning dengan kebutuhan nyata di lapangan.  

Dalam proyek ini, **IBM Granite** berperan sebagai *AI Assistant* yang membantu menganalisis serta menjelaskan hasil evaluasi model KNN secara lebih mudah dipahami. Granite tidak menggantikan perhitungan teknis, tetapi melengkapinya dengan **narasi interpretatif** sehingga hasil yang kompleks bisa disampaikan secara sederhana dan relevan, terutama di konteks medis.
