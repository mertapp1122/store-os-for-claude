# Cart recovery · run 2026-12-03 (Thu) · checkouts from Wed 2026-12-02

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV exports in `data/`. The store was not connected. Files used: `abandoned_checkouts.csv` (46 rows, all `created_at` 2026-12-02), `products.csv` (30-day columns), `daily_funnel.csv` (2026-10-23 to 2026-12-03, per device), plus `store/offers.md` and `store/policies.md` for the email facts.
**Nothing was sent. No discount codes were created.**

## What changed

- Yesterday, 46 checkouts were abandoned with 7,267 in cart value. 29 of them (4,683 in value) have email consent.
- **Phone payments look broken.** On phones, only 47.1% of people who reached payment placed an order on Wed 2 Dec (24 of 51). The average for the four Wednesdays before 22 Nov was 73.2% (145 of 198). On desktop the rate held at 73.9% (17 of 23) against 74.2% (72 of 97). Wed 25 Nov was also low on phones, at 45.2% (19 of 42). This looks like a technical problem, not a reluctant shopper. Per the loop rule, it goes to Loop 5 before any payment email goes out.
- The abandoned-checkout export hides this. It shows only 8 payment stops. The funnel shows 33 for the same day: phones 51 − 24 = 27, desktop 23 − 17 = 6. In total the export has 46 abandoned checkouts and the funnel has 71 (checkout_started − orders: phones 79 − 24, desktop 33 − 17). The data doesn't say why the two files differ.

## 1–2. Groups by the step where people stopped

| Step | Checkouts | Cart value | With email consent | Consent cart value | Phone / desktop |
|---|---|---|---|---|---|
| Cart | 16 | 3,040 | **12** | 2,072 | 10 / 6 |
| Shipping | 22 | 3,097 | **13** | 2,059 | 12 / 10 |
| Payment | 8 | 1,130 | **4** (hold) | 552 | 7 / 1 |
| **Total** | **46** | **7,267** | **29** | **4,683** | 29 / 17 |

How these were counted: rows in `abandoned_checkouts.csv` grouped by `last_step`. Value is the sum of `cart_value`. Consent means `email_consent = yes`. Each `cart_value` equals the sum of its items' prices in `products.csv` (checked for all 46 rows, no mismatch). Currency is not in the data.

Recipients. Cart: ac-1002, 1004, 1015, 1017, 1025, 1027, 1028, 1037, 1038, 1040, 1042, 1044. Shipping: ac-1000, 1006, 1008, 1010, 1013, 1018, 1020, 1023, 1026, 1032, 1033, 1034, 1036. Payment (hold): ac-1009, 1019, 1021, 1031.

## 3. Why each group may have stopped (all guesses)

- **Cart: GUESS. Still deciding on a bigger basket, not put off by cost.** This group has the highest average cart: 3,040 / 16 = 190.00, against 140.77 for shipping and 141.25 for payment. 12 of 16 carts hold 2–3 items. 13 of 16 are already over the 75 free-shipping line in `offers.md`, so a shipping charge would not apply to most of them.
- **Shipping: GUESS. A shipping charge on small, single-item carts.** 14 of 22 carts hold one item. 9 of 22 are under 75, so they would have been charged shipping at this step. Five of those nine have consent. The data doesn't give the shipping charge itself. For the other 13 carts, which already ship free, the data gives no reason.
- **Payment: GUESS. A phone payment problem rather than the shopper.** 7 of 8 stops were on phones, and the phone funnel shows payment completion falling since late November while desktop holds steady (see above). Ceramic Table Lamp is in 4 of the 8 carts, and all 4 were on phones. With only 8 rows, a product effect can't be told apart from the phone problem.

## 4. Email drafts (one per group, one button each)

Word counts cover the body from "Hi" to the last sentence, without merge blocks or the sign-off. All facts come from `offers.md` (free shipping over 75) and `policies.md` (2–5 working days, 30-day returns on unused items, replacement for damage within 7 days of delivery). The emails make no stock, material or "handmade" claims.

**A · Cart (12 recipients)** · 67 words
- Subject: Your picks are still in your cart
- Preview: Take your time. Here is what you chose.

> Hi {first_name},
> You left a few things in your cart. They are still there, just as you left them.
> {cart items: photo, name, price}
> If you are still choosing, take your time. You can change a quantity or remove an item before you pay. Orders over {currency}75 ship free, and delivery takes 2–5 working days. Unused items can be returned within 30 days. Tap the button to pick up where you stopped.
> **[ View my cart ]**
> — the Demo Home team

**B · Shipping (13 recipients)** · 69 words, or 77 with the under-75 line
- Subject: Shipping, made clear
- Preview: Free over {currency}75. Delivered in 2–5 working days.

> Hi {first_name},
> You stopped at the shipping step, so here is everything in one place.
> Orders over {currency}75 ship free. Delivery takes 2–5 working days.
> {only if cart is under 75: You are {currency}{75 − cart value} away from free shipping.}
> If something arrives damaged or missing, send us a photo within 7 days of delivery and we will replace it free of charge. Unused items can be returned within 30 days. Tap the button to pick up where you stopped.
> {cart items: photo, name, price}
> **[ Finish my order ]**
> — the Demo Home team

**C · Payment (4 recipients, hold until the phone payment check passes)** · 70 words, no discount
- Subject: Your cart is saved
- Preview: Here is how to finish your order.

> Hi {first_name},
> You got as far as payment, but the order did not go through. Your cart is saved just as you left it.
> Here is how to finish:
> 1. Tap the button below to open your saved checkout.
> 2. Check your delivery address.
> 3. Choose how you want to pay and confirm.
> If the payment page gave you trouble, reply to this email and we will help you finish.
> **[ Finish my order ]**
> — the Demo Home team

Before sending C, check that someone reads the reply-to inbox. The data doesn't show this.

## 5. Send timing (a starting point to test, not a rule)

| Group | Going forward | For yesterday's batch |
|---|---|---|
| Cart | 1 h and 24 h | The 1 h point has passed. Send once today, at the same clock time as each checkout's `created_at`, which is about the 24 h point. |
| Shipping | 1 h and 24 h | Same as cart: one send today, around the 24 h point. |
| Payment | 1 h and 24 h, but only once phone payment works | Hold. Send one email after a test phone order goes through. |

With 12, 13 and 4 recipients a day, a timing test needs many days of sends before it can show a difference. Past email results (opens, clicks, recovered orders) are not in the data.

## 6. Most abandoned products and stock

The count is the number of abandoned checkouts that contain the product. Stock cover is inventory ÷ (units_sold_30d ÷ 30). The target is 14 days, from `CLAUDE.md`. Lead times come from `policies.md`.

| # | Product (SKU) | Abandoned checkouts | Inventory | Sold 30d | Cover | Low stock? |
|---|---|---|---|---|---|---|
| 1 | Ceramic Table Lamp (NW-104) | 9 | 257 | 99 | 257 ÷ 3.30 = 77.9 d | No |
| 2 | Cast Iron Casserole (NW-116) | 8 | 80 | 56 | 80 ÷ 1.87 = 42.9 d | No |
| 3= | Velvet Cushion Cover (NW-107) | 7 | 79 | 240 | 79 ÷ 8.00 = **9.9 d** | **Yes.** Under the 14-day target and under the 28-day Living Room lead time. |
| 3= | Percale Duvet Cover (NW-112) | 7 | 281 | 109 | 281 ÷ 3.63 = 77.3 d | No |
| 3= | Ceramic Vase Tall (NW-115) | 7 | 110 | 73 | 110 ÷ 2.43 = 45.2 d | No |

Third place is a three-way tie at 7. Two other abandoned products are also under 14 days: Stoneware Mug Set (4) (NW-102) at 64 ÷ 8.57 = 7.5 d, in 5 checkouts, and Scented Soy Candle (NW-110) at 69 ÷ 10.57 = 6.5 d, in 2 checkouts. Velvet Cushion Cover is in 4 consented carts (ac-1002, 1017, 1042, 1031). If those recover, they draw on stock that already runs short.

## Actions (a person decides)

1. **Phone payment check first (Loop 5).** Run a test order on a phone through to payment. Keep email C (4 people, 552 in value) on hold until it works. The phone completion drop, from 73.2% to 47.1% on Wednesdays, is costing far more orders than these 4 emails can recover.
2. **Approve and send A (12) and B (13) today** at the times in section 5, if the copy is OK.
3. **Restock: pass Velvet Cushion Cover (9.9 d against a 28-day lead time), the Mug Set (7.5 d) and the Candle (6.5 d) to Loop 1.**

## Could not check (not in the data)

- Recipient email addresses and names. The export only has the consent flag, so the send list has to come from the store.
- The shipping charge per cart, payment methods, error messages, and the browser or app used.
- Why the export (46) and the funnel (71) disagree, and any abandoned-checkout history before 2 Dec. That is why the "usual" check used the funnel.
- Whether the recovery link opens on a different device than the one used, and past recovery-email results.

---
**Summary**
1. 46 abandoned checkouts on 2 Dec (7,267). Of the 29 with consent, 12 stopped at cart, 13 at shipping and 4 at payment. Drafts A, B and C are ready, with no discounts.
2. Phone payment completion fell from 73.2% to 47.1% (Wednesdays) while desktop held at about 74%. Email C is held, and Loop 5 should test phone checkout first.
3. Top abandoned products: Ceramic Table Lamp (9), Cast Iron Casserole (8), then a three-way tie at 7. Only Velvet Cushion Cover is low on stock, at 9.9 days.
