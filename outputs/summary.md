# Financial Fraud Detection - Results Summary

## Methodology
Pipeline untuk deteksi fraud laporan keuangan menggunakan NLP dengan pendekatan baseline TF-IDF dan advanced FinBERT fine-tuning. Dataset terdiri dari 7 dokumen laporan keuangan dengan fokus pada teks naratif (MD&A, opini auditor, catatan).

## Dataset
- Total dokumen: 7
- Training set: 5 dokumen
- Test set: 2 dokumen  
- Label distribution: {0: np.int64(6), 1: np.int64(1)}
- Random seed: 42

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|-----------|
| TF-IDF + LogisticRegression | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

## Interpretasi dan Keterbatasan
- Dataset kecil dapat menyebabkan overfitting dan generalisasi terbatas
- Label fraud berdasarkan asumsi/simulasi, bukan kasus fraud aktual yang terverifikasi  
- Fokus pada teks naratif, tidak menganalisis angka keuangan atau rasio finansial
- Performa model sangat bergantung pada kualitas dan distribusi label training data

## Artifacts Generated
- Dataset: `./outputs/data/dataset_final.csv`
- Models: `./outputs/models/`
- Evaluation: `./outputs/figures/` dan `./outputs/data/*_metrics.csv`
- Explainability: `./outputs/explain/`
