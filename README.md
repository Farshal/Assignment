# Sales Revenue Loss Dashboard — Online Fashion Store

## Business context

The Sales Manager wants to grow revenue but first needs to understand **why** sales are declining in some areas and growing in others. Before diving into deeper analysis, the manager needs a clear summary that shows where revenue is being lost and which factors are driving it. This project delivers a cleaned dataset, an interactive dashboard, and a set of data-driven insights to support that decision.

## Business questions answered

1. **How much revenue was lost, and which products caused the most loss?**
2. **Which locations should we consider stopping sales in?**
3. **What insights support the Sales Manager's decision-making?**

## Tools used

- **Google Sheets** — data cleaning, modelling (helper columns, lookups), and pivot tables
- **Looker Studio** — interactive public dashboard

## Process overview

1. Cleaned and validated 5 raw tables: `customers`, `products`, `orders`, `orders_item`, `reviews`
2. Built helper columns (`XLOOKUP`/`VLOOKUP`) to join order status and product category into the transaction-level table
3. Built pivot tables to summarize revenue loss by status, product, category, province, and month
4. Connected the cleaned tables to Looker Studio and designed a 3-section dashboard (Overview, Product Loss, Location)
5. Documented the full process and business insights in an accompanying PDF

## Key insights

- **Total revenue loss** (orders with status *cancelled* or *returned*): **Rp 229,163,567**, about **15.3%** of total recorded order value (net of discounts).
- Revenue loss viewed by category (gross, before discount) is fairly evenly spread across categories, with **Jacket** the highest contributor (Rp 42.96M), followed by Pants, Dress, Shirt, Accessories, and T-Shirt.
- Loss is **not concentrated in a handful of products** it takes roughly **133 out of 278 products (~48%)** to reach 80% of total loss, unlike a classic 80/20 Pareto pattern. This points to a **systemic issue** (e.g. product quality or listing accuracy) rather than a few problem SKUs.
- **Sulawesi Utara** and **Kalimantan Selatan** stand out with loss rates around **23%** of orders, well above healthier provinces such as **Sumatera Barat** (~7.5%). These are the top candidates for evaluation before deciding to reduce or stop sales there.
- Loss rate also varies by **courier** (highest: J&T at 18.4%, lowest: SiCepat at 14.2%) and by **payment method** (highest: OVO at 18.7%, lowest: GoPay at 14.2%), suggesting operational factors — not just product or location — contribute to lost revenue.

*Note: two loss figures appear in the workbook — a **net** figure (from `orders.total_amount_idr`, after discounts) used for the headline number, and a **gross** figure (from `orders_item.subtotal_idr`, before discounts) used for the category/product breakdown. Both are correct; they simply measure loss before vs. after promo discounts are applied.*

## Dashboard

[Add your published Looker Studio link here]

## Repository structure

```
├── Assignment/
    └── Assignment_Gayanara_Cleaned.xlsx
    └── README.md
    └── Dashboard.pdf
```

## Author

[Farshal]
