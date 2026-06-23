# Machine Learning Prediction: Titanic Survival

## Project Overview
This project builds, trains, and evaluates a machine learning pipeline designed to predict passenger survival outcomes based on historical data. The objective is to properly preprocess raw data, handle missing values, encode categorical variables, and mathematically compare multiple classification algorithms to find the most highly optimized predictive model.

## Dataset
Dataset sourced from Kaggle: **Titanic - Machine Learning from Disaster**.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
* **Environment:** Google Colab

## Machine Learning Models Evaluated
The following three classification algorithms were trained and evaluated on an 80/20 train/test split:
1. Logistic Regression
2. Random Forest Classifier
3. K-Nearest Neighbors (KNN)

## Final Results & Conclusion
The **Random Forest Classifier** emerged as the absolute best-performing model, achieving the highest accuracy (**82.1%**) and the highest precision (**80.8%**) across the testing data. 

It significantly outperformed both Logistic Regression and KNN because Random Forest is an ensemble learning algorithm that easily captures complex, non-linear relationships in the data (such as the interaction between age, gender, and ticket class) without struggling with mixed categorical and unscaled numerical data.
