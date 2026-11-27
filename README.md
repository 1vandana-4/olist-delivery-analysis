# E-commerce Delivery Delay Analysis (Olist)

**Business question:** Which orders are delivered late, where, and does it hurt customer satisfaction?

**Data:** Brazilian E-Commerce Public Dataset by Olist (Kaggle), 99,441 real orders.
**Tools:** SQL (SQLite: CTEs, window functions), Python (Pandas, Matplotlib), Google Colab

## Data cleaning
- Checked order status mix: 96,478 delivered; others shipped, canceled, unavailable, etc.
- Excluded 8 delivered orders with no delivery date, leaving 96,470 for analysis.
- "Late" = delivered after the estimated delivery date.

## Key findings
- **6.8%** of delivered orders were late (6,534 orders); average delivery time was **12.6 days**.
- **Rio de Janeiro (RJ)** was late on **12.1%** of orders and caused **22.9%** of all late deliveries (1,495 of 6,534).
- **MA** had the highest late rate (**17.4%**) but low volume (717 orders).
- Late orders averaged a **2.27** review score vs **4.29** for on-time orders; **62.4%** of late orders were rated 1–2 stars vs **9.2%** of on-time orders.

## Recommendation
Prioritise Rio de Janeiro's delivery performance (carrier review and more realistic delivery estimates). Bringing RJ to the 6.8% average would cut overall late deliveries to about **6.1%** (an estimate, assuming other states stay the same).

## Files
- `Olist_Delivery_Analysis.ipynb`: full SQL + Pandas analysis and charts
