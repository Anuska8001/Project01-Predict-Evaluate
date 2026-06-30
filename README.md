# 🏠 House Price Prediction using Machine Learning

## Project Overview

This project predicts house prices using Machine Learning regression algorithms. The dataset was preprocessed, analyzed, and multiple regression models were trained and compared to identify the best-performing model.

This project was developed as part of the **Pluto Academy AI & ML Internship Program (Project 02)**.

---

## Dataset

- Dataset: House Prices - Advanced Regression Techniques
- Source: Kaggle

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## Project Workflow

1. Data Loading
2. Data Exploration
3. Missing Value Handling
4. Feature Engineering
5. Correlation Analysis
6. Train-Test Split
7. Model Training
   - Linear Regression
   - Decision Tree Regressor
   - Random Forest Regressor
8. Model Evaluation
9. Model Comparison
10. Best Model Analysis

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Model Performance

| Model | MAE | RMSE | R² Score |
|-------|---------|---------|---------|
| Linear Regression | 21434.64 | 34326.67 | 0.8464 |
| Decision Tree | 28133.03 | 42460.73 | 0.7650 |
| Random Forest | **17653.59** | **28374.19** | **0.8950** |

---

## Best Model

Random Forest Regressor achieved the highest R² Score and the lowest prediction error, making it the best-performing model for this dataset.

---

## Project Structure

```
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── train.csv
├── README.md
```

---

## Author

Anushka Sharma

AI & ML Internship Project
Pluto Academy
