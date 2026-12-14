# Online Retail Sales & Customer Analysis — French Market

## Overview
An interactive Excel dashboard analysing the French market of a UK-based online retailer using historical transaction data.

## Dashboard preview

![Online retail sales dashboard](./Online%20Retail%20Analysis.png)

## Objectives
- Monitor gross sales, net revenue and cancellation value.
- Identify high-value customers and products.
- Explore monthly revenue and weekday sales patterns.

## Methodology
- Prepare transaction records using Power Query.
- Treat customer IDs as text identifiers and preserve unidentified transactions.
- Separate positive sales quantities from negative cancellation quantities.
- Calculate revenue, sales value and cancellation value; extract weekday names.
- Build PivotTables, six charts, four KPIs and year/month slicers.

## Metrics
Net revenue = gross sales minus cancellation value. Cancellation rate measures cancelled monetary value relative to gross sales, not the proportion of orders cancelled.

## Tools
Microsoft Excel, Power Query, PivotTables, PivotCharts and slicers.

## Data source
[UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online-retail).

## Limitations
Historical descriptive analysis of one market. Costs and cancellation reasons are unavailable; revenue is not profit. The Excel workbook is not yet published.
