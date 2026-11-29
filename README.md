# Computer Vision Project — Estimasi Kecepatan Kendaraan Berbasis Lintasan

[![Open V3 In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/perbaikan-kalibrasi-dan-evaluasi-v3/CVL_FinalProjectV3.ipynb)

Repositori Projek Akhir: **Estimasi Kecepatan Kendaraan Berbasis Lintasan Menggunakan SSD MobileNet V1, SORT, dan Kalibrasi Bidang Jalan pada Video CCTV Lalu Lintas**.

## Daftar Notebook

- **`CVL_FinalProjectV3.ipynb`** *(Direkomendasikan — Versi Perbaikan & Evaluasi Lengkap K1 vs K2)*:
  - **Pemilih Titik Kalibrasi Interaktif (Kaca Pembesar 4×)** di atas frame jalan bersih tanpa kendaraan bergerak, dilengkapi panduan marka jalan yang harus diklik serta pengurutan sudut otomatis.
  - **Perbaikan Deteksi & Titik Kontak**: NMS lintas-kelas (*class-agnostic*) berbasis skor tertinggi, pengecekan batas citra aktif (*pillarbox* 4:3), serta penolakan titik kontak yang teroklusi kendaraan di depannya.
  - **Estimator Kecepatan Robust *Theil-Sen*** dengan validasi arah gerak jalan, *confidence-weighted class voting* (`Mobil`, `Bus`, `Truk`), dan metrik kualitas **IQR** per lintasan.
  - **Bagian A (Uji Ketelitian Kuantitatif — `UTFPR subset01`)**: pemisahan *Data Pengembangan* (`video01`, penentuan faktor skala piksel tunggal $\alpha^*$) dan *Data Uji* (`video02`, evaluasi **MAE, Median AE, RMSE, MAPE, IQR, Rasio Perspektif, & Cakupan** antara **K1 vs K2** terhadap kecepatan acuan sensor jalan pada `30.15 FPS`).
  - **Bagian B (Studi Kasus Operasional Dua Arah — CCTV Tol Semarang `JPO Mrican 1`)**: penerapan pada 6 rekaman CCTV lalu lintas jalan tol dua arah beserta audit konsistensi perspektif K1 vs K2 dan ekspor video/CSV.
- `CVL_FinalProjectV2.ipynb`: Versi sebelumnya (studi kasus CCTV dua sisi dengan kalibrasi perkiraan 100 m).
- `CVL_FinalProject.ipynb`: Prototipe awal deteksi dan pelacakan kendaraan.

## Cara Menjalankan `CVL_FinalProjectV3.ipynb` di Google Colab

1. Klik badge **Open V3 In Colab** di atas.
2. Jalankan **Sel 1** (Instalasi pustaka) satu kali sampai selesai.
3. Klik menu **Runtime > Restart session** agar OpenCV `4.11.0.86` aktif di memori.
4. Jalankan berurutan mulai dari **Sel 2** hingga selesai (Anda dapat mencentang/mengubah opsi kalibrasi titik sendiri pada form parameter di Sel 6 dan Sel 8).
