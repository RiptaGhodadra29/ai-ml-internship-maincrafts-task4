# ai-ml-internship-maincrafts-task4
AI &amp; Machine Learning Internship Tasks 1–4 (Maincrafts Technology): EDA, Feature Scaling, Model Validation, Hyperparameter Tuning, and Classification Models with Evaluation Metrics &amp; Imbalanced Data Handling (Python, scikit-learn).
## 📊 Task 4 – Detailed Overview

### Dataset

| Property | Details |
|----------|----------|
| Name | Breast Cancer Dataset (scikit-learn built-in) |
| Samples | 569 (212 Malignant, 357 Benign) |
| Problem Type | Binary Classification |
| Target | 0 = Malignant, 1 = Benign |

### Results Summary

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|--------|----------|-----------|--------|----------|------|
| **Logistic Regression (Baseline)** | **0.9825** | **0.9861** | **0.9861** | **0.9861** | **0.9954** |
| Logistic Regression (Balanced) | 0.9561 | 0.9855 | 0.9444 | 0.9645 | 0.9954 |
| Decision Tree | 0.9123 | 0.9559 | 0.9028 | 0.9286 | 0.9157 |

**Final Model:** Logistic Regression (Baseline) — best across all evaluation metrics with excellent generalization and no signs of overfitting.

### Key Learnings

- Accuracy alone can be misleading when dealing with imbalanced datasets.
- Recall is especially important in medical diagnosis because missing a malignant case can have serious consequences.
- Class weighting is most beneficial for severely imbalanced datasets and may not always improve performance on moderately imbalanced data.
- Decision Trees tend to overfit without proper tuning (Train Accuracy = 100% vs Test Accuracy = 91.2%).
- Multiple evaluation metrics should be considered before selecting a final model.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|--------|---------|
| Python 3 | Programming Language |
| Jupyter Notebook | Interactive Development Environment |
| Pandas & NumPy | Data Manipulation and Analysis |
| Scikit-learn | Machine Learning Models, Cross-Validation, GridSearchCV, Evaluation Metrics |
| Matplotlib & Seaborn | Data Visualization |

---

## 🚀 How to Run

# Navigate to the project directory
cd ai-ml-internship-maincrafts-tasks

# Install required dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Open Task 4 notebook
cd Task4
jupyter notebook AI_ML_Task4_Classification_Evaluation.ipynb
