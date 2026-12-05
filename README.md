# Patient_readmission_prediction
machine Learning project predicting 30_day hospital patient readmission using Random Forest.

## Project Overview
This project focuses on developing a machine learning model to predict whether a hospital patient will be readmitted within 30 days of discharge.
The project uses Python and Scikit-learn to perform data preprocessing, exploratory data analysis, feature selection, model development and evaluation.
## Business Problem
Hospital readmissions can increase healthcare costs and affect patient outcomes.
The objective is to develop a predictive model that can help identify patients who may be at risk of readmission and support hospitals in planning appropriate follow-up care.
## Dataset
The dataset contains 3,000 hospital admission records and 10 fields.
Key variables include:
-Age
-Gender
-Admission Type
-Length of Stay
-Number of Diagnoses
-Blood Pressure
-Blood Sugar Levels
-Previous Admissions
-Readmission

The original patient dataset is not included in this repository to protect patient confidentiality.
## Tools and Technologies
-Python
-Pandas
-NumPy
-Matplotlib
-Seaborn
-Scikit-learn
-Jupyter Notebook
-Databricks

## Project Tasks

### Task 1: Data Preprocessing and Cleaning
Inspected the dataset, handled missing values, checked duplicates, prepared categorical variables and performed data preprocessing.
### Task 2: Exploratory Data Analysis
Examined numerical and categorical variables, distributions, relationships and readmission patterns.
### Task 3: Feature Selection
Applied statistical and feature-importance techniques to identify relevant predictive variables.
### Task 4: Model Development
Developed and evaluated machine learning models. Random Forest was selected and tuned using GridSearchCV with cross-validation.
### Task 5: Model Evaluation and Testing
Evaluated the selected Random Forest model using accuracy, precision, recall, F1-score, ROC-AUC, confusion matrix, ROC curve and precision-recall analysis.
## Random Forest Evaluation
The selected Random Forest model produced the following ROC-AUC results:
Evaluation
ROC-AUC
Training
0.9803
Cross-validation
0.5134
Testing
0.5400
The large difference between training and test performance indicates overfitting and poor generalisation to unseen patient records.
### Conclusion
Although the Random Forest model achieved excellent performance on the training data, its cross-validation and test results showed weak predictive discrimination.
Further improvements are necessary before the model could be considered for practical healthcare applications.
The model should not be used independently for clinical decisions.
### Disclaimer
This project is for educational and portfolio purposes only. It is not a clinically validated medical prediction system.
After pasting:
