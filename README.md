# 🚢 Titanic Survival Prediction - Machine Learning Project

## 📌 Project Overview

This project predicts wheather a passenger survived the Titanic disaster using Machine Learning models.  
The goal is to compare multiple classification algorithms and evaluate their performance.

---

## 📊 Dataset

The dataset contains passenger details such as:

- Pclass (Ticket class)
- Sex
- Age
- SibSp (Siblings/Spouses aboard)
- Parch (Parents/Children aboard)
- Fare
- Embarked (Port of embarkation)
- Survived (Target variable)

---

## ⚙️ Machine Learning Pipeline

1. Data Cleaning
2. Handling Missing Values
3. Encoding Categorical Variables
4. Train-Test Split
5. Model Training
6. Cross-Validation
7. Hyperparameter Tuning
8. Model Comparison
9. Feature Importance Analysis

---

## 🤖 Models Used

- Logistic Regression
- Decision Tree
- Random Forest

---

## 📈 Results

| Model | Test Accuracy |
|--------|--------------|
| Logistic Regression | ~81% |
| Decision Tree | ~78% |
| Random Forest | ~81% |

Random Forest showed slightly higher training accuracy but similar test performance compared to Logistic Regression.

---

## 🔍 Key Insights

- Sex, Fare, and Age were the most important features.
- Logistic Regression performed comparably to Random Forest.
- Cross-validation ensured stable model performance.
- Hyperparameter tuning improved model optimization.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🚀 How to Run

1. Clone the repository: