status: owner-action

# scheduled-data-refresh

Weekly GitHub Actions refresh of cards, prices, rulings and combos, plus a new-rules-edition issue. See `IDEA.md`.

Design: `DESIGN-BRIEF.md`. Proposed product truth (eight blocks: new REQ-251, REQ-252, REQ-253; amended REQ-195, REQ-196, REQ-093, REQ-066, NFR-013) awaits the owner's verdicts in `GATE-QUESTIONS.md`. No blocker questions.

## Intake

Evidence, not authority: `intake/GRAPH-BRIEF.md` (verbatim, staged by the graph run `graph-20261211-172626`; staging path `.worktrees/.graph-intake/graph-20261211-172626/`).

## Autonomous metadata

- Autonomous base: origin/thejudge-auto/scheduled-data-refresh

## Preparation gate

- Quality-check: PASS
- Checked artifact: `PRD/work/scheduled-data-refresh/DESIGN-BRIEF.md`
- Findings: none blocking. Three Minor notes for the build: (1) the job timeout and the self-merge wait limit are unmeasured, so set generous limits and record them in the receipt; (2) re-confirm the repository's `allow_auto_merge` and ruleset facts before relying on them (the design already avoids `--auto`); (3) pin the rules TXT link's real file-name format in a test, using a fixture from the existing `findComprehensiveRulesTxtUrl` tests.
