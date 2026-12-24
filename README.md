# SupplyIQ: Supply Chain & Logistics Power BI Dashboard

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## Project Overview
A 3-page Power BI dashboard built on 98K+ e-commerce orders (Olist public dataset, Jan 2017 to Aug 2018).
It shows where deliveries run late, what lateness costs in customer reviews, and what delivery promise
the business should make. Built with Power Query, a star schema and 20+ DAX measures.

## Dashboard
![Page 1: Executive Overview](screenshots/page1_overview.png)
![Page 2: Delay Hotspots](screenshots/page2_hotspots.png)
![Page 3: Root Causes & Recommendations](screenshots/page3_root_causes.png)

## What the Dashboard Shows
| Page | Question it answers | Key visuals |
|---|---|---|
| Executive Overview | How reliable is delivery overall? | KPI cards, monthly trend, on-time vs late donut, Top 5 categories by revenue |
| Delay Hotspots | Where and for whom does delivery run late? | Decomposition Tree, customer states, categories, seller escalation table |
| Root Causes & Recommendations | Why does it matter and what should we do? | Key Influencers, review score by delay bucket, what-if buffer, recommendations |

## Data
Olist Brazilian E-commerce Public Dataset (Kaggle), 7 tables, 112,650 order items. The raw CSV files are not
included; see `data/README.md` to download them.

## Data Preparation (Power Query)
- Date-only columns for a fair late check (estimated dates are always midnight)
- Excluded 8 orders marked delivered with no delivery date
- Fixed 610 blank categories (stored as empty text)
- Averaged multi-review orders so rows are not duplicated
- Merged orders into order items (left outer, row count checked at 112,650)

## Data Model
Star schema: `Fact_OrderItems` with `Dim_Customers`, `Dim_Sellers`, `Dim_Products` and `Dim_Date`.
All relationships are one-to-many, single direction; the date table has 3 relationships (1 active, 2 inactive).

![Data model](screenshots/model_view.png)

## DAX Measures
- Delivered Orders, Late Orders: `CALCULATE(DISTINCTCOUNT(order_id), ...)`
- On-Time % and Late % = orders / delivered orders
- Avg Delivery Days: `AVERAGEX(VALUES(order_id), ...)`, so each order counts once
- Late % (min 100): blank for small groups, to avoid noisy rankings
- Worst Seller State and Sellers Flagged: `ADDCOLUMNS`, `FILTER`, `TOPN`
- On-Time % (Buffered): what-if for padding the delivery promise

## Key Insights
- 93.21% of delivered orders arrive on time; 6,531 of 96,203 are late (6.79%)
- Promised delivery averages 24.3 days against 12.5 days actual, so the problem is the late tail
- Five north-eastern states (AL, MA, SE, PI, CE) run 14% to 21% late vs 6.8% overall
- 37 sellers with 30+ orders are at least 15% late
- Late orders score 2.27 in reviews vs 4.29 for on-time orders
- A 3-day buffer lifts on-time delivery from 93.2% to 95.2%; 7 days gives 97.0%

*Note: reviews show association, not causation, and the data covers one marketplace in 2016 to 2018.*

## Recommendations
1. Add 3+ days to the promise only for AL, MA, SE, PI and CE
2. Escalate the 37 flagged sellers, starting with those above 30% late
3. Review audio, home comfort, fashion underwear and technical books first
4. Notify customers early when an order will be late

## Tools Used
- Power BI Desktop, Power Query, DAX

## Project Structure
```
SupplyIQ-PowerBI-Dashboard/
├── README.md
├── data/README.md
├── powerbi/SupplyIQ_Dashboard.pbix
└── screenshots/
```

## How to Open
1. Download `powerbi/SupplyIQ_Dashboard.pbix`
2. Open it in Power BI Desktop (free)
3. If the data source path breaks, use **Transform data → Data source settings** to point to your local Olist CSV files

## Credits
Data: Olist Brazilian E-commerce Public Dataset on Kaggle (check its licence before reuse).

## Author
**Basil**, Aspiring Data Analyst
📍 Kochi, Kerala
🔗 [LinkedIn](https://www.linkedin.com/in/basil-paul94) | [GitHub](https://github.com/basil940)
