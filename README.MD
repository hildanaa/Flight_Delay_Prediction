Flight Delay Analysis

This project explores factors influencing commercial airline delays and builds predictive models to estimate flight delay times. Using flight records, weather indicators, and airport characteristics, the goal is to understand the key drivers of delays and evaluate model performance.

The included notebook walks through each step of the workflow, from data cleaning to model evaluation.


Analysis Workflow
1. Data Understanding

Import and inspect raw flight and weather datasets
Identify missing values, data types, and basic distributions
Explore delays by airline, airport, and time of day

2. Data Cleaning

Handle missing or inconsistent values
Remove outliers where necessary
Standardize column formats (dates, categoricals, etc.)

3. Feature Engineering

Extract time-based features (day, month, hour, season)
Encode airline and airport categories
Merge external datasets (e.g., weather, holiday schedules)

4. Modeling

Compare baseline models
Train predictive models such as:
Linear Regression
Random Forest
Gradient Boosting
Evaluate using MAE, RMSE, and R²

5. Results & Insights

Identify key features driving delays
Visualize model performance
Discuss limitations and opportunities for improvement

Tech Stack

Python 3.x
Pandas, NumPy
Scikit-learn
Matplotlib, Seaborn
Jupyter Notebook


Key Findings 

Weather conditions significantly affect delays
Certain airports consistently experience higher delays
Early morning flights are less likely to be delayed


Future Improvements

Add deep learning models
Use real-time weather APIs
Deploy as a web app (Streamlit or Flask)
Add hyperparameter optimization (Optuna/GridSearchCV)

Author

Hildana Kebede
hildana.kebede@student.ie.edu