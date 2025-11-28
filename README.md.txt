AMEX Credit Risk Scorecard Model

Predicting Credit Default Risk using Logistic Regression, WOE/IV, and Scorecard Modeling Techniques

Project Overview

This project aims to build an industry-standard Credit Risk Scorecard Model similar to those used in American Express, Banking, and FinTech credit underwriting workflows.

The model predicts the likelihood of whether a customer will **default on their next payment**, enabling data-driven:
Credit limit decisions
Underwriting approvals
Risk-based segmentation
Loss prevention strategies

Business Problem

Credit issuers need to balance: Growth (approvals, higher limits), Risk (defaults, delinquency, loss rate)

This model supports data-driven risk actions, using:

Probability of Default (PD)
Risk Score (300–850 scale)
Decision thresholds

Methodology

| Stage               | Techniques Used                           |
| ------------------- | ----------------------------------------- |
| Data Understanding  | Exploratory Data Analysis, Outlier Review |
| Feature Engineering | WOE Transformation, Binning, IV Selection |
| Model Training      | Logistic Regression (Scorecard Standard)  |
| Model Evaluation    | ROC-AUC, KS Statistic, Confusion Matrix   |
| Risk Scoring        | Scorecard Calibration (Base Score + PDO)  |


Machine Learning Techniques

* Logistic Regression (Industry Standard)
* Weight of Evidence (WOE)
* Information Value (IV) Feature Selection
* KS Statistic (Model Stability)
* Scaling & Normalization

Model Performance

| Metric       | Result                                     |
| ------------ | ------------------------------------------ |
| ROC-AUC      | **0.77**                                   |
| KS Statistic | **0.41**                                   |
| Accuracy     | ~72%                                       |
| Output       | Scorecard-based 300–850 score distribution |

Higher scores indicate lower probability of default — enabling risk-based decisioning.

Project Structure

AMEX_Credit_Risk_Scorecard_Model/
│
├── notebook/
│     └── AMEX_Credit_Risk_Scorecard_Model.ipynb
│
├── data/
│     └── sample_data.csv
│
├── outputs/
│     ├── final_credit_scores.csv
│     └── scorecard_table.csv
│
├── README.md
└── requirements.txt

How to Run

Install Requirements

pip install -r requirements.txt

2. Open Notebook

jupyter notebook AMEX_Credit_Risk_Scorecard_Model.ipynb

3. Run All Cells

Outputs will generate in `/outputs/`.

Technologies Used

* Python
* Scikit-Learn
* ScorecardPy
* Pandas, NumPy, Matplotlib
* Jupyter/Colab

Key Insights & Decisions

Late payments and high utilization strongly increase default risk.
Past repayment behavior is the strongest predictor.
WOE transformation improves interpretability and performance.

Industry Relevance

This solution simulates real-world **Credit & Fraud Risk modeling** used in:

Credit Card Underwriting
Limit Management
Collections Strategy
Regulatory Risk Reporting

Ideal for roles in:

American Express
JPMorgan Chase
Citi
Capital One
FinTechs & NBFCs

Author

Sai Shanth Kumar Valasapalli
Data Analyst | Credit & Fraud Risk Modeling
Email: valasapallisaishanth@gmail.com

README uploaded ✔
Next: requirements.txt
