# Estimasi Kecepatan Kendaraan Monokular Berbasis Lintasan Lintas Sudut Pandang Kamera

[![Open V3 In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romizzidiamly/computer-vision-project/blob/perbaikan-kalibrasi-dan-evaluasi-v3/CVL_FinalProjectV3.ipynb)

Repositori ini menyajikan implementasi dan evaluasi komprehensif estimasi kecepatan kendaraan monokular berbasis lintasan (*trajectory-based monocular vehicle speed estimation*) menggunakan deteksi multi-skala **SSD MobileNet V1 COCO**, pelacakan multi-objek **SORT**, serta pemetaan metrik **Homografi Bidang Jalan**.

## Struktur & Ruang Lingkup `CVL_FinalProjectV3.ipynb`

1. **Kerangka Deteksi, Pelacakan, dan Pra-Pemrosesan Geometris Adaptif**
   - **Deteksi Multi-Skala & *Containment Suppression***: pemotongan citra bertingkat (*multi-crop*) untuk menjaga keterdeteksian kendaraan sejak koridor jauh di dekat horizon hingga latar depan, disertai *class-agnostic NMS* dan penekanan kotak bagian (*sub-box*) pada kendaraan besar.
   - **Pelacakan SORT & *Confidence-Weighted Class Voting***: stabilisasi kelas `Mobil`, `Bus`, dan `Truk` sepanjang umur lintasan beserta penolakan titik kontak roda-jalan yang menyentuh batas citra aktif (*pillarbox*) atau teroklusi objek latar depan.
   - **Kompensasi Optik & Orientasi Kamera**: koreksi distorsi radial (*barrel undistortion*) pada kamera berlensa lebar, registrasi homografi rotasi latar $H_{\text{rot}} = K R K^{-1}$ berbasis fitur AKAZE+RANSAC pada kamera tepi jalan ber-tripod, serta kanvas pemilihan empat titik kalibrasi interaktif berkaca pembesar 4×.
   - **Estimator Kemiringan Median *Theil-Sen***: membandingkan **Skala Piksel Tunggal (K1)** dan **Homografi Bidang Jalan (K2)** pada lintasan titik kontak yang identik, dilengkapi diagnostik sebaran antar-kuartil (**IQR**) dan rasio kecepatan segmen dekat terhadap segmen jauh ($R_{\text{dekat/jauh}}$).

2. **Bagian A — Evaluasi Ketelitian Kuantitatif pada Lima Sudut Pandang Kamera Berlintasan Panjang**
   - **View 1 (`ForeSpeed Lorex Cam 2`)**: sudut menyerong tinggi sisi kiri jalan (`1920×1080 @ 30 FPS`, 8 video ber-sensor Laser + GPS).
   - **View 2 (`ForeSpeed Kasa Cam 1`)**: sudut melintang tegak lurus samping jalan dengan koreksi distorsi lensa radial (`1920×1080 @ 15 FPS`, 6 video ber-sensor Laser + GPS).
   - **View 3 (`VS13 GoPro Hero5`)**: sudut rendah sejajar mata di tepi jalan raya lurus dengan **lintasan sangat panjang (29–64 meter, durasi lacak hingga 4,9 detik / 148 frame per kendaraan)** pada rentang kecepatan **30–81 km/jam** (`1920×1080 @ 30 FPS`, 6 video ber-acuan *Cruise Control* & sensor optik).
   - **View 4 (`ForeSpeed Eufy Cam 1 2K`)**: sudut trotoar sisi kanan beresolusi 2K menghadap koridor panjang ke arah persimpangan (`2304×1296 @ 15 FPS`, 8 video ber-sensor Laser + GPS), dikalibrasi pada segiempat 2 lajur × 3 petak beton (7,315 m × 12,726 m) dari ukuran lapangan Gambar 2b paper ForeSpeed.
   - **View 5 (`UTFPR Gantry subset01`)**: sudut tampak atas tinggi (*overhead gantry*) tiga lajur jalan arteri dalam aliran kontinu ~960 frame (`1920×1080 @ 30,15 FPS`, 16 kendaraan terukur ber-sensor *Inductive Loop* Radar).

3. **Bagian B — Analisis Operasional pada Tiga Sudut Pandang Jalan Raya di Indonesia & Kategorisasi Spesifik Jenis Kendaraan**
   - **Tiga Lokasi dengan Geometri Berbeda**:
     1. *Jalan Tol Semarang (`JPO Mrican 1`, Jawa Tengah — 1 Video)*: kamera *overhead* jembatan penyeberangan simetris dua jalur jalan bebas hambatan.
     2. *Jalan Nasional Lingkar Selatan (`Cianjur`, Jawa Barat — 1 Video)*: kamera menyerong tinggi pada jalan arteri primer antar-kota dengan lalu lintas campuran `Mobil` dan `Truk`.
     3. *Koridor Arteri Perkotaan Jati Kencana (`D.I. Yogyakarta` — 1 Video)*: kamera median arteri perkotaan dua arah dengan arus campuran `Mobil` dan `Bus`.
   - **Ambang Kecepatan Spesifik Kelas Kendaraan & Hierarki Jalan**: klasifikasi `LAMBAT`, `NORMAL`, dan `CEPAT` dibedakan menurut kombinasi jenis kendaraan (`Mobil`, `Bus`, `Truk`) dan fungsi jalan (`tol`, `arteri`, `perkotaan`) sesuai karakteristik jarak pengereman kendaraan berat dan regulasi batas kecepatan operasional di Indonesia.

## Daftar Berkas Utama

- `CVL_FinalProjectV3.ipynb`: Notebook utama evaluasi multi-sudut pandang kamera berlintasan panjang (5 *view* kuantitatif ber-sensor acuan + 3 *view* operasional jalan raya Indonesia).
- `data_cctv_indonesia/`: Sampel video lalu lintas jalan arteri antar-kota dan perkotaan di Indonesia (`ID2_Jabar_LingkarSelatan_Cianjur.mp4` dan `ID3_Jogja_Arteri_JatiKencana.mp4`).
- `CVL_FinalProjectV2.ipynb` & `CVL_FinalProject.ipynb`: Iterasi pengembangan terdahulu yang dipertahankan sebagai arsip riwayat eksperimen.

## Panduan Eksekusi di Google Colab

1. Buka `CVL_FinalProjectV3.ipynb` di Google Colab melalui lencana **Open V3 In Colab** di atas.
2. Jalankan **Sel 1** untuk memasang dependensi terukur, kemudian pilih menu **Runtime > Restart session**.
3. Jalankan berurutan mulai dari **Sel 2** hingga **Sel 9** (opsi pemilihan empat titik kalibrasi interaktif tersedia pada **Sel 6** dan **Sel 8**).
