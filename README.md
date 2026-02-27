# Customer Churn Prediction

## Overview
Customer churn prediction is an important task for subscription-based businesses. This project builds a machine learning pipeline to analyze customer behavior and predict whether a customer will churn.

By identifying potential churners early, companies can take preventive actions such as targeted offers, improved customer support, or retention campaigns.

---

## Project Objectives
- Perform Exploratory Data Analysis (EDA) to understand customer behavior.
- Identify patterns between features and churn.
- Handle outliers and feature scaling.
- Train and compare multiple machine learning models.
- Evaluate model performance using classification metrics.
- Build a predictive system for customer churn classification.

---

## Dataset Features
The dataset contains customer information related to subscription usage and demographics.

Key Features:
- Age
- Gender
- Location
- Subscription_Length_Months
- Monthly_Bill
- Total_Usage_GB
- Churn (Target Variable)

---

## Project Workflow

### 1. Data Exploration
- Dataset structure and feature analysis
- Distribution of numerical features
- Relationship between features and churn
- Correlation analysis

### 2. Exploratory Data Analysis (EDA)
Key analysis performed:
- Age distribution
- Subscription length analysis
- Monthly billing patterns
- Usage behavior
- Gender and location impact on churn
- Feature relationships with churn

### 3. Data Preprocessing
- Missing value checks
- Outlier detection and treatment
- Feature scaling using:
  - StandardScaler
  - MinMaxScaler
- Train-test split

### 4. Feature Engineering
- Multicollinearity check using VIF
- Dimensionality reduction using PCA

### 5. Machine Learning Models
The following models were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Gradient Boosting
- AdaBoost
- Neural Network (Keras)

### 6. Hyperparameter Tuning
Model optimization performed using:
- GridSearchCV
- Cross-validation

### 7. Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

---

## Tech Stack

### Programming
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Statsmodels

---

## Project Structure
Customer-Churn-Prediction
│
├── Customer Churn Prediction.ipynb
├── README.md
└── dataset.csv



---

## Results
The trained models were compared to identify the best-performing classifier for predicting churn. Ensemble models and tuned classifiers showed improved predictive performance.

The final model helps classify whether a customer is likely to churn based on behavioral and subscription features.

---

## How to Run the Project

### 1. Clone the Repository
git clone https://github.com/yourusername/customer-churn-prediction.git


### 2. Install Dependencies
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow statsmodels


### 3. Run the Notebook
jupyter notebook


Open and run:
Customer Churn Prediction.ipynb


---

## Future Improvements
- Deploy the model using Flask or FastAPI
- Build a real-time churn prediction dashboard
- Add SHAP for model explainability
- Use deep learning architectures for improved performance
