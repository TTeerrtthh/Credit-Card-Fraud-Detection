# 💳 Credit Card Fraud Detection Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📌 Project Overview

Credit card fraud is one of the major challenges faced by financial institutions due to the rapid growth of digital payment systems. Detecting fraudulent transactions accurately is difficult because fraud cases represent only a very small portion of all transactions.

This project develops a **Machine Learning-based Credit Card Fraud Detection System** capable of identifying fraudulent transactions using multiple classification algorithms. The project includes Exploratory Data Analysis (EDA), data preprocessing, class balancing using SMOTE, model training, evaluation, and comparison to identify the most suitable model.

---

## 🎯 Objectives

- Analyze the credit card transaction dataset.
- Perform Exploratory Data Analysis (EDA).
- Handle class imbalance using SMOTE.
- Train multiple Machine Learning models.
- Compare model performance.
- Select the best-performing model.
- Build a reliable fraud detection system.

---

# 🏗 Project Workflow

```text
Credit Card Dataset
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Data Cleaning
        │
        ▼
SMOTE
(Class Balancing)
        │
        ▼
Train-Test Split
        │
        ▼
Feature Scaling
(StandardScaler)
        │
        ▼
Model Training
 ├── Logistic Regression
 ├── Random Forest
 └── XGBoost
        │
        ▼
Model Evaluation
        │
        ▼
Performance Comparison
        │
        ▼
Best Model Selection
```

---

# 📂 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── dataset/
├── notebooks/
│   ├── 01_EDA_Preprocessing.ipynb
│   ├── 02_Data_Preprocessing_SMOTE.ipynb
│   ├── 03_Model_Training.ipynb
│   └── 04_Model_Evaluation.ipynb
│
├── saved_models/
│   ├── logistic_regression.pkl
│   ├── random_forest.pkl
│   └── xgboost.pkl
│
├── images/
├── reports/
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📊 Dataset Information

| Attribute | Value |
|-----------|------:|
| Total Transactions | 284,807 |
| Fraud Transactions | 492 |
| Genuine Transactions | 284,315 |
| Features | 30 |
| Target Variable | Class |

**Target Classes**

- **0** → Genuine Transaction
- **1** → Fraudulent Transaction

---

# ⚙️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Joblib

---

# 🤖 Machine Learning Models

| Model | Description |
|--------|-------------|
| Logistic Regression | Baseline linear classifier |
| Random Forest | Ensemble learning using multiple decision trees |
| XGBoost | Gradient boosting classifier |

---

# 📈 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

---

# 🏆 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------|---------:|----------:|-------:|---------:|--------:|
| Logistic Regression | 97.9% | 99.1% | 96.7% | 97.9% | 99.7% |
| Random Forest | **100%** | **100%** | **100%** | **100%** | **100%** |
| XGBoost | **100%** | **100%** | **100%** | **100%** | **100%** |

---

# 🥇 Best Performing Model

**Selected Model: Random Forest**

### Why Random Forest?

- Highest Accuracy
- Highest Precision
- Highest Recall
- Highest F1 Score
- Highest ROC-AUC
- Robust against overfitting
- Handles nonlinear relationships effectively
- Lower computational complexity than XGBoost for this implementation

---

# 📸 Results

Add screenshots here after uploading them to the `images` folder.

Example:

```markdown
## Fraud Distribution

![Fraud Distribution](images/class_distribution.png)

---

## Correlation Heatmap

![Heatmap](images/heatmap.png)

---

## ROC Curve

![ROC](images/roc_curve.png)

---

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

## Model Comparison

![Comparison](images/comparison_chart.png)
```

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Credit-Card-Fraud-Detection.git
```

Move into the project folder:

```bash
cd Credit-Card-Fraud-Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebooks in order:

1. 01_EDA_Preprocessing
2. 02_Data_Preprocessing_SMOTE
3. 03_Model_Training
4. 04_Model_Evaluation

---

# 🔮 Future Scope

- Streamlit Web Application
- Real-Time Fraud Detection
- Explainable AI (XAI)
- Cloud Deployment
- Deep Learning Models

---

# ⭐ If you found this project useful, consider giving it a star!