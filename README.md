# **Credit Risk \& Loan Default Dashboard**



#### Business Problem:

Loan defaults pose significant financial risk to lending institutions. This dashboard helps risk analysts identify high-risk borrower profiles, monitor portfolio health, and support data-driven lending decisions across borrower segments, loan grades, and credit history indicators.



#### Dataset:

* Source: Kaggle — Credit Risk Dataset
* Records: 28,638 loan applications (after data cleaning)
* Features: 13 columns including borrower demographics, loan details, and credit history
* Target Variable: 'loan\_status' — 0 = Paid, 1 = Default



#### Tools Used:

* Power BI — Dashboard development \& DAX measures
* Excel — Data cleaning \& preparation



#### Key KPIs:



* Total Loan Applications - 28,638
* Overall Default Rate - 21.66% 
* Average Interest Rate - 11.04% 
* Average Loan Amount- $9,656 
* Average Borrower Income - $66,649 



#### Key Findings:



**Loan grade** is the strongest predictor of default in this dataset:



A - 9.61%

B - 15.88%

C - 20.30%

D - 59.21%

E - 64.60%

F - 69.86%

G - 98.31%



Grade G loans default at an alarming rate of 98.31% — nearly every loan issued at this grade results in a default.



**Home Ownership Risk by Default Rate:**



RENT - 31.23%

OTHER - 28.72%

MORTGAGE - 12.58%

OWN - 6.66%



Renters are nearly 5x more likely to default than outright property owners.



**Loan Purpose Risk by Default Rate:**



DEBT CONSOLIDATION - 28.39%

MEDICAL - 26.85%

HOME IMPROVEMENT - 25.67%

PERSONAL - 19.75%

EDUCATION - 17.02%

VENTURE - 14.62%



Debt consolidation and medical loans carry the highest default risk by purpose.



**Borrowers by default history:**



Yes (Y) - 37.76%

No (N) - 18.17%



Borrowers with a prior default history are twice as likely to default again — making this one of the strongest individual risk signals.



**Dashboard Pages:**



*Page 1 — Executive Risk Summary:*

High-level KPI cards, default rate by loan grade, loan purpose breakdown, and loan status by home ownership.



*Page 2 — Borrower Risk Profile:*

Default rate by employment length, age group, and income range. Debt-to-income ratio vs default rate scatter plot.



*Page 3 — Credit Risk Indicators:*

Credit history length vs default rate, average interest rate by loan grade, prior default history analysis, and high-risk borrower summary table.



**Dashboard Preview:**

Page 1 — Executive Risk Summary



Page 2 — Borrower Risk Profile



Page 3 — Credit Risk Indicators

