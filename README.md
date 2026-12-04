# Store OS for Claude

A folder Claude reads before it does any work on your store. Fill in `store/`, drop your exports into `data/`, and open the folder in Claude Code (the Code tab in Claude Desktop, or the terminal). The commands, agents and settings in `.claude/` are Claude Code features.

What is inside, and what each part does:

| Folder | What it is for |
|---|---|
| `CLAUDE.md` | The rulebook Claude reads every time: targets, voice, what it may and may not do |
| `store/` | Brand voice, offers, policies (returns, shipping, supplier lead times) |
| `data/` | Your exports (products, funnel, abandoned checkouts, reviews, collections) |
| `analytics/` | KPI targets and the weekly report template |
| `loops/` | 7 scheduled tasks: stock, carts, product pages, reviews, conversion, collections, Monday report |
| `pages/` | Product and collection page checklists |
| `email-sms/` | Abandoned cart, post-purchase and win-back briefs |
| `reviews/` | Reply style and what goes to a person |
| `ads/` | Targets and rules per channel |
| `seo/` | Keywords and product description rules |
| `promos/` | Promo calendar and bundle rules |
| `.claude/commands/` | Shortcuts: `/audit`, `/report`, `/restock` |
| `.claude/agents/` | Specialised helpers: CRO auditor, review replier, merchandiser |
| `stores/` | Where you keep one full copy of this folder per store or client, so rules never mix |

Start here:
0. Try it on the example first: copy `examples/demo-home-store/store/` and `examples/demo-home-store/data/` over `store/` and `data/`, run `/audit`, and compare your report with `examples/demo-home-store/reports/`. Then put your own files back.
1. Fill in `store/brand.md`, `store/offers.md`, `store/policies.md` and the targets in `CLAUDE.md`.
2. Export your CSVs into `data/` (see `data/README.md`; empty templates with the column names are already there). We ran the loops this way, by hand in Claude Code. The Shopify connector and the ikas MCP can also feed the loops, but we have not tested them with this folder.
3. Run `/audit` once by hand. Read the report.
4. Schedule the loops you want (see `loops/SCHEDULE.md`).

Claude drafts, you decide. The loops and commands only read and write reports; they never ask Claude to send, publish or change anything. Two honest limits: `.claude/settings.json` allows `python3` so Claude can do the math on your CSVs, and a Python script is not stopped by the `rm` and `curl` denies. And if you connect Shopify, the connector also has write tools (inventory, discounts, products). Turn those off or set them to ask in the connector's tool settings if you don't want them used. Claude Code applies the folder's settings only after you open the folder once and accept the trust prompt.

`examples/demo-home-store/` is a filled-in example with synthetic data (not a real store) so you can try every loop before connecting your own.
