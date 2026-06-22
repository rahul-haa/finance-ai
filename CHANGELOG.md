# Changelog

## 1.0.0

### Rebranded
- Project renamed from Ray to **FinanceAI**
- CLI command changed from `ray` to `financeai`
- All documentation and references updated

### Added
- **Savings rate tracking** — `financeai status` now shows your monthly savings rate as a percentage with color-coded display (green ≥20%, yellow ≥0%, red <0%)
- **Spending velocity alert** — Smart alert warns when your current month's spending pace is projected to exceed last month's total by 20%+ (only triggers after day 5 of the month for data stability)
- **Saver's Club achievement** — New unlockable achievement for maintaining a 20%+ savings rate for a full calendar month

## 0.5.0

### Added
- **AI can now scope questions to an account.** "What's my biggest expense in Free to Spend?" works — previously the AI had no way to filter transactions by account name.
- **Transaction filters in AI chat:** label/note (find anything you tagged "tax-deductible"), account name, and pending.
- **Spending summary by account or merchant** — break down "where did the Bills account money go" by category.
- **Credit utilization** surfaced when you list accounts (e.g. "15% of $5,000 limit").
- **New AI tools:** `get_achievements` (list unlocks), `get_score_trend` (daily score history), `get_investment_transactions` (buy/sell activity), `list_recat_rules` + `delete_recat_rule` (audit and remove auto-recategorization rules).
- **Recurring now merges manual bills** alongside Plaid-detected streams — previously manually-added bills were invisible to the AI.
- `financeai import-apple <path>` — import Apple Card transactions from Apple's CSV export. Apple Card isn't supported by Plaid; this creates a manual account, maps Apple's categories to FinanceAI's taxonomy so transactions participate in spending/scoring/budgets, and is safe to re-run monthly via hash-based deduplication (or `--replace-range` for authoritative overwrites of a date window).
- `financeai import-apple --apr <percent>` — record the Apple Card's APR (e.g. `--apr 22.24`). Persisted into `liabilities.interest_rate`; re-runs without `--apr` preserve the prior stored rate via COALESCE, so you only need to set it once. In TTY mode the command also prompts interactively (blank to skip). Without an APR, AI debt tools now render the card as "APR unknown" rather than 0%.
- AI debt tooling now distinguishes "APR unknown" from "0% APR".

### Changed
- Streak chaining now requires the most recent prior `daily_scores` row to be from the immediately preceding calendar day; any gap resets the streak to 1.

### Fixed
- Multiple Apple Card import fixes (balance preservation, date validation, debt visibility)
- Auto-recategorization rules now fire for subcategory-only refinements
- `categoryLabel()` no longer crashes on null/undefined categories

## 0.4.0

- **Bring your own model** — use any AI provider: Anthropic (Claude), OpenAI (GPT), Ollama (local), or any OpenAI-compatible endpoint.
- Setup flow improvements: provider picker, dynamic model list, masked key input
- Max tool step guard (10 iterations) to prevent runaway loops

## 0.2.0

Initial release.

- CLI interface with 13 commands
- AI financial advisor powered by Claude with 13+ tools
- Plaid integration for bank sync
- Encrypted local SQLite database (AES-256)
- Daily financial scoring (0-100) with streaks and 14 achievements
- Budget tracking with overage alerts
- Financial goal tracking
- Transaction auto-recategorization
- Conversation memory and persistent financial context
- Data export/import for backup and restore
