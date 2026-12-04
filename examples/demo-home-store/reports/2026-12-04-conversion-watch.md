# Conversion watch · 2026-12-04 (Loop 5)

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV export `data/daily_funnel.csv` (2026-10-23 to 2026-12-03, mobile + desktop, 84 rows; no connector connected). Synthetic demo data. Calculation script: `reports/_calc/f.py`.
**Periods:** last 7 days = 2026-11-27 to 2026-12-03 (Fri–Thu). Baseline = the 28 days before, 2026-10-30 to 2026-11-26 (also Fri–Thu, 4 full weeks).

## Step rates per device (sums over each period)

| Step | Mobile base | Mobile last 7 | Change | Desktop base | Desktop last 7 | Change |
|---|---|---|---|---|---|---|
| sessions → add to cart | 3,830/48,330 = 7.92% | 984/12,426 = 7.92% | −0.1% | 7.99% | 8.05% | +0.8% |
| add to cart → checkout | 54.70% | 54.88% | +0.3% | 55.01% | 54.74% | −0.5% |
| checkout → shipping | 82.43% | 82.22% | −0.3% | 82.29% | 83.86% | +1.9% |
| shipping → payment | 80.25% | 80.63% | +0.5% | 80.57% | 80.28% | −0.4% |
| **payment → order** | **953/1,386 = 68.76%** | **169/358 = 47.21%** | **−31.3% FLAG** | 482/655 = 73.59% | 124/171 = 72.51% | −1.5% |

One flag: **mobile, reached payment → order.** Every other step on both devices is within ±2%. Desktop at the same step is flat.

## When it started: 2026-11-22 (Sunday)

Mobile, reached payment → orders, per day:

| Date | Day | Reached payment | Orders | Rate |
|---|---|---|---|---|
| 2026-11-20 | Fri | 40 | 30 | 75.0% |
| 2026-11-21 | Sat | 48 | 36 | 75.0% |
| **2026-11-22** | **Sun** | **49** | **22** | **44.9%** |
| 2026-11-23 | Mon | 51 | 23 | 45.1% |
| 2026-11-24 | Tue | 51 | 24 | 47.1% |
| 2026-11-25 | Wed | 42 | 19 | 45.2% |
| 2026-11-26 | Thu | 48 | 23 | 47.9% |
| 2026-11-27 … 2026-12-03 | | 43–60 | 21–28 | 45.8%–48.8% |

Before 2026-11-22 the daily rate never went below 70.8% (2026-10-30 to 2026-11-21). From 2026-11-22 it never went above 48.8%. It is a step change on one day, not a slow slide. Desktop on the same days: 68.4%–76.2%.

Side check from `data/abandoned_checkouts.csv` (2026-12-02 only): 7 mobile checkouts were abandoned at the payment step against 1 on desktop.

## Lost orders (mobile, payment step)

Formula from the loop: baseline step rate × last-7-day entries − actual orders
- **0.6876 × 358 − 169 = 246.2 − 169 = 77.2 orders** in the last 7 days.

The 28-day baseline already contains 5 days after the drop (2026-11-22 to 11-26), so 77.2 is the low end. With the clean pre-drop period instead (2026-10-30 to 2026-11-21: 842 orders ÷ 1,145 reached payment = 73.54%):
- last 7 days: 0.7354 × 358 − 169 = **94.3 orders**
- since 2026-11-22 (12 days): 0.7354 × 599 − 280 = **160.5 orders**

Revenue lost is not calculated. It needs an assumption about the order value of the missing orders.

## Check first (things to check, not conclusions)
1. **Mobile payment provider and wallet buttons** (Apple Pay / Google Pay / card form on mobile): any update, error or outage starting 2026-11-21/22. Do a real test order on a phone up to and including payment.
2. **Theme, app or checkout changes deployed on 2026-11-21 or 2026-11-22.** Look at the change log for that weekend.
3. **3-D Secure / bank redirect on mobile:** the drop happens after the customer reaches payment, where a redirect that fails or does not return would show up.
4. Shipping cost display is unlikely to be the cause. The shipping → payment step is unchanged (+0.5%).

## Could not check
- Payment provider error logs, payment method split and browser/OS split: not in the data.
- Change log of theme/apps: not in the data.

No settings were changed.

---
1. Mobile payment → order fell from 68.8% to 47.2% (−31.3%). Everything else, and desktop, is flat.
2. It started on 2026-11-22 as a one-day step change and has held at 45–49% every day since.
3. That is 77–94 lost mobile orders in the last 7 days (160.5 since 11-22 on the clean baseline). Test mobile checkout payment first.
