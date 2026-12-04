# Stock watch · bestsellers · 2026-12-03 (Thu)

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Source:** CSV exports in `data/`. The store was not connected. Files used: `data/products.csv` (16 rows), `data/daily_funnel.csv` (2026-10-23 → 2026-12-03), and the lead times in `store/policies.md`.
**Window:** `units_sold_30d` has no dates in the export. I take it as the 30 days ending 2026-12-03, the last date in `daily_funnel.csv`.
**Lead times (policies.md):** Kitchen 21 · Decor 14 · Living Room 28 · Bedding 18 · Bath 14 · Lighting 30 days. I used the lead time for every SKU, so the 14-day fallback was never needed.

## 1. Bestsellers (top 80% of units)
Total units sold in 30 days is 2,099 (sum of `units_sold_30d`, all 16 rows), so 80% is 1,679.2. Sorted by units, the first 8 SKUs add up to 1,620 (77.2%). The 9th, NW-104 with 99 units, takes the total to 1,719 (81.9%), so I counted it in. That gives **9 bestsellers**: NW-110, 102, 107, 105, 101, 106, 108, 112, 104.

## 2–5. Flagged: days of cover below lead time + 7 (lowest cover first)
Daily sales = `units_sold_30d` ÷ 30. Days of cover = `inventory` ÷ daily sales. Runs out = 2026-12-03 + days of cover, rounded down. "Order today lands" = 2026-12-03 + lead time.

| SKU | Title | Inventory | Daily sales | Days of cover | Line (lead + 7) | Runs out | Order today lands | Out before a new order can arrive? |
|---|---|---|---|---|---|---|---|---|
| NW-110 | Scented Soy Candle | 69 | 317/30 = 10.57 | 69/10.57 = **6.5** | 14+7 = 21 | **2026-12-09** | 2026-12-17 | **YES**, out for 7.5 days (14 − 6.5) |
| NW-102 | Stoneware Mug Set (4) | 64 | 257/30 = 8.57 | 64/8.57 = **7.5** | 21+7 = 28 | **2026-12-10** | 2026-12-24 | **YES**, out for 13.5 days (21 − 7.5) |
| NW-107 | Velvet Cushion Cover | 79 | 240/30 = 8.00 | 79/8.00 = **9.9** | 28+7 = 35 | **2026-12-12** | 2026-12-31 | **YES**, out for 18.1 days (28 − 9.9) |
| NW-108 | Glass Storage Jar Set | 98 | 127/30 = 4.23 | 98/4.23 = **23.1** | 21+7 = 28 | 2026-12-26 | 2026-12-24 | No: 2.1 days to spare, so order by 2026-12-05 |
| NW-101 | Linen Throw Blanket | 158 | 195/30 = 6.50 | 158/6.50 = **24.3** | 18+7 = 25 | 2026-12-27 | 2026-12-21 | No: 6.3 days to spare, so order by 2026-12-09 |

**Not flagged (4):** NW-106 34.7 days vs a line of 28 · NW-105 49.5 vs 21 · NW-112 77.3 vs 25 · NW-104 77.9 vs 37. NW-106 drops below its line in 6.7 days (34.7 − 28), around 2026-12-09.
**Outside the bestsellers**, no SKU is below its line. The closest is NW-113 Pendant Light Rattan at 35 ÷ (27/30) = 38.9 days vs a line of 37.

## Pace check (last 7 days vs the 30-day average)
- `products.csv` has no per-SKU sales for the last 7 days. Only store-level orders could be checked.
- Store orders: last 7 days (11-27 → 12-03) were 293, or **41.86 a day**. The four full weeks before that (11-06 → 12-03, same weekday mix) were 1,355, or **48.39 a day**. That is **−13.5%**.
  - Mobile: 24.14 vs 31.07 a day (−22.3%).
  - Desktop: 17.71 vs 17.32 a day (+2.3%).
  - Sessions: 2,598 vs 2,546 a day (+2.1%).
- What this means: traffic is steady and the drop comes only from mobile orders. It looks like a checkout problem, not weaker demand, so I planned on the 30-day pace.
- Even if every SKU had slowed by the same 13.5%, NW-110, NW-102 and NW-107 would still run out before an order could arrive. Their covers would be 7.5, 8.6 and 11.4 days (cover × 48.39/41.86). NW-101 would sit just above its line: 28.1 vs 25.
- `promos/calendar.md` is empty, so no planned sale is in the data.

## Actions (for a person to decide)
1. Today, order NW-110, NW-102 and NW-107. Even an order placed today lands after they run out.
2. Ask the Decor, Kitchen and Living Room suppliers whether part of the order can ship faster. The gaps are 7.5, 13.5 and 18.1 days.
3. Put NW-108 on the same Kitchen order (order by 12-05). Order NW-101 by 12-09. Quantities are in `reports/2026-12-03-restock.md`.

## Could not check
- Per-SKU sales for the last 7 days (not in the data).
- Open purchase orders and stock in transit (not in the data). This loop only sees stock on hand, so it will keep flagging these SKUs until the orders arrive.
- The exact dates behind `units_sold_30d` (not in the data).
- Supplier names, minimum order quantities and case packs (not in the data).

## Per flagged product
- NW-110 Scented Soy Candle: **reorder now**
- NW-102 Stoneware Mug Set (4): **reorder now**
- NW-107 Velvet Cushion Cover: **reorder now**
- NW-108 Glass Storage Jar Set: **reorder this week** (by 2026-12-05)
- NW-101 Linen Throw Blanket: **reorder this week** (by 2026-12-09)

Rule used: **reorder now** = days of cover < lead time. **Reorder this week** = days of cover between the lead time and lead time + 7. **Watch** = no flagged SKU was in this group. Nothing was ordered and no inventory was changed.

---
**Summary**
1. 5 of the 9 bestsellers are below lead time + 7. NW-110, NW-102 and NW-107 (6.5 / 7.5 / 9.9 days) run out before any new order could arrive.
2. NW-108 (order by 12-05) and NW-101 (order by 12-09) can still be reordered in time.
3. Store orders fell 13.5% in the last 7 days, all on mobile, with traffic flat. The 30-day pace stays the planning basis, and per-SKU 7-day sales are not in the data.
