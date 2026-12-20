# Online Shop Performance Analysis

This BrightLearn case study looks at how an online shop performed from January 2024 to June 2026. The analysis uses Python and pandas in Databricks, with a Databricks AI/BI dashboard to present the results.

## Data and approach

The four source datasets are orders, customers, products and payments. The analysis removes exact duplicate orders and excludes records with missing order dates or non-positive or missing quantities. Blank discounts are treated as zero. Orders with unmatched customers are retained under an unknown city and segment. Recognised revenue includes only orders that were both completed and paid.

The notebook covers monthly revenue, best-selling products and categories, customer segments and cities, cancellations and returns, payment failures, and the relationship between discounts and order size.

## Key findings

- Of 49,860 cleaned orders, 42,721 were completed and paid, generating 2,990,114.95 in recognised revenue at an average order value of 69.99.
- Monthly revenue was broadly stable in 2024 and 2025, then fell from 107,851.00 in January 2026 to 64,512.90 in February.
- Headphones led product revenue, while notebooks sold the most units. Electronics led category revenue, while accessories sold the most units.
- Tehran and the Regular customer segment led their respective revenue rankings.
- Average units per order stayed close to 1.9 across discount levels, while average order value was 74.59 at 0% and 56.13 at 30%.

## Recommendations

1. Investigate the decline in completed and paid orders from February 2026.
2. Test larger discounts on selected products before expanding them, and track both order volumes and average order value.
3. Start the payment-failure review with Gateway, which accounted for 920 of the 1,924 failures in the cleaned analysis.

## Project deliverables

- **Project plan:** one-page overview of the scope, workflow and checks.
- **Databricks notebook:** data cleaning, joins and calculations for the six business questions.
- **Dashboard PDF:** KPI cards, charts, discount comparison and recommendations.

**Author:** Katlego Leroala
