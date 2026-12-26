# Adidas US Sales & Profitability | Power BI Dashboard

![Adidas US Sales Performance Dashboard](images/dashboard-overview.png)

## Overview
An interactive business intelligence dashboard exploring **US sales and operating profitability** across retailers, products, regions, sales methods and time. The analysis uses the publicly available Adidas US Sales educational dataset covering **2020–2021**. It is a portfolio case study, **not official or audited Adidas reporting**.

**Tools:** Power BI Desktop, Power Query, DAX  
**Dataset:** [Adidas US Sales Dataset — Kaggle](https://www.kaggle.com/datasets/neilanshchauhan/adidas-us-sales-dataset)

## Business questions
- Which retailers and product categories generate the most sales?
- How do sales and operating profit compare across products and regions?
- How do sales channels contribute to revenue?
- How do sales and operating margin vary over time?
- Where should managers investigate performance differences in greater detail?

## Headline KPIs

| Measure | Result |
|---|---:|
| Total sales | $899,902,125 |
| Operating profit | $332,134,761.45 |
| Units sold | 2,478,861 |
| Weighted operating margin | 36.9% |
| Valid analytical records | 9,648 |

**Operating margin** is calculated as total operating profit divided by total sales, rather than the unweighted average of row-level margins.

## Data preparation and modelling
The original imported table contained **10,648 rows**, including **1,000 fully blank rows**. Power Query data profiling was applied across the full dataset; blank rows were removed, leaving **9,648 valid records**. Year, month name and month number were derived from invoice dates, and month labels were sorted chronologically. Four DAX measures support the KPI cards: total sales, total operating profit, units sold and operating margin.

## Dashboard features
- **Four KPI cards** for sales, profit, volume and weighted margin.
- **Slicers** for product, retailer, region and year.
- **Retailer comparison** using a ranked sales bar chart.
- **Product contribution** using a treemap.
- **Monthly sales trend** for time-based comparison.
- **Sales vs operating profit** scatter plot by product.
- **Regional operating profit** waterfall chart.
- **Sales method mix** using a donut chart.
- **Yearly sales and margin** comparison.
- **Decomposition tree** to drill into sales by region, state, product and retailer.

## Selected findings
- **West Gear** and **Foot Locker** lead retailer sales, at approximately **$242.96M** and **$220.09M**, respectively.
- **Men's Street Footwear** contributes the most product sales, approximately **$208.83M**.
- **In-store** sales account for approximately **39.63%** of total revenue, followed by **Outlet (32.85%)** and **Online (27.52%)**.
- **The West** contributes the most operating profit; the **Midwest** contributes the least in absolute terms.
- Recorded sales increased from approximately **$182.08M in 2020** to **$717.82M in 2021**. The two-year dataset alone cannot establish a long-term growth trend.

## Business interpretation
The dashboard helps stakeholders identify areas for follow-up investigation. Retailer revenue should be considered alongside profitability before changing commercial support; product revenue alone does not establish product margin; and regional differences may reflect product mix, pricing or retailer coverage. The dataset does not contain competitor activity, marketing spend or customer preferences, so it cannot establish why these differences occur.

## Open the report
1. Download `Adidas_US_Sales_Dashboard.pbix`.
2. Open the file in **Microsoft Power BI Desktop**.
3. Explore the dashboard with the product, retailer, region and year slicers, and expand the decomposition tree to investigate sales drivers.

## Files
- [`Adidas_US_Sales_Dashboard.pbix`](Adidas_US_Sales_Dashboard.pbix) — editable Power BI report.
- [`images/dashboard-overview.png`](images/dashboard-overview.png) — screenshot from the completed dashboard, reproduced from the accompanying assessment report.

## Data and attribution
The source dataset is credited to its Kaggle publisher. This project is an independent educational analysis using public data and is not affiliated with or endorsed by Adidas. The dashboard screenshot is provided as a static preview; interactive exploration requires Power BI Desktop.
