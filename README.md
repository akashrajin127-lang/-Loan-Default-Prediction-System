Loan Default Analysis & Prediction (Synthetic Data)
A Python project that generates synthetic loan data, performs exploratory data analysis, assigns risk levels, and builds a Linear Regression model to predict loan amounts.

Overview
This script simulates 1,000 loan records with borrower attributes such as income, interest rate, employment length, and loan purpose using the Faker library. It then analyzes the data with visualizations and trains a regression model to predict loan amounts.

Note: All data in this project is randomly generated and does not represent real-world loan or financial data.


Features

Generates 1,000 synthetic loan records across multiple borrower attributes
Performs data cleaning (null checks, duplicate removal)
Computes summary statistics (average loan, average income, max/min loan)
Assigns a Risk Level (Low / Medium / High) based on interest rate
Produces 6 visualizations:

Loan status distribution (count plot)
Loan amount distribution (histogram with KDE)
Annual income distribution (histogram with KDE)
Income vs. Loan Amount scatter plot (colored by loan status)
Risk level distribution (count plot)
Correlation heatmap (with one-hot encoded categorical features)


Trains a Linear Regression model to predict loan amount
Evaluates the model using R² score and an Actual vs. Predicted scatter plot


Requirements
Install the required libraries before running:
bashpip install pandas numpy faker matplotlib seaborn plotly scikit-learn

How to Run
In Google Colab (recommended)

Open Google Colab
Upload the .py file or paste the code into a notebook cell
Run all cells — !pip install faker plotly scikit-learn -q is already included

Locally
bashpython python_project_loan_default.py

Project Structure
python_project_loan_default.py    # Main script — data generation, EDA, and ML model

Data Schema
ColumnTypeDescriptionloan_amntintLoan amount (1,000–50,000)termintLoan term in months (36 or 60)int_ratefloatInterest rate (5%–25%)annual_incintAnnual income (20,000–150,000)emp_lengthintEmployment length in years (1–20)home_ownershipstringRent, Own, or MortgagepurposestringEducation, Business, Car, Medical, or PersonalgradestringLoan grade (A, B, C, or D)loan_statusstringFully Paid or DefaultRisk_LevelstringDerived from int_rate: Low / Medium / High Risk

Risk Level Classification
Interest RateRisk LevelBelow 10%Low Risk10% – 17.99%Medium Risk18% and aboveHigh Risk

Visualizations
ChartLibraryDescriptionLoan Status DistributionseabornCount of Fully Paid vs. Default loansLoan Amount DistributionseabornHistogram with KDE of loan amountsAnnual Income DistributionseabornHistogram with KDE of borrower incomesIncome vs. Loan AmountseabornScatter plot colored by loan statusRisk Level DistributionseabornCount of Low / Medium / High risk loansCorrelation HeatmapseabornCorrelations across numeric and encoded featuresActual vs. PredictedmatplotlibRegression model output — actual vs. predicted loans

Machine Learning Model
DetailValueModelLinear Regression (scikit-learn)Features (X)annual_inc, int_rate, termTarget (y)loan_amntTrain/Test80% / 20% split (random_state=42)MetricR² Score

Since the data is randomly generated, the R² score is expected to be close to 0, indicating no real relationship between the features and target."
<img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/4e16543c-fdc0-427d-bf41-7a08b9468e40" />
<img width="868" height="547" alt="image" src="https://github.com/user-attachments/assets/b1cd10fc-fe2a-475e-8f9d-674002db39b1" />
<img width="841" height="470" alt="image" src="https://github.com/user-attachments/assets/5fccddb4-69e5-4446-aa75-b48331c80729" />
<img width="841" height="470" alt="image" src="https://github.com/user-attachments/assets/f0a0fcd2-06a5-46ce-8060-8a1e1bfe6d27" />
<img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/d0032b46-d24e-49d8-98de-5503a1362183" />
<img width="1182" height="824" alt="image" src="https://github.com/user-attachments/assets/a0cb458b-e067-4ae9-a0b5-acaaf67fe82a" />
<img width="868" height="547" alt="image" src="https://github.com/user-attachments/assets/90c597a5-232f-494f-a7fe-0ffc0b6d39a4" />
