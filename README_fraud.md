# Credit Card Fraud Detection 🔍

A machine learning project to detect fraudulent credit card transactions using classification models on a real-world imbalanced dataset.

## 📌 Techniques Used
- **SMOTE** — Handles class imbalance by oversampling the minority class
- **Feature Scaling** — StandardScaler normalization
- **Ensemble Classifiers** — Random Forest, Gradient Boosting, Logistic Regression
- **Evaluation** — Precision, Recall, F1-Score, ROC-AUC

## 📁 Project Structure
```
credit-card-fraud-detection/
├── credit_card_fraud_detection.ipynb
├── creditcard.csv               ← Download from Kaggle (link below)
├── class_distribution.png
├── confusion_matrices.png
├── roc_curves.png
├── feature_importance.png
└── README.md
```

## 📊 Dataset
Download from Kaggle: [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)  
Place `creditcard.csv` in the project directory before running.

## 🚀 Setup & Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn
jupyter notebook credit_card_fraud_detection.ipynb
```

## 📈 Results
| Model | ROC-AUC |
|---|---|
| Logistic Regression | ~0.97 |
| Random Forest | ~0.99 |
| Gradient Boosting | ~0.98 |

## 👤 Author
**M. Srujan Kumar** — [GitHub](https://github.com/smaskoor1205)
