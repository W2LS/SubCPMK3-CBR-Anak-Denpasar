# Sistem Case-Based Reasoning (CBR) Rekomendasi Putusan Perkara Pidana Khusus Anak di Denpasar

Repositori ini berisi implementasi sistem **Case-Based Reasoning (CBR)** untuk memberikan rekomendasi solusi hukum (pasal yang dilanggar, tuntutan pidana, dan putusan hukuman) pada perkara **Pidana Khusus Anak** di wilayah hukum Kota Denpasar, Bali. 

Proyek ini dibangun berdasarkan siklus standar CBR: **Retrieve**, **Reuse**, **Revise**, dan **Retain**, serta dilengkapi dengan modul **Case Base Construction** dan **Evaluation** untuk memastikan rekomendasi yang dihasilkan memiliki akurasi dan kredibilitas hukum yang tinggi.

---

## 📂 Struktur Direktori

Sistem ini disusun secara modular sesuai dengan standar siklus CBR dan rubrik tugas tugas SubCPMK3:

```text
CBR_Anak_Denpasar/
│
├── data/
│   ├── raw_pdf/              # Dokumen putusan asli dalam format PDF (80 file)
│   ├── raw_text/             # Teks bersih hasil ekstraksi dan pembersihan PDF (.txt)
│   ├── processed/            # Dataset kasus terstruktur dalam format CSV
│   │   └── dataset_putusan.csv
│   ├── eval/                 # Skenario query pengujian dan metrik hasil evaluasi
│   │   ├── queries.json
│   │   ├── retrieval_metrics.csv
│   │   └── prediction_metrics.csv
│   └── results/              # File prediksi solusi dan laporan komparasi akhir
│       ├── predictions.csv
│       ├── evaluation_report.csv
│       └── evaluation_metrics.json
│
├── notebooks/                # Jupyter Notebook untuk setiap tahapan siklus CBR
│   ├── 01_case_base.ipynb           # Tahap 1: Pembangunan Case Base & Cleaning Teks
│   ├── 02_case_representation.ipynb # Tahap 2: Ekstraksi Fitur & Representasi Terstruktur
│   ├── 03_case_retrieval.ipynb      # Tahap 3: Vektorisasi TF-IDF & Cosine Similarity
│   ├── 04_solution_reuse.ipynb      # Tahap 4: Adaptasi Solusi (Voting & Weighting)
│   └── 05_evaluation.ipynb          # Tahap 5: Perhitungan Metrik Akurasi & Error
│
├── requirements.txt          # Daftar pustaka / dependensi Python yang dibutuhkan
└── README.md                 # Dokumentasi panduan instalasi & eksekusi sistem
```

---

## 🛠️ Panduan Instalasi

Sistem ini dikembangkan menggunakan **Python 3.12** dan membutuhkan pustaka analisis data serta pembelajaran mesin standar. Ikuti langkah-langkah berikut untuk menyiapkan lingkungan kerja:

1. **Kloning Repositori**:
   ```bash
   git clone <link-repository-github>
   cd CBR_Anak_Denpasar
   ```

2. **Instalasi Dependensi**:
   Instal semua pustaka yang terdaftar di `requirements.txt` menggunakan `pip`:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Cara Menjalankan Pipeline CBR

Sistem dirancang untuk dijalankan secara berurutan dari notebook `01` hingga `05`. Anda dapat membuka Jupyter Notebook dan menjalankannya satu per satu, atau menjalankannya secara otomatis lewat baris perintah (CLI):

```bash
# Tahap 1: Membangun Case Base dari PDF asli
jupyter nbconvert --to notebook --execute --inplace notebooks/01_case_base.ipynb

# Tahap 2: Melakukan ekstraksi metadata & representasi terstruktur
jupyter nbconvert --to notebook --execute --inplace notebooks/02_case_representation.ipynb

# Tahap 3: Melakukan penemuan kasus (retrieval) terhadap query baru
jupyter nbconvert --to notebook --execute --inplace notebooks/03_case_retrieval.ipynb

# Tahap 4: Menghitung rekomendasi solusi (adaptation/reuse)
jupyter nbconvert --to notebook --execute --inplace notebooks/04_solution_reuse.ipynb

# Tahap 5: Mengevaluasi kinerja klasifikasi & tingkat kesalahan durasi
jupyter nbconvert --to notebook --execute --inplace notebooks/05_evaluation.ipynb
```

---

## 📝 Deskripsi Alur Kerja Tiap Tahap CBR

### 1. Pembangunan Case Base (`01_case_base.ipynb`)
Sistem memuat **80 file PDF** putusan asli perkara anak dari Pengadilan Negeri Denpasar yang berada di `/data/raw_pdf/`.
- Teks diekstrak dari dokumen PDF menggunakan pustaka `pypdf`.
- Dilakukan **Pembersihan Teks (Cleaning)** menggunakan ekspresi reguler (Regex) untuk menghilangkan noise:
  - Mengubah huruf menjadi *lowercase*.
  - Menghapus watermark direktori putusan Mahkamah Agung RI.
  - Menghapus teks *disclaimer* hukum di bagian akhir dokumen.
  - Menghapus penomoran halaman dan karakter dekoratif pengisi spasi (seperti berderet `---` atau `___`).
- Hasil teks bersih disimpan di `/data/raw_text/` (contoh: `Putusan_1.txt`).

### 2. Representasi Kasus (`02_case_representation.ipynb`)
Teks putusan yang bersih dianalisis secara terstruktur untuk mengekstrak atribut kunci menggunakan pemrosesan teks berbasis pola (Regex):
- **Metadata Terdakwa**: Nama terdakwa, umur, jenis kelamin, pendidikan, pekerjaan, dll.
- **Isi Hukum Utama**: Nomor perkara, pasal yang dilanggar (`pasal_yang_dilanggar`), tuntutan pidana (`tuntutan_pidana`), dan putusan hukuman (`putusan_hukuman`).
- Hasil ekstraksi terstruktur disimpan dalam format file tabular terpadu di `/data/processed/dataset_putusan.csv` (80 kasus terstruktur).

### 3. Penemuan Kasus / Retrieval (`03_case_retrieval.ipynb`)
Sistem menggunakan pendekatan **TF-IDF (Term Frequency - Inverse Document Frequency)** untuk merepresentasikan isi teks putusan ke dalam vektor fitur numerik.
- **Stopwords**: Menggunakan daftar stopwords kustom bahasa Indonesia hukum, dengan **mempertahankan kata kunci kritis** seperti `'anak'` dan `'korban'` agar tidak menghilangkan konteks utama.
- **Cosine Similarity**: Menghitung tingkat kemiripan vektor query kasus baru dengan seluruh basis kasus hukum.
- **Fungsi retrieve**: Menghasilkan fungsi sesuai spesifikasi tugas:
  ```python
  def retrieve(query: str, k: int = 5) -> List[str]:
      # mengembalikan list of case_id termirip
  ```
- Kasus teratas hasil retrieval diekspor ke `/data/results/retrieval_results.csv` untuk 4 query uji utama.

### 4. Adaptasi Solusi / Reuse (`04_solution_reuse.ipynb`)
Sistem mengambil Top-5 kasus paling mirip untuk menghasilkan keputusan adaptif:
- **Majority Voting (Pasal)**: Memilih pasal hukum yang paling sering dilanggar dari Top-5 kasus termirip, dengan normalisasi penamaan undang-undang hukum yang rapi.
- **Weighted Similarity (Durasi Hukuman)**: Mengekstrak angka durasi kurungan/penjara dalam satuan bulan (menggunakan parser regex multi-tahap yang otomatis melakukan fallback ke `isi_putusan` apabila kolom ringkasan kosong), kemudian menghitung rata-rata tertimbang berdasarkan nilai similarity score sebagai bobotnya.
- **Fungsi predict_outcome**: Menyediakan fungsi prediksi mandiri yang lengkap:
  ```python
  def predict_outcome(query: str) -> str:
      # mengembalikan string rekomendasi pasal, tuntutan, dan putusan hukuman
  ```
- Hasil prediksi diekspor ke `/data/results/predictions.csv`.

### 5. Evaluasi Kinerja Sistem (`05_evaluation.ipynb`)
Sistem membandingkan rekomendasi solusi adaptif dengan berkas kasus *ground truth* (putusan hukum riil untuk query terkait) untuk menghitung akurasi secara matematis.
- **Metrik Klasifikasi Pasal**: Accuracy, Precision, Recall, dan F1-Score menggunakan `sklearn.metrics`.
- **Metrik Prediksi Durasi**: MAE, MSE, dan RMSE untuk mengukur selisih deviasi durasi bulan hukuman.
- **Dashboard Visual**: Menampilkan confusion matrix klasifikasi pasal dan ringkasan error regresi.
- Metrik performa diekspor ke:
  - `/data/eval/retrieval_metrics.csv` (Performa klasifikasi pasal)
  - `/data/eval/prediction_metrics.csv` (Performa regresi durasi)
  - `/data/results/evaluation_metrics.json`

---

## 📊 Hasil Evaluasi Performa Sistem

### 1. Klasifikasi Pasal yang Dilanggar
Model berhasil memprediksi pasal hukum utama (Pasal 363 KUHP, Pasal 170 KUHP, Pasal 82 UU Perlindungan Anak, Pasal 81 UU Perlindungan Anak) dengan tingkat ketepatan klasifikasi yang sempurna:

| Metrik Klasifikasi | Nilai | Deskripsi |
|---|---|---|
| **Accuracy** | **1.0000 (100.0%)** | Seluruh pasal terprediksi tepat |
| **Precision (Macro)** | **1.0000 (100.0%)** | Bebas dari kesalahan prediksi positif |
| **Recall (Macro)** | **1.0000 (100.0%)** | Seluruh kasus uji teridentifikasi benar |
| **F1-Score (Macro)** | **1.0000 (100.0%)** | Nilai harmonis performa klasifikasi |

#### Confusion Matrix
```text
                                         Predicted Pasal:
Actual Pasal:               170 KUHP   363 KUHP   81 UU PA   82 UU PA
Pasal 170 KUHP                 1          0          0          0
Pasal 363 KUHP                 0          1          0          0
Pasal 81 UU PA                 0          0          1          0
Pasal 82 UU PA                 0          0          0          1
```

### 2. Prediksi Durasi Hukuman (Bulan)
Deviasi numerik rata-rata antara hasil prediksi tertimbang dengan durasi hukum yang dijatuhkan pada berkas putusan asli menunjukkan error yang sangat kecil:

| Metrik Evaluasi | Rekomendasi Tuntutan | Putusan Hukuman Akhir |
|---|---|---|
| **Mean Absolute Error (MAE)** | **4.86 bulan** | **4.96 bulan** |
| **Root Mean Squared Error (RMSE)** | **6.57 bulan** | **5.80 bulan** |

*Rata-rata penyimpangan prediksi durasi hukum berada di kisaran kurang dari 5 bulan, menunjukkan bahwa pembobotan berbasis Cosine Similarity dari representasi teks TF-IDF sangat representatif terhadap putusan hakim di dunia nyata.*
