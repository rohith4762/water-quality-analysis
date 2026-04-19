# Water Quality Prediction Using Machine Learning

> Predicting water potability from chemical properties using 6 ML classifiers — Decision Tree achieves best F1 with Random Forest highest ROC-AUC (0.671) on 3,276 water samples.

---

## Problem Statement

Access to safe drinking water is a global public health priority. Manual laboratory testing is slow, expensive, and not scalable. This project builds a machine learning pipeline to **automatically classify water as potable or non-potable** based on 9 measurable chemical properties — enabling faster, data-driven water safety assessment.

---

## Dataset

| Property | Value |
|---|---|
| Source | [Kaggle — Water Potability](https://www.kaggle.com/datasets/adityakadiwal/water-potability) |
| Samples | 3,276 water samples |
| Features | 9 chemical properties |
| Target | `Potability` (1 = Safe, 0 = Not Safe) |
| Class balance | 61% Not Potable / 39% Potable |
| Missing values | pH (15%), Sulfate (24%), Trihalomethanes (5%) |

**Features:** pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic Carbon, Trihalomethanes, Turbidity

---

## Results

### Model Comparison

| Model | Accuracy | F1 Score | ROC-AUC | Precision | Recall |
|---|---|---|---|---|---|
| Logistic Regression | 0.6098 | 0.0000 | 0.5481 | 0.0000 | 0.0000 |
| Decision Tree | **0.6006** | **0.4449** | 0.5910 | 0.4861 | 0.4102 |
| KNN | 0.6357 | 0.2461 | 0.6126 | 0.6393 | 0.1523 |
| **Random Forest** | **0.6646** | 0.3333 | **0.6711** | **0.7432** | 0.2148 |
| Gradient Boosting | 0.6601 | 0.3890 | 0.6605 | 0.6514 | 0.2773 |
| SVM | 0.6387 | 0.4371 | 0.6302 | 0.5576 | 0.3594 |

**Best by F1:** Decision Tree (0.4449) — balanced precision/recall for imbalanced classes  
**Best by ROC-AUC:** Random Forest (0.6711) — best ranking/discrimination ability  
**5-fold CV F1:** 0.4780 ± 0.0311 — confirms generalization, not overfitting

> **Why F1 over Accuracy?** The dataset is imbalanced (61/39 split). A model predicting "not potable" for all samples would achieve 61% accuracy while being completely useless. F1 score balances precision and recall and is the appropriate metric here.

---

## Visualizations

### Class Distribution
![Class Distribution](images/class_distribution.png)

### Feature Distributions by Potability
![Feature Distributions](images/feature_distributions.png)

### Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### Model Comparison
![Model Comparison](images/model_comparison.png)

### ROC Curves — All Models
![ROC Curves](images/roc_curves.png)

### Confusion Matrix — Best Model (Decision Tree)
![Confusion Matrix](images/confusion_matrix.png)

### Feature Importance — Random Forest
![Feature Importance](images/feature_importance.png)

### Cross-Validation
![Cross Validation](images/cross_validation.png)

---

## Project Pipeline

```
water.csv
    │
    ▼
Data Loading & EDA
    │ → Missing value analysis (ph: 15%, Sulfate: 24%, Trihalomethanes: 5%)
    │ → Class distribution, feature histograms, correlation heatmap
    │
    ▼
Preprocessing
    │ → Median imputation (robust to outliers vs mean)
    │ → Stratified train/test split (80/20, stratify=y)
    │ → StandardScaler for distance-based models (LR, KNN, SVM)
    │
    ▼
Model Training (6 classifiers)
    │ → Logistic Regression, Decision Tree, KNN
    │ → Random Forest, Gradient Boosting, SVM
    │
    ▼
Evaluation
    │ → Accuracy, F1, ROC-AUC, Precision, Recall
    │ → Confusion matrix, ROC curves
    │ → 5-fold stratified cross-validation
    │
    ▼
Analysis
    └ → Feature importance (Random Forest)
        Model selection rationale
        Business interpretation
```

---

## Key Findings

- **Random Forest** achieves the highest ROC-AUC (0.671) and precision (0.743) — best for applications where false positives (flagging safe water as unsafe) are costly
- **Decision Tree** achieves the best F1 (0.445) — best for balanced precision/recall tradeoff
- **Logistic Regression fails** completely (F1 = 0) — features have non-linear relationships that a linear model cannot capture
- **Sulfate** and **Solids** are the top predictors of potability according to Random Forest feature importance
- Low inter-feature correlation (heatmap) confirms each feature carries independent signal — no need for aggressive feature reduction

---

## Setup & Usage

```bash
# Clone the repo
git clone https://github.com/rohith-muppi/water-quality-prediction
cd water-quality-prediction

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Water_Quality_Prediction.ipynb
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Author

**Rohith Muppi**  
MS Data Science — University of Alabama at Birmingham  
[LinkedIn](https://linkedin.com/in/rohith-muppi) · [GitHub](https://github.com/rohith-muppi)
