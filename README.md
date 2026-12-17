# Jamii Mobile: Customer Churn Analysis

An end-to-end Python analysis of customer churn for **Jamii Mobile**, a fictional Kenyan mobile operator, using 2025 data. The project inspects five raw datasets, cleans them, and explores where customers leave and which signals set churned customers apart from retained ones. An executive PowerPoint deck summarises the results for managers and decision makers.

> **Note:** All data in this project is synthetic.

## Business questions

1. Which plans lose the most customers?
2. Which regions are most at risk?
3. Do network quality, billing behaviour and support tickets set churned customers apart?

## Key findings

| Area | Finding |
|---|---|
| Overall churn | **21.7%** of customers churned (1,087 of 5,000) |
| By plan | Prepaid plans churn most: Prepaid Basic **25.4%**, Prepaid Plus 21.8%, Postpaid Standard 20.0%, Postpaid Premium 14.5% |
| By region | Turkana **33.8%**, Garissa 28.2%, Nyeri 24.8%, Kisumu 22.2%, Nakuru 19.8%, Mombasa 19.6%, Eldoret 19.1%, Nairobi **17.5%** |
| Network (Eldoret) | Dropped-call rate peaked at 5.67% in July 2025 (4.06% in August) against 2.1% to 2.8% in other months; outages reached 13 and 14 hours in July and August |
| Billing | Late or unpaid bills: **13.6%** for churned customers vs 8.4% for retained |
| Support | Average tickets per customer: 2.03 for churned vs 1.84 for retained |

Eldoret's overall churn (19.1%)
## Implications and recommended actions

These follow directly from the findings above.

- **Prepaid plans:** prioritise retention efforts on prepaid customers, starting with Prepaid Basic.
- **Turkana, Garissa and Nyeri:** investigate what drives churn there. This analysis does not yet explain why.
- **Payment and support signals:** monitor late or unpaid bills as an early-warning signal and track tickets as a secondary one (the ticket gap is smaller).
- **Eldoret:** review the July to August incident and keep monitoring regional network KPIs.

## Data

Five raw CSV files are used (row counts before and after cleaning):

| Table | Description | Raw rows | Clean rows |
|---|---|---|---|
| `customers` | Region, plan, age group, signup and churn dates, churn flag | 5,060 | 5,000 |
| `billing` | Monthly charges, discounts, payment status, days late | 53,319 | 52,790 |
| `usage` | Monthly data (GB), call minutes, SMS count | 53,160 | 52,878 |
| `network_quality` | Monthly dropped-call rate, data speed and outage hours by region | 96 | 96 |
| `support_tickets` | Category, status, resolution hours, satisfaction score | 9,395 | 9,395 |

Tables join on `customer_id` (customers, billing, usage, tickets) and on `region` plus month (network quality).

## Workflow

| Notebook | Purpose |
|---|---|
| `01_Data_Inspection_&_Understanding.ipynb` | Load the raw files; check shape, data types, missing values, duplicates, numeric ranges and messy text labels |
| `02_Data_Cleaning_&_Preparation.ipynb` | Fix the issues found and save cleaned files to `data/processed/` |
| `03_Exploratory_Analysis_&_Insights.ipynb` | Calculate churn rate and compare churn by plan, region, network quality, billing and support tickets |

### Data issues found and how they were handled

- **Duplicates:** exact duplicate rows were dropped in the customers, billing, usage and tickets tables.
- **Inconsistent text:** whitespace and casing were standardised (for example region, plan, churn status, payment status and ticket category).
- **Missing values:** missing `age_group` set to "Unknown", missing `discount_kes` set to 0, and missing `call_minutes` filled with the median.
- **Mixed date formats:** `signup_date` was parsed into a single date type; other date columns were converted to dates.
- **Impossible or extreme values:** negative monthly charges were removed, `data_used_gb` above 500 GB was removed, data speeds above 200 Mbps were treated as missing and interpolated within each region, and negative resolution times were set to missing.
- **New field:** `churned_flag` (1 = churned, 0 = retained).

## Project structure

```
.
├── data/
│   ├── raw/          # customers, billing, usage, network_quality, support_tickets
│   └── processed/    # clean_*.csv files written by Notebook 2
├── notebooks/
│   ├── 01_Data_Inspection_&_Understanding.ipynb
│   ├── 02_Data_Cleaning_&_Preparation.ipynb
│   └── 03_Exploratory_Analysis_&_Insights.ipynb
├── report/           # executive PowerPoint deck
└── README.md
```

The notebooks read data with relative paths (`../data/raw/` and `../data/processed/`), so run them from inside the `notebooks/` folder.

## How to run

1. Install Python 3 and the dependencies: `pip install pandas matplotlib jupyter`
2. Place the five raw CSV files in `data/raw/`.
3. Run the notebooks in order: 01, then 02 (which writes the cleaned files), then 03.

## Tools

Python, pandas, matplotlib, Jupyter Notebook.

## Executive deck

A 7-slide executive presentation in the `report/` folder (objective and KPIs, churn by plan, churn by region, Eldoret network trend, billing and support signals, and recommendations) is available in black and gold and in navy blue and teal.



