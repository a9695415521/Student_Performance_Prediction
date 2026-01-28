# Student Performance Prediction System

## 📌 Project Overview
This project aims to predict students' final academic performance (G3) using machine learning techniques based on academic, personal, and family-related attributes.

The goal is to understand which factors influence student performance and build a predictive model that can estimate final grades with reasonable accuracy.

---

## 📊 Dataset Description
The dataset contains information about secondary school students, including:

- Academic factors (study time, failures, previous grades)
- Personal attributes (age, gender)
- Family background (parental education, family support)
- Lifestyle and social factors (internet access, activities, alcohol consumption)

Target Variable:
- **G3**: Final grade (0–20)

The dataset is clean and contains no missing values.

---

## 🛠️ Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## ⚙️ Project Workflow
1. Data loading and exploration
2. Data preprocessing and feature encoding
3. Train-test split
4. Baseline model using Linear Regression
5. Improved model using Random Forest Regressor
6. Model evaluation using MAE and R² score

---

## 📈 Model Performance

| Model | MAE | R² Score |
|------|-----|----------|
| Linear Regression | 1.65 | 0.72 |
| Random Forest Regressor | 1.17 | 0.81 |

The Random Forest model performed better by capturing non-linear relationships in the data.

---

## ▶️ How to Run the Project
1. Clone the repository
2. Install required dependencies:
