# Used Car Price Prediction Using Gradient Boosting Regressor

## 1. Project Overview

This project focuses on predicting the selling price of used cars in the Indian automobile market using machine learning regression techniques.

The project uses a Gradient Boosting Regressor to learn the relationship between vehicle specifications, usage history, and selling prices. Multiple regression algorithms are also compared to evaluate predictive performance.

The objective is to help individual sellers and dealerships estimate reasonable market prices for used vehicles using data-driven predictions.

## 2. Problem Statement

The used car market is highly dynamic, and vehicle prices depend on several factors, including brand, model, vehicle age, mileage, engine capacity, fuel type, and transmission.

Incorrect pricing can result in financial losses for sellers or prolonged listing periods.

This project aims to develop a machine learning model that estimates used car selling prices based on available vehicle attributes.

## 3. Dataset Description

**Dataset:** CarDekho Used Car Dataset

The dataset contains vehicle information and their corresponding selling prices.

### Features

| Feature | Description |
|---|---|
| car_name | Full name of the vehicle |
| brand | Vehicle manufacturer |
| model | Specific vehicle model |
| seller_type | Type of seller |
| fuel_type | Fuel used by the vehicle |
| transmission_type | Transmission category |
| vehicle_age | Age of the vehicle |
| mileage | Fuel efficiency |
| engine | Engine capacity |
| max_power | Maximum engine power |
| seats | Number of seats |
| km_driven | Distance travelled by the vehicle |

**Target Variable:** `selling_price`

## 4. Concepts Used

- Supervised Machine Learning
- Regression Analysis
- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Feature Engineering
- Categorical Encoding
- Gradient Boosting Regression
- Random Forest Regression
- Hyperparameter Tuning
- Model Evaluation
- Feature Importance and Model Explainability
- Model Persistence and Inference

## 5. Algorithms Used

- Linear Regression / Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Extra Trees Regressor
- Gradient Boosting Regressor

Gradient Boosting Regressor is the primary algorithm used in this project.

## 6. Implementation Workflow

1. Import the required Python libraries.
2. Load and inspect the dataset.
3. Perform exploratory data analysis.
4. Analyse numerical and categorical features.
5. Handle data preprocessing and feature engineering.
6. Encode categorical variables.
7. Split the dataset into training and testing sets.
8. Train and compare multiple regression models.
9. Tune Gradient Boosting hyperparameters.
10. Evaluate models using regression metrics.
11. Analyse feature importance and prediction errors.
12. Build an inference pipeline for predicting used car prices.

## 7. Evaluation Metrics

The models are evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted prices.
- **Root Mean Squared Error (RMSE):** Penalises larger prediction errors.
- **R² Score:** Measures how much variation in selling prices is explained by the model.
- **Mean Absolute Percentage Error (MAPE):** Measures prediction error in percentage terms.

## 8. Tech Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 9. Installation and Usage

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/used-car-price-prediction.git
```

Navigate to the project directory:

```bash
cd used-car-price-prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `used_car_price_prediction_gbr.ipynb` and run the cells sequentially.

## 10. Project Structure

```text
used-car-price-prediction/
│
├── README.md
├── used_car_price_prediction_gbr.ipynb
├── cardekho_imputated.csv
└── requirements.txt
```

## 11. Future Improvements

- Experiment with XGBoost, CatBoost and LightGBM.
- Improve model performance through advanced feature engineering.
- Integrate the trained model into a web application.
- Develop an interactive used car price prediction interface.

## 12. Conclusion

This project demonstrates an end-to-end machine learning regression workflow for used car price prediction. By analysing vehicle characteristics and comparing multiple regression algorithms, the project aims to develop a reliable data-driven approach to estimating used car prices.
