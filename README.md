# Student Performance Predictor

## Project Overview

An end-to-end supervised machine learning project that predicts student examination scores based on study hours using Simple Linear Regression.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Features

- Dataset inspection and preprocessing
- Missing value and duplicate detection
- Exploratory Data Analysis
- Correlation analysis
- Model training using an 80:20 train-test split
- Interactive score prediction
- Input validation and exception handling
- Model serialization and reuse

## Model Performance

| Metric              |  Result |
| ------------------- | ------: |
| Mean Absolute Error |  3.9208 |
| Mean Squared Error  | 18.9432 |
| R² Score            |  0.9678 |

## Machine Learning Workflow

Data Collection → Data Preprocessing → EDA → Feature Selection → Train-Test Split → Model Training → Evaluation → Prediction → Model Serialization

## Installation

Install the required dependencies:

`pip install -r requirements.txt`

Open `predictor.ipynb` in Jupyter Notebook and execute the cells sequentially.

## Example Prediction

Input: 6.7 study hours

Predicted Score: 67.70

## Limitations

The dataset contains only 25 observations, with five records used for testing. The model considers study hours as its only predictive feature. Predictions outside the observed study-hour range of 1.1–9.2 hours may be unreliable.

This project is intended for educational purposes.

## Author

Sumit Bal  
B.Tech Computer Science and Engineering (AI & ML)
