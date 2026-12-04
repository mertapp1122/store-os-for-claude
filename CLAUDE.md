# Rulebook for this store

Claude: read this file and everything in `store/` before any task in this folder.

## Targets (fill in)
- Conversion rate target: [ ]%
- Average order value target: [ ]
- Target CPA / ROAS per channel: see `ads/`
- Stock cover we want on bestsellers: [14] days

## How to work
- Data source: the Shopify connector (or ikas MCP) if connected, otherwise the newest files in `data/`. Say which one you used.
- Every number comes from the data, with the row, date range and calculation next to it. Missing means "not in the data", never an estimate.
- Compare like with like: same device, same weekdays, same length of period.
- Reports go to `reports/YYYY-MM-DD-<task>.md`. Short: what changed, why it matters, 1–3 actions, what you could not check.

## What Claude may not do here
- Send emails or messages, publish review replies, change prices, inventory, collections, discounts or ads.
- Promise refunds, discounts or delivery dates that `store/policies.md` does not allow.
- Invent product facts (material, size, care). Write `[add: …]` instead.

## Voice
Follow `store/brand.md`.

## Several stores or clients
Each store gets its own folder under `stores/<name>/` with its own `CLAUDE.md`, `store/` and `data/`. Work only inside the folder of the store you were asked about.
