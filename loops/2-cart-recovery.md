# Loop 2 · Abandoned cart recovery draft

**Runs:** daily, 08:00 · **Reads:** yesterday's abandoned checkouts, products · **Writes:** `reports/…-cart-recovery.md`

## Instructions

```
Look at yesterday's abandoned checkouts and draft today's recovery.
1. Group them by the step where people stopped: cart, shipping, payment. Count each group and its cart value.
2. Only people with email consent can get an email. Count how many that is per group.
3. For each group, write one reason it may have stopped, based only on what the data shows (step, device, products, cart value). Mark it as a guess.
4. Draft one email per group: subject line, preview text, 60–90 words, one button. Payment-step stops get a "your cart is saved, here is how to finish" email, not a discount.
5. Suggest send timing per group (for example 1 hour and 24 hours) and say it is a starting point to test.
6. List the 3 most abandoned products and whether they also have low stock.
Offer a discount only if `promos/` lists one for these products; otherwise write no discount. Do not send anything and do not create discount codes.
```

**Check before you act:** if one step (for example payment) suddenly has far more stops than usual, it may be a technical problem. Send that to Loop 5 before you send emails.
