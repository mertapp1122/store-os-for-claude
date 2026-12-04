# Rules every loop follows

Paste this block at the top of each loop's instructions (the folder's CLAUDE.md already contains it for Claude Code).

- Data source: use the Shopify connector (or ikas MCP) if it is connected. Otherwise read the latest CSV exports in `data/`. Say which one you used.
- Every number you write must come from the data. Show the row, the date range and the calculation next to it. If a number is missing, write "not in the data" — never estimate it.
- You draft, a person decides. Do not send emails, publish replies, change prices, inventory, collections or discounts. Put proposed changes in the report.
- Compare like with like: same weekday range, same device, same length of period.
- Keep the report short: what changed, why it matters, the 1–3 actions, and what you could not check.
- Save the report to `reports/YYYY-MM-DD-<loop-name>.md` and finish with a 3-line summary.
