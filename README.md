# 🏠 House Price Prediction

A beginner-friendly machine learning project that predicts house prices using multiple regression algorithms and compares their performance to select the best model.

## 📌 Project Overview

The goal of this project is to build a regression model capable of predicting house prices from the available features in the dataset.

Instead of relying on a single algorithm, several regression models are trained, evaluated, and compared using multiple performance metrics and 5-fold cross-validation.

## 🤖 Models Used

The following regression models are compared:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Support Vector Regression (SVR)
- Polynomial Regression
- Decision Tree Regression
- Random Forest Regression

## 🔧 Project Workflow

1. Load and explore the dataset
2. Separate features and target
3. Split the data into training and test sets
4. Identify numerical and categorical features
5. Handle missing values
6. Encode categorical features
7. Scale numerical features where needed
8. Train multiple regression models
9. Evaluate model performance
10. Apply 5-fold cross-validation
11. Compare the models
12. Select the best-performing model
13. Evaluate the final model on the test set
14. Generate sample predictions

## 📊 Evaluation Metrics

The models are evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices. Lower is better.
- **RMSE (Root Mean Squared Error):** Gives more weight to larger prediction errors. Lower is better.
- **R² Score:** Measures how well the model explains the variation in house prices. Higher is better.

## 🏆 Best Model

Based on the 5-fold cross-validation results, **Random Forest Regression** achieved the best overall performance.

### Cross-Validation Results

| Metric | Score |
|---|---:|
| CV MAE | 32,197.71 |
| CV RMSE | 49,274.32 |
| CV R² | 0.8183 |

### Final Test Results

The final Random Forest model achieved:

| Metric | Score |
|---|---:|
| MAE | 31,669.96 |
| RMSE | 49,037.07 |
| R² | 0.8165 |

The final R² score of **0.8165** means the model explains approximately **81.65% of the variation in the target house values on the unseen test set**.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
└── README.md
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open `House_Price_Prediction.ipynb` in Google Colab or Jupyter Notebook.
3. Run the cells from top to bottom.
4. Review the model evaluation and comparison results.

## 🎯 What I Learned

Through this project, I practiced:

- Data preprocessing
- Handling missing values
- Categorical encoding
- Feature scaling
- Regression modeling
- Model evaluation
- Cross-validation
- Model comparison
- Selecting a final machine learning model

## 📌 Conclusion

This project demonstrates a complete beginner-level machine learning regression workflow, from data preprocessing to model selection and final evaluation.

Among the tested models, **Random Forest Regression** performed the best and was selected as the final model for predicting house prices.

---

**Built as a machine learning practice project.**
