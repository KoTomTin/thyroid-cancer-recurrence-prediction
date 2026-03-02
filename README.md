# Thyroid Cancer Recurrence Prediction
### Comparative Analysis of SVM and MLP

**Author:** Kaung Khant Tin
**Program:** MSc Data Science — Neural Computing

---

## Overview

This project investigates whether machine learning can reliably predict thyroid cancer recurrence from clinicopathological data. Two supervised classification methods are compared — Support Vector Machine (SVM) and Multilayer Perceptron (MLP) — using a dataset of 383 thyroid cancer patients.

The study is framed as a controlled comparison: both models are evaluated under the same experimental conditions (identical train/test splits, same number of hyperparameter combinations, same evaluation metric) to ensure any performance difference is attributable to the models themselves and not the experimental setup.

---

## Dataset

The dataset contains 13 clinicopathological features from 383 patients followed for up to 15 years.
Target variable: `Recurred` (Yes / No) — class split approximately 72% / 28%.

Download instructions and dataset details: [data/README.md](data/README.md)
Source: [Differentiated Thyroid Cancer Recurrence — Kaggle](https://www.kaggle.com/datasets/joebeachcapital/differentiated-thyroid-cancer-recurrence)

---

## Project Structure

```
thyroid-cancer-recurrence-prediction/
├── notebooks/
│   ├── 01_EDA.ipynb            # Data loading, cleaning, univariate & bivariate analysis
│   ├── 02_Modelling.ipynb      # Preprocessing, hyperparameter search, model training
│   └── 03_Evaluation.ipynb     # Learning curves, test set results, comparison
├── data/
│   └── README.md               # Dataset download instructions
├── models/
│   ├── best_svm_model.pkl      # Saved best SVM model
│   └── best_mlp_model.pkl      # Saved best MLP model
├── outputs/
│   ├── categorical_plot.png
│   ├── bivariate_plot.png
│   ├── learning_curves.png
│   └── evaluation_plots.png
├── requirements.txt
└── README.md
```

---

## Methodology

**Data split:** Stratified 70/30 train-test, with 20% of the training set held as a validation set.
Stratification preserves the class ratio across all splits.

**Hyperparameter search:** 18 combinations per model, evaluated with 5-fold stratified cross-validation.
The same constraint (18 combinations) is applied to both models for a fair comparison.

**SVM combinations:** Linear, RBF, and polynomial kernels (degree 2–4) × C values {0.01, 0.1, 1, 10}
**MLP combinations:** Hidden layer sizes {(32,32), (64,32), (128,64)} × learning rates × momentum values

**Evaluation metric:** ROC-AUC — chosen for robustness to class imbalance.

---

## Results

| Model | Configuration | CV AUC | Test AUC | Recall (Recurrence) |
|---|---|---|---|---|
| **SVM** | Linear kernel, C=1 | 0.9853 | **0.989** | **0.91** |
| MLP | (64,32) layers, LR=0.1, momentum=0.7 | 0.9704 | 0.978 | 0.78 |

SVM outperformed MLP across all metrics. The linear kernel proved well-suited to this dataset's tabular, categorical structure and small sample size. The recall gap on the recurrence class (0.91 vs. 0.78) is particularly notable in a clinical context where missing a recurrence has serious consequences.

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/kaungkhanttin/thyroid-cancer-recurrence-prediction.git
cd thyroid-cancer-recurrence-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset (see data/README.md) and place it at:
#    data/filtered_thyroid_data.xlsx

# 4. Run the notebooks in order
jupyter notebook notebooks/01_EDA.ipynb
jupyter notebook notebooks/02_Modelling.ipynb
jupyter notebook notebooks/03_Evaluation.ipynb
```

---

## References

1. R. L. Siegel et al., "Cancer statistics, 2019," CA: A Cancer Journal for Clinicians, 2019.
2. S. Borzooei et al., "Machine learning for risk stratification of thyroid cancer patients," Eur Arch Otorhinolaryngol, 2024.
3. C. Cortes and V. Vapnik, "Support-vector networks," Machine Learning, 1995.
4. T. Fawcett, "An introduction to ROC analysis," Pattern Recognition Letters, 2006.
