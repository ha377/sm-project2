🏠 Home Price Prediction using XGBoost
# Overview

This project focuses on developing a machine learning model to predict residential house prices using the King County housing dataset.
The system uses the XGBoost (Extreme Gradient Boosting) algorithm to build a high-accuracy regression model that estimates house prices based on various features like location, size, and quality.

# Features
Predicts house prices using real-world dataset
Uses advanced ML model (XGBoost) for high accuracy
Performs data cleaning and preprocessing
Applies feature engineering techniques
Generates feature importance visualization
Evaluates model using performance metrics
# Technologies Used
Python
Pandas
Scikit-learn
XGBoost
Matplotlib
Seaborn
# Installation
Install Required Packages
pip install pandas xgboost scikit-learn matplotlib seaborn
# ▶️ How to Run
python house_prediction.py

OR

Open house_prediction.ipynb in Jupyter Notebook / Google Colab
# Usage
Load dataset (kc_house_data.csv)
Run the script or notebook
Model will automatically:
Clean data
Train model
Evaluate performance
Provide input features like:
Area
Location
Rooms
System predicts the house price
# How It Works
Data Cleaning
Load dataset using Pandas
Remove unnecessary columns (id, date)
Feature Engineering
House Age = Year Sold – Year Built
Total Area = Living Area + Basement
Renovation Status
Model Training
Split data into 90% training and 10% testing
Train XGBoost model with optimized parameters
Evaluation
Measure performance using:
R² Score
Mean Absolute Error (MAE)
Prediction
Model predicts house price for new inputs
## 📁 File Structure
Home_Price_Prediction/
│
├── dataset/
│   └── kc_house_data.csv
│
├── house_prediction.py
├── house_prediction.ipynb
└── README.md
## 📊 Example

Input:
Area = 1200 sq.ft
Location = Urban

Output:
Predicted Price: ₹45 Lakhs

## 📈 Performance
Accuracy (R² Score): 85% – 92%
Key Factors:
Location (Latitude/Longitude)
House Grade
Square Footage
## 🌍 Applications
Real estate platforms
Property valuation systems
Investment analysis
Market trend prediction
## 👩‍💻 Author

HARSHA VARDHAN
