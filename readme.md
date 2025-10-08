# Lending Club - EDA Case Study
This project analyzes loan default risk factors for a consumer lending company using accepted loan data. The goal is to identify applicant and loan attributes most indicative of default to improve risk management and lending policy.

## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

## General Information
The project investigates key factors driving loan default risk by examining outcomes of accepted loans: Fully Paid, Current, and Charged Off.

Business problem: To understand risk factors that predict loan defaults, enabling better credit decisions and policy making for a consumer lending company.

Dataset: Loan data including applicant details, loan features, employment info, and repayment outcomes. Data cleaning involved converting string columns to numeric, handling missing values, removing leakage columns, and filtering accepted loans only.

## Conclusions
- Loan grade is a strong risk indicator; lower grades show higher default rates.
- Defaulted loans tend to have higher interest rates, supporting risk-based pricing.
- Lower income and shorter employment duration associate with increased default risk.
- Higher Debt-to-Income (DTI) ratio correlates with loan defaults.

## Technologies Used
- pandas — for data manipulation
- numpy — for numerical operations
- matplotlib — for visualizations
- seaborn — for statistical plotting

## Acknowledgements
This analysis was inspired by real-world consumer lending risk management applications.

The project workflow was developed based on standard data science and exploratory data analysis best practices.
