# Monday report · week of Mon 2026-11-23 → Sun 2026-11-29

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV exports in `data/`. The store is not connected, and the data is synthetic demo data. Run on Thu 2026-12-03. "Week before" = Mon 2026-11-16 → Sun 2026-11-22, so both periods are 7 days, Monday to Sunday. Every figure is a sum of the mobile and desktop rows in `daily_funnel.csv`. The currency is not in the data.

## 1. Numbers

| | Last week | Week before | Change |
|---|---|---|---|
| Revenue | 20,722.88 | 25,203.93 | **−17.8%** |
| Orders | 284 | 354 | **−19.8%** |
| AOV (revenue ÷ orders) | 20,722.88 ÷ 284 = 72.97 | 25,203.93 ÷ 354 = 71.20 | +2.5% |
| Conversion (orders ÷ sessions) | 284 ÷ 18,175 = 1.56% | 354 ÷ 17,126 = 2.07% | **−24.4%** |
| Sessions | 18,175 | 17,126 | +6.1% |

| By device (same weeks) | Mobile: last → before | Change | Desktop: last → before | Change |
|---|---|---|---|---|
| Revenue | 11,985.33 → 16,405.87 | −26.9% | 8,737.55 → 8,798.06 | −0.7% |
| Orders | 166 → 232 | −28.4% | 118 → 122 | −3.3% |
| Conversion | 1.32% → 2.02% | −34.5% | 2.09% → 2.16% | −3.2% |
| Payment → order | 166 ÷ 356 = 46.6% → 232 ÷ 334 = 69.5% | **−32.9%** | 118 ÷ 164 = 72.0% → 122 ÷ 164 = 74.4% | −3.3% |

The week before already includes the first bad day (11-22, mobile 22 ÷ 49 = 44.9%). Over Mon–Sat, 11-16 → 11-21, mobile payment → order was 210 ÷ 285 = 73.7%.

## 2. Products

- **Top 5 by revenue last week: not in the data.** `products.csv` has only 30-day totals (`units_sold_30d`), with no dates. The nearest thing is a 30-day ranking by price × units: 1. NW-101 Linen Throw Blanket 89 × 195 = 17,355 · 2. NW-105 Cotton Bath Towel Set 64 × 235 = 15,040 · 3. NW-103 Wool Area Rug 349 × 43 = 15,007 · 4. NW-104 Ceramic Table Lamp 119 × 99 = 11,781 · 5. NW-102 Stoneware Mug Set (4) 42 × 257 = 10,794. NW-112 Percale Duvet Cover is 3 behind, at 10,791. Use this to rank products only. All 16 products add up to 132,028, but funnel revenue for 11-04 → 12-03 is 105,194.22, and the data doesn't explain the gap.
- **3 biggest movers in units: not in the data.** These need per-product units for two periods, and the file has a single 30-day snapshot.

## 3. What changed and why

Sessions rose 6.1% and AOV rose 2.5%, so traffic and basket size held up. Revenue still fell 17.8% because fewer shoppers finished checking out. Mobile accounts for 66 of the 70 lost orders (232 → 166, against 122 → 118 on desktop) and for 4,420.54 of the 4,481.05 drop in revenue. The orders are lost at the last step. Mobile payment → order fell from 69.5% to 46.6%, while desktop stayed between 72% and 74%. Conversion-watch shows every earlier mobile step within ±2% of its baseline. It dates the start to Sun 11-22 (75.0% on 11-21, then 44.9%) and shows 45.8–48.8% every day through 12-03, so the problem is still there. Cart-recovery saw the same thing on 12-02, when 7 of the 8 stops at the payment step were on phones. Two other problems will cost sales this week if nobody acts. Stock-watch shows three bestsellers running out before a reorder could arrive. Review-replies found a 1★ order that never arrived and a 2★ chipped-mug review whose only reply is "Thank you!".

## 4. Three priorities this week

| # | Priority | Number behind it | Who |
|---|---|---|---|
| 1 | Find the mobile payment fault. Place test orders on iOS Safari and Android Chrome, check the payment provider's mobile logs, and look for theme, app or payment changes on 11-21/22. Hold the payment-step recovery email until then. | Mobile payment → order went from 69.5% to 46.6% (−32.9%). That is 66 of the 70 lost orders. | Whoever manages checkout and payment settings (owner or developer) |
| 2 | Approve reorders for NW-110, NW-102 and NW-107. Draft quantities are in `2026-12-03-restock.md`. | Days of cover are 6.5, 7.5 and 9.9 against lead times of 14, 21 and 28 days (stock-watch). The target is 14 days. | Whoever places supplier orders |
| 3 | Handle r-506 (1★, order missing), r-504 (chipped mug, damage window ends 12-03 at the latest) and r-503 (dented box, window ends 12-06 at the latest). Then post the other drafts. | 9 reviews have no reply and the oldest has waited 9 days. The KPI target is 0 older than 48 h (`analytics/kpis.md`). | Customer service |

Owner names are not in the data, so the table gives roles instead.

## 5. Could not check

- Ad spend, ROAS and traffic sources. No ad data is connected, and the `ads/` folder that CLAUDE.md points to does not exist.
- Weekly sales per product, and why price × units (132,028) is higher than funnel revenue (105,194.22).
- Payment methods, error codes, and the theme or app change history for 11-21/22.
- Targets. The conversion and AOV targets are blank, and `promos/calendar.md` is empty, so a promo can't be ruled in or out.

---
1. Last week: revenue 20,722.88 (−17.8%), orders 284 (−19.8%), AOV 72.97 (+2.5%), conversion 1.56% (−24.4%) against the week of 11-16 → 11-22.
2. Mobile payment → order fell from 69.5% to 46.6% (desktop 74.4% → 72.0%). Mobile accounts for 66 of the 70 lost orders. Per conversion-watch, the problem started on 11-22 and is still there on 12-03.
3. Priorities: (1) fix mobile payment, (2) reorder NW-110, NW-102 and NW-107 (6.5, 7.5 and 9.9 days of cover), (3) handle r-506, r-504 and r-503. Weekly product top 5 and movers are not in the data.
