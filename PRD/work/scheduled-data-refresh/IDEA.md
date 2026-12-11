# Scheduled data refresh

Problem: new cards, card prices, rulings and combos only reach players when the owner runs `npm run data:refresh-pr` by hand. Past gaps were one to three months, so a player searching a new set or balancing a trade meets stale data. The owner also learns of a new Comprehensive Rules edition months late.

Outcome: a weekly GitHub Actions run refreshes cards, prices, rulings and combos (never the rules files) and opens a pull request. When a newer rules edition is published, the run opens one GitHub issue per edition as the cue for a hands-on rules session. Self-merge of the cards-and-prices pull request is built but off by default.

Non-goals: no runtime fetch or sync, no AWS access, no rules-file builds in the scheduled job, no change to the local command, no push to `main`, no change to the scanner card-image pipeline.

## Prior run

- `PRD/instructions/receipts/weekly-data-refresh-pr-2026-09-08.md`
- `PRD/instructions/receipts/resilient-weekly-data-refresh-2026-09-08.md`
