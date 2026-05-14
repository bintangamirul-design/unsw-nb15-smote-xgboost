# Network Intrusion Detection Using SMOTE + XGBoost on UNSW-NB15

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

This project implements a **Network Intrusion Detection System (NIDS)** using machine learning on the UNSW-NB15 dataset. The dataset contains modern network traffic features with both normal and attack records across 9 attack categories.

**Key challenge:** Severe class imbalance (normal traffic >> attack traffic)  
**Solution:** SMOTE (Synthetic Minority Over-sampling Technique) + XGBoost ensemble classifier

## Results

| Metric | Score |
|--------|-------|
| Accuracy | - |
| Precision | - |
| Recall | - |
| F1-Score | - |
| AUC-ROC | - |

> Results will be updated after full training run.

## Dataset

**UNSW-NB15** — Created by the Australian Centre for Cyber Security (ACCS)
- 2,540,044 records
- 49 features
- 9 attack categories: Fuzzers, Analysis, Backdoors, DoS, Exploits, Generic, Reconnaissance, Shellcode, Worms

Download: [UNSW-NB15 Official Page](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

## Project Structure

```
unsw-nb15-smote-xgboost/
├── notebooks/
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_smote_balancing.ipynb
│   └── 04_xgboost_training.ipynb
├── src/
│   ├── preprocessing.py
│   ├── balancing.py
│   └── model.py
├── data/
│   ├── raw/          # original dataset (not uploaded - too large)
│   └── processed/    # cleaned & balanced data
├── results/
│   └── figures/      # confusion matrix, ROC curve, etc.
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/Begkoze/unsw-nb15-smote-xgboost.git
cd unsw-nb15-smote-xgboost
pip install -r requirements.txt
```

## Usage

```python
# Run preprocessing
python src/preprocessing.py

# Apply SMOTE balancing
python src/balancing.py

# Train XGBoost model
python src/model.py
```

## Methodology

1. **Exploratory Data Analysis** — understand feature distributions and class imbalance
2. **Preprocessing** — handle missing values, encode categoricals, normalize features
3. **SMOTE** — oversample minority attack classes to balance training data
4. **XGBoost** — gradient boosting classifier with hyperparameter tuning
5. **Evaluation** — confusion matrix, classification report, ROC-AUC

## Author

**Bintang Amirul Gusni, S.Kom**  
ML Engineer & Full-Stack Developer  
📧 bintangamirul@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/bintang-amirul) | [GitHub](https://github.com/Begkoze)

## License

MIT License — feel free to use and modify with attribution.
