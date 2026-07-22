
# Sales Funnel, Deal Cycle & Customer Segmentation Analysis

An Excel project simulating a B2B sales funnel and customer segmentation analysis, built on the classic "Sample Sales Data" dataset.

## Dataset
[Sample Sales Data](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data) — Kaggle, 2,823 records, 92 customers.

## What's in this repo
- `sales_data_sample.xlsx` — full working workbook (data, formulas, PivotTables, dashboard)
- `Kinlong_Sales_Project2_Report.pdf` — detailed project write-up with methodology, findings, and recommendations

## Techniques Used
- Data cleaning (mixed text/date formats, resolved with a locale-independent formula)
- Deal-stage classification from order status using IFS logic
- COUNTIFS (conversion rate), AVERAGEIFS (sales cycle length)
- PivotTable-based funnel and customer segmentation analysis
- INDEX-MATCH lookups, interactive dashboard with slicers

## Key Findings
- Conversion rate of 94.4% reflects a mostly order-fulfilled dataset rather than a true funnel conversion rate.
- Top 20% of customers generate 41% of total revenue.
- EMEA leads all territories in total revenue, driven by order volume rather than higher deal value.

Full details, methodology, and recommendations are in the PDF report above.
