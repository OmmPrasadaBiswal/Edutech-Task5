# Task 5: Train-Test Split & Evaluation Metrics
## Edutech Solution | AI & ML Internship

---

## 📌 Objective
Understand model evaluation fundamentals by training a Logistic Regression model on the Heart Disease dataset and evaluating it using standard metrics.

## 🛠️ Tools & Libraries
- Python 3, Scikit-learn, Pandas, Matplotlib, Seaborn

## 📊 Dataset
**Heart Disease Dataset** — 303 samples, 13 features, binary target (0=No Disease, 1=Disease)

## 📁 Repository Structure
```
Task5_TrainTest_Evaluation/
├── Task5_TrainTest_Evaluation.ipynb   # Jupyter Notebook
├── heart_disease.csv                  # Dataset
├── Evaluation_Report.md               # Evaluation report
└── README.md                          # This file
```

## 📈 Steps Performed
1. Loaded and explored Heart Disease dataset
2. Split data 80% train / 20% test using `train_test_split` with stratify
3. Applied StandardScaler (fit only on train)
4. Trained Logistic Regression model
5. Predicted on test set
6. Calculated Accuracy, Precision, Recall, F1 Score
7. Plotted Confusion Matrix with detailed explanation
8. Plotted ROC Curve (AUC = 0.931)
9. Checked for overfitting (train vs test accuracy)

## 📊 Results

| Metric | Score |
|--------|-------|
| Test Accuracy | 81.97% |
| Precision | 84.62% |
| Recall | 75.86% |
| F1 Score | 80.00% |
| AUC-ROC | 0.931 |

## 🚀 How to Run
```bash
git clone https://github.com/YOUR_USERNAME/Task5-TrainTest-Evaluation.git
pip install pandas matplotlib seaborn scikit-learn
jupyter notebook Task5_TrainTest_Evaluation.ipynb
```

## 📝 Interview Answers

**Q: What is overfitting?**  
Model memorizes training data but fails on new data. Train accuracy >> Test accuracy.

**Q: Accuracy vs Precision?**  
Accuracy = overall correct predictions. Precision = of all predicted positives, how many are truly positive.

**Q: What is Recall?**  
Of all actual positives, how many did the model correctly find. Critical in healthcare.

**Q: What is Confusion Matrix?**  
Table showing TP, TN, FP, FN — all four prediction outcomes.

**Q: Why split data?**  
To test model on unseen data and detect overfitting.
