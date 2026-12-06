# Estimasi Kecepatan Kendaraan Berbasis Lintasan Menggunakan Deteksi Multi-Skala SSD MobileNet V1, Pelacakan SORT, dan Homografi Bidang Jalan Lintas Sudut Pandang Kamera

[![Open Final Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/main/CVL_FinalProjectV3.ipynb)
[![Laporan IEEE Access](https://img.shields.io/badge/Laporan-IEEE%20Access%20PDF-00629B?logo=ieee&logoColor=white)](./Laporan_Proyek_Estimasi_Kecepatan_IEEE_Access_Kelompok_4.pdf)
[![Video Hasil Google Drive](https://img.shields.io/badge/Video%20Hasil-Google%20Drive-34A853?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1T0aVXvmvI7fCv7cPeBhiNOp0f40CVXXb?usp=sharing)

Repositori proyek tugas akhir mata kuliah **Computer Vision Lanjut** — Program Magister Kecerdasan Artifisial, Departemen Ilmu Komputer dan Elektronika, Fakultas Matematika dan Ilmu Pengetahuan Alam, **Universitas Gadjah Mada (UGM)**.

---

## Anggota Kelompok 4

| No | Nama | NIM |
| :-: | :--- | :--- |
| 1 | **M. Irfansyah** | `26/589710/PPA/07370` |
| 2 | **Mar'iy Romizzidi Amly** | `26/589558/PPA/07365` |

---

## Tautan Penting

- **Notebook Final:** [`CVL_FinalProjectV3.ipynb`](./CVL_FinalProjectV3.ipynb) — [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/main/CVL_FinalProjectV3.ipynb)
- **Laporan Proyek (Format IEEE Access):** [`Laporan_Proyek_Estimasi_Kecepatan_IEEE_Access_Kelompok_4.pdf`](./Laporan_Proyek_Estimasi_Kecepatan_IEEE_Access_Kelompok_4.pdf)
- **Video Hasil & Dokumentasi (Google Drive):** [Buka Folder Video Hasil di Google Drive](https://drive.google.com/drive/folders/1T0aVXvmvI7fCv7cPeBhiNOp0f40CVXXb?usp=sharing)

> **Catatan Notebook Final:** Gunakan **`CVL_FinalProjectV3.ipynb`** sebagai notebook utama/final yang memuat seluruh alur eksperimen (Bagian A, Bagian B, dan Bagian C) beserta hasil eksekusi lengkap. Berkas `CVL_FinalProjectV2.ipynb` dan `CVL_FinalProject.ipynb` dipertahankan hanya sebagai arsip iterasi pengembangan sebelumnya.

---

## Ringkasan Proyek

Sistem ini mengestimasi kecepatan kendaraan secara monokular dari rekaman kamera CCTV tetap lintas sudut pandang menggunakan kombinasi:

1. **Pra-Pemrosesan Geometris & Waktu:** pembacaan *presentation timestamp* (PTS) untuk mencegah kesalahan durasi pada video *variable frame rate* (VFR), koreksi distorsi radial (*barrel undistortion*) pada kamera berlensa *wide-angle* (View 2 dan View 4), serta stabilisasi goyangan latar berbasis AKAZE + RANSAC *2D homography* pada kamera tepi jalan (View 3).
2. **Deteksi Multi-Skala & Pelacakan:** deteksi kendaraan (`Mobil`, `Bus`, `Truk`) menggunakan **SSD MobileNet V1 COCO** dengan *multi-scale crop*, *class-agnostic NMS*, dan *containment suppression*, dilanjutkan pelacakan **SORT** dengan *confidence-weighted class voting*.
3. **Kalibrasi Bidang Jalan & Estimator Kecepatan:** perbandingan **Skala Piksel Tunggal (K1)** terhadap **Homografi Bidang Jalan (K2)** berbasis empat titik acuan fisik dengan estimator median **Theil-Sen** pada titik tengah bawah *bounding box* $(c_x, y_2)$ di bidang jalan ($Z = 0$).
4. **Audit Validasi Empat Syarat & Evaluasi Titik Acuan (Bagian C):** verifikasi empat syarat kelayakan *track* (margin tepi *frame* / *pillarbox*, bebas *occlusion*, berada di dalam poligon area ukur di bawah horizon, dan jumlah sampel/pasangan Theil-Sen memadai) dengan penandaan `TIDAK_DAPAT_DINILAI` (*not evaluated*), serta pengujian terkontrol perbandingan titik bawah $(c_x, y_2)$ terhadap titik tengah *bounding box* $(c_x, c_y)$ pada $Z = h/2$.

---

## Ringkasan Hasil Utama

### 1. Bagian A — Evaluasi Kuantitatif Lintas 5 Sudut Pandang Kamera (21 *Dev* / 21 *Test* Ber-Sensor Acuan)

| View | Dataset & Sudut Pandang | MAE Test K1 (km/jam) | MAE Test K2 (km/jam) | RMSE Test K2 (km/jam) |
| :--- | :--- | :---: | :---: | :---: |
| View 1 | ForeSpeed Lorex (*oblique*, 1080p) | 14,90 | **1,81** | 2,17 |
| View 2 | ForeSpeed Kasa (melintang, 1080p) | 6,53 | **1,46** | 1,73 |
| View 3 | VS13 GoPro (koridor panjang, 1080p) | 26,18 | **9,20** | 10,65 |
| View 4 | ForeSpeed Eufy 2K (trotoar, 1296p) | 17,35 | **4,75** | 5,72 |
| View 5 | UTFPR Gantry (*overhead* 3 lajur, 1080p) | 5,82 | **2,83** | 3,31 |
| **Gabungan** | **5 Sudut Pandang (21 kendaraan *test*)** | **12,76** | **3,72** | **5,24** |

### 2. Bagian B — Pengujian Operasional 3 CCTV Jalan Raya Indonesia (93 Kendaraan Terukur)

| Lokasi | Tipe Jalan & Sudut Kamera | Terukur | Median K2 (km/jam) | Rasio Dekat/Jauh K2 |
| :--- | :--- | :---: | :---: | :---: |
| Tol Semarang (`JPO Mrican 1`) | Jalan tol, *overhead* JPO | 50 | 70,19 | 1,006 |
| Arteri Cianjur (`Lingkar Selatan`) | Arteri primer, menyerong tinggi | 38 | 17,46 | 0,905 |
| Perkotaan Yogyakarta (`Jati Kencana`) | Arteri perkotaan, median | 5 | 41,87 | 0,979 |

### 3. Bagian C — Perbandingan Titik Bawah $(c_x, y_2)$ vs Titik Tengah $(c_x, c_y)$ & Audit Validasi *Track*

| Metrik Evaluasi | Titik Bawah $(c_x, y_2)$ [$Z=0$] | Titik Tengah $(c_x, c_y)$ [$Z=h/2$] | Perubahan |
| :--- | :---: | :---: | :---: |
| MAE *Test* K2 Gabungan (Bagian A) | **3,72 km/jam** | 22,15 km/jam | `+18,44 km/jam` |
| Bias Bertanda *Test* K2 (Bagian A) | **$-1{,}68$ km/jam** | $+21{,}98$ km/jam | *Overestimation* sistematis |
| Median IQR K2 *Test* (Bagian A) | **2,97 km/jam** | 8,29 km/jam | Kestabilan memburuk |
| Cakupan Validasi 4 Syarat (Bagian A, 218 *track*) | **22,94%** (50/218) | 20,18% (44/218) | 2 kendaraan *test* gugur |
| Deviasi Invariansi Perspektif $\|r - 1{,}0\|$ (Bagian B) | **0,071** | 0,119 | Konsistensi perspektif memburuk |

---

## Struktur Repositori

```text
computer-vision-project/
├── CVL_FinalProjectV3.ipynb                                       # [FINAL] Notebook lengkap (Bagian A, B, dan C)
├── Laporan_Proyek_Estimasi_Kecepatan_IEEE_Access_Kelompok_4.pdf   # Laporan akhir proyek (format IEEE Access)
├── Proposal Kelompok - M Irfansyah and Mar`iy Romizzidi Amly.pdf  # Proposal awal proyek
├── data_cctv_indonesia/                                           # Sampel rekaman CCTV Indonesia (Bagian B)
│   ├── ID2_Jabar_LingkarSelatan_Cianjur.mp4
│   └── ID3_Jogja_Arteri_JatiKencana.mp4
├── CVL_FinalProjectV2.ipynb                                       # Arsip iterasi v2
├── CVL_FinalProject.ipynb                                         # Arsip iterasi v1
├── Laporan_Proyek_Estimasi_Kecepatan.pdf                          # Arsip draf laporan sebelumnya
└── README.md
```

---

## Panduan Eksekusi Notebook (`CVL_FinalProjectV3.ipynb`)

Notebook dirancang untuk dijalankan langsung di **Google Colab** (disarankan mengaktifkan akselerator GPU T4 atau CPU standar dengan RAM memadai).

### Langkah-Langkah Eksekusi

1. **Buka Notebook Final di Google Colab**  
   Klik tombol [![Open Final Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/main/CVL_FinalProjectV3.ipynb) atau unggah berkas `CVL_FinalProjectV3.ipynb` ke Google Colab.

2. **Sel 1 — Instalasi Pustaka**  
   Jalankan **Sel 1** untuk memasang seluruh dependensi (`opencv-python-headless`, `tensorflow`, `tensorflow-hub`, `filterpy`, `scipy`, `yt-dlp`, dll.).  
   Setelah selesai, **wajib lakukan *restart* sesi** melalui menu **`Runtime > Restart session`** agar seluruh pustaka termuat bersih.

3. **Sel 2 — Persiapan Lingkungan & Model SSD MobileNet V1**  
   Jalankan **Sel 2** untuk menghubungkan Google Drive (opsional — atur `HUBUNGKAN_GOOGLE_DRIVE = True` untuk menyimpan artefak permanen ke Drive, atau `False` jika ingin menjalankan hanya di penyimpanan sementara Colab) dan memuat model deteksi SSD MobileNet V1 COCO.

4. **Sel 3 sampai Sel 5 — Definisi Modul Inti**  
   Jalankan berurutan **Sel 3** (pra-pemrosesan geometris, deteksi SSD *multi-crop*, validasi kontak), **Sel 4** (homografi bidang jalan, ambang kecepatan kelas kendaraan, estimator Theil-Sen), dan **Sel 5** (utilitas pemilih 4 titik kalibrasi interaktif & visualisasi K1 vs K2).

5. **Sel 6 dan Sel 7 — Bagian A (Evaluasi Kuantitatif 5 Sudut Pandang Kamera)**  
   - **Sel 6:** Mengunduh sampel video ForeSpeed, VS13, dan UTFPR, menjalankan pra-pemrosesan geometris, dan menerapkan kalibrasi 4 titik (*preset* terverifikasi aktif secara *default*; opsi kalibrasi interaktif berkaca pembesar 4× juga tersedia).
   - **Sel 7:** Menjalankan deteksi, pelacakan SORT, evaluasi K1 vs K2 pada 21 kendaraan *dev* dan 21 kendaraan *test*, serta menghasilkan grafik diagnostik dan video beranotasi.

6. **Sel 8 dan Sel 9 — Bagian B (Pengujian Operasional 3 CCTV Indonesia)**  
   - **Sel 8:** Menyiapkan tiga rekaman jalan raya Indonesia (Tol Semarang, Arteri Cianjur, Perkotaan Yogyakarta) beserta kalibrasi 4 titiknya.
   - **Sel 9:** Memproses ketiga rekaman, mengklasifikasikan kecepatan (`LAMBAT`, `NORMAL`, `CEPAT`) berdasarkan jenis kendaraan dan hierarki jalan, serta menghasilkan grafik dan video hasil.

7. **Sel 10 dan Sel 11 — Bagian C (Perbandingan Titik Bawah vs Titik Tengah & Audit Validasi)**  
   - **Sel 10:** Menjalankan evaluasi ulang menggunakan titik tengah *bounding box* $(c_x, c_y)$ pada keluaran deteksi dan *track* yang identik untuk Bagian A dan Bagian B.
   - **Sel 11:** Menghasilkan tabel pembanding lengkap, audit validasi 4 syarat (`TIDAK_DAPAT_DINILAI`), dan grafik pembanding $(c_x, y_2)$ vs $(c_x, c_y)$.

> **Tips:** Jika ingin langsung meninjau seluruh video beranotasi hasil eksekusi tanpa menjalankan ulang komputasi dari awal, seluruh video hasil dapat diakses melalui [Folder Google Drive Video Hasil](https://drive.google.com/drive/folders/1T0aVXvmvI7fCv7cPeBhiNOp0f40CVXXb?usp=sharing).
