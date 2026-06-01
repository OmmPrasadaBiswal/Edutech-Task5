# Evaluation Report – Heart Disease Prediction
### Edutech Solution | AI & ML Internship | Task 5

---

## 1. Dataset Overview

| Property | Value |
|---|---|
| Dataset | Heart Disease Dataset |
| Total Samples | 303 |
| Features | 13 (age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal) |
| Target | 0 = No Disease, 1 = Heart Disease |
| Class Balance | 157 (No Disease) vs 146 (Disease) — nearly balanced |

---

## 2. Train-Test Split

| Set | Samples | Percentage |
|---|---|---|
| Training Set | 242 | 80% |
| Test Set | 61 | 20% |

`stratify=y` used to maintain class ratio in both sets.

**Why split?** To evaluate how well the model performs on completely unseen data. Training on all data and testing on same data gives artificially high accuracy (overfitting).

---

## 3. Model: Logistic Regression

- Preprocessing: StandardScaler (fit on train only, transform both)
- Algorithm: Logistic Regression (max_iter=1000, random_state=42)
- Scaler was fit ONLY on training data to prevent data leakage

---

## 4. Evaluation Metrics

| Metric | Score |
|---|---|
| **Train Accuracy** | 84.30% |
| **Test Accuracy** | **81.97%** |
| **Precision** | 84.62% |
| **Recall** | 75.86% |
| **F1 Score** | 80.00% |
| **AUC-ROC** | **0.931** |

### Confusion Matrix

```
                  Predicted: No   Predicted: Yes
Actual: No             28 (TN)          4 (FP)
Actual: Yes             7 (FN)         22 (TP)
```

| Term | Value | Meaning |
|---|---|---|
| TN (True Negative) | 28 | Correctly predicted no disease |
| FP (False Positive) | 4 | Wrongly predicted disease (Type I Error) |
| FN (False Negative) | 7 | Missed actual disease cases (Type II Error) |
| TP (True Positive) | 22 | Correctly predicted disease |

---

## 5. Results Interpretation

- **Accuracy (82%):** Model correctly classifies 82% of patients.
- **Precision (85%):** When model predicts disease, it is correct 85% of the time.
- **Recall (76%):** Model catches 76% of all actual disease cases. In medical domain, this is the most critical metric — missing a disease is dangerous.
- **F1 Score (80%):** Balanced metric — good since classes are nearly equal.
- **AUC = 0.931:** Excellent discriminating ability. An AUC above 0.9 indicates the model is very good at distinguishing between classes.
- **No Overfitting:** Train accuracy (84%) and test accuracy (82%) are close — difference < 3%.

---

## 6. Key Insights

1. Model performs well with AUC = 0.931 (excellent).
2. No significant overfitting observed (train-test gap < 3%).
3. Recall (76%) can be improved — missing 7 actual disease patients is risky in healthcare.
4. For medical applications, improving recall (at some cost to precision) is preferred.
5. Future improvement: try Random Forest or SVM for potentially higher recall.

---

*Report generated as part of Edutech Solution AI & ML Internship – Task 5*
