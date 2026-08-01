# Telco Customer Churn Analysis

Exploratory analysis of ~7,000 telecom customers to identify key drivers of customer churn.

## Tools
Python, pandas, matplotlib, Google Colab

## Data Cleaning
Identified and resolved a hidden data quality issue: 11 rows with blank `TotalCharges` (stored as spaces, missed by standard null checks). Investigation showed these were new customers with 0 tenure; filled with 0 rather than dropped.

## Key Findings
- **Contract type:** Month-to-month customers churn ~15x more than two-year contract customers (~43% vs ~3%)
- **Monthly charges:** Churned customers pay ~₹13/month more on average
- **Support add-ons:** Customers without TechSupport/OnlineSecurity churn ~3x more (~42% vs ~15%)
- **Internet type:** Fiber optic customers churn over 2x more than DSL customers (~42% vs ~19%)

## Recommendation
Target month-to-month, Fiber optic customers without support add-ons — the highest-risk segment — with discounted annual contract offers or bundled TechSupport/OnlineSecurity to reduce churn.

## Files
`churn_analysis.ipynb` — full notebook: cleaning, analysis, and visualizations
