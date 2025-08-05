# 🎓 Student Performance Prediction Using Logistic Regression

This project demonstrates how to build a machine learning pipeline using real-world student performance data. It includes data preprocessing, database integration (PostgreSQL), model training using Logistic Regression, and performance evaluation.

---

## 📊 Dataset Overview

The dataset includes the following features:
- gender
- race/ethnicity
- parental level of education
- lunch
- test preparation course
- reading score
- writing score
- math score

---

## 🎯 Objective

Predict whether a student will pass math based on demographic and academic performance features (excluding math score itself).

---

## 🧠 Technologies Used

- Python
- Jupyter Notebook
- PostgreSQL with pgAdmin for data storage
- pandas, scikit-learn, SQLAlchemy
- Logistic Regression as the ML model

---

## 🛠️ ML Pipeline

1. Data loaded from PostgreSQL database
2. Preprocessing:
   - Binary encoding & One-hot encoding for categorical features
   - Created pass_math as the target
3. Model Training:
   - Logistic Regression classifier
   - Train-test split: 80/20
4. Evaluation:
   - Accuracy: 88%
   - F1 Score: 93%

---

## 📈 Model Results

| Metric       | Score   |
|--------------|---------|
| Accuracy     | 88%     |
| F1 Score     | 93%     |

---

## 💾 How to Run

1. Clone this repo
2. Ensure PostgreSQL is running with student dataset imported
3. Install dependencies:
   pip install -r requirements.txt
4. Run the Jupyter Notebook to reproduce the results


---

## 🙌 Author

Abid Ali Atif – Aspiring Data Scientist | PostgreSQL + ML Enthusiast
