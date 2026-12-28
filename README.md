# Customer Retention & Churn Analysis

Future Interns, Data Science & Analytics, Task 2

## Objective
Find churn patterns, retention trends and churn reasons for a subscription business, and suggest ways to reduce customer loss.

![Dashboard](dashboard.png)

## Dataset
RavenStack, a synthetic SaaS dataset by River @ Rivalytics. It has five tables: accounts, subscriptions, feature usage, support tickets and churn events. The findings describe this dataset, not a real company.

## Tools
Python, Jupyter Notebook, Power BI

## Key Metrics
| Metric | Value |
|---|---|
| Total Accounts | 500 |
| Churned Accounts | 352 |
| Churn Rate | 70.4% |
| Retention Rate | 29.6% |
| Median Days to First Churn | 81.5 |
| Ended Subscriptions | 486 (about 10%) |

"Churned" means an account with at least one churn event.

## Key Insights
- Price is the top churn reason (32.5% of 600 churn events).
- Missing product features (19%) and customer support (17.3%) come next.
- Newer signup cohorts retain worse: 1-month retention fell from about 98% (2023 Q2) to about 67% (2024 Q4).
- DevTools has the highest churn rate (73.5%) and HealthTech the lowest (66.7%).
- Subscription churn is similar across all plans, at about 10%.

## Recommendations
- Review pricing and offer annual or flexible plans.
- Improve onboarding in the first 90 days.
- Build the most requested missing features.
- Improve support response and quality.
- Follow up with new accounts every month.

## Project Structure
- `Data/` - dataset
- `Notebook/` - analysis notebook
- `dashboard/` - Power BI dashboard (.pbix)
- `images/` - charts
- `dashboard.png` - dashboard screenshot
