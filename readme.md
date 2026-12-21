# Angka harapan hidup di 183 negara pada 2015

**Tugas Besar Statistika Industri (BBK2GAB3) · Kelompok 1 · Kelas 25-02**  
S1 Sistem Informasi, Fakultas Rekayasa Industri, Telkom University

[![Buka di Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dex-toxicabyss/tubes-statin-kel1/blob/main/25-02_Kelompok%201%20Tugas%20Besar%20Statistika%20Industri.ipynb)
[Laporan dan kode di GitHub](./25-02_Kelompok%201%20Tugas%20Besar%20Statistika%20Industri.ipynb) · [Data mentah (CSV)](./Life%20Expectancy%20Data.csv) · [Sumber data di Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

Bagaimana angka harapan hidup berbeda antara negara maju dan berkembang? Seberapa kuat hubungannya dengan lama pendidikan, kematian dewasa, dan PDB per kapita? Kami menggunakan data *Life Expectancy (WHO)* tahun 2015 untuk menjawab kedua pertanyaan ini.

## Temuan utama

Rata-rata angka harapan hidup di 183 negara mencapai **71,62 tahun**. Setiap negara memiliki bobot yang sama, berapa pun jumlah penduduknya. Berdasarkan klasifikasi dalam dataset, rata-rata kedua kelompok terpaut **11,02 tahun**.

| Status negara | Jumlah negara | Rata-rata harapan hidup | Jumlah dalam sampel |
| --- | ---: | ---: | ---: |
| Maju (`Developed`) | 32 | 80,71 tahun | 22 |
| Berkembang (`Developing`) | 151 | 69,69 tahun | 104 |
| **Keseluruhan** | **183** | **71,62 tahun** | **126** |

Dalam sampel 126 negara, lama pendidikan berkorelasi positif dengan angka harapan hidup (**r = 0,7703**). Model regresi memprediksi angka harapan hidup **69,52 tahun** untuk negara dengan lama pendidikan 12 tahun. Data satu tahun ini menunjukkan hubungan antarnegara dan tidak membuktikan sebab-akibat.

## Cara menjalankan analisis

### Google Colab

1. [Buka notebook di Colab](https://colab.research.google.com/github/Dex-toxicabyss/tubes-statin-kel1/blob/main/25-02_Kelompok%201%20Tugas%20Besar%20Statistika%20Industri.ipynb).
2. Pilih **Runtime → Run all**. Jalankan sel secara berurutan karena tiap bab memakai hasil bab sebelumnya.
3. Untuk menyimpan hasil pengolahan, unduh `Life_Expectancy_2015_Transformed.csv` dari panel **Files** sebelum sesi berakhir.

### Jupyter Notebook di komputer lokal

Siapkan Git dan Python 3. Jalankan perintah berikut di terminal, sebaiknya dalam lingkungan virtual yang sudah aktif.

```bash
git clone https://github.com/Dex-toxicabyss/tubes-statin-kel1.git
cd tubes-statin-kel1
python -m pip install notebook pandas numpy scipy statsmodels matplotlib seaborn
python -m notebook "25-02_Kelompok 1 Tugas Besar Statistika Industri.ipynb"
```

Jalankan semua sel dari awal. Notebook membaca CSV dari GitHub terlebih dahulu. Jika pembacaan gagal karena `OSError`, notebook mencari `Life Expectancy Data.csv` di direktori kerja.

**Cek hasil Bab III.** File `Life_Expectancy_2015_Transformed.csv` yang dihasilkan memuat 183 baris dan 10 kolom tanpa nilai kosong. File ini berisi seluruh populasi tahun 2015. Notebook baru menarik sampel pada Bab IV.

## Data dan metode

### Bab II–III · Pembersihan dan eksplorasi

Setelah menyaring `Year == 2015`, kami memperoleh 183 baris tanpa duplikat. Kolom `Country` mengidentifikasi negara dan `Status` menentukan kelompoknya. Kami mengisi 29 nilai kosong pada `GDP` dan 10 pada `Schooling` dengan rata-rata masing-masing variabel.

| Variabel numerik | Rata-rata | Median | Simpangan baku populasi | Pencilan IQR |
| --- | ---: | ---: | ---: | ---: |
| `Life_expectancy` (tahun) | 71,62 | 73,90 | 8,10 | 0 |
| `Adult_Mortality` (per 1.000 penduduk) | 152,86 | 138,00 | 97,29 | 1 |
| `GDP` (USD per kapita) | 7.185,33 | 4.132,76 | 10.695,81 | 16 |
| `Schooling` (tahun) | 12,93 | 12,93 | 2,82 | 3 |

Kami mempertahankan semua pencilan yang terdeteksi dengan aturan 1,5 × IQR. Untuk menilai normalitas, kami menggunakan uji Shapiro–Wilk dan grafik Q–Q pada taraf signifikansi 5%.

| Variabel | Transformasi | Nilai p akhir | Keputusan uji normalitas |
| --- | --- | ---: | --- |
| `Life_expectancy` | Pangkat tiga | 0,0112 | Tolak H₀ |
| `Adult_Mortality` | Akar kuadrat | 0,4135 | Gagal menolak H₀ |
| `GDP` | Logaritma basis 10 | 0,000091 | Tolak H₀ |
| `Schooling` | Tanpa transformasi | 0,3611 | Gagal menolak H₀ |

Ketiga kolom hasil transformasi disimpan bersama tujuh kolom awal. Regresi memakai skala asli agar koefisiennya dapat dibaca dalam tahun.

### Bab IV–V · Pengambilan sampel dan uji hipotesis

Rumus Slovin dengan batas kesalahan 5% menghasilkan ukuran sampel 125,557 yang dibulatkan ke atas menjadi 126 negara. Kami mengambil sampel acak secara proporsional dari setiap kelompok `Status` dengan `random_state=42`.

- **Uji Z satu sampel dua sisi.** Rata-rata sampel sebesar 71,55 tahun. Pada taraf 5%, selisih dari rata-rata populasi 71,62 tahun tidak signifikan (Z = −0,0960, p = 0,9235). Perhitungan ini mengikuti rumus dasar modul tanpa koreksi desain berstrata.
- **Uji chi-square independensi.** Status negara berkaitan dengan kategori harapan hidup (χ² = 22,8097, df = 1, p ≈ 0,00000179). Batas kategori tinggi adalah median populasi, yaitu **73,90 tahun atau lebih**.

| Kelompok dalam sampel | Di bawah median | Sama dengan atau di atas median | Total |
| --- | ---: | ---: | ---: |
| Maju | 1 | 21 | 22 |
| Berkembang | 63 | 41 | 104 |
| **Total** | **64** | **62** | **126** |

### Bab VI · Korelasi dan regresi linear sederhana

Dalam sampel, korelasi Pearson dengan angka harapan hidup paling kuat untuk kematian dewasa (r = −0,7748), disusul lama pendidikan (r = 0,7703) dan PDB per kapita (r = 0,4634).

Model dengan satu prediktor, lama pendidikan, menghasilkan persamaan berikut.

**Prediksi harapan hidup (tahun) = 42,9519 + 2,2143 × lama pendidikan (tahun)**

Setiap tambahan satu tahun pendidikan berkaitan dengan kenaikan prediksi harapan hidup sebesar 2,21 tahun. Model menjelaskan **59,34%** variasi angka harapan hidup dalam sampel.

> **Batas interpretasi**  
> Pengisian nilai kosong dengan rata-rata dapat mengurangi variasi data dan memengaruhi korelasi. Residual regresi menyimpang dari distribusi normal menurut uji Shapiro–Wilk (p = 0,00397). Akurasi prediksi di luar sampel belum diuji.

## Tim Kelompok 1

| Anggota | NIM | Subbab | Tanggung jawab |
| --- | --- | --- | --- |
| Raffata Izacky Yuarga Aletama | 102042500123 | 2.4, 3.5 | Visualisasi data, uji ulang normalitas dan grafik Q–Q |
| Muhammad Dyandra Putra | 102042500152 | 2.1, 3.2, 5.2 | Pengumpulan dan pembersihan data, uji Shapiro–Wilk dan chi-square |
| Muhammad Abyan Setiabudi | 102042500062 | 2.2, 3.1, 6.2 | Statistika deskriptif, hipotesis normalitas dan regresi linear |
| Dustin Alea Maisan | 102042500095 | 3.4, 4.1 | Transformasi data dan pengambilan sampel berstrata |
| Elang Reyfan Bagaskara | 102042500204 | 2.4, 3.3, 6.1 | Visualisasi, peta panas korelasi, grafik Q–Q awal dan korelasi Pearson |
| Nailah Farah Ramadhani | 102042500215 | 2.3, 3.6, 5.1 | Deteksi pencilan, ekspor data dan uji Z satu sampel |

## Referensi

- [Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) · Kaggle
- [Exploratory Data Analysis – Life Expectancy WHO Dataset](https://rpubs.com/chaidaraji/eda-life-expectancy) · C. Aji (2022)
- [Life Expectancy Statistical Analysis (WHO)](https://rstudio-pubs-static.s3.amazonaws.com/920150_6696a808906844cb98fc53a6c31d6999.html) · N. G. Kar (2022)
- Modul Statistika Industri BBK2GAB3 · *Sampling Techniques*, *Pengujian Hipotesis*, *Pengujian Chi-Square* dan *Regression Analysis*. Rincian slide tersedia di Bab VII notebook.
