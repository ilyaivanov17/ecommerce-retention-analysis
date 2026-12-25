# E-commerce Retention Analysis

**Product analytics case study | Python · Pandas · Plotly · Jupyter**

## Problem → Solution → Metric

**Problem.** Transaction tables show revenue and order volume, but do not by themselves explain whether customers return, how repeat purchasing differs from short-term cohort activity, or where revenue is concentrated.

**Solution.** A reproducible notebook that cleans order-line data, aggregates it to invoice/customer grain, calculates customer-level repeat purchasing, builds monthly acquisition cohorts and visualises sales mix and cohort activity.

**Observed result (public 1,000-row sample).**

| Metric | Result |
|---|---:|
| Order-line records | 1,000 |
| Distinct orders | 979 |
| Distinct customers | 654 |
| Customers with 2+ distinct orders | 229 |
| Repeat-customer rate | 35.0% |
| Sample revenue | $243,960.06 |
| Average order value | $249.19 |
| Sample profit margin | 11.5% |
| Month-1 cohort activity | 1.89% of customers in cohorts with follow-up |

> These figures describe only the published 1,000-line sample, not a complete company dataset or an industry benchmark. Cohort activity is sparse in this sample; avoid using it for forecasting or comparing business performance.

## What the sample suggests

- Furniture is the largest revenue category in this sample (35.3%), followed by Technology (33.3%) and Office Supplies (31.5%).
- 229 of 654 observed customer IDs have at least two distinct order IDs. This is a sample-level repeat-purchase measure, not a month-1 retention rate.
- Month-1 cohort activity is only 1.89% among eligible first-order cohorts. The gap versus the  35.0% repeat-customer rate illustrates why repeat purchase and short-horizon retention should not be treated as the same KPI.

## Visual analysis

### Sales by year

![Sales by year](charts/annual_sales.svg)

### Revenue mix by category

![Category mix](charts/category_mix.svg)

### Customer cohort activity

![Cohort retention heatmap](charts/cohort_retention.svg)

## Methodology

1. Load a public Global Superstore order-line sample.
2. Remove the empty source index column and parse dates/numeric fields.
3. Aggregate line items by `Order ID` and `Customer ID` to calculate order-level revenue and profit.
4. Calculate AOV, profit margin and the share of customers with at least two distinct orders.
5. Assign each customer to their first observed order month and calculate subsequent monthly activity.
6. Visualise annual sales, category contribution and cohort retention with Plotly.

**Definitions.** Repeat customer = customer with at least two distinct order IDs. Cohort month = month of the first observed order. Cohort retention = share of a cohort with at least one order in the given month offset. Month-1 retention is calculated only for cohorts with at least one month of follow-up.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `analysis.ipynb` and run all cells. The notebook downloads the public TSV directly from the source URL; no API key is required.

## Tools

- **Python** — reproducible analysis
- **Pandas / NumPy** — data preparation and metric calculation
- **Plotly** — interactive charts
- **Jupyter** — documented analytical workflow

## Data source

[Plotly datasets — global_super_store_orders.tsv](https://github.com/plotly/datasets/blob/master/global_super_store_orders.tsv). This repository provides a public mirror of an educational Global Superstore sample. The notebook links to the source file directly; the dataset is not redistributed here.

## Limitations and next steps

The dataset is historical, small and sampled. There is no acquisition channel, web-event funnel, marketing exposure, experiment assignment or full customer lifecycle. Next steps for a production-grade analysis would be to use complete order/event data, validate customer identity and cancellation/refund rules, add acquisition segments, compare mature cohorts only, and instrument a view → cart → checkout → purchase funnel.
