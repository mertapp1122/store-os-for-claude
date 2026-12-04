# Exports

We tested the loops with these CSV exports. Each file here is an empty template with the column names. Export your data into them and keep the file names:

| File | What | Shopify | ikas |
|---|---|---|---|
| `products.csv` | price, cost, inventory, units sold 30 days, sessions, conversion, description length, SEO title, FAQ count, rating, reviews | Products export + Analytics › Reports | Ürünler › Dışa aktar + Raporlar |
| `daily_funnel.csv` | per day and device: sessions, add to cart, checkout started, reached shipping, reached payment, orders, revenue | Analytics › Reports (conversion funnel) | Raporlar |
| `abandoned_checkouts.csv` | yesterday's abandoned checkouts | Orders › Abandoned checkouts › Export | Siparişler › Terk edilen sepetler |
| `reviews.csv` | reviews and whether they have a reply | your reviews app export | yorum uygulamanızın dışa aktarımı |
| `collections.csv` | sort order, intro length, last update | Products › Collections | Kategoriler |

Column names do not have to match exactly; Claude maps them. Not every platform exports every column (a per-device funnel down to the payment step, or an FAQ count, may not exist in your exports). The loops work with the columns you have and list what they could not check. The example store in `examples/demo-home-store/data/` shows the format.
