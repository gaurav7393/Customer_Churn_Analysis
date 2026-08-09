# Customer Churn Analysis

## Project Title
**Customer Churn Analysis — SQLite + Python (Pandas, Seaborn, Matplotlib)**

## Objective
To analyze customer, subscription, and support-ticket data from a SQLite database in order to:
- Measure overall customer churn and retention rates
- Identify which customer segments (plan type, contract type, acquisition/subscription source, state) churn the most
- Quantify revenue at risk from churned customers
- Test whether support escalations are correlated with churn, to support proactive retention efforts
- Score each customer into a churn-risk tier (low / medium / high) based on their churn score

## Tools & Technologies Used
- **Python 3** — core language for the analysis
- **Pandas / NumPy** — data cleaning, merging, and feature engineering
- **SQLite3** — connecting to and querying `customer_churn.db` directly with SQL
- **Matplotlib & Seaborn** — churn trend line, bar charts, correlation heatmap, pairplot, and facet (catplot) visualizations
- **Jupyter Notebook** (`Churn_Analysis.ipynb`) — end-to-end interactive analysis environment

## Data
Source: `customer_churn.db` (SQLite), with three raw tables:
| Table | Contents |
|---|---|
| `db_customer` | customerid, name, country, state, gender, date of birth, interests, pincode |
| `db_subscription` | subscription/renewal/cancellation dates, plan_type, contract_type, cancellation_reason, monthly_charges, cltv, churn_score |
| `db_support` | customerid, complaint_date, escalations (Y/N), csat_score |

The three tables were cleaned (missing values handled, dates typed, duplicates removed) and merged on `customerid` into a single analytical dataset of **21 unique customers**.

## Methodology
1. **Data Cleaning** — renamed columns, dropped fully/mostly-null columns (`interests`, `pincode`), converted date columns to datetime, standardized gender labels, filled missing `country` via a state→country lookup, and de-duplicated support tickets (kept latest complaint per customer while preserving a `complaint_count`).
2. **Feature Engineering** — created `churn_flag`, `complaint_count`, `Customer_Age`, `Tenure`, and a `churn_risk` tier (low / medium / high) from `churn_score`.
3. **Analysis** — computed churn rate, retention rate, ARPU, revenue at risk, average tenure, escalation rate, and average complaints per customer; broke churn down by plan type, subscription source, and state.
4. **Visualization** — churn-by-month trend, churn-by-plan and churn-by-state bar charts, a correlation heatmap of numeric/encoded churn drivers, a pairplot, and a catplot comparing monthly charges across plan type, gender, and churn-risk tier.

## Highlighted Key Insights
- **Overall churn rate: 28.57%** (retention: 71.43%) across the 21-customer dataset.
- **Plan type matters:** Basic-plan customers churn at **60%**, versus **22.22%** for Standard and just **14.29%** for Premium — Basic subscribers are by far the highest-risk segment.
- **Acquisition source matters more:** Referral-acquired customers churn at **83.33%**, Paid at **16.67%**, and Organic at **0%** in this sample.
- **State-level hot spots:** Karnataka (100%), Meghalaya (66.67%) and Telangana (50%) show the highest churn; several states recorded no churn at all.
- **Escalations predict churn:** correlation between support escalations and churn is **0.77** — a strong positive relationship — and escalations also correlate with churn-risk tier at **0.73**.
- **Revenue at risk:** churned customers represent **$73.94/month** in lost recurring revenue, against an overall ARPU of **$18.85/month**.
- **Average customer tenure** across the dataset is roughly **1,505 days (~4.1 years)**.
- Cancellations are not evenly distributed through the year — a visible spike occurs around **September**, with isolated single cancellations in February, May, October, and November.

## Conclusion
Basic-plan subscribers, referral-acquired customers, and customers who escalate a support complaint are the three clearest churn-risk signals in this dataset. Prioritizing retention offers for Basic-plan and referral-sourced customers, and building a proactive follow-up process for escalated support tickets, are the most actionable levers suggested by the data. Because the current dataset covers only 21 customers, these findings are directional; the same cleaning → feature engineering → churn-scoring pipeline is designed to scale to a larger production dataset for statistically robust conclusions.

## Project Structure
```
├── Report/
│   └── Customer_Churn_Analysis_Report.docx   # Full formatted report with charts
├── Churn_Analysis.ipynb                      # Source analysis notebook
├── customer_churn.db                         # Source SQLite database
├── README.md
└── requirements.txt
```

## Note on Deliverables
This README, the requirements file, and the report were generated directly from the analysis and outputs already present in `Churn_Analysis.ipynb` and `customer_churn.db`, plus the three dashboard/chart screenshots supplied. No Power BI (`.pbix`) file was included in the uploaded materials, so it was not used as a source for this report — if you'd like the report or README to also reflect a Power BI dashboard, please upload the `.pbix` file (or export its visuals) and it can be incorporated.
