# Sales Performance Dashboard (Power Query + Power BI)

An end-to-end business analytics project: four raw CSV files from a multi-country online retailer are cleaned in Power Query, modelled as a star schema, and turned into a six-page management dashboard that answers three questions:

1. How is the business doing?
2. Where is profit being lost?
3. What should management do about it?

> **Data note:** this is a practice dataset (not employer data): 62,620 order rows, 6,060 customers, 550 products and 221 employees, with orders from July 2023 to July 2026. The currency is not stated in the data, so no currency sign is used.

![Executive Summary](images/Dashboard_1_Executive_Summary.png)

## Tools

- **Excel 2016:** Power Query, Power Pivot, PivotTables
- **Power BI Desktop:** Power Query M, star-schema data model, DAX measures, custom JSON report theme

## What I built

**1. Data cleaning (Power Query)**
- Removed 620 duplicate orders and 60 duplicate customers.
- Removed a summary "Total" row from the employee table.
- Handled blanks without deleting rows: discount and shipping set to 0, missing text set to "Unknown", missing age, stock and rating left empty so averages stay correct.
- Forced a consistent US date format.
- Flagged 235 bulk orders for review.

**2. Data model**
- Star schema: `orders` as the fact table, linked to `customers`, `products` and a Calendar table.
- Core DAX measures: gross revenue, discount amount, net revenue, gross profit, gross margin %, year-on-year comparison.

**3. Six-page dashboard**

| Page | What it answers |
|---|---|
| Executive Summary | Revenue, profit and margin trend, year on year |
| Profit & Discounts | Where discounts destroy margin, with a "cap discounts at 20%" scenario |
| Products | Pareto (80/20) analysis of profit by product |
| Customers | RFM segmentation and lapsed customers |
| Operations | Delivery time, shipping cost, cancellations and returns |
| HR | Salary structure and a 10% raise check |

## Key findings

- **Sales are flat:** net revenue in the last 12 months was 4.84 million, the same as the year before (−0.1%), while gross margin slipped from 15.3% to 14.9%.
- **Deep discounts destroy profit:** 18% of orders had discounts above 20%. They brought 2.2 million in revenue with about zero profit and did not raise quantity per order (2.2 items on average). A 20% discount cap would add about 198,000 in profit (+9%), assuming the same orders.
- **Seasonality:** November and December bring 30% of revenue, but heavier discounts there cut margin from 16.6% to 11.6%.
- **Concentration:** 103 of 541 products (19%) make 80% of profit; 978 customers (18%) bring 55% of revenue; 479 previously active customers stopped buying 6–12 months ago; loyalty tier does not match real buying behaviour.
- **Cancellations and returns (~12%)** are the same across categories, countries and payment methods, so the data cannot explain them. I report this as a monitoring KPI instead of claiming a cause.

## Recommendations

1. Cap discounts at 20% except for approved campaigns.
2. Use seasonal pricing in November–December to protect margin.
3. Run a win-back campaign for the 479 lapsed customers.
4. Re-define loyalty tiers based on actual spend and frequency (RFM).

## Dashboard pages

| | |
|---|---|
| ![Profit & Discounts](images/Dashboard_2_Profit_Discounts.png) | ![Products](images/Dashboard_3_Products.png) |
| ![Customers](images/Dashboard_4_Customers.png) | ![Operations](images/Dashboard_5_Operations.png) |
| ![HR](images/Dashboard_6_HR.png) | |

## Repository structure

```
data/        raw CSV files (orders, customers, products, employees)
dashboard/   interactive HTML preview of the dashboard + Power BI JSON theme
images/      screenshots of the six dashboard pages
docs/        one-page project summary (PDF)
```

To view the interactive preview, download `dashboard/index.html` and open it in a browser.

## Author

Mahmoud Amer, operations data analyst (Excel, Power BI, Python), MBA student at Ain Shams University, Egypt.
