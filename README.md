# Praktek KNN

Repo ini berisi praktik klasifikasi pada dataset Wine dari scikit-learn. Model K-Nearest Neighbors (KNN) dibandingkan dengan Decision Tree, Bagging, Random Forest, dan AdaBoost, lalu dievaluasi dengan accuracy dan F1 macro. Sebuah baseline sederhana dipakai sebagai pembanding.

## Penulis

Satria Ramadhani (20264920010) - Matana University

Mata kuliah: Pengantar Sains Data

## Tujuan Praktik

- Melatih model KNN dengan scaling fitur dan menilai hasilnya.
- Membandingkan KNN dengan model tree dan ensemble pada data yang sama.
- Memakai baseline (`DummyClassifier`) untuk memastikan model benar-benar lebih baik dari tebakan kelas terbanyak.

## Dataset

- Sumber: dataset Wine bawaan scikit-learn (`load_wine`).
- Ukuran: 178 baris dan 13 fitur (142 data latih + 36 data uji).
- Variabel target: jenis wine (klasifikasi multikelas).
- Pembagian data: `test_size=0.20`, `random_state=42`, `stratify=y`.

## Metode

| Model | Konfigurasi |
|---|---|
| Baseline | `DummyClassifier(strategy='most_frequent')` |
| KNN | `StandardScaler` + `KNeighborsClassifier(n_neighbors=5)` |
| Decision Tree | `max_depth=4`, `min_samples_leaf=3` |
| Bagging | Decision Tree (`max_depth=4`, `min_samples_leaf=3`), `n_estimators=60` |
| Random Forest | `n_estimators=120`, `max_depth=5`, `min_samples_leaf=2` |
| AdaBoost | `n_estimators=100` |

Semua model memakai `random_state=42`.

## Hasil

Evaluasi pada 36 data uji:

| Model | Accuracy | F1 (macro) |
|---|---|---|
| Baseline | 0.3889 | - |
| KNN | 0.9722 | 0.9718 |
| Decision Tree | 0.9444 | 0.9475 |
| Bagging | 1.0000 | 1.0000 |
| Random Forest | 1.0000 | 1.0000 |
| AdaBoost | 0.9167 | 0.9198 |

Catatan: data uji hanya 36 baris dan dibagi satu kali, jadi selisih kecil antar model bisa berubah jika `random_state` diganti.

## Struktur Folder

```
Praktek_KNN/
├── Praktek_KNN.ipynb
└── README.md
```

## Cara Menjalankan

1. Buka `Praktek_KNN.ipynb` di Google Colab.
2. Jika dijalankan lokal, pasang library:
   ```bash
   pip install scikit-learn pandas jupyter
   ```
3. Jalankan semua sel dari atas ke bawah. Dataset Wine sudah ada di scikit-learn, jadi tidak perlu mengunduh file apa pun.
