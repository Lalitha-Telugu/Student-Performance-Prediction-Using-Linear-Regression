# Student Performance Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting students' final academic grades (G3) using Linear Regression, a supervised Machine Learning algorithm.

The model uses various academic, personal, family, and social factors to predict students' final performance.

## 🎯 Project Objectives

- Understand and explore student performance data.
- Perform data preprocessing and feature engineering.
- Convert categorical variables into numerical values.
- Build a Linear Regression model.
- Evaluate model performance using regression metrics.
- Predict final grades for new student input data.

## 📂 Dataset Information

- **Dataset:** Student Performance Dataset
- **Total Records:** 395
- **Total Columns:** 33
- **Input Features:** 32
- **Target Variable:** G3 (Final Grade)

The dataset contains information about students' demographics, family background, study habits, previous grades, and academic performance.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Data Loading
2. Dataset Exploration
3. Exploratory Data Analysis (EDA)
4. Input and Output Feature Separation
5. Categorical Feature Encoding using One-Hot Encoding
6. Train-Test Split
7. Linear Regression Model Building
8. Model Training
9. Model Prediction
10. Model Evaluation
11. Actual vs Predicted Visualization
12. Prediction for New Student Data

## 🤖 Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values by identifying the relationship between input features and the target variable.

In this project, it is used to predict students' final grades.

## 📊 Model Evaluation

The model was evaluated using the following regression metrics:

| Metric | Result |
|---|---:|
| MAE | 1.6467 |
| MSE | 5.6566 |
| RMSE | 2.3784 |
| R² Score | 0.7241 (72.41%) |

The model achieved an R² score of 72.41%, indicating that it explains approximately 72.41% of the variation in the test-set final grades.

## 🔍 Sample Prediction

The trained model was used to predict the final grade for a new student input.

**Predicted Final Grade:** 10.33

## 📈 Visualization

The project includes an Actual vs Predicted Grades scatter plot to compare the model's predictions with the actual student grades.

## 📁 Project Structure

```text
Student-Performance-Prediction-Using-Linear-Regression/
│
├── Linear_Regression.ipynb
├── README.md
└── student-mat.csv
```

## 💡 Key Learnings

- Understanding the complete Linear Regression workflow.
- Working with real-world datasets.
- Performing exploratory data analysis.
- Handling categorical features using One-Hot Encoding.
- Training and evaluating regression models.
- Interpreting regression evaluation metrics.
- Making predictions using a trained Machine Learning model.

## 🙏 Acknowledgment

Thanks to Innomatics Research Labs for providing a supportive learning environment and practical opportunities to improve my Machine Learning skills.

Special thanks to my mentors for their continuous guidance and support.

---

**If you find this project useful, feel free to explore the repository!**
