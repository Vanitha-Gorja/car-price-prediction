Car Price Prediction

Overview

This project builds a Machine Learning model to predict the price of used cars based on various features such as manufacturer, model, engine specifications, mileage, fuel type, and more.

The goal is to help buyers and sellers estimate fair market value using data-driven insights.

🎯 Problem Statement

Car prices vary depending on multiple factors like:

Brand and Model

Production Year

Engine Volume

Mileage

Fuel Type

Transmission Type

Number of Airbags

Drive Wheels

The objective of this project is to develop a regression model that accurately predicts car prices based on these attributes.


⚙️ Methodology

Data cleaning (handled mileage and door formatting issues)

Feature preprocessing using:

ColumnTransformer

StandardScaler for numerical features

OneHotEncoder for categorical features

Built ML Pipeline

Model training and evaluation



Model Used

Random Forest Regressor

📈 Model Performance

R² Score: 0.79

Root Mean Squared Error (RMSE): 0.7649