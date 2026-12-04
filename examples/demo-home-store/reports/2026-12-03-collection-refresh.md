# Collection refresh · 2026-12-03

> Synthetic demo store. Every number here comes from generated data, not from a real store.

**Data source:** CSV exports in `data/`. The store is not connected. I used `products.csv` (inventory, units_sold_30d, ratings), `collections.csv` (current_sort, intro_words, intro_last_updated) and `store/policies.md` (supplier lead times, shipping, returns).
**30-day window:** `products.csv` has no dates for `units_sold_30d`, so the exact 30 days are not in the data.
**Method:** days of stock = inventory ÷ (units_sold_30d ÷ 30). Products under 7 days go below the first row. An intro is flagged if it is more than 90 days old on 2026-12-03 or has fewer than 60 words.
**Nothing was changed in the store.** The orders and intros below are proposals only.

## What changed

- **3 of 6 collections need a new order: Kitchen, Living Room and Decor.** In each, a slower product is in slot 1. Bath, Bedding and Lighting already follow sales.
- **1 product is under 7 days of stock:** NW-110 Scented Soy Candle, 69 ÷ (317 ÷ 30) = 69 ÷ 10.567 = **6.5 days**. The Decor supplier lead time is 14 days.
- **All 6 intros are flagged.** All are 248–339 days old. Bath (25 words), Bedding (58), Kitchen (27) and Lighting (43) are also under 60 words.

## Why it matters

- Kitchen: the bestseller, NW-102 Stoneware Mug Set (4), has 257 units but sits in slot 4. Slot 1 holds NW-106 with 140 units.
- Living Room: NW-107 Velvet Cushion Cover has 240 units but sits in slot 2. Slot 1 holds NW-103 with 43 units.
- Decor: slot 1 holds the slowest Decor product, NW-111 (35 units).

## Actions (a person decides)

1. **Apply the new order for Kitchen, Living Room and Decor** in the store admin.
2. **Before you apply Kitchen, check NW-102's inventory again.** It is 4 units above the 7-day line: 7 × 8.567 = 59.97 and 64 − 59.97 = 4.03. At 59 units or fewer it falls under 7 days, so keep it last as it is now. NW-107 in Living Room has 9.9 days of stock against a 28-day supplier lead time. The rule lets it move to slot 1, but you decide.
3. **Review the 6 draft intros, fill in each `[add: …]` and then publish.** Reordering NW-110 is a job for Loop 1 (stock watch). It has 6.5 days of stock and a 14-day lead time.

---

## Per collection

### Bath: no change
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-105 Cotton Bath Towel Set | 235 | 388 ÷ 7.833 = 49.5 | NW-105 |
| 2 | NW-114 Bamboo Bath Mat | 79 | 114 ÷ 2.633 = 43.3 | NW-114 |
| 3 | NW-109 Rattan Laundry Basket | 67 | 80 ÷ 2.233 = 35.8 | NW-109 |

**Moves:** none. The current order already matches sales.
**Intro flagged:** updated 2026-03-30, which is 248 days ago, and has 25 words (under 60).
**Draft (108 words, not counting the placeholder):**
> Our Bath collection covers bath towels, a bath mat and a laundry basket, so you can set up a bathroom in a first home or refresh the one you have. The piece customers buy most is the Cotton Bath Towel Set, rated 4.8 from 71 reviews. [add: what is in the set]. For the floor, the Bamboo Bath Mat is rated 4.6 from 29 reviews. The Rattan Laundry Basket keeps towels and clothes in one place and has 155 reviews. Orders ship in 2 to 5 working days. If something arrives damaged, send us a photo within 7 days of delivery and we replace it free. Unused items can be returned within 30 days.

### Bedding: no change
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-101 Linen Throw Blanket | 195 | 158 ÷ 6.500 = 24.3 | NW-101 |
| 2 | NW-112 Percale Duvet Cover | 109 | 281 ÷ 3.633 = 77.3 | NW-112 |

**Moves:** none. The current order already matches sales.
**Intro flagged:** updated 2025-12-29, which is 339 days ago, and has 58 words (under 60).
**Draft (95 words, not counting the placeholder):**
> Bedding for a calm bedroom, built around two pieces. The Linen Throw Blanket is the one customers buy most, rated 4.8 from 147 reviews. Lay it at the foot of the bed or over a chair. The Percale Duvet Cover is rated 4.5 from 66 reviews. [add: duvet cover sizes]. Both suit someone furnishing a first home or changing one room at a time. Orders ship in 2 to 5 working days. Unused items can be returned within 30 days. If anything arrives damaged, send us a photo within 7 days of delivery and we send a free replacement.

### Decor: reorder
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-111 Wall Mirror Round 60cm | 35 | 79 ÷ 1.167 = 67.7 | **NW-115** Ceramic Vase Tall |
| 2 | NW-115 Ceramic Vase Tall | 73 | 110 ÷ 2.433 = 45.2 | **NW-111** Wall Mirror Round 60cm |
| 3 | NW-110 Scented Soy Candle | 317 | 69 ÷ 10.567 = **6.5** | NW-110 Scented Soy Candle |

**3 biggest moves:**
1. **NW-110 Scented Soy Candle stays in slot 3.** By sales alone it would be in slot 1 with 317 units. It has 6.5 days of stock, which is under 7, so it stays below the first row. The Decor supplier lead time is 14 days.
2. **NW-115 Ceramic Vase Tall moves from slot 2 to slot 1.** It has 73 units against 35 for NW-111, and it is the best-selling Decor product with more than 7 days of stock (45.2 days).
3. **NW-111 Wall Mirror moves from slot 1 to slot 2.** It is the slowest-selling Decor product, with 35 units.

**Intro flagged:** updated 2026-03-09, which is 269 days ago. It has 86 words, so the word count is fine.
**Draft (99 words, not counting the placeholder).** The candle is named last so the intro does not push it:
> Home decor for walls, shelves and tables, chosen for calm, lived-in rooms. The Ceramic Vase Tall is a simple place to start, rated 4.4 from 112 reviews. [add: height in cm]. For a wall, the Wall Mirror Round 60cm suits a hallway, a bedroom or a living room, and is rated 4.5 from 64 reviews. The Scented Soy Candle, rated 4.5 from 125 reviews, finishes a shelf or a bedside table. Each piece works on its own, so you can refresh one room at a time. Orders ship in 2 to 5 working days, and unused items can be returned within 30 days.

The vase height placeholder is there because review r-508 (2026-11-24) says "smaller than I expected from the photos".

### Kitchen: reorder
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-106 Oak Serving Board | 140 | 162 ÷ 4.667 = 34.7 | **NW-102** Stoneware Mug Set (4) |
| 2 | NW-108 Glass Storage Jar Set | 127 | 98 ÷ 4.233 = 23.1 | **NW-106** Oak Serving Board |
| 3 | NW-116 Cast Iron Casserole | 56 | 80 ÷ 1.867 = 42.9 | **NW-108** Glass Storage Jar Set |
| 4 | NW-102 Stoneware Mug Set (4) | 257 | 64 ÷ 8.567 = 7.5 | **NW-116** Cast Iron Casserole |

**3 biggest moves:**
1. **NW-102 Stoneware Mug Set (4) moves from slot 4 to slot 1.** It is the top Kitchen seller with 257 units, almost twice the 140 for the next product. It has 7.5 days of stock, which is above the 7-day line, but only by 4 units. See action 2.
2. **NW-106 Oak Serving Board moves from slot 1 to slot 2.** It is the second-best Kitchen seller, with 140 units.
3. **NW-108 and NW-116 each drop one slot** (2→3 and 3→4) only because NW-102 moves above them. Their order (127 units, then 56) already follows sales.

**Intro flagged:** updated 2026-03-16, which is 262 days ago, and has 27 words (under 60).
**Draft (108 words):**
> Kitchen pieces for everyday cooking, serving and storage. The Stoneware Mug Set (4) is the one customers buy most, rated 4.7 from 99 reviews. The Oak Serving Board comes next, for bread, cheese or a shared plate. The Glass Storage Jar Set keeps dry food in sight on an open shelf and is rated 4.8 from 88 reviews. For slow cooking, the Cast Iron Casserole is rated 4.5 from 111 reviews. If you are setting up a first kitchen, start with one or two pieces and add the rest over time. Orders ship in 2 to 5 working days, and unused items can be returned within 30 days.

### Lighting: no change
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-104 Ceramic Table Lamp | 99 | 257 ÷ 3.300 = 77.9 | NW-104 |
| 2 | NW-113 Pendant Light Rattan | 27 | 35 ÷ 0.900 = 38.9 | NW-113 |

**Moves:** none. The current order already matches sales.
**Intro flagged:** updated 2026-01-02, which is 335 days ago, and has 43 words (under 60).
**Draft (101 words, not counting the placeholder):**
> Lighting for a calm, lived-in home: one lamp for a table and one light for the ceiling. The Ceramic Table Lamp is the one most customers choose, rated 4.3 from 72 reviews. It sits on a bedside table, a desk or a sideboard. The Pendant Light Rattan hangs over a dining table or in a hallway, and is rated 4.4 from 134 reviews. [add: bulb type and cable length]. If you are lighting a first home one room at a time, start with the room you use most in the evening. Orders ship in 2 to 5 working days. Unused items can be returned within 30 days.

### Living Room: reorder
| Slot | Current | Units 30d | Days of stock | Proposed |
|---|---|---|---|---|
| 1 | NW-103 Wool Area Rug 160x230 | 43 | 104 ÷ 1.433 = 72.6 | **NW-107** Velvet Cushion Cover |
| 2 | NW-107 Velvet Cushion Cover | 240 | 79 ÷ 8.000 = 9.9 | **NW-103** Wool Area Rug 160x230 |

**Biggest moves (only one swap):**
1. **NW-107 Velvet Cushion Cover moves from slot 2 to slot 1.** It has 240 units against 43, and 9.9 days of stock, which is above the 7-day line. The Living Room supplier lead time is 28 days, so it will run short before a restock unless one is already ordered. See action 2.
2. **NW-103 Wool Area Rug moves from slot 1 to slot 2.** It has 43 units.

**Intro flagged:** updated 2026-03-12, which is 266 days ago. It has 75 words, so the word count is fine.
**Draft (104 words, not counting the placeholder):**
> Living room pieces for the sofa and the floor. The Velvet Cushion Cover is the piece customers buy most, rated 4.5 from 44 reviews. [add: cushion size]. A new cover is an easy way to change how a room feels without buying new furniture. For the floor, the Wool Area Rug 160x230 is rated 4.5 from 123 reviews. Both suit someone furnishing a first home or refreshing one room at a time. Orders ship in 2 to 5 working days. Unused items can be returned within 30 days. If anything arrives damaged, send us a photo within 7 days of delivery and we send a free replacement.

---

## What I could not check

- **Which 30 days `units_sold_30d` covers.** `products.csv` has no dates for it.
- **How many products fit in the first row.** Grid width on mobile and desktop is not in the data. I put NW-110 in the last slot (3). That is below the first row only if the grid shows 2 or fewer products per row. With 3 or more per row, all of Decor is one row, and changing the order cannot move the candle down.
- **The current intro texts.** `collections.csv` has only word counts and dates, so the drafts are new, not edits.
- **Search terms.** `seo/keywords.md` is empty, so the drafts are written for the category name and product types. Add terms there, and the next run can work them in.
- **Launch or margin targets.** None are in the data: the CLAUDE.md targets are blank and `promos/calendar.md` is empty. No product was held in place for one.
- **Prices.** The currency is not in the data, so the intros have no prices and leave out the free-shipping threshold (75).
- **Product facts that are not in the data**, such as set contents, sizes, vase height and bulb type. These are marked `[add: …]`. Word counts above leave out the placeholders.

---

**Summary**
1. Kitchen, Living Room and Decor should be reordered so the bestseller leads. Bath, Bedding and Lighting already match sales.
2. The Scented Soy Candle (6.5 days of stock) stays below the first row in Decor. The Mug Set (7.5 days) is 4 units from the same line, so check it before you apply the Kitchen order.
3. All 6 intros are over 90 days old, and 4 of them are under 60 words. There are 6 drafts of 95–108 words with `[add: …]` gaps for a person to fill. Nothing in the store was changed.
