# Stock watch · 2026-12-04 (Loop 1)

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV export `data/products.csv` (no Shopify connector or ikas MCP connected). Synthetic demo data (`data/README.txt`). Lead times from `store/policies.md`. Calculation script: `reports/_calc/a.py`.

**Bestsellers (top 80% of units, last 30 days):** 9 of 16 products. Total units 30d = 2,099 (sum of `units_sold_30d`). The 9 products below, sorted by units, reach 1,719 units = 81.9% (the 9th product crosses 80%).

**Method:** daily sales = `units_sold_30d` ÷ 30. Days of cover = `inventory` ÷ daily sales. Flag if cover < lead time + 7. Run-out date = 2026-12-04 + days of cover.

## Flagged bestsellers (lowest cover first)

| SKU | Title | Inventory | Daily sales | Days of cover | Lead time (+7) | Runs out | New stock if ordered today | Before a reorder can arrive? |
|---|---|---|---|---|---|---|---|---|
| NW-110 | Scented Soy Candle | 69 | 317÷30 = 10.57 | 69÷10.57 = **6.5** | Decor 14 (21) | ~2026-12-10 | 2026-12-18 | **Yes, ~8 days without stock** |
| NW-102 | Stoneware Mug Set (4) | 64 | 257÷30 = 8.57 | 64÷8.57 = **7.5** | Kitchen 21 (28) | ~2026-12-11 | 2026-12-25 | **Yes, ~14 days without stock** |
| NW-107 | Velvet Cushion Cover | 79 | 240÷30 = 8.00 | 79÷8.00 = **9.9** | Living Room 28 (35) | ~2026-12-13 | 2027-01-01 | **Yes, ~19 days without stock** |
| NW-108 | Glass Storage Jar Set | 98 | 127÷30 = 4.23 | 98÷4.23 = **23.1** | Kitchen 21 (28) | ~2026-12-27 | 2026-12-25 | No, if ordered by ~2026-12-06 |
| NW-101 | Linen Throw Blanket | 158 | 195÷30 = 6.50 | 158÷6.50 = **24.3** | Bedding 18 (25) | ~2026-12-28 | 2026-12-22 | No, if ordered by ~2026-12-10 |

Not flagged bestsellers: NW-105 (49.5 days, lead 14), NW-106 (34.7, lead 21), NW-112 (77.3, lead 18), NW-104 (77.9, lead 30).

Three of the four highest-selling products (NW-110, NW-102, NW-107) also sit under the 14-day bestseller cover target in `CLAUDE.md`.

## Why it matters
NW-110, NW-102 and NW-107 are the #1, #2 and #3 products by units sold. Together they sold 814 units in 30 days (317+257+240), 38.8% of all units (814÷2,099). Even if all three are ordered today, each one is out of stock for 8 to 19 days at the current pace.

## Actions
- NW-110 Scented Soy Candle: **reorder now**
- NW-102 Stoneware Mug Set (4): **reorder now**
- NW-107 Velvet Cushion Cover: **reorder now**
- NW-108 Glass Storage Jar Set: **reorder this week** (by ~2026-12-06: cover 23.1 − lead 21 = 2.1 days of slack)
- NW-101 Linen Throw Blanket: **reorder this week** (by ~2026-12-10: 24.3 − 18 = 6.3 days of slack)

## Could not check
- **Last 7 days per product:** not in the data. `products.csv` only has 30-day units, so I could not compare the 7-day pace with the 30-day average. The store-wide funnel shows mobile orders down since 2026-11-22 (see conversion-watch report). If that holds, the real pace is slower and the run-out dates above are early, not late.
- Open purchase orders or stock in transit: not in the data.
- Supplier minimums and reorder quantities: not in the data.

No inventory was changed and no purchase order was created.

---
1. 5 of 9 bestsellers are below lead time + 7 days of cover.
2. Candle, mug set and cushion cover (#1–#3 by units) run out 2026-12-10 to 2026-12-13, before any reorder can arrive.
3. Reorder those three now; jar set and throw blanket this week.
