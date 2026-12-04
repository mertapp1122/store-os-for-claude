# Review replies · 2026-12-03

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV export `data/reviews.csv` (the store is not connected). Also read `store/brand.md`, `store/policies.md`, `reviews/reply-style.md` and `data/products.csv`.
**Range:** 12 reviews dated 2026-11-24 to 2026-12-02. 9 have an empty `reply` column, so 9 replies are drafted below. Ratings of the 9: 4 × 5★, 2 × 4★, 1 × 3★, 1 × 2★, 1 × 1★.
**Nothing was published.** These are drafts only. `[add: support email]` is a placeholder because no contact address appears in `store/`.

## What changed and why it matters

- 3 of the 9 need a person today: a missing order (r-506), a 2★ review (r-509) and a dented box (r-503).
- One review that already has a reply also needs a person today. r-504 (2★, chipped mug, 2026-11-26) says "Waiting for a reply." The published reply is "Thank you!", which doesn't answer the problem. Our damage policy covers 7 days from delivery, and 2026-11-26 + 7 days = 2026-12-03, today. If delivery came before the review, the window has already closed. The delivery date is not in the data.
- The 3 replies already published (r-500, r-504, r-508) all say exactly "Thank you!". Two of them sit under problem reviews (2★ damage, 3★ "smaller than expected").
- The two oldest reviews without a reply (r-505, r-511, dated 2026-11-24) have been waiting 9 days (2026-12-03 − 2026-11-24).

## Drafts (needs a person first)

| Review ID | Rating | Product | Draft reply | Needs a person |
|---|---|---|---|---|
| r-506 | 1 | Percale Duvet Cover | We're sorry. Twelve days is far too long, and you should have had an answer to your email. Our usual shipping time is 2–5 working days, so something has gone wrong with this order. We're looking into it today and will write to you directly. If you'd like to reach us first, write to [add: support email] with your order number. — the Demo Home team | **yes** (1★, missing order) |
| r-509 | 2 | Scented Soy Candle | Sorry the scent of your candle is so faint. That's disappointing when the scent is the reason you buy one. If the candle is still unused, you can return it within 30 days. Either way, please write to us at [add: support email] with your order number so we can look into it. — the Demo Home team | **yes** (2★) |
| r-503 | 3 | Wool Area Rug 160x230 | Sorry the box arrived dented. If you spot any damage on the rug itself, send us a photo within 7 days of delivery and we'll send a free replacement. And if anything else about the rug isn't right, write to us at [add: support email]. — the Demo Home team | **yes** (mentions damage) |
| r-504 *(already replied "Thank you!")* | 2 | Stoneware Mug Set (4) | We're sorry one of your mugs arrived chipped, and sorry our earlier reply didn't answer you. Please send a photo of the chipped mug and your order number to [add: support email]. Damaged items get a free replacement within 7 days of delivery once we have the photo. — the Demo Home team | **yes** (2★, damage. Follow-up to an existing reply) |
| r-502 | 4 | Ceramic Table Lamp | Thank you, we're glad you like the lamp. Thanks too for the note on the colour. We'll check the photo against the real thing so the next buyer knows what to expect. — the Demo Home team | no |
| r-507 | 4 | Velvet Cushion Cover | Thank you. Glad the cushion cover felt like good value. Sorry it took a week to reach you. We aim for 2–5 working days. — the Demo Home team | no |
| r-501 | 5 | Scented Soy Candle | Thank you. We're glad the candle arrived looking just like the photos, and that the quality felt right. — the Demo Home team | no |
| r-505 | 5 | Cotton Bath Towel Set | Thanks for the kind words about the towel set. Good to know it matched the pictures once you unpacked it. — the Demo Home team | no |
| r-510 | 5 | Oak Serving Board | Good to hear the serving board arrived fast and well packed. Thank you for letting us know. — the Demo Home team | no |
| r-511 | 5 | Glass Storage Jar Set | We're happy the jars lived up to the photos. Thank you for taking the time to say so. — the Demo Home team | no |

Voice check: no exclamation marks, no emojis, no "handmade" or "eco-friendly", every reply signed "— the Demo Home team" (`store/brand.md`). No refund or discount is promised. The only remedies offered are the ones in `store/policies.md`: a 30-day unused return, a free replacement within 7 days of delivery after a photo, and the 2–5 working-day shipping time.

## Actions (for a person)

1. **Before posting r-506 today, find the order.** The review (2026-11-30) says the order was placed "12 days ago", which puts it around 2026-11-18. With 2–5 working days of shipping it should have arrived by 2026-11-25. The customer also says their email got no answer, so reply to that email first. The draft promises "we'll write to you directly", which only holds if someone does.
2. **Decide on r-504 and r-503 against the 7-day damage window.** The r-504 window closes 2026-12-03 at the latest (review date + 7). The r-503 window closes 2026-12-06 at the latest (2026-11-29 + 7). Both depend on delivery dates that are not in the data. If r-504 falls outside the window, honouring it anyway is your call. The draft only states the policy.
3. **Fix the two "doesn't match the photo" products.** r-502 (Ceramic Table Lamp, colour darker) and r-508 (Ceramic Vase Tall, smaller than expected) are on 2 of the 5 product pages with 0 FAQ items and fewer than 40 description words (`products.csv`: NW-104 has 36 words and 0 FAQ, NW-115 has 26 words and 0 FAQ). Add the real colour and dimensions to those pages as `[add: …]`. Those facts are not in the data. Consider replacing the "Thank you!" under r-508 with a reply that addresses the size.

## What I could not check

- Orders, delivery dates, tracking and the customer's email for r-506: not in the data.
- Delivery dates for r-503 and r-504, so whether the 7-day replacement window is still open: not in the data.
- Whether the r-509 candle is used or unused, which decides whether a return is possible: not in the data.
- Who pays return shipping for r-509. The policy pays for damaged items only, so a non-damaged return would be at the customer's cost. The draft doesn't mention it, so a person should confirm before quoting it.
- r-501, r-505 and r-511 have identical text ("Beautiful quality, exactly as pictured."). I could not check whether they are verified buyers.
- The store's support email: not in `store/`, so it is left as `[add: support email]`.
