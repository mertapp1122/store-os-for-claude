# Loop 5 · Conversion rate dips

**Runs:** daily, 07:30 · **Reads:** daily funnel by device · **Writes:** `reports/…-conversion-watch.md`

## Instructions

```
Find out if conversion dropped and where.
1. For the last 7 days and the 28 days before them, per device, calculate each step: sessions → add to cart → checkout started → reached shipping → reached payment → order.
2. Flag any step where the last 7 days are more than 15% lower (relative) than the 28-day baseline for the same device.
3. For each flag, find the first day it started and show the daily numbers around that day.
4. Say which step and which device lost the most orders. Estimate lost orders only as: baseline step rate × last-7-day entries − actual orders, and show that calculation.
5. List what to check first (for example: payment provider on mobile, a theme or app change on that date, shipping cost display). These are things to check, not conclusions.
Do not change any settings.
```

**Check before you act:** open the store on a phone and complete a test order at the flagged step.
