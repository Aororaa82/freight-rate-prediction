# Freight Rate Prediction

## Overview
A machine learning project that predicts freight transportation rates using historical load data.

## Dataset
- `Data/train-test.csv`: 48,000 labelled records.
- `Data/validation.csv`: 12,000 records requiring predictions.
- `Data/december-chart-inputs.csv`: 31 December scenario records with predicted rates.

## Exploratory Data Analysis
The analysis explored freight rate distributions, missing values, outliers, equipment types, routes, and monthly trends. Distance had the strongest positive correlation with freight rates.

## Data Preparation
- Missing numerical values handled through median imputation.
- Missing categorical values handled through most-frequent imputation.
- Date converted into month and day features.
- Categorical features encoded using One-Hot Encoding.
- Preprocessing performed through a machine learning pipeline.

## Models Evaluated
- Linear Regression
- Random Forest Regressor
- Extra Trees Regressor

Linear Regression achieved the best internal evaluation results.

## Validation Strategy
The 48,000 labelled records were split into 80% training and 20% testing data using `random_state=42`.

Evaluation metrics:
- MAE
- RMSE
- R-squared

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 157.50 | 631.23 | 0.8244 |
| Random Forest | 158.17 | 670.59 | 0.8018 |
| Extra Trees | 167.81 | 737.77 | 0.7601 |

## Project Structure
- `Data/`: Input datasets.
- `notebooks/`: Exploration, modelling and validation predictions.
- `scorer_results/`: December prediction chart.
- `score.py`: Assessment scoring script.
- `requirements.txt`: Python dependencies.

## Installation

```bash
pip install -r requirements.txt

