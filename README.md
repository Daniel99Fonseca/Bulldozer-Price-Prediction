# Bulldozer Price Prediction

Machine learning project for predicting **bulldozer auction prices** using historical sales data and Random Forest regression.

## Overview

This project uses the Kaggle **Blue Book for Bulldozers** dataset to predict future auction prices from machine characteristics and previous sales.

### What was done

* **Data Exploration**: Analysis of 412,698 observations and 53 variables.
* **Data Preprocessing**: Missing-value handling, categorical encoding and feature engineering.
* **Temporal Features**: Extraction of year and month information from sale dates.
* **Time-Based Validation**: Training on data before 2012 and validation on 2012 sales.
* **Random Forest Regression**: Training and evaluation of tree-based regression models.
* **Hyperparameter Tuning**: Optimization of Random Forest parameters.
* **Model Evaluation**: RMSLE, MAE and R² used to assess performance.

## Final Model

The final Random Forest model achieved:

| Metric | Validation |
| ------ | ---------: |
| RMSLE  |     0.2462 |
| MAE    |   5,951.67 |
| R²     |     0.8823 |

The model was configured with **40 trees**, `min_samples_split=14` and `max_features=0.5`.

## Tech Stack

**Python · Pandas · NumPy · Scikit-learn · Matplotlib · Jupyter Notebook**

## Dataset

The project uses the **Blue Book for Bulldozers** dataset from Kaggle.

## Project Structure

```text
Bulldozer-Price-Prediction/
└── bulldozer_price_regression.ipynb
```

## Focus

**Regression · Feature Engineering · Time-Based Validation · Random Forest · Hyperparameter Tuning**
