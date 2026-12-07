# E-commerce Product & Profitability Analysis

## Project Overview

An end-to-end commercial data analytics project
using the Google BigQuery theLook eCommerce dataset
to investigate product pricing, profitability,
brand positioning and product distribution.

## Business Objectives

- Identify high-value product categories.
- Analyse pricing and gross profit margins.
- Compare pricing across departments and brands.
- Evaluate product ranges across distribution centres.
- Communicate findings through Tableau dashboards.

## Technologies Used

- SQL
- Google BigQuery
- Python
- Pandas
- Matplotlib
- SciPy
- Tableau
- Jupyter Notebook

## Methodology

- Cloud-based data extraction using SQL
- Data cleaning and missing value treatment
- Exploratory data analysis
- Profit and profit margin calculations
- Correlation analysis
- Product and brand segmentation
- Welch's independent-samples t-test
- Tableau dashboard development

## Key Findings

| Metric | Result |
|---|---:|
| Products analysed | 29,120 |
| Business questions investigated | 10 |
| Average men's retail price | $63.21 |
| Average women's retail price | $55.94 |
| Cost and price correlation | 0.983 |

- Outerwear & Coats had the highest average
  retail price and gross profit per product.
- Cost and retail price demonstrated a strong
  positive correlation.
- Hypothesis testing identified a statistically
  significant difference in average retail prices
  between men's and women's products.

## Tableau Dashboard

The dashboard presents:

- Top 10 categories by average retail price
- Average profit margin by category and department
- Brand analysis across profitable product categories

## Business Applications

- Pricing strategy
- Product assortment analysis
- Profitability analysis
- Commercial decision-making
- Retail business intelligence

## Limitations

Profit calculations are based on listed product
prices and costs, rather than realised sales.
Product mix may influence department-level
price differences.

## Dataset

Google BigQuery public dataset:
bigquery-public-data.thelook_ecommerce.products

Google Cloud credentials are not included
for security reasons.
