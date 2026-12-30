# Prediksi Koefisien Lift (Cl) Airfoil dengan Regresi Linear Berganda

Tugas Besar Kecerdasan Buatan, Semester Ganjil 2026/2027.

## Anggota kelompok

| Nama | NIM |
| --- | --- |
| Mohamad Alfarizi | 101032400119 |
| Muh. Aura Khaibran | 101032400141 |
| Anggi Jose Hutagalung | 101032400103 |

Model regresi linear berganda yang memprediksi koefisien lift (Cl) airfoil dari 8 koefisien CST (bentuk airfoil) dan sudut serang (AoA).

## Isi repository

| File | Isi |
| --- | --- |
| `Tubes_Regresi_Cl_Airfoil.ipynb` | Notebook utama: EDA, matriks korelasi, preprocessing, training, evaluasi, uji subset CST, validasi, prediksi, dan demo interaktif |
| `COMPILED AIRFOIL DATA.csv` | Dataset (33.705 baris), dari [kanakaero/Dataset-of-Aerodynamic-and-Geometric-Coefficients-of-Airfoils](https://github.com/kanakaero/Dataset-of-Aerodynamic-and-Geometric-Coefficients-of-Airfoils) |
| `laporan/` | Laporan final tugas besar: `Laporan Tubes AI - Kelompok 6.pdf` dan versi Word (`.docx`) |
| `perhitungan_manual/` | Hasil perhitungan manual kasus uji (pindaian tulisan tangan) |

## Cara menjalankan

1. Buka `Tubes_Regresi_Cl_Airfoil.ipynb` di [Google Colab](https://colab.research.google.com) (File > Upload notebook).
2. Pilih **Runtime > Run all**.
3. Saat diminta, unggah `COMPILED AIRFOIL DATA.csv`. Sebagai alternatif, isi variabel `GITHUB_RAW_URL` di sel tahap 3 dengan link Raw file CSV di repository ini.
4. Demo interaktif ada di bagian 9.1 dan baru bisa dipakai setelah semua sel di atasnya selesai dijalankan.

Library: pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels, scipy, ipywidgets (semuanya sudah tersedia di Google Colab).

## Reproduksibilitas

Semua proses acak memakai `random_state = 42`. Data dibagi 80:20 per geometri airfoil (`GroupShuffleSplit`), sehingga tidak ada bentuk airfoil yang muncul sekaligus di data latih dan data uji. Perbandingan dengan pembagian per baris dan per nama airfoil ada di notebook bagian 8.9.

Hasil utama: R² uji 0,9490, MAE 0,0581, RMSE 0,0903; 5-fold R² 0,9543 ± 0,0026.
