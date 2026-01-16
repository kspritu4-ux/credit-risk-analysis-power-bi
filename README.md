# 📊 Credit Risk Analysis Project

## 📑 Table of Contents
- [📌 Project Overview](#-project-overview)

- [❓ Business Questions](#-business-questions)

- [🗂 Dataset Overview](#-dataset-overview)

- [✅ Key Takeaways](#-key-takeawayas)

- [📈 Loan Grade & Default Risk Analysis](#-loan-grade--default-risk-analysis)

- [👥 Employment & Home Ownership Analysis](#-employment--home-ownership-analysis)

- [💳 Loan Intent & Loan-to-Income Analysis](#-loan-intent--loan-to-income-analysis)

- [⏳ Credit History & Default Trends](#-credit-history--default-trends)

- [⚠️ Risk Score Analysis](#-risk-score-analysis)

- [🔮 What-If Analysis (Interest Rate Simulation)](#-what-if-analysis-interest-rate-simulation)

- [📊 Dashboard Overview](#-dashboard-overview)

- [🛠 Tools & Skills Used](#-tools-skills-used)

- [🎯 Project Outcome](#-project-outcome)

## 📌 Project Overview

This project analyzes credit risk data using Power BI to identify patterns in loan defaults, borrower risk factors, and lending behavior.
Advanced DAX calculations, segmentation, time-based analysis, and what-if simulations are combined into an interactive dashboard to support strategic lending and risk decisions.

## ❓ Business Questions

Which loan grades carry the highest default risk?

How do interest rates and loan amounts vary by credit grade?

Which borrower profiles (employment, home ownership) are riskier?

How does loan intent affect loan-to-income ratio and default risk?

How does credit history length influence defaults?

What happens to defaults when interest rate thresholds change?

## 🗂 Dataset Overview

The dataset contains borrower-level credit information including:

Loan grade (A–G)

Loan amount

Interest rate

Loan status (default / non-default)

Employment length

Home ownership

Loan intent

Income & loan-to-income ratio

Credit history length

DAX-calculated risk score

## ✅ Key Takeaways

Default rate increases sharply from Grade A (0.10) to Grade G (0.98), making loan grade a strong risk predictor.

Interest rates rise from 7.33% (A) to 20.25% (G), reflecting risk-based pricing.

Renters show the highest default rate (0.32), while homeowners have the lowest (0.07).

Medical loans have the highest loan-to-income ratio (0.16), indicating higher financial stress.

Overall default rate is 22%, with an average risk score of 6.53.

Risk scores above 9 strongly align with past credit bureau defaults.

## 📈 Loan Grade & Default Risk Analysis

Average loan amount and interest rate increase steadily from Grade A to G.

Grades E–G form the highest-risk cluster with extreme default rates.

Scatter analysis shows a positive correlation between interest rate and default rate.

Loan grade is a powerful predictor of repayment behavior.

## 👥 Employment & Home Ownership Analysis

Borrowers with 0–3 years of employment form the largest applicant group.

Renters contribute the highest number of defaults.

Mortgage holders show moderate defaults due to repayment pressure.

Homeowners (OWN) are the lowest-risk segment.

## 💳 Loan Intent & Loan-to-Income Analysis

Medical loans show the highest loan-to-income ratio (0.16).

Education loans follow with a ratio of 0.15.

Home improvement loans have the lowest ratio (0.13).

Higher loan-to-income ratios indicate greater financial stress.

## ⏳ Credit History & Default Trends

Highest default rate occurs at 0 years of credit history (0.24).

Default rates decline around 15–17 years, indicating stable repayment.

Rates rise again after 25+ years, showing a non-linear trend.

Credit history length alone is not a linear risk indicator.

## ⚠️ Risk Score Analysis

Average risk score: 6.53, indicating moderate overall portfolio risk.

Higher risk scores strongly correlate with past defaults.

Lower income borrowers tend to show higher risk scores.

Risk scores vary minimally by loan intent (range 6.51–6.62).

## 🔮 What-If Analysis (Interest Rate Simulation)

Lower interest thresholds (4–6%) show highest simulated defaults (~29K).

Defaults decline sharply as thresholds increase.

Above 15–20%, simulated defaults approach zero.

Demonstrates how interest-rate filtering impacts portfolio exposure.

## 📊 Dashboard Overview
<img width="1885" height="1125" alt="image" src="https://github.com/user-attachments/assets/2f87736c-2f29-494d-a13b-5afe809fe2e0" />

<img width="1885" height="1125" alt="image" src="https://github.com/user-attachments/assets/e43b19fc-a552-4627-a115-36eaa1831958" />

The interactive Power BI dashboards highlights:

Average Loan Amount: 9.59K

Average Interest Rate: 11.01%

Average Risk Score: 6.53

Overall Default Rate: 22%

Loan-to-Income Ratio: 0.15

Dashboard Features

Filters by loan grade, loan intent, home ownership, and credit history

Default trends and borrower risk segmentation

What-if interest rate simulation

Secure access using Row-Level Security (RLS)

## 🎥 Presentation Walkthrough:
https://youtu.be/Wp5nfliGYOw

## 🛠 Tools & Skills Used

Power BI

DAX (CALCULATE, FILTER, AVERAGE, custom risk score)

What-If Parameters

Interactive Dashboards

Row-Level Security

Analytics Skills

Credit Risk Analysis

KPI & Default Metrics

Segmentation & Time-Series Analysis

Business Risk Interpretation

## 🎯 Project Outcome

This project demonstrates strong capability in credit risk analytics using Power BI, transforming complex borrower data into clear, decision-ready insights. It showcases analytical thinking, financial risk understanding, and stakeholder-focused dashboard design.
