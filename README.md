# Explainable Machine Learning for Heart Disease Prediction

## Project Overview

We are studying how machine learning and Explainable Machine Learning can be used to classify heart disease. We. Tested four supervised machine learning algorithms with the UCI Heart Disease dataset.

SHAP (SHapley Additive exPlanations) is used to explain model predictions and increase transparency.

## Objectives

- Develop and compare machine learning classifiers.

- Create reproducible data preprocessing pipelines.

- Assess model performance with stratified cross‑validation.

- Find influential features using Explainable Machine Learning.

- Explain model predictions with SHAP.

## Dataset

- Source: UCI Machine Learning Repository

- Dataset: Cleveland Heart Disease

- Total records: 303

- Input features: 13

- Training records: 242

- Testing records: 61

- Classification: Binary

Original target labels were converted into two classes:

- 0: Absence of heart disease

- 1: Presence of heart disease

Dataset source:

https://archive.ics.uci.edu/dataset/45/heart+disease

## Technologies Used

- Python

- NumPy

- Pandas

- Scikit‑learn

- XGBoost

- SHAP

- Matplotlib

- Seaborn

- Google Colab

- Joblib

## Methodology

1. Acquire the dataset

2. Explore the data

3. Convert target to binary

4. Split data into training and testing with 80% training and 20% testing, keeping class balance

5. Fill values

6. Standardize features. Apply one‑hot encoding

7. Train machine learning models

8. Perform stratified cross‑validation

9. Evaluate model performance

10. Interpret models with SHAP

Preprocessing and model training were integrated into pipelines to prevent data leakage during cross‑validation.

## Machine Learning Models

- Logistic Regression

- Decision Tree

- Random Forest

- XGBoost

## Experimental Results

| Model | Accuracy | Precision | Recall F1 Score | ROC‑AUC | CV ROC‑AUC |

|---|---:|---:|---:|---:|---:|---:|

| Logistic Regression | 86.89% | 81.25% | 92.86% | 86.67% | 0.9578 | 0.9065 |

| Random Forest | 88.52% | 83.87% | 92.86% | 88.14% | 0.9334 0.8888 |

| XGBoost | 85.25% | 78.79% | 92.86% | 85.25% | 0.9177 | 0.8630 |

Decision Tree | 75.41% | 68.57% | 85.71% | 76.19% | 0.7619 | 0.7001 |

## Model Selection

Logistic Regression was chosen as the model because it had the highest average cross‑validation ROC‑AUC of 0.9065 and the lowest cross‑validation standard deviation of 0.0197.

Even though Random Forest had the test accuracy, Logistic Regression showed better discrimination and more consistent cross‑validation results in this experiment.

## Explainable Machine Learning Using SHAP

SHAP was used on the chosen Logistic Regression model to look at feature importance and individual predictions.

### Global Feature Importance

![SHAP Feature Importance](Visualizations/shap_importance.png)

The count of vessels seen by fluoroscopy was the most important feature, with a mean absolute SHAP value of about 1.17.

### SHAP Beeswarm Plot

![SHAP Beeswarm](Visualizations/shap_beeswarm.png)

The beeswarm plot shows how big and which way each feature contributes across the test data.

### Individual Prediction Explanation

![SHAP Waterfall](Visualizations/shap_waterfall.png)

The waterfall plot shows how each feature changes the model output from the baseline log‑odds to the prediction.

## Repository Structure

explainable-heart-disease-prediction/

|

|-- Models/

|-- Results/

|-- Visualizations/

|-- Explainable_Heart_Disease_Prediction.ipynb

|-- requirements.txt

|-- README.md

|-- LICENSE

## Installation

Clone the repository:

git clone https://github.com/Huzaifa484/explainable-heart-disease-prediction.git

Install the required dependencies:

pip install -r requirements.txt

Open the Jupyter notebook locally or on Google Colab. Run the cells one by one.

## Key Findings

- Logistic Regression reached the cross‑validation ROC‑AUC.

- Random Forest reached the highest test accuracy.

- More complex models did not always beat models on this dataset.

- SHAP gave clear global and individual feature contributions.

- Model interpretability adds to normal performance evaluation.

## Limitations

- The dataset has 303 records.

- No external clinical validation was done.

- The model classifies existing disease labels of predicting future disease onset.

- SHAP explanations describe how the model behaves but do not prove medical causation.

- Some features need clinical exams and are not directly obtainable from wearable sensors.

## Future Work

- Evaluate how well the model works on separate datasets.

- Look into how to tweak the model’s hyperparameters.

- Check how well the model’s predictions are calibrated and whether the model treats all groups fairly.

- Look at ways to explain what the model is doing.

- Test different models by using repeated cross‑validation.

## Disclaimer

This project is made for academic and educational use. It is not a validated medical diagnostic system and should not be used for medical decision‑making.

## Author

Huzaifa Babar

Computer and Information Systems Engineering

NED University of Engineering and Technology

## License

MIT License
