# Conversion watch · 2026-12-03

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV exports in `data/`, because the store is not connected. I used `daily_funnel.csv` (84 rows: one row per device per day, mobile and desktop, 2026-10-23 → 2026-12-03, no missing days) and `abandoned_checkouts.csv`.
**Periods:** the last 7 days are 2026-11-27 (Fri) → 2026-12-03 (Thu). The baseline is the 28 days before that: 2026-10-30 (Fri) → 2026-11-26 (Thu). Both periods run Friday to Thursday, so each weekday appears once in the last 7 days and four times in the baseline.
**Method:** each step rate is the summed count of the later step ÷ the summed count of the earlier step for that period, not an average of daily rates. A step is flagged when its last-7-day rate is below 0.85 × the baseline rate for the same device.

## 1–2. Step rates and flags

**Mobile**

| Step | Baseline (28 d) | Last 7 d | Relative change |
|---|---|---|---|
| Sessions → add to cart | 3,830 / 48,330 = 7.92% | 984 / 12,426 = 7.92% | −0.1% |
| Add to cart → checkout started | 2,095 / 3,830 = 54.70% | 540 / 984 = 54.88% | +0.3% |
| Checkout → reached shipping | 1,727 / 2,095 = 82.43% | 444 / 540 = 82.22% | −0.3% |
| Shipping → reached payment | 1,386 / 1,727 = 80.25% | 358 / 444 = 80.63% | +0.5% |
| **Payment → order** | **953 / 1,386 = 68.76%** | **169 / 358 = 47.21%** | **−31.3% ⚑ FLAG** |
| Overall (sessions → order) | 953 / 48,330 = 1.97% | 169 / 12,426 = 1.36% | −31.0% |

**Desktop**: no flags

| Step | Baseline (28 d) | Last 7 d | Relative change |
|---|---|---|---|
| Sessions → add to cart | 1,796 / 22,476 = 7.99% | 464 / 5,763 = 8.05% | +0.8% |
| Add to cart → checkout started | 988 / 1,796 = 55.01% | 254 / 464 = 54.74% | −0.5% |
| Checkout → reached shipping | 813 / 988 = 82.29% | 213 / 254 = 83.86% | +1.9% |
| Shipping → reached payment | 655 / 813 = 80.57% | 171 / 213 = 80.28% | −0.4% |
| Payment → order | 482 / 655 = 73.59% | 124 / 171 = 72.51% | −1.5% |
| Overall (sessions → order) | 482 / 22,476 = 2.14% | 124 / 5,763 = 2.15% | +0.3% |

There is one flag: **mobile, payment → order**. The flag line is 0.85 × 68.76% = 58.45%. Every other step on both devices is within ±2% of its baseline.

Context: mobile is not losing traffic or cart size. Mobile sessions averaged 48,330 / 28 = 1,726.1 per day in the baseline and 12,426 / 7 = 1,775.1 per day in the last 7 days. Mobile average order value was 68,591.25 / 953 = 71.97 in the baseline and 12,055.10 / 169 = 71.33 in the last 7 days.

## 3. When it started

The first day below the flag line was **2026-11-22 (Sunday)**. All 12 mobile days from 11-22 to 12-03 are below 58.45%. No mobile day before 11-22 in the file (from 10-23) is below it; the lowest is 70.8%. On those same days desktop stayed between 68.4% and 76.2%.

| Date | Day | Mobile reached payment | Mobile orders | Mobile payment → order | Desktop payment → order |
|---|---|---|---|---|---|
| 11-18 | Wed | 51 | 38 | 74.5% | 19 / 25 = 76.0% |
| 11-19 | Thu | 48 | 34 | 70.8% | 19 / 25 = 76.0% |
| 11-20 | Fri | 40 | 30 | 75.0% | 18 / 24 = 75.0% |
| 11-21 | Sat | 48 | 36 | 75.0% | 19 / 26 = 73.1% |
| **11-22** | **Sun** | **49** | **22** | **44.9%** | 17 / 23 = 73.9% |
| 11-23 | Mon | 51 | 23 | 45.1% | 13 / 19 = 68.4% |
| 11-24 | Tue | 51 | 24 | 47.1% | 15 / 21 = 71.4% |
| 11-25 | Wed | 42 | 19 | 45.2% | 17 / 24 = 70.8% |
| 11-26 | Thu | 48 | 23 | 47.9% | 16 / 21 = 76.2% |

Earlier steps on mobile did not change that day. On 11-21 the counts were 1,708 sessions, 135 add to cart, 77 checkout, 62 shipping and 48 payment. On 11-22 they were 1,765, 135, 76, 61 and 49. The rate dropped in a single day and has not come back. In the last 7 days mobile payment → order was 48.0%, 46.7%, 46.3%, 48.1%, 45.8%, 47.1% and 48.8% (11-27 → 12-03).

## 4. Where orders were lost

**Mobile, reached payment → order.** Using the set formula:

> baseline rate 953 / 1,386 = 0.6876 × last-7-day entries 358 = 246.2 expected − 169 actual = **77 orders** over 2026-11-27 → 12-03

This is the only flagged step. On both devices, every other step is within 4 people of what its baseline rate predicts. For comparison, desktop payment → order gives 0.7359 × 171 = 125.8 − 124 = 1.8.

**The 77 is probably too low.** Five of the 28 baseline days (11-22 → 11-26) are already after the drop, at 111 / 241 = 46.1%. Before that, from 10-30 to 11-21 (23 days), the rate was 842 / 1,145 = 73.5%. Those five days pull the baseline down.

## 5. What to check first

These are things to check, not conclusions.

1. **Mobile payment on a real phone.** Place a test order through the payment step on iOS Safari and on Android Chrome, once with each payment method shown (card and any wallets). In the payment provider's dashboard, compare failed, declined or abandoned mobile payments from 2026-11-22 onward with the week before. Only mobile and only the last step changed.
2. **Anything changed on 2026-11-21 or 2026-11-22.** Look for a theme publish, checkout customisations, apps installed or updated, payment settings or 3-D Secure settings. Check the admin activity log and the theme history for those two dates.
3. **What the mobile payment page shows.** Check the order total and shipping line, whether the pay button is visible without scrolling, and whether a pop-up or cookie banner covers it. A shipping-cost surprise is lower on the list. Mobile shipping → payment did not change (80.25% → 80.63%). Also, 6 of the 7 mobile carts that stopped at payment on 12-02 are over the free-shipping threshold of 75 from `store/offers.md`: ac-1003 155, ac-1019 306, ac-1021 129, ac-1022 208, ac-1024 96 and ac-1029 119. ac-1009 is 34.

**Proposed, not done:** don't send payment-step cart-recovery emails to mobile shoppers until check 1 is done. If payment is broken, the email sends them back to the same error. `email-sms/abandoned-cart.md` says "check for a technical problem first".

## What I could not check

- **Payment method, browser, OS and error codes:** not in the data. `daily_funnel.csv` has only device and step counts.
- **Theme, app and payment-setting change history:** not in the data.
- **Abandoned checkouts before and after:** `abandoned_checkouts.csv` covers only 2026-12-02 (08:09 → 23:37), so I can't compare before and after. It lists 7 mobile stops at payment that day. The funnel shows 51 − 24 = 27 mobile shoppers who reached payment and didn't order, so the export doesn't include all of them.
- **Whether 12-03 is a complete day:** the export time is not in the data. The 12-03 rows are about the same size as other days (1,578 mobile sessions), so I counted it as a full day.
- **Promos:** the last 7 days include 11-27 → 11-30, and `promos/calendar.md` is empty, so I can't rule a promo in or out. The drop started on 11-22, before those dates, and desktop's rate did not move.
- **Future runs will under-flag:** as the 28-day baseline takes in more days after 11-22, the flag will shrink, even if nothing is fixed.

---
1. One flag: mobile payment → order went from 68.76% (28-day baseline) to 47.21% (last 7 days), −31.3%. All other steps on both devices are within ±2%.
2. It started on 2026-11-22. Mobile went from 75.0% on 11-21 to 44.9% and has stayed between 45% and 49% every day since. Desktop stayed at 68–76%.
3. Estimated loss: 0.6876 × 358 − 169 = 77 mobile orders in 7 days, probably on the low side. Check first: a test order on a phone, the payment provider's mobile logs, and anything changed on 11-21/22.
