# Water Quality Prediction and Analysis (VOIS AICTE Major Project)

A Machine Learning binary classification project that analyses 9 physical and chemical water-quality measurements to predict whether a water sample is **Potable (`1`)** or **Non-Potable (`0`)**.

> **Disclaimer:** This project is a data-driven analytical screening tool trained on historical dataset patterns. It is **not** a replacement for official laboratory water-safety testing or certification.

## Project Structure

```text
Water-Potability-Test/
├── dataset/
│   └── water_potability.csv
├── notebook/
│   └── Water_Quality_Prediction.ipynb
├── models/
│   └── best_water_quality_model.joblib
├── outputs/
│   ├── confusion_matrices_all.png
│   ├── confusion_matrix_best.png
│   ├── correlation_heatmap.png
│   ├── feature_boxplots_by_potability.png
│   ├── feature_importance_decision_tree.png
│   ├── feature_importance_random_forest.png
│   ├── missing_values.png
│   ├── model_comparison.csv
│   ├── potability_distribution.png
│   └── VOIS ALML Internship Project Whole  code As Well As Output.pdf
├── docs/
│   ├── Certificate of Introduction to ML.pdf
│   ├── Major_Project_WaterQualityPrediction.docx
│   ├── Offer letter PRIYANSHU BHARADAVA_271.pdf
│   ├── STU695f6de51ebdf1767861733 (Priyanshu Bharadava).pptx
│   └── VOIS_Certificate.png
├── README.md
└── requirements.txt
```

## Dataset Summary

- **Samples:** `3,276` rows, `10` columns (`9` input features + `Potability` target)
- **Duplicates:** `0`
- **Missing Values:** `ph` (`491`), `Sulfate` (`781`), `Trihalomethanes` (`162`)
- **Target Distribution:** Non-Potable (`0`) = `1,998` (~61%), Potable (`1`) = `1,278` (~39%)

## Setup & Execution

```powershell
pip install -r requirements.txt
jupyter notebook notebook/Water_Quality_Prediction.ipynb
```

## Model Comparison Results (20% Stratified Test Set)

| Model | Accuracy | Precision (Potable) | Recall (Potable) | F1 Score (Potable) |
|---|---:|---:|---:|---:|
| Decision Tree | 0.5960 | 0.4813 | 0.4531 | **0.4668** |
| Random Forest | **0.6677** | **0.6484** | 0.3242 | 0.4323 |
| Logistic Regression | 0.6098 | 0.0000 | 0.0000 | 0.0000 |

- **Preprocessing:** `SimpleImputer(strategy="median")` inside `scikit-learn` `Pipeline` (plus `StandardScaler` for Logistic Regression) fit strictly on training data to prevent data leakage.
- **Saved Model:** `models/best_water_quality_model.joblib` (selected by Potable-class F1 Score; `Random Forest` achieves higher Accuracy and Precision with fewer False Positives).
