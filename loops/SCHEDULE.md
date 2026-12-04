# Put the loops on a schedule

**On your computer:** Claude Desktop › Code tab › Scheduled › New task. Expand Advanced settings, turn on "Only on this computer" and pick this folder. Paste the instructions from a loop file (with `_shared-rules.md` at the top) and pick a schedule preset. The task runs while the app is open and the computer is awake, and it reads and writes the files in this folder. We ran every loop by hand in Claude Code on the CSV exports in `data/`. We have not run them through this scheduler; the steps above come from Claude's documentation. Source: code.claude.com/docs, "Desktop scheduled tasks".

**Connecting the store instead of exporting:** ikas connects to Claude Desktop through its own MCP. In Claude Desktop open Settings › Developer › Edit Config, and get the token from your ikas panel under Apps › My Apps › Private Apps (add a private app, choose MCP Client). Node.js must be installed. Shopify has a connector in Claude (Settings › Connectors). We have not tested the loops through either connection. Sources: support.ikas.com, "How to integrate Claude AI with ikas"; claude.com/connectors/shopify.

**Cloud scheduled tasks (Claude › Scheduled › New task):** these keep running while your computer sleeps, on paid plans (on Team and Enterprise, when Cowork in the cloud is on). The form offers a frequency (hourly, daily, weekly, weekdays), not a clock time. They only see your connectors and the files saved to your Claude account, not this folder. If you pick a folder, the task needs your computer awake again. So a cloud loop needs its rules pasted into the task (brand voice, offers, policies) and its data from a connector. Loop 4 also needs a review source, which the Shopify connector does not provide. We have not tested this path. Source: support.claude.com, "Schedule recurring tasks in Claude Cowork".

| Loop | Suggested time |
|---|---|
| 1 Stock watch | daily 07:00 |
| 2 Cart recovery | daily 08:00 |
| 3 Product page audit | Monday 06:30 |
| 4 Review replies | daily 09:00 |
| 5 Conversion watch | daily 07:30 |
| 6 Collection refresh | Thursday 06:00 |
| 7 Monday report | Monday 07:00 |

Run each one by hand once before you schedule it and read the report.
