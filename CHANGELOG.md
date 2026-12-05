# Changelog

All notable changes to this project are documented here.

## [1.1.0] - 2026-12-05

### Added
- Marking an EMI as paid now subtracts the amount from "Money I have"
- Clearing a loan asks whether to subtract the remaining amount from "Money I have"
- "Money I have" never goes below zero; the log records when less money was available
- More detailed change log for "Money others owe me": return dates, amount changes (+/-) and balance after money received

## [1.0.0] - 2026-12-04

### Added
- Dashboard with total left to pay, EMIs due this month, next EMI and money summary
- Loans tab sorted by due date, with mark EMI paid, mark loan cleared and change EMI
- Money tab: balance, people who owe you, income and expenses, affordability check
- Add and subtract controls for balances, amounts owed and amounts left
- Cleared loans tab
- Change log of every edit with date and time
- Light and dark mode
- Local browser storage, no account needed
