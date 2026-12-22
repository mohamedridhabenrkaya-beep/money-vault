# FinVault

FinVault is a personal finance app that lives in a single HTML file. I built it to keep track of my actual cash, monthly budgets, savings, expected future payments (previsions), and debts without linking a bank account or sending financial data to a server.

Everything runs locally in your browser using `localStorage` and IndexedDB, and you can export or import your entire state as a JSON file whenever you want a backup.

## What's inside

- **Overview:** Net worth split between your Recurring account and Savings, plus this month's cash flow and recent activity.
- **Recurring:** Track monthly income and expense envelopes. Expense budgets don't touch your real balance—only the spends you actually log do. Unused budget can be banked into a per-flow **Surplus Pool**, moved to savings, or used to cover another flow's deficit during the **Month Diagnostic**.
- **Savings:** Organize savings into custom buckets (Bank, Cash, Investments, etc.) with one-time deposits, withdrawals (with reasons), recurring monthly contributions, and multi-month projections.
- **Previsions:** Log expected future income or expenses (one-time or monthly recurring) with a 1–10 likelihood score. Anything scored under 5 is excluded from your Prevision Balance so optimistic guesses don't inflate your numbers. Supports partial **tranches**, early withdrawals, delays, and a **Key Dates Forecast** to see where you'll stand at the end of a target month.
- **Debts:** Flag any prevision as "Someone owes me this" to track who owes what, overdue amounts, a 10-week collection calendar, aging buckets, copy-paste payment reminders, and CSV export.
- **Transfers:** Move money between Recurring, Savings buckets, and External accounts.
- **Drag-and-drop ordering:** Reorder previsions, recurring templates, flows, and savings sources directly in the UI (or with `Alt + Up/Down`).

## How to use it

1. Download `finvault.1.html` (or clone this repo).
2. Double-click it to open in any modern browser.
3. On first launch, it loads a small set of demo data so you can click around. Hit **Reset all data** in the sidebar footer when you're ready to start fresh.

> **Note on `file://` storage:** Some browsers restrict `localStorage` for local HTML files, which is why FinVault also writes to IndexedDB and includes **Export / Import** buttons in the sidebar. If you switch browsers or clear site data, keep a JSON backup handy.

## Tech

Plain HTML, CSS, and vanilla JavaScript in one file. Zero build step, zero frameworks, zero external API calls (aside from optional Google Fonts for typography). Currency is formatted in `DT` by default—you can change it in the `fmt()` helper if you use something else.

## License

MIT — do whatever you want with it.