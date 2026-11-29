# Computer Vision Project — Estimasi Kecepatan Kendaraan Berbasis Lintasan

[![Open V3 In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/perbaikan-kalibrasi-dan-evaluasi-v3/CVL_FinalProjectV3.ipynb)

Repositori Projek Akhir: **Estimasi Kecepatan Kendaraan Berbasis Lintasan Menggunakan SSD MobileNet V1, SORT, dan Kalibrasi Bidang Jalan pada Video CCTV Lalu Lintas**.

## Daftar Notebook

- **`CVL_FinalProjectV3.ipynb`** *(Direkomendasikan — Evaluasi Dua Sudut Pandang Kamera, Lintasan Panjang, & Visualisasi Lengkap K1 vs K2)*:
  - **Pemilih Titik Kalibrasi Interaktif (Kaca Pembesar 4×)** di atas frame jalan bersih tanpa kendaraan bergerak, dilengkapi panduan titik acuan jalan serta pengurutan sudut otomatis.
  - **Perbaikan Deteksi, Koreksi Lensa Radial, & Titik Kontak**: koreksi kelengkungan lensa (*radial undistortion*), NMS lintas-kelas (*class-agnostic*) + *containment suppression*, pengecekan batas citra aktif (*pillarbox* 4:3), serta penolakan titik kontak teroklusi.
  - **Estimator Kecepatan Robust *Theil-Sen*** dengan validasi arah gerak jalan (mendukung jalan membujur maupun melintang), *confidence-weighted class voting* (`Mobil`, `Bus`, `Truk`), dan metrik kualitas **IQR** per lintasan.
  - **Bagian A — Uji Ketelitian Kuantitatif pada Dua Sudut Pandang Kamera Berbeda (`ForeSpeed`, 14 Video Ber-Sensor Laser + GPS)**:
    - **View 1 — Sudut Menyerong Memanjang (`Skenario T2 — Perspektif Kuat`, `Lorex Cam 2` `1920×1080 @ 30 FPS`, 8 Video: `T2P1–T2P4` Pengembangan & `T2P5–T2P8` Uji Akhir)**.
    - **View 2 — Sudut Melintang Sejajar Jalan (`Skenario T1 — Perspektif Rendah + Koreksi Lensa`, `Kasa Cam 1` `1920×1080 @ 15 FPS VFR`, 6 Video: `T1P1–T1P3` Pengembangan & `T1P4–T1P6` Uji Akhir)**.
    - **Luaran Visual Siap-Laporan**:
      1. `visual_koreksi_lensa_view2_t1.png`, `visual_konsep_geometri_view1_t2.png`, & `visual_konsep_geometri_view2_t1.png` — ilustrasi koreksi lensa radial, penggaris piksel **K1** vs grid perspektif **K2**, serta rektifikasi tampak atas (*Bird's-Eye View* `warpPerspective`) pada kedua sudut pandang kamera,
      2. `video_evaluasi_view1_menyerong_t2.mp4`, `video_evaluasi_view2_melintang_t1.mp4`, & `rangkaian_frame_duaview_gt_k1_k2.png` — perbandingan langsung *bounding box* Acuan GT (kuning putus-putus) vs Deteksi SSD+SORT (hijau), skor IoU, kecepatan Asli vs K2 vs K1 di atas kotak, panel perhitungan *live*, serta *mini-map Bird's-Eye View*,
      3. `grafik_evaluasi_duaview_k1_vs_k2.png` — perbandingan MAE K1 vs K2 lintas sudut pandang kamera, kurva bias intra-lintasan View 1, dan grafik bias antar-lajur View 2.
  - **Bagian B — Studi Kasus Operasional Dua Arah pada CCTV Tol Semarang (`JPO Mrican 1`, 6 Video)**: penerapan pada 6 rekaman CCTV lalu lintas jalan tol dua arah beserta audit konsistensi perspektif (`grafik_audit_cctv_tol_k1_vs_k2.png`) dan ekspor paket ZIP lengkap (total **20 video** diproses di seluruh notebook).
- `CVL_FinalProjectV2.ipynb`: Versi sebelumnya (studi kasus CCTV dua sisi dengan kalibrasi perkiraan 100 m).
- `CVL_FinalProject.ipynb`: Prototipe awal deteksi dan pelacakan kendaraan.

## Cara Menjalankan `CVL_FinalProjectV3.ipynb` di Google Colab

1. Klik badge **Open V3 In Colab** di atas.
2. Jalankan **Sel 1** (Instalasi pustaka) satu kali sampai selesai.
3. Klik menu **Runtime > Restart session** agar OpenCV `4.11.0.86` aktif di memori.
4. Jalankan berurutan mulai dari **Sel 2** hingga selesai (Anda dapat memilih titik kalibrasi sendiri secara interaktif pada **Sel 6** untuk View 1 & View 2 serta **Sel 8** untuk CCTV Tol Semarang).
