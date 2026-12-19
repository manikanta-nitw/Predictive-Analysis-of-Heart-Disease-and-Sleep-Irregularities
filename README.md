![Heart & sleep · KNIME · Classification · Data preparation](./docs/portfolio-cover.svg)

# Heart disease and sleep analysis with KNIME

**Where do missing values enter the workflow?**

Follow the data from cleaning to the train/test partition. The two public datasets support an exploratory learning project, not a clinical assessment.

[Manikanta Mommileti](https://github.com/manikanta-nitw)  ·  [Project directory](https://github.com/manikanta-nitw#project-directory)

---

## Abstract

Using the KNIME Analytics Platform, this project develops an intelligent predictive system to analyze and forecast the risk of heart disease and sleep irregularities. The dataset—containing cardiovascular parameters and sleep-related attributes—is cleaned, transformed, and processed using KNIME’s workflow-based machine learning environment.

A Random Forest classifier was selected due to its strong performance on healthcare data, offering reliable predictions and handling complex feature interactions. The workflow includes:

- Data preprocessing

- Handling missing values

- Feature engineering

- Partitioning into training/testing sets

- Model training & evaluation

The model predicts individuals with a higher likelihood of heart disease by examining sleep behavior patterns along with attributes such as age, blood pressure, cholesterol, and lifestyle indicators.
This analysis reinforces the connection between sleep health and cardiovascular health, supporting early detection and preventive healthcare efforts.

## Introduction

Heart disease remains a leading global cause of mortality. Recent studies emphasize that irregular sleep patterns significantly increase cardiovascular risk. This project aims to build a predictive model that evaluates heart disease risk based on sleep patterns combined with clinical and lifestyle health indicators.

Using KNIME, the entire data science pipeline—preprocessing, feature engineering, model evaluation, and visualization—is designed efficiently. KNIME’s node-based environment makes it easy to automate large data workflows and derive meaningful insights from healthcare data.
This project ultimately demonstrates how machine learning can enhance early risk detection and support preventive medical decision-making.

## Data Flow

## Related Work
## Predictive Analytics in Healthcare

Predictive analytics plays a central role in early disease detection, personalized treatment planning, and outcome monitoring. Machine learning techniques help identify critical risk factors — such as sleep irregularities — that influence cardiovascular health.

## Heart Disease Prediction Models

Existing research commonly uses Decision Trees, Random Forest, Logistic Regression, and SVM for predicting heart disease.
Random Forest, in particular, shows high accuracy.
In KNIME, the Random Forest Learner and Scorer nodes enable efficient training and evaluation on these health-related datasets.

## Sleep Disorders & Cardiovascular Health

Studies show strong correlations between poor sleep patterns and increased risk of hypertension, diabetes, and heart disease.
In KNIME, sleep-related datasets are processed with nodes like Missing Value, Column Filter, and Time-series operators, enhancing prediction accuracy and feature relevance.

## Experimentation & Workflow

The KNIME workflow is composed of the following key nodes and steps:

CSV Reader – Loads heart disease & sleep datasets

Column Filter – Removes irrelevant attributes

Missing Value – Handles missing or incomplete data

Rule Engine – Creates new risk-related features

Partitioning – Splits data into training/testing sets

Random Forest Learner – Builds the predictive model

Random Forest Predictor – Predicts outcomes

Scorer – Evaluates accuracy, sensitivity, specificity

Joiner – Merges actual vs predicted values

CSV Writer – Exports results for documentation

🧩 Workflow
![Dataflow](IMAGES/Knime-dataflow.jpg)
![Workflow](IMAGES/Knime-WorkFlow.jpg)

## ROC Curve
![ROC Curve](IMAGES/ROC-Knime.jpg)
## Results
![Results](IMAGES/Results.jpg)
## Conclusion

This project demonstrates the effectiveness of applying machine learning—especially the Random Forest model—on multidimensional healthcare and sleep datasets. Accurate preprocessing and carefully selected features significantly improved prediction performance.

The workflow highlights the importance of:

- Appropriate partitioning

- Strong feature engineering

- Effective model evaluation

The workflow explores associations within the datasets. Clinical validation is outside its scope.
Future enhancements may include integrating real-time sleep data from wearable devices and exploring deep learning approaches for improved predictive accuracy.

## References

Sleep & Lifestyle Dataset (Kaggle):
https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset

Heart Disease Dataset (Kaggle):
https://www.kaggle.com/datasets/aasheesh200/framingham-heart-study-dataset
