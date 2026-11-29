# Computer Vision Project — Estimasi Kecepatan Kendaraan Berbasis Lintasan

[![Open V3 In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/perbaikan-kalibrasi-dan-evaluasi-v3/CVL_FinalProjectV3.ipynb)

Repositori Projek Akhir: **Estimasi Kecepatan Kendaraan Berbasis Lintasan Menggunakan SSD MobileNet V1, SORT, dan Kalibrasi Bidang Jalan pada Video CCTV Lalu Lintas**.

## Daftar Notebook

- **`CVL_FinalProjectV3.ipynb`** *(Direkomendasikan — Versi Perbaikan, Lintasan Panjang, & Visualisasi Lengkap K1 vs K2)*:
  - **Pemilih Titik Kalibrasi Interaktif (Kaca Pembesar 4×)** di atas frame jalan bersih tanpa kendaraan bergerak, dilengkapi panduan titik acuan jalan serta pengurutan sudut otomatis.
  - **Perbaikan Deteksi & Titik Kontak**: NMS lintas-kelas (*class-agnostic*) berbasis skor tertinggi, pengecekan batas citra aktif (*pillarbox* 4:3), serta penolakan titik kontak yang teroklusi kendaraan di depannya.
  - **Estimator Kecepatan Robust *Theil-Sen*** dengan validasi arah gerak jalan, *confidence-weighted class voting* (`Mobil`, `Bus`, `Truk`), dan metrik kualitas **IQR** per lintasan.
  - **Bagian A (Uji Ketelitian Kuantitatif & Visualisasi Video — Dataset CCTV `ForeSpeed`, `Lorex Cam 2` `1920×1080 @ 30 FPS`)**:
    - Lintasan panjang (~15–26 meter per kendaraan, durasi ~1,1–2,2 detik) dengan acuan kecepatan terverifikasi sensor laser + GPS + *speedometer* (Iuliani dkk., 2025).
    - Pemisahan *Data Pengembangan* (`T2P1–T2P4`, kalibrasi faktor skala piksel tunggal $\alpha^*$ untuk K1) dan *Data Uji Akhir* (`T2P5–T2P8`, evaluasi **MAE, Median AE, RMSE, MAPE, IQR, Rasio Perspektif, IoU Deteksi vs Acuan GT, & Cakupan**).
    - **Luaran Visual Siap-Laporan**:
      1. `visual_konsep_geometri_k1_vs_k2.png` — ilustrasi perbedaan penggaris piksel seragam **K1** vs grid perspektif **K2** beserta rektifikasi tampak atas (*Bird's-Eye View* `warpPerspective`),
      2. `video_evaluasi_forespeed_k1_vs_k2.mp4` & `rangkaian_frame_deteksi_gt_k1_k2.png` — perbandingan langsung *bounding box* Acuan GT (kuning putus-putus) vs Deteksi SSD+SORT (hijau), nilai IoU, kecepatan Asli vs K2 vs K1 di atas kotak, panel perhitungan jarak/waktu *live*, serta *mini-map Bird's-Eye View*,
      3. `profil_kecepatan_lintasan_k1_vs_k2.png` — kurva profil kecepatan sepanjang lintasan dari jauh ke dekat,
      4. `grafik_evaluasi_k1_vs_k2.png` — diagram batang per video uji, *scatter plot*, dan *boxplot* galat absolut.
  - **Bagian B (Studi Kasus Operasional Dua Arah — CCTV Tol Semarang `JPO Mrican 1`)**: penerapan pada 6 rekaman CCTV lalu lintas jalan tol dua arah dengan label K2 & K1, audit konsistensi perspektif (`grafik_audit_cctv_tol_k1_vs_k2.png`), dan ekspor paket ZIP lengkap.
- `CVL_FinalProjectV2.ipynb`: Versi sebelumnya (studi kasus CCTV dua sisi dengan kalibrasi perkiraan 100 m).
- `CVL_FinalProject.ipynb`: Prototipe awal deteksi dan pelacakan kendaraan.

## Cara Menjalankan `CVL_FinalProjectV3.ipynb` di Google Colab

1. Klik badge **Open V3 In Colab** di atas.
2. Jalankan **Sel 1** (Instalasi pustaka) satu kali sampai selesai.
3. Klik menu **Runtime > Restart session** agar OpenCV `4.11.0.86` aktif di memori.
4. Jalankan berurutan mulai dari **Sel 2** hingga selesai (Anda dapat memilih titik kalibrasi sendiri secara interaktif pada **Sel 6** untuk `ForeSpeed` dan **Sel 8** untuk `CCTV Tol Semarang`).
