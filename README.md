Student Exam Score Prediction

A machine learning regression project that predicts students' exam scores based on demographic, academic, and lifestyle-related features.
This project focuses on practicing data preprocessing, pipelines, categorical encoding, feature scaling, multiple regression models, and model evaluation using Scikit-learn.

📌 Project Overview
The goal of this project is to predict a student's exam score using features such as:
Age
Study hours
Class attendance
Sleep hours
Gender
Course
Internet access
Sleep quality
Study method
Facility rating
Exam difficulty
The project uses a ColumnTransformer and Pipeline to perform preprocessing consistently across multiple machine learning models.

🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
XGBoost
Jupyter Notebook

🔄 Machine Learning Workflow
Dataset
   ↓
Data Exploration
   ↓
Train/Test Split
   ↓
Identify Numerical & Categorical Features
   ↓
ColumnTransformer
   ├── Numerical → StandardScaler
   └── Categorical → OneHotEncoder
   ↓
Machine Learning Pipelines
   ↓
Model Training
   ↓
Prediction
   ↓
Evaluation
   ↓
Model Comparison

⚙️ Preprocessing
Categorical Features
Categorical features are processed using:
OneHotEncoder(
    handle_unknown="ignore",
    drop="first"
)
Numerical Features
Numerical features are standardized using:
StandardScaler()
Both transformations are handled using ColumnTransformer.

🤖 Models Used
The following regression models were compared:
Linear Regression
Decision Tree Regressor
Random Forest Regressor
Lasso Regression
Ridge Regression
XGBoost Regressor
Each model was placed inside its own Pipeline so that the same preprocessing was applied consistently.

📊 Model Results
Evaluation was performed using:
MSE (Mean Squared Error) — lower is better
MAE (Mean Absolute Error) — lower is better
R² Score — higher is better

🏆 Best Performing Models
Based on the current test-set results:
Ridge Regression achieved the lowest MSE and essentially the same R² and MAE as Linear Regression.
Ridge R² ≈ 0.733
Linear Regression also performed very similarly.

🔑 Key Learnings
Through this project, I practiced:
Splitting data into training and testing sets
Identifying numerical and categorical columns
One-hot encoding categorical variables
Feature scaling using StandardScaler
Using ColumnTransformer
Building Scikit-learn Pipelines
Training multiple regression models
Using regularization with Lasso and Ridge
Evaluating regression models using MSE, MAE and R²
Comparing different machine learning algorithms

🚀 Future Improvements
Perform K-Fold Cross Validation
Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
Tune Random Forest and XGBoost
Analyze feature importance
Perform residual/error analysis
Compare training and validation performance
Select the final model based on cross-validation rather than a single test split
