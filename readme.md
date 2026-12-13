# Water Quality Potability Prediction

## Project Overview
This project uses machine learning algorithms to predict whether a water sample is classified as potable or non-potable based on its physical and chemical properties.

## Dataset
The dataset contains 3,276 observations and 9 input features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

Target variable: `Potability`

- 0 – Non-Potable
- 1 – Potable

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)
5. AdaBoost
6. XGBoost
7. Gaussian Naive Bayes

## Methodology
- Data inspection and exploratory data analysis
- Missing-value handling using median imputation
- Feature scaling where required
- Model training and evaluation
- Stratified K-Fold cross-validation
- GridSearchCV and RandomizedSearchCV
- Model comparison using accuracy, precision, recall and F1-score
- Feature importance analysis
- Saving trained pipelines using Joblib

## Current Results
- Highest accuracy: Random Forest – 68.45%
- Highest F1-score: Decision Tree – 46.68%

## Project Structure
- `Water_Quality_Prediction.ipynb` – Main notebook
- `water_potability.csv` – Dataset
- `saved_models/` – Saved trained pipelines
- `requirements.txt` – Required Python libraries

## How to Run
1. Clone this repository.
2. Install the required libraries:
   `pip install -r requirements.txt`
3. Open the Jupyter Notebook.
4. Run the notebook cells in order.

## Important Disclaimer
This model is intended for educational and preliminary screening purposes only. Predictions do not certify drinking-water safety. Laboratory testing is necessary to determine whether water is safe for consumption.
