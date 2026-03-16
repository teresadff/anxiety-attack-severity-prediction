# Anxiety Attack Severity Prediction

This project was developed as part of a university machine learning course. The goal was to build predictive models capable of estimating the severity of anxiety attacks using behavioral and physiological indicators.

The project explores how machine learning can support health insurers in identifying individuals at risk of severe anxiety episodes and enabling preventive interventions.

## Business Problem

Health insurers face increasing costs related to mental health disorders, particularly anxiety-related incidents. Predicting the severity of anxiety attacks can help insurers proactively identify high-risk individuals and offer preventive support.

By shifting from reactive treatment to preventive care, insurers can both reduce costs and improve patient outcomes.

## Methods

The analysis follows a complete machine learning workflow:

1. Exploratory Data Analysis (EDA)
2. Feature engineering and preprocessing
3. Model development
4. Model evaluation and comparison

Three models were implemented:

- Logistic Regression (baseline interpretable model)
- Random Forest
- XGBoost

Models were evaluated using metrics including accuracy, precision, recall, F1-score, and AUC.

## Key Insights

Lifestyle and physiological indicators such as:

- breathing rate
- stress level
- sleep hours
- physical activity
- caffeine intake

emerged as strong predictors of anxiety severity.

Among the tested models, the Random Forest achieved the best balance between predictive performance and recall for severe cases.

## Repository Structure

- `notebook.ipynb` – full analysis and model development
- `feature_engineering.py` – preprocessing and feature transformation
- `model.pkl` – trained Random Forest model
- `requirements.txt` – Python dependencies

## Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Academic Context

This project was developed as part of a university machine learning assignment focusing on applying classification algorithms to a real-world healthcare analytics problem.
