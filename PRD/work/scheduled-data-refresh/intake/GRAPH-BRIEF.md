# Graph-run brief — scheduled data refresh

Self-contained intake for `graph-kickoff`. The investigate-first questions are
**resolved with data below**, so refinement can go straight to a DESIGN-BRIEF.
Owner approved this plan in chat on 2026-12-11.

## What the player gets

New cards, card prices, rulings and combos reach the app every week without the
owner remembering anything. Today they only move when the owner runs a command
by hand, and the gaps so far were three months (June to 8 Sep), one month
(to 7 Oct) and two months (to 11 Dec). A player searching for a card from a new
set, or balancing a trade, meets stale data for that whole gap.

The rules text still updates in a hands-on session, but the owner is told the
day a new Comprehensive Rules edition is published instead of finding out
months later.

## Why (measured — do not re-derive)

- The refresh is already one command: `npm run data:refresh-pr`
  (`scripts/refresh-and-open-pr.mjs`, REQ-195). It runs `data:refresh` then
  `data:build`, cuts `chore/data-refresh-<YYYY-MM-DD>` off `origin/main`,
  stages an explicit 14-path list, pushes, and opens a pull request. The only
  missing piece is something that runs it without the owner.
- There are two kinds of week.
  - **Ordinary week:** only cards, prices, rulings and combos change. The
    8 Sep refresh was this kind and went out on its own.
  - **Rules week:** Wizards publishes a new Comprehensive Rules edition
    (roughly once per set). The 11 Dec refresh (PR #345) was one: 132 rule ids
    added, 117 removed, 209 reworded; 26 approved rules test cases went stale;
    2 new mechanics needed draft cases the owner reviews; 23 benchmark ids and
    21 prompt goldens needed regenerating; and the owner had to accept two
    lost rule hits with `--allow-regressions`. That work needs the owner's
    judgment. A job cannot finish it.
- The rule vectors (`gameRulesRuleEmbeddings.json`) are only rebuilt when the
  rule index changes (`build-rule-embeddings.mjs` skips on an unchanged
  `ruleIndexHash`). The trained search model that builds them lives in private
  S3. So a job that never touches the rules needs **no AWS access**.
- CI is x86 and the owner's machine is arm64. A last-digit maths difference
  between them has bitten this repo before (rule-side numbers). A job that
  never builds rule files sidesteps it.
- The repo is public: GitHub Actions minutes are free. The repo already runs
  its tests and its deploy from `.github/workflows/quality-check.yml`.
- A merged data pull request deploys by itself: the deploy job's change
  detector treats any path under `apps/` as code, and every data artifact
  lives under `apps/`.
- Repo settings read on 2026-12-11: `allow_auto_merge` is **false**; the
  `main` ruleset requires a pull request (0 approvals) and has **no required
  status checks**. So GitHub's own auto-merge would merge at once without
  waiting for tests. Any self-merge must wait for the checks itself.
- A pull request opened with the workflow's default `GITHUB_TOKEN` does **not**
  start the `pull_request` checks. Running `quality-check.yml` by
  `workflow_dispatch` is not a way round it: that trigger always deploys.

## Decisions already made — do not re-litigate

1. **It runs on GitHub Actions, weekly.** Not on the owner's machine, not a
   scheduled Claude agent (costs money weekly and still stops at owner
   decisions), not new AWS infrastructure.
2. **The scheduled run refreshes cards, prices, rulings and combos only.** It
   never downloads, builds or stages the rules files, even when a new edition
   is out.
3. **A new rules edition opens a GitHub issue, not a pull request.** One issue
   per edition, never a duplicate for the same edition. The issue is the cue
   for a hands-on rules session.
4. **The local command keeps working as it does today**, rules included. The
   owner and Claude use it for the rules session.
5. **The product spec is amended.** The owner's words: "this is the project
   evolving." The scheduled workflow committed to `main` is the owner's
   standing approval for the weekly download; the "no CI cron" and
   "human-approved before each run" wording goes for this one pipeline.
6. **Self-merge is built but switched off.** The job can merge its own
   cards-and-prices pull request once every check is green, but only when a
   repository variable turns it on. It ships off. The owner did not answer the
   self-merge question in chat, so this default is the safe reading; carry it
   as a gate question (see below).
7. **Runtime posture is unchanged.** The running app still reads only
   committed artifacts: no live fetch, no runtime sync.

## Open question for the gate (one)

- **Should the weekly cards-and-prices pull request merge itself when every
  check passes?** Recommendation: yes, limited to this one kind of pull
  request, because otherwise a forgotten merge is the same staleness with one
  less step. It breaks the standing rule that every merge to `main` is the
  owner's click, so the owner decides. Either answer builds the same code; the
  answer only sets what the spec says the default is.

## Design direction (converged)

- **New workflow file** `.github/workflows/data-refresh.yml`: a weekly
  `schedule` trigger plus `workflow_dispatch` for a manual run. Node 22,
  `ONNXRUNTIME_NODE_INSTALL_CUDA: skip` like the existing workflow, a job
  timeout (the Scryfall bulk download and a combo re-expansion are slow), and
  a `concurrency` group so two runs never overlap. No AWS credentials, no
  `id-token`.
- **A cards-only mode on the refresh command** (a flag on
  `scripts/refresh-and-open-pr.mjs`, name is refinement's call). In that mode:
  - the Comprehensive Rules download and the rule builds
    (`build-game-rules.mjs`, `build-rule-embeddings.mjs`) do not run;
  - the staged path list is the card-side subset only. Rule-side paths, never
    staged in this mode: `gameRulesByTopic.json`, `gameRulesRuleIndex.json`,
    `gameRulesTokenStats.json`, `gameRulesGlossary.json`,
    `gameRulesBookMeta.json`, `gameRulesRuleEmbeddings.json` (all under
    `apps/backend/data/`) and `apps/frontend/public/data/gameRulesCoreTopics.json`;
  - the pull-request body says it was opened by the scheduled job.
  Keep the existing shape: every git/gh/pipeline effect injectable, pure
  helpers unit-tested, explicit path lists (never a glob or `git add -A`).
- **New-edition check.** `refresh-scryfall-data.mjs` already finds the current
  rules TXT link on `https://magic.wizards.com/en/rules`. The committed edition
  is `apps/backend/data/gameRulesBookMeta.json` → `edition` (today
  `2026-11-06`, with `sourceSha256`). The check compares the published edition
  to the committed one and, when it is newer, opens an issue titled with the
  edition date unless an open issue for that edition already exists. A failure
  of this check must not fail the cards refresh (the rules download is already
  warn-and-continue today).
- **An older refresh pull request still open.** Branch names are dated, so
  unmerged weeks would pile up. Direction: the new run supersedes it — close
  the older scheduled refresh pull request with a comment and delete its
  branch. Never touch a refresh pull request a person opened or pushed to.
- **Self-merge step, gated on a repository variable** (for example
  `DATA_REFRESH_AUTO_MERGE == 'true'`). It waits for the pull request's checks
  to finish, merges only when all pass, and leaves the pull request open
  otherwise. It must never use GitHub's `--auto` merge: with no required
  checks on `main` that merges immediately.
- **Credentials.** One repository secret holding a fine-grained token scoped
  to this repo (contents, pull requests, issues: write), used for push, pull
  request, issue and merge so the checks run. The workflow fails with a clear
  message when the secret is missing or expired. A GitHub App token is an
  acceptable alternative if refinement prefers it; the owner creates either
  by hand.
- **Failure is loud.** A failed bulk download keeps today's behaviour: exit
  non-zero, no branch, no pull request. GitHub emails the owner about a failed
  scheduled run.

## Current-state PRD truth to amend

Name the files; refinement proposes the edits. The decision log is retired —
amend in place, no new DEC. Next free requirement number is refinement's call
(REQ-248 is held by the open life-tracker-desktop-nav proposal; REQ-249 is in
use).

Enumerate the full set with this grep and give every hit a disposition row
(amend / leave, with why) — do not work from the list below alone:

`grep -rn -i "human-approved\|human approval\|scheduled refresh\|CI cron\|unattended network\|owner-invoked\|data:refresh-pr" PRD/sections README.md scripts`

Hits that certainly change:

- `PRD/sections/functional-requirements.md` REQ-195 — description and
  constraints say "owner-invoked and local, never a CI cron" and "no CI cron
  and no unattended network download". Add the scheduled run and the
  cards-only mode (amend REQ-195 or add a sibling requirement).
- `PRD/sections/non-functional-requirements.md` NFR-013 — "no
  automated/scheduled refresh". Keep "no runtime fetch, no runtime sync";
  allow the scheduled build-time refresh.
- `PRD/sections/integrations-and-data.md` lines near 242, 246, 264, 270, 288,
  327 — "requires explicit human approval before the command runs".
- `PRD/sections/functional-requirements.md` REQ-093, REQ-196 and the price
  requirement near line 1571–1574 ("no scheduled refresh").
- `PRD/sections/trade-balancer/README.md` (lines near 150, 230) and
  `PRD/sections/trade-balancer/data/cardPrintingPrices.md` (near 30, 54–56, 72).
- `PRD/sections/system-map.md` line near 431 ("network refresh is
  human-approved only") and 459.
- Root `README.md` lines near 58 and 150, and the header comment and PR body
  in `scripts/refresh-and-open-pr.mjs`.

Hits that stay as they are: the card-image download for the scanner
(`build-card-hashes.mjs`, `cardhashes.md`, `cardScanMap.md`,
functional-requirements near 696 and 786) is a different pipeline and keeps
its human-approval rule. Agent-run refreshes outside the scheduled workflow
keep theirs too.

## Constraints (don't rediscover)

- No test hits the live network. The workflow and the new mode are tested
  with injected effects, like the existing `refresh-and-open-pr.test.mjs`.
- The scheduled job never pushes to `main`. `main` is reached only by a pull
  request.
- The scheduled job never builds or stages a rule-side file, and needs no AWS
  access. If a design step seems to need the S3 model, the design is wrong.
- Self-merge waits for the checks itself; never `gh pr merge --auto`.
- Never trigger `quality-check.yml` by `workflow_dispatch` from the refresh
  job: it deploys.
- A cards-only refresh can still turn a check red (the 11 Dec refresh needed a
  browser-smoke fix for the first priced printing). A red pull request stays
  open for the owner; it is never merged by the job.
- The first run on GitHub's machines is a trial: the card artifacts were last
  built on arm64 with a newer Node, so the first diff may be larger than a
  week's real change. That is expected once. It cannot be proven before merge,
  because a scheduled workflow only exists once it is on `main`: do not put it
  in the acceptance criteria as a pre-merge check. List it as a post-merge
  owner step.
- GitHub pauses scheduled workflows in a repo with no activity for 60 days.
  Not a risk at today's pace; note it in the workflow comment.
- Mock-default local development is untouched. No runtime code path changes.
- Not to conflate: the meta-sidecar date follow-up (snapshot date is build
  time, not Scryfall's `updated_at`) and the 25 unresolved combo templates are
  separate parked items.

## Evidence + reusable tooling

- Receipts: `PRD/instructions/receipts/weekly-data-refresh-pr-2026-09-08.md`,
  `PRD/instructions/receipts/resilient-weekly-data-refresh-2026-09-08.md`.
- Rules-week work, for scale: PR #345 (commits `b3670463`, `4184c0e4`).
- The wrapper and its tests: `scripts/refresh-and-open-pr.mjs`,
  `scripts/refresh-and-open-pr.test.mjs`.

## What the graph run should produce

A DESIGN-BRIEF for the weekly scheduled refresh; the spec amendments above as
a proposal in GATE-QUESTIONS.md with the one self-merge question; and slices
that add the cards-only mode, the new-edition issue check, the supersede rule,
the gated self-merge step, the workflow file, and the doc updates. The handoff
must end with a numbered list of the owner's manual steps: create the token
and save it as the repository secret, merge, trigger the first run by hand and
check its pull request, and (if wanted) set the self-merge variable.

## How to hand this off

/graph-kickoff "Run the cards, prices, rulings and combos refresh weekly on GitHub Actions and flag new rules editions" PRD/work/probe-scheduled-data-refresh/GRAPH-BRIEF.md
