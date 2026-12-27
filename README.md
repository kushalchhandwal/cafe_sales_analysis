# Cafe Sales Data Cleaning and Analysis

Cleaning a messy public practice dataset from Kaggle (https://www.kaggle.com/code/martinnassib/cafe-sales-dataset?select=dirty_cafe_sales.csv) with Python, pandas and matplotlib.

## Questions
1. Which item earns the most revenue?
2. How do sales change month by month?
3. Do in-store and takeaway sales differ?

## Cleaning
- Treated `ERROR` and `UNKNOWN` as missing values.
- Converted number and date columns to proper types.
- Recovered quantity, price and total using Total = Quantity x Price.
- Filled prices from the item name, and item names from prices that belong to only one item.
- Labelled remaining missing text values as "Unknown".

| Missing values | Before | After |
|---|---|---|
| Item | 969 | 480 |
| Quantity | 479 | 23 |
| Price Per Unit | 533 | 6 |
| Total Spent | 502 | 23 |

## Findings
- Salad earns the most: 19,095, about 23% of revenue from identified items.
- Monthly sales are stable, from 6,644 (February) to 7,353 (June). Rows without a date are excluded.
- In-store (27,174) and takeaway (26,552.5) revenue are nearly equal. About 40% of revenue has no recorded location, so this comparison is uncertain.

![Charts](cafe_charts.png)

## Suggestion for the cafe
Make item, location and payment method required fields at billing, so future analysis is reliable.
