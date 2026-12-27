# 🍔 Food Delivery Data Analysis

Exploring restaurant demand, order value, ratings and payment preferences with Pandas and Matplotlib.

## Objectives
- Track weekly order volume
- Find the most ordered-from restaurant
- Study how order amounts are distributed
- Check whether order amount relates to customer rating
- Find the preferred payment method

## Dataset
`cleaned_food_delivery.csv`: 40 rows and 12 columns, covering 2 Nov to 8 Dec 2026. After removing 3 repeated orders, 37 are analysed. Some amounts and ratings are missing.

## Tools
Python, Pandas, Matplotlib, Jupyter Notebook

## Data Preparation
- Trimmed extra spaces in restaurant names
- Removed 3 duplicate orders
- Grouped payment labels into UPI (incl. GPay), Card (incl. CC, debit, credit) and Cash (incl. COD)
- Converted `unknown` amounts to missing values

## Visualisations
| Chart | Question |
|---|---|
| Line | How do orders change week to week? |
| Bar | Which restaurant gets the most orders? |
| Histogram | How are order amounts spread? |
| Scatter | Do higher amounts mean higher ratings? |
| Pie | How do customers pay? |

## Key Business Insights
1. **Weekly orders:** Steady at 7 per full week. The last week shows 2 because it has only two days of data.
2. **Restaurants:** KFC leads with 6 orders, followed by A2B with 5.
3. **Order value:** 16 of 27 known amounts are below ₹500 (median ₹299).
4. **Ratings vs amount:** No clear relationship (correlation about -0.13, only 13 orders).
5. **Payments:** UPI 37.8%, Card 32.4%, Cash 29.7%.

## Recommendations
- Test weekly offers to grow demand.
- Partner with KFC and A2B on promotions.
- Try combo deals to raise order value.
- Keep UPI checkout smooth and reliable.
- Record every amount and rating for stronger analysis.

## Limitations
Only 37 orders are analysed, so the findings are early indications. The data names no currency; rupees are assumed. `ORD1027` is shared by two different customers, and both orders are kept.
