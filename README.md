# Case-Based Reasoning (CBR) Putusan Perikanan

## Deskripsi

Proyek ini merupakan implementasi metode Case-Based Reasoning (CBR) untuk pencarian dan prediksi putusan perkara tindak pidana perikanan berdasarkan dokumen putusan Mahkamah Agung Republik Indonesia.

Metode yang digunakan:

* Case Base Construction
* TF-IDF Representation
* Cosine Similarity Retrieval
* Case Solution Reuse
* Naive Bayes Classification
* Evaluation menggunakan Accuracy, Precision, Recall, dan F1-Score

Dataset terdiri dari 30 dokumen putusan pidana perikanan yang telah diproses menjadi basis kasus (case base).

---

## Struktur Folder

```text
CBR_Perikanan/
│
├── data/
│   ├── pdf/
│   ├── raw/
│   ├── processed/
│   ├── results/
│   └── eval/
│
├── notebooks/
│   ├── 01_casebase.ipynb
│   ├── 02_representation.ipynb
│   ├── 03_retrieval.ipynb
│   ├── 04_predict.ipynb
│   └── 05_evaluation.ipynb
│
├── requirements.txt
└── README.md
```

---

## Instalasi

### 1. Clone Repository

```bash
git clone <repository-url>
cd CBR_Perikanan
```

### 2. Buat Virtual Environment (Opsional)

```bash
python -m venv venv
```

Aktivasi:

Windows

```bash
venv\Scripts\activate
```

Linux / MacOS

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Library yang Digunakan

* pandas
* numpy
* scikit-learn
* matplotlib
* seaborn
* pickle

---

## Menjalankan Pipeline

### Tahap 1 - Case Base Construction

Buka notebook:

```bash
notebooks/01_casebase.ipynb
```

Output:

```text
data/processed/cases.csv
```

---

### Tahap 2 - Representation

Buka notebook:

```bash
notebooks/02_representation.ipynb
```

Proses:

* Text preprocessing
* TF-IDF Vectorization

Output:

```text
data/results/tfidf_matrix.pkl
data/results/tfidf_vectorizer.pkl
```

---

### Tahap 3 - Retrieval

Buka notebook:

```bash
notebooks/03_retrieval.ipynb
```

Proses:

* Cosine Similarity
* Similar Case Retrieval
* Naive Bayes Classification

Output:

```text
data/results/similarity_matrix.pkl
data/results/naive_bayes.pkl
data/eval/queries.json
```

---

### Tahap 4 - Predict

Buka notebook:

```bash
notebooks/04_predict.ipynb
```

Proses:

* Case Solution Reuse
* Majority Voting
* Prediksi Jenis Putusan

Output:

```text
data/results/predictions.csv
```

---

### Tahap 5 - Evaluation

Buka notebook:

```bash
notebooks/05_evaluation.ipynb
```

Proses:

* Accuracy
* Precision
* Recall
* F1-Score
* Error Analysis

Output:

```text
data/eval/retrieval_metrics.csv
data/eval/prediction_metrics.csv
```

---

## Contoh Penggunaan Retrieval

```python
retrieve_similar_cases(
    "case_001",
    top_k=5
)
```

Output:

```text
case_004
case_024
case_009
case_005
case_025
```

---

## Hasil Evaluasi

### CBR + TF-IDF

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8333 |
| Precision | 0.7298 |
| Recall    | 0.8333 |
| F1-Score  | 0.7715 |

### Naive Bayes + TF-IDF

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.6667 |
| Precision | 0.4444 |
| Recall    | 0.6667 |
| F1-Score  | 0.5333 |

---

## Error Analysis

# Error Analysis

Berdasarkan hasil evaluasi, model masih melakukan beberapa kesalahan klasifikasi pada kasus tertentu.

## Penyebab Kesalahan

### 1. Ketidakseimbangan Data (Class Imbalance)

Distribusi data menunjukkan bahwa sebagian besar putusan termasuk kategori "penjara", sedangkan kategori "denda" dan "lainnya" memiliki jumlah data yang jauh lebih sedikit.

Akibatnya model cenderung memprediksi kelas mayoritas (penjara) dan kesulitan mengenali kelas minoritas.

### 2. Kemiripan Istilah Hukum

Banyak dokumen putusan memiliki istilah hukum yang serupa seperti:

- terdakwa
- pidana
- penuntut umum
- pengadilan
- barang bukti

Meskipun jenis putusannya berbeda, representasi TF-IDF menghasilkan nilai cosine similarity yang tinggi sehingga beberapa kasus yang sebenarnya berbeda dianggap mirip.

### 3. Ukuran Dataset Terbatas

Dataset yang digunakan hanya terdiri dari 30 putusan pidana perikanan.

Jumlah data yang relatif sedikit menyebabkan representasi pengetahuan pada case base belum mampu mencakup seluruh variasi kasus yang ada.

### 4. Keterbatasan Representasi TF-IDF

TF-IDF hanya memperhatikan frekuensi kata tanpa memahami konteks kalimat.

Dua dokumen yang memiliki makna berbeda namun menggunakan kata-kata yang mirip dapat menghasilkan skor similarity yang tinggi.

## Rekomendasi Perbaikan

1. Menambah jumlah kasus pada case base.
2. Menyeimbangkan jumlah data pada setiap kategori putusan.
3. Menggunakan representasi embedding berbasis Transformer seperti IndoBERT atau Legal-BERT.
4. Menambahkan fitur penting seperti:
   - Amar Putusan
   - Pasal yang dilanggar
   - Jenis tindak pidana
5. Menggunakan metode retrieval berbasis semantic similarity.

---

## Author

Sherlin Wulandari - 202310370311147
Annisa Qurrata A'yun - 202310370311113

Penalaran Komputer A
Program Studi Informatika
Universitas Muhammadiyah Malang