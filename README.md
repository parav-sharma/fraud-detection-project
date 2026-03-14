# 💳 Financial Transaction Fraud Detection

## 📌 Project Overview
A machine learning pipeline to detect fraudulent credit card transactions using a dataset of 284,807 real-world transactions. This project demonstrates end-to-end data science workflow — from raw data to executive-ready insights.

## 📊 Results Summary
| Model | AUC-ROC | Fraud Precision | Fraud Recall |
|-------|---------|-----------------|--------------|
| Logistic Regression | 0.9698 | 6% | 92% |
| Random Forest | 0.9688 | 82% | 82% |
| XGBoost | 0.9792 | 83% | 89% |

🏆 **XGBoost achieved the best overall performance with 0.9792 AUC-ROC**

## 🔍 Key Findings
- Only 0.17% of transactions are fraudulent — a highly imbalanced dataset
- SMOTE was applied to balance training data from 394 to 227,451 fraud samples
- Feature V14 was identified as the strongest fraud indicator
- XGBoost outperformed all models with the best balance of precision and recall

## 🛠️ Tech Stack
- **Python** (Pandas, NumPy, Scikit-learn, XGBoost, Imbalanced-learn)
- **Visualisation:** Matplotlib, Seaborn
- **Dataset:** [Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## 📁 Project Structure
```
fraud-detection-project/
│
├── fraud_detection.ipynb   # Main notebook
├── confusion_matrices.png  # Model comparison charts
├── feature_importance.png  # Top fraud indicators
├── roc_curves.png          # ROC comparison
├── requirements.txt        # Dependencies
└── README.md               # This file
```

## 🚀 How to Run
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Download dataset from Kaggle and place `creditcard.csv` in the root folder
4. Open and run `fraud_detection.ipynb`

## 👤 Author
**Parav Sharma**

📧 sparav35@gmail.com | [LinkedIn](https://linkedin.com/in/paravsharma)