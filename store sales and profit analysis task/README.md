# Store Sales and Profit Analysis

## What This Project Is About

This project looks at sales data from a retail store and tries to understand two simple things: **what's selling well**, and **what's actually making money**. Selling a lot and making a profit aren't always the same thing, and this analysis digs into that gap using Python.

The dataset has thousands of orders, each with details like the date, the product category, the customer type, the region, how much discount was given, and how much profit or loss that order made.

## What We Did

**Step 1: Cleaning the data**
Real-world data is messy. Some rows had missing sales or profit numbers, and a few had wildly unrealistic values (like one order somehow making 15 times more money than a normal order). Before doing any analysis, we fixed the missing numbers using sensible averages from similar products, and toned down the extreme values so they didn't throw off the results.

**Step 2: Looking at sales over time**
We tracked how total sales moved month by month, and which product categories and sub-categories brought in the most revenue.

**Step 3: Looking at profit over time**
Selling a lot doesn't always mean earning a lot, so we separately tracked profit trends, and checked which products and customer types were actually the most profitable.

**Step 4: Turning it into visuals**
Instead of just tables of numbers, everything was turned into interactive charts, so you can hover over any chart and see exact figures, zoom in on a time period, and explore the data yourself.

**Step 5: Digging into the "why"**
Finally, we compared sales against profit to find profit margins across different categories and regions, and built a summary of how each customer segment (Consumer, Corporate, Home Office) is performing.

## What We Found

- **Technology** products bring in the most sales overall, but that's misleading — Copiers, one of the biggest sellers, actually lose money. Machines barely break even too.
- **Office Supplies** sells the least in dollar terms, but earns the best profit margins by far, between 15% and 18% depending on the region.
- **Consumer** customers bring in the most total sales and profit, but **Home Office** customers are the most profitable per order and get the best margins, even though they're the smallest group.
- Profitability isn't consistent across regions either — the same product category can be a strong earner in one region and barely profitable in another.

## The Output

All of this analysis produced:
- A cleaned version of the original dataset, with missing values fixed and extreme values corrected
- Eight interactive charts covering sales trends, profit trends, category and sub-category performance, customer segment breakdowns, and a profit margin comparison across regions
- A ready-to-run notebook that recreates this entire analysis from scratch, from raw data to final charts
