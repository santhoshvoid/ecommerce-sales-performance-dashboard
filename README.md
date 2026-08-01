# E-Commerce Sales Performance & Regional Growth Analysis

## Business Objective

An e-commerce retailer operating across 19 Indian states wants to understand where its sales and profit are actually being generated, which product lines are worth doubling down on, and where the business is quietly losing money. Using order-level transaction data, I built a Power BI dashboard and underlying analysis to answer: **where should this business focus its next quarter of investment, and what should it stop doing?**

## Data Overview

Two linked datasets, joined on Order ID:

- **Orders** — 500 unique orders, with customer, state, and city
- **Details** — 1,500 line items, with amount, profit, quantity, category, sub-category, and payment mode

## Key Findings

**Performance metrics**
- Total sales: ₹4,37,771 across 500 orders, 5,615 units sold
- Average order value: **₹876** — note: the original dashboard build mislabeled this metric at ₹121K, which doesn't reconcile against total sales ÷ order count; corrected here to Amount ÷ unique orders

**Geographic concentration**
- Maharashtra (₹1,02,498) and Madhya Pradesh (₹87,463) together account for **43% of total revenue** — the business is heavily concentrated in two states
- Delhi (₹22,957) underperforms sharply relative to its market size as a major metro, ranking behind mid-sized states like Uttar Pradesh and Gujarat

**Product & profitability**
- Clothing drives 62.6% of units sold, but **unit volume doesn't track profit**: Printers (₹8,606) and Bookcases (₹6,516) are the two most profitable sub-categories despite far lower volume
- Four sub-categories are actively losing money: **Furnishings (–₹806), Electronic Games (–₹644), Kurti (–₹401), Skirt (–₹315)**

**Monthly profit trend**
- November was the highest-profit month (₹10,253), not December as commonly assumed for e-commerce — December actually posted a **loss (–₹1,604)**
- May was the weakest month (–₹3,730)

**Payment behavior**
- Cash on Delivery accounts for 43.7% of quantity sold — the single largest payment mode, ahead of UPI (20.6%)

## Recommendation

1. **Reduce reliance on Maharashtra/Madhya Pradesh** by reallocating a portion of marketing spend toward Delhi, where sales are disproportionately low relative to the state's economic size — likely the single largest untapped opportunity in the dataset
2. **Discontinue or renegotiate sourcing for the four loss-making sub-categories** (Furnishings, Electronic Games, Kurti, Skirt) rather than continuing to stock them at current terms
3. **Shift marketing spend toward November**, not December, and investigate why December underperforms despite being a conventional peak season for retail
4. **Reduce COD dependency** — at 43.7% of volume, COD carries higher fulfillment cost and lower payment certainty than digital modes; a small incentive to shift COD customers to UPI could materially cut operational cost per order

## Tech Stack

- Python (Pandas) for data merging and metric validation
- Power BI (DAX, Power Query) for the interactive dashboard
- SQL for data extraction and aggregation logic

## Dashboard Preview

![Dashboard](Ecommerce-Sales-Dashboard-main/images/dashboard-preview.png)

## Limitations

- Dataset covers a single year with no explicit year-over-year comparison, so the November/December finding should be validated against a longer time series before acting on it
- Customer data doesn't include acquisition channel or repeat-purchase history, which limits how far the customer engagement recommendation can be taken
