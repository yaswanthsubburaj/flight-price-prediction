# Flight Price Prediction Using Machine Learning

## Project Overview

This project focuses on predicting airline ticket prices using Machine Learning regression algorithms.

The objective is to estimate flight ticket prices based on airline information, source, destination, journey duration, departure time, arrival time, and number of stops.

## Dataset

- Total observations: 10,683
- Total features: 11
- Target variable: Price
- Dataset format: Excel

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Category Encoders
- Joblib

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Missing Value Treatment
4. Duplicate Removal
5. Exploratory Data Analysis
6. Feature Engineering
7. Outlier Analysis
8. Train-Test Split
9. Categorical Encoding
10. Feature Scaling
11. Model Building
12. Cross-Validation
13. Model Comparison
14. Hyperparameter Tuning
15. Model Evaluation
16. Model Saving and Loading

## Machine Learning Algorithms

- Linear Regression
- K-Nearest Neighbors
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor
- Support Vector Regression

## Best Model

Tuned XGBoost Regressor

### Final Evaluation Results

| Metric | Score |
|---|---:|
| MAE | 632.14 |
| RMSE | 1371.10 |
| R² | 0.9099 |
| MAPE | 7.30% |

## Model Persistence

The complete preprocessing and modelling pipeline was saved using Joblib.

The saved pipeline was successfully reloaded and tested using sample flight information.

## Project Files

#### Project Structure

```text
flight-price-prediction/
│
├── models/
│   └── flight_price_prediction_model.pkl
│
├── Flight Price Prediction.ipynb
├── Flight_Fare.xlsx
├── requirements.txt
└── README.md
```
## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/yaswanthsubburaj/flight-price-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd flight-price-prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open `Flight Price Prediction.ipynb` and execute the notebook cells sequentially.

## Loading the Saved Model

The trained Machine Learning model is saved using Joblib.

To load the model:

```python
import joblib

model = joblib.load('models/flight_price_prediction_model.pkl')
```

The loaded model can be used to make predictions on new flight data.

## Conclusion

The tuned XGBoost Regressor achieved an R² score of 0.9099 on the held-out test dataset.

The project demonstrates an end-to-end Machine Learning regression workflow, including data preprocessing, feature engineering, model evaluation, hyperparameter optimization, and model persistence.
