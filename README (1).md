# 📊 Analisis Kemampuan Numerasi Siswa SMP Berdasarkan Asesmen Nasional 2025

> Proyek Akhir Mata Kuliah Data Mining — Program Studi Pendidikan Matematika, Universitas Negeri Semarang

Proyek ini menganalisis kemampuan numerasi siswa Sekolah Menengah Pertama (SMP) di Indonesia menggunakan data **Rapor Publik Asesmen Nasional (AN) 2025** dari Kementerian Pendidikan Dasar dan Menengah (Kemendikdasmen). Analisis dilakukan dengan pendekatan *data mining* yang mengombinasikan tiga teknik utama: **regresi**, **klasifikasi**, dan **klastering**, guna memahami pola kemampuan numerasi serta faktor-faktor yang memengaruhinya.

---

## 🎯 Latar Belakang & Tujuan

Numerasi merupakan salah satu indikator utama kualitas pendidikan yang diukur dalam Asesmen Nasional. Proyek ini bertujuan untuk:

1. Mengidentifikasi faktor-faktor (literasi, status sosial ekonomi, fasilitas sekolah, dll.) yang paling berpengaruh terhadap kemampuan numerasi siswa.
2. Mengklasifikasikan siswa ke dalam kategori kemampuan numerasi (Rendah, Sedang, Tinggi).
3. Mengelompokkan (klaster) siswa berdasarkan karakteristik numerasi dan literasi untuk menemukan profil-profil siswa yang khas.

## 🗂️ Dataset

| Detail | Keterangan |
|---|---|
| Sumber | Rapor Publik Asesmen Nasional 2025, Kemendikdasmen |
| Jumlah data | 522.303 siswa SMP |
| Variabel utama | `NUM` (skor numerasi), `LIT` (skor literasi), status sosial ekonomi siswa & sekolah, ketersediaan internet, jumlah komputer, jumlah perpustakaan, kualifikasi pendidik, dll. |
| Akses dataset | Karena ukuran file besar, dataset lengkap tidak disertakan di repo ini. Lihat bagian [Dataset](#-akses-dataset-lengkap) di bawah. |

## 🔍 Metodologi

Tahapan analisis dalam notebook ini mengikuti pipeline *data mining* standar:

1. **Pra-pemrosesan data** — pembersihan data kategorikal, imputasi *missing value* (median), deteksi & penghapusan duplikat, serta penanganan *outlier* dengan metode IQR.
2. **Analisis korelasi** — mengukur hubungan antar variabel terhadap skor numerasi (`NUM`).
3. **Regresi** — *Linear Regression* dan *Random Forest Regressor* untuk memprediksi skor numerasi secara kontinu.
4. **Klasifikasi** — *Decision Tree* dan *Random Forest Classifier* untuk mengelompokkan siswa ke kategori Rendah/Sedang/Tinggi.
5. **Klastering** — *K-Means* dengan evaluasi *Elbow Method* dan *Silhouette Score* untuk menemukan profil kelompok siswa.

## 📈 Hasil Utama

| Aspek | Hasil |
|---|---|
| Regresi | Variabel literasi (`LIT`) memiliki koefisien tertinggi (8.369) terhadap skor numerasi, dengan R² ≈ 0.40 |
| Klasifikasi | Akurasi model berkisar 57–58% (Decision Tree & Random Forest) |
| Klastering | K-Means dengan k = 3, *silhouette score* = 0.1522 |

*Interpretasi lebih lengkap tersedia di [artikel](./reports) dan di dalam notebook.*

## 🗃️ Struktur Repository

```
.
├── notebooks/
│   └── Analisis_Numerasi_Siswa_SMP.ipynb   # Notebook utama analisis
├── reports/
│   └── artikel_numerasi_smp.pdf            # Artikel/laporan akademik
├── docs/
│   └── slide_presentasi.pptx               # Slide presentasi
├── assets/
│   └── (gambar/visualisasi pendukung)
├── .gitignore
└── README.md
```

## 🛠️ Tools & Library

- Python 3 (Google Colab)
- `pandas`, `numpy` — manipulasi data
- `scikit-learn` — regresi, klasifikasi, klastering
- `matplotlib`, `seaborn` — visualisasi

## 🚀 Cara Menjalankan

1. Clone repository ini:
   ```bash
   git clone https://github.com/nurulmufidasalsabila-web/analisis-numerasi-siswa-smp.git
   ```
2. Buka `notebooks/Analisis_Numerasi_Siswa_SMP.ipynb` di Google Colab atau Jupyter Notebook.
3. Unduh dataset (lihat bagian di bawah) dan sesuaikan path file pada notebook.
4. Jalankan sel secara berurutan dari atas ke bawah.

## 📦 Akses Dataset Lengkap

Dataset Rapor Publik AN 2025 tidak disertakan langsung di repository ini karena ukurannya besar. Dataset dapat diunduh melalui:
- [ ] Tautan Google Drive: *(isi link di sini)*
- [ ] Sumber resmi Kemendikdasmen: *(isi link di sini)*

## 🎥 Presentasi

- 📄 Artikel lengkap: [`reports/artikel_numerasi_smp.pdf`](./reports)
- 🖼️ Slide presentasi: [`docs/slide_presentasi.pptx`](./docs)
- ▶️ Video presentasi: *(isi link YouTube/Drive di sini)*

## ✍️ Penulis

**Nurul Mufida Salsabila**
Mahasiswa Pendidikan Matematika, Universitas Negeri Semarang
Mata Kuliah Data Mining — Proyek Akhir Semester

---

*Proyek ini dibuat untuk memenuhi tugas akhir mata kuliah Data Mining dan dimaksudkan sebagai kontribusi pada riset terapan di bidang pendidikan matematika.*
