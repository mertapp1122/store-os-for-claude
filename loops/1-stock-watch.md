# Loop 1 · Stock watch on your bestsellers

**Runs:** daily, 07:00 · **Reads:** products (inventory, units sold) · **Writes:** `reports/…-stock-watch.md`

## Instructions (copy into the scheduled task)

```
Check stock on my bestsellers.
1. Take the products that make up the top 80% of units sold in the last 30 days.
2. For each one: days of cover = inventory ÷ (units sold in 30 days ÷ 30).
3. Flag every bestseller whose days of cover is less than its supplier lead time plus 7 days. If no lead time is known, use 14 days. Sort by days of cover, lowest first.
4. For each flagged product write: SKU, title, inventory, daily sales, days of cover, and the date it runs out at the current pace.
5. If my supplier lead times are in store/policies.md, mark the products that will run out before a new order can arrive.
6. End with one line per flagged product: reorder now / reorder this week / watch.
Do not change inventory or create purchase orders.
```

**Check before you act:** a sale or an ad push changes the pace. Look at the last 7 days next to the 30-day average before you reorder.
