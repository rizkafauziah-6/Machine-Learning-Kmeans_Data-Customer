# Praktikum Machine Learning - K-Means Clustering

## Deskripsi Singkat
Repositori ini berisi dokumentasi praktikum Machine Learning mengenai implementasi algoritma **K-Means Clustering** menggunakan Python. Model ini digunakan untuk mengelompokkan data pelanggan (`Mall_Customers.csv`) berdasarkan fitur `Annual Income (k$)` dan `Spending Score (1-100)`.

## Tools & Library
* **Python 3**
* **Pandas & NumPy** (Manipulasi data)
* **Matplotlib & Seaborn** (Visualisasi data)
* **Scikit-Learn** (Pemodelan K-Means, MinMaxScaler, dan metrik evaluasi)

## Alur Kerja Program
1. **Import Dataset:** Membaca data `Mall_Customers.csv` menggunakan Pandas.
2. **Data Cleaning:** Menghapus kolom yang tidak relevan (misalnya, `CustomerID` jika tidak digunakan).
3. **Seleksi Fitur:** Memilih kolom `Annual Income (k$)` dan `Spending Score (1-100)` untuk diklusterkan.
4. **Data Scaling:** Mengubah skala data menggunakan `MinMaxScaler` agar tidak ada fitur yang mendominasi jarak (karena perbedaan satuan).
5. **Pemodelan K-Means:** Menjalankan algoritma K-Means dengan `n_clusters` yang sesuai (berdasarkan elbow method atau silhouette score).
6. **Evaluasi:** Mengukur kualitas kluster menggunakan nilai *Silhouette Score*.
7. **Visualisasi:** Menampilkan hasil kluster dan titik pusatnya (*centroid*) ke dalam grafik *scatter plot*.

## Hasil Evaluasi
* Model berhasil membagi data ke dalam kelompok-kelompok berdasarkan pola pendapatan dan skor pengeluaran.
* **Silhouette Score:** 0.4498539603795658. Nilai ini mengindikasikan seberapa baik objek dipisahkan dari kluster lain. Nilai mendekati 1 menunjukkan kluster yang baik, sementara nilai mendekati -1 menunjukkan penugasan yang salah.

> **Note:** Pada grafik plot visualisasi, sumbu X mewakili `Annual Income (k$)` dan sumbu Y mewakili `Spending Score (1-100)`.