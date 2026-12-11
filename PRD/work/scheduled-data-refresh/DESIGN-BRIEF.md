# Design brief — scheduled-data-refresh

**What you need to do:** Merge the pull request. The nine product-truth
changes in `GATE-QUESTIONS.md` are answered (in session, 2026-12-11): four new
requirements (REQ-251 the weekly scheduled refresh, REQ-252 the
new-rules-edition issue, REQ-253 the self-merge switch, REQ-254 the data
guards) and five amendments (REQ-195, REQ-196, REQ-093, REQ-066, NFR-013). You
chose self-merge on from day one, and REQ-254 was added to guard it. There are
no blocker questions.

## What it means for a player

Today new cards, card prices, rulings and combos reach the app only when the
owner remembers to run `npm run data:refresh-pr` by hand. The gaps so far were
three months (June to 8 September), one month (to 7 October) and two months
(to 11 December). For that whole gap a player who searches a card from a new
set does not find it, and a player balancing a trade sees old prices under a
`Prices as of <date>` line that keeps falling behind.

After this change a GitHub Actions run (a job GitHub runs on its own machines,
on a timer, for free on a public repository) refreshes cards, prices, rulings
and combos every week and opens a pull request to `main`. Merging it deploys
the new data the same way every data refresh deploys today. The owner's job
shrinks from "remember to run a command" to "merge a pull request that turns
up every week" — or nothing at all, if the self-merge switch (REQ-253) is on.

The rules text still moves only in a hands-on session. What changes is that
the owner hears about a new Comprehensive Rules edition the week Wizards
publishes it: the same weekly run opens one GitHub issue per new edition.

## Why the rules stay out of the weekly run

Two kinds of week exist (measured in the intake, `intake/GRAPH-BRIEF.md`):

- **Ordinary week.** Only cards, prices, rulings and combos move. The 8
  September refresh was this kind and needed nothing from the owner but the
  merge.
- **Rules week.** Wizards publishes a new Comprehensive Rules edition, roughly
  once per set. The 11 December refresh (PR #345) was one: 132 rule ids
  added, 117 removed, 209 reworded, 26 approved rules test cases stale, two new
  mechanics needing reviewed draft cases, 23 benchmark ids and 21 prompt
  goldens regenerated, and two lost rule hits the owner had to accept. That is
  owner judgment. A job cannot do it.

Keeping the rules out also removes two technical traps. The rule vectors are
built with the trained search model, which lives in private S3, so a run that
never touches the rules needs no AWS access. And CI runs on x86 while the
owner's machine is arm64; a last-digit maths difference between them has
bitten rule-side numbers before. A run that builds no rule file sidesteps it.

## What exists today (grounded in the repository)

- `scripts/refresh-and-open-pr.mjs` (REQ-195) is the whole weekly refresh in
  one command. It refuses a dirty working tree, runs `git fetch origin` and
  cuts `chore/data-refresh-<YYYY-MM-DD>` off `origin/main`, runs
  `npm run data:refresh` then `npm run data:build`, diffs a hard-coded list of
  fourteen committed artifact paths, and when one changed commits them by
  explicit path, pushes, and opens a pull request with `gh pr create`. A
  no-op run deletes its local branch. A pipeline failure stops before any
  commit. Every git, gh and pipeline effect is injected, so
  `scripts/refresh-and-open-pr.test.mjs` tests it with no network.
- `scripts/refresh-scryfall-data.mjs` (`npm run data:refresh`) downloads the
  Scryfall `default_cards` and `rulings` bulk files (a failure there is a hard
  failure), then the Comprehensive Rules TXT (warn and continue on failure),
  then the Commander Spellbook export behind the REQ-196 hash gate (warn and
  continue), then runs `npm run data:build` itself. So today's wrapper builds
  twice: once inside `data:refresh`, once as its own second step. This brief
  keeps that shape and does not fix it.
- `npm run data:build` runs, in order: `build-card-metadata.mjs`,
  `build-card-detail-by-oracle-id.mjs`, `build-card-rulings.mjs`,
  `build-game-rules.mjs`, `build-rule-embeddings.mjs` (through `tsx`),
  `build-commander-spellbook-combos.mjs`. The two rule steps are the only ones
  that write rule-side files. None of the four card-side builders reads a rule
  artifact (checked by grep for `gameRules` in each).
- `findComprehensiveRulesTxtUrl(pageHtml)` in `refresh-scryfall-data.mjs`
  already finds the current rules TXT link on
  `https://magic.wizards.com/en/rules`. The committed edition is
  `apps/backend/data/gameRulesBookMeta.json` → `edition` (today
  `2026-11-06`), written by `parseRuleBookMeta` in `build-game-rules.mjs` from
  the rule book's "effective as of" line.
- `.github/workflows/quality-check.yml` runs the tests on every pull request
  and every push to `main`, and its `deploy` job runs on a push to `main` that
  changes any path under `apps/` — which every data artifact is. So a merged
  data pull request deploys by itself. Its `workflow_dispatch` trigger always
  deploys, so the refresh job must never use it.
- `scripts/ci-workflow-parity.test.mjs` already parses workflow files with the
  `yaml` dev dependency and scans every file in `.github/workflows/` for a
  rerun of `npm run quality:check`. A new workflow file must not run it.
- Repository facts the intake read on 2026-12-11 (not re-read here):
  `allow_auto_merge` is false, and the `main` ruleset requires a pull request
  with zero approvals and **no required status checks**. GitHub's own
  auto-merge would therefore merge at once without waiting for tests. A pull
  request opened with a workflow's built-in token (`GITHUB_TOKEN`) starts no
  `pull_request` checks, and a merge made with it starts no `push` run, so
  nothing would deploy.

## The design

### 1. A cards-only mode on the existing wrapper

`scripts/refresh-and-open-pr.mjs` gains one flag, `--cards-only`. Without it,
the local command refreshes, builds and stages all fourteen artifacts, rules
included, as today; its one change is that the data guards of section 6 run
before it commits.

With it:

- **Pipeline.** The two steps become `npm run data:refresh-cards` then
  `npm run data:build-cards` — two new npm scripts, not new code:
  - `data:refresh-cards` = `node scripts/refresh-scryfall-data.mjs
    --cards-only`. That flag skips the Comprehensive Rules download and makes
    the script's own internal build call `data:build-cards` instead of
    `data:build`. The decision is a small pure helper (for example
    `planRefresh({ cardsOnly })` returning whether to download the rules and
    which build script to run), unit-tested. The bulk downloads, the combo
    hash gate and the combo marker write are untouched.
  - `data:build-cards` = the `data:build` chain with `build-game-rules.mjs`
    and `build-rule-embeddings.mjs` removed, in the same order. A script test
    asserts exactly that relationship, so the two chains can never drift.
- **Paths.** Two hard-coded lists replace the one, and the full list stays
  their union in today's order:
  - card-side (staged in cards-only mode):
    `apps/frontend/public/data/cardMetadata.json`,
    `apps/backend/data/cardDetailByOracleId.json.br`,
    `apps/backend/data/cardRulingsByOracleId.json.br`,
    `apps/backend/data/cardPrintingPricesByOracleId.json.br`,
    `apps/backend/data/commanderSpellbookComboBlocks.br`,
    `apps/backend/data/commanderSpellbookComboIndex.json.br`,
    `apps/backend/data/commanderSpellbookComboSource.meta.json`;
  - rule-side (never staged in cards-only mode):
    `apps/backend/data/gameRulesByTopic.json`,
    `apps/backend/data/gameRulesRuleIndex.json`,
    `apps/backend/data/gameRulesTokenStats.json`,
    `apps/backend/data/gameRulesGlossary.json`,
    `apps/backend/data/gameRulesBookMeta.json`,
    `apps/backend/data/gameRulesRuleEmbeddings.json`,
    `apps/frontend/public/data/gameRulesCoreTopics.json`.
  The existing "exactly fourteen paths" test stays and gains: card-side plus
  rule-side equals the full list, and the two never overlap.
- **Rule-side tripwire.** After the build and before any commit, a cards-only
  run diffs the rule-side list. Any difference stops the run with an error
  naming the path. On a clean CI checkout this can only fire if a build step
  leaked, which is exactly when it should stop.
- **Pull-request body.** Cards-only mode gets its own body (pure function,
  unit-tested), led by a plain-language block: what this is (the weekly
  scheduled refresh of cards, prices, rulings and combos; rules untouched),
  what to do (review and merge; a red check means fix before merging), and
  what it changes (the `Prices as of` line moves forward on deploy). It links
  the workflow run when `GITHUB_SERVER_URL`, `GITHUB_REPOSITORY` and
  `GITHUB_RUN_ID` are set, says whether self-merge is on, and ends with a
  fixed marker line (an HTML comment such as
  `<!-- thejudge:scheduled-data-refresh -->`) that identifies the pull request
  as the job's. The full-mode body changes only its wording about approval.
- **Job identity.** The workflow sets one fixed git author name and email for
  the job's commits. The supersede rule below relies on it.

### 2. Superseding the job's own older pull request

Branch names are dated, so unmerged weeks would pile up. When a cards-only run
opens a new pull request, it lists open pull requests whose head branch starts
`chore/data-refresh-` and closes each one that is **provably the job's own**:

- its body carries the scheduled marker, and
- every commit on it was made under the job identity.

It closes each with a comment naming the new pull request and deletes its
branch. A pull request the owner opened with the local command never carries
the marker, so it is never touched; one that anybody pushed a commit to fails
the second test, so it is never touched either. The selection is a pure helper
over the listed pull requests, unit-tested.

Same-day collision (a manual run on the day of a scheduled run): before
pushing, if the remote already has today's branch, the run supersedes it when
it is provably the job's own, and otherwise stops with a clear message and
pushes nothing. A no-op week leaves an older open pull request alone — it is
still the newest data.

### 3. The new-rules-edition issue (REQ-252)

A new script (proposed name `scripts/check-rules-edition.mjs`) runs as its own
job in the same workflow, independent of the cards job. It:

1. fetches the rules page and finds the TXT link with the existing
   `findComprehensiveRulesTxtUrl`;
2. reads the published edition from the eight-digit date (`YYYYMMDD`) in the
   link's file name — it never downloads the rules text, honoring the owner's
   decision that the scheduled run never downloads, builds or stages the rules
   files;
3. reads `edition` from the committed `gameRulesBookMeta.json`;
4. when the published date is later, opens an issue titled
   `Comprehensive Rules <YYYY-MM-DD> published — rules session needed`, unless
   an issue with that exact title already exists, open or closed.

Its body names both editions and the link, and says the weekly cards refresh
keeps going without the rules. It uses the workflow's built-in token with only
`issues: write`, so it works even when the personal token below is missing or
expired.

A broken check fails its own job (red run, GitHub's failure email) and opens
no issue; the cards job is unaffected. A silent warning would let the check
die unnoticed, and missing an edition for months is the pain this fixes.

### 4. The self-merge switch (REQ-253)

When the workflow runs with the repository variable
`DATA_REFRESH_AUTO_MERGE` set to exactly `true`, the wrapper is called with a
`--self-merge` flag (refused unless `--cards-only` is also given). After
opening the pull request it:

1. waits for the Quality Check run (`quality-check.yml`) on the pull request's
   head commit to appear and finish, up to a wait limit inside the job's
   timeout;
2. merges only if that run concluded `success` (a workflow run is `success`
   when every job passed or was skipped — on a pull request `changes` and
   `deploy` are skipped by design), with a merge commit, pinned to the head
   commit it checked (`gh pr merge --merge --match-head-commit <sha>`), so a
   commit pushed while it waited blocks the merge;
3. otherwise leaves the pull request open and says why in the job log.

It never calls `gh pr merge --auto`. It merges with the personal token, so the
merge's push to `main` starts the normal deploy. The decision is a pure helper
over injected gh calls, unit-tested.

The code is identical whatever the owner answers. "Off" means the variable is
unset; "on" means the owner sets it after merge. The answer only sets what the
spec states as the launch default and whether the variable is in the owner's
post-merge steps.

### 5. The workflow file

`.github/workflows/data-refresh.yml`:

- triggers: a weekly `schedule` and `workflow_dispatch` — nothing else, so no
  pull request from a fork can ever run with the token;
- top-level `permissions: contents: read`; the edition job adds
  `issues: write`; no job has `id-token`, no AWS action, no model fetch;
- `ubuntu-24.04`, Node 22 (the version every CI test job uses),
  `ONNXRUNTIME_NODE_INSTALL_CUDA: skip` as in `quality-check.yml`, `npm ci`;
- the cards job: check the secret `DATA_REFRESH_TOKEN` is set and accepted
  (`gh api user` or equivalent) before anything slow, with a failure message
  that names the secret and how to replace it; check out with that token so
  `git push` uses it; set the job identity; run
  `node scripts/refresh-and-open-pr.mjs --cards-only` plus `--self-merge` only
  when `vars.DATA_REFRESH_AUTO_MERGE == 'true'`; `GH_TOKEN` is the secret;
- a `timeout-minutes` on each job and a `concurrency` group that never runs
  two refreshes at once and never cancels one in flight;
- a header comment that says what the job does and does not do, that it is
  the owner's standing approval for the download, and that GitHub pauses
  schedules after 60 days without repository activity.

A new script test parses the file with `yaml` and asserts those properties:
only `schedule` and `workflow_dispatch` triggers, no `id-token` anywhere, no
`aws-actions` step, `--cards-only` present, `--self-merge` gated on the
variable, no `--auto`, and no `gh workflow run` call. That is how the build
earns the workflow's shape before merge.

### 6. Data guards and held-back pieces (REQ-254)

Added on 2026-12-11 at the owner's request, after the owner chose self-merge
on from day one. Today a refresh checks only that each download succeeded. The
2026-09-08 download, committed on 2026-09-09, carried 15 U+FFFD replacement
characters in the rulings artifact and no check failed.

**Where it runs.** A new `scripts/check-refreshed-data.mjs` runs after the
build and before the wrapper commits or pushes. The wrapper has already cut
its branch off `origin/main` by then, so `HEAD` is `origin/main`. It compares each freshly built
card-side artifact with the committed one (read from `HEAD`) through pure
functions in `scripts/lib/data-guards.mjs`. Every limit is a named constant in
that module. It runs in both modes: the scheduled cards-only run and the local
command.

**The guards and their limits.**

| Guard | Stops the run (cards, prices) | Trips a leg |
| --- | --- | --- |
| Garbled text (U+FFFD) | card `name`, `oracleText`, `typeLine` | ruling `comment` → rulings; combo artifacts → combos |
| Shrinking data | card count or printing count more than 1% below committed | ruling count more than 2% below → rulings; combo `variantCount` more than 5% below → combos |
| Missing prices | fewer than 88% of printings priced | — |
| Known cards | Sol Ring, Lightning Bolt, Counterspell, Swords to Plowshares, Llanowar Elves each present with card text and a priced printing | — |

A fifth guard, large change, stops nothing: more than 600 new card ids, or
more than 50 committed card ids missing or renamed, flags the run as needing
the owner. Card ids are the `cardId` values in `cardMetadata.json`. The pull
request opens with a note giving the numbers, `--self-merge` leaves it
unmerged, and the scheduled run then ends failed so the owner gets the email.
On a local run the flag only adds the note.

Every limit is exclusive: a value exactly at a limit passes.

The combo blocks file is many separate brotli streams. The garbled-text guard
decodes each block through the index's `blocks` offsets; decoding the file as
one stream reads only the first block.

**Measured basis (2026-12-11).** Read from the committed artifacts of the
last three refreshes:

| Refresh | Cards | Printings | Priced | Rulings | Combos |
| --- | --- | --- | --- | --- | --- |
| 2026-09-09 | 34,356 | 105,557 | 91.3% | 78,734 | 108,484 |
| 2026-10-06 | 34,639 | 106,746 | 91.7% | 79,491 | 113,858 |
| 2026-12-11 | 35,144 | 108,380 | 92.5% | 80,726 | 132,055 |

No count ever fell. Since June 2026 the most card ids removed in one refresh
was 38 and the most renamed was 2. Cards added per refresh were 287 (one
month), 506 (two months) and 973 (three months), so 600 in one week is far
outside an ordinary week and inside a large set release. Price movement is
not a guard: 79% and 87% of prices changed between these refreshes, so it
carries no signal.

**Stop or hold.** Cards and prices are the spine: combos are matched against
the card list, rulings attach to cards, and prices come from the same Scryfall
card file. They ship whole or the run stops with nothing pushed. Rulings and
combos can each lag a week without breaking anything, so on the scheduled run
each is a leg:

- the rulings leg is `cardRulingsByOracleId.json.br`; the combos leg is the
  three `commanderSpellbookCombo*` paths, always together so the source marker
  and the artifacts agree (REQ-196);
- a leg is held when its download fails or its guard trips. Its paths are
  restored to `HEAD` and never staged. A failed rulings download also skips
  the rulings builder for that run. A failed Commander Spellbook download
  already reuses the committed combo artifacts; it now also counts as held;
- the pull request description lists each held piece and why;
- a held leg does not block self-merge: what ships is either freshly checked
  or unchanged.

The local command holds nothing back. Every tripped stop or leg guard stops
it, because the owner is there to rerun it; the large-change flag only adds
its note. A local-only `--accept-count-drop` flag turns off the shrinking-data
guard for one run, so the owner can ship a real drop. It is refused with
`--cards-only`, the workflow never passes it, and the pull request description
says it was used. Until the owner does that, a real drop past a limit holds
that piece on every scheduled run, with an email each week.

**How the owner is told.** A stop fails the job, and GitHub emails the owner.
A run with a held leg ships the rest first (pull request, and merge under
REQ-253) and then exits non-zero naming the held piece, so the same email
arrives. A large-change run opens its pull request and then exits non-zero
the same way. GitHub sends no email for a warning on a green run, which is why the
run ends failed on purpose.

**Recovery.** Every refresh is a commit. Reverting its pull request restores
the previous data and redeploys it. Every refresh pull request description
says so.

**How the refresh reports to the wrapper.** One ignored report file,
`.tmp/data-refresh-report.json`, carries download holds, guard stops, guard
holds, the large-change flag and the measured numbers. The refresh script
writes the download holds; `check-refreshed-data.mjs` adds the rest; the
wrapper reads it through an injected effect, in the shape of its existing
injected effects.

A failed rulings download in cards-only mode needs no new build step:
`refresh-scryfall-data.mjs --cards-only` logs it, deletes any stale rulings
download and records the hold. `build-card-rulings.mjs` already keeps the
committed artifact when the download file is missing.

### Credentials

One repository secret, `DATA_REFRESH_TOKEN`: a fine-grained personal access
token the owner creates by hand, scoped to this repository only, with
Contents, Pull requests and Issues set to read and write. It is used for the
push, the pull request, the supersede closes and the merge, because a pull
request opened with the built-in token starts no checks and a merge made with
it deploys nothing. Fine-grained tokens expire (the owner picks the date, at
most a year out); the job's first step turns an expired or missing token into
one clear failure, and GitHub emails the owner about a failed scheduled run.

The secret is reachable only by the two triggers above. A GitHub App token is
an acceptable swap later; it changes the secret, not the design.

Note for the owner: a personal token acts as the owner's account, so the
weekly pull requests and any self-merge show the owner as author. That is why
supersede keys on the marker and the job's commit identity, not on the author.

### Failure behavior

- Card bulk download fails: REQ-195's hard failure stands — the job exits
  non-zero, nothing reaches `origin`, no pull request. GitHub emails the
  owner.
- Rulings bulk download fails: on the scheduled run the rulings are held back
  and the rest ships (REQ-254); on a local run it is the hard failure it is
  today.
- Commander Spellbook download fails: today's warn-and-continue stands; the
  committed combo artifacts are reused, and on the scheduled run it counts as
  a held combos leg (REQ-254).
- A card or price guard trips: the run stops, nothing is pushed (REQ-254).
- A rulings or combos guard trips: scheduled run holds that piece back; local
  run stops (REQ-254).
- A held piece: the run ships the rest, then ends failed so GitHub emails the
  owner.
- Nothing changed: the job ends green with no branch, commit or pull request.
- A check goes red on the pull request: it stays open for the owner and is
  never merged by the job. A cards-only refresh can do this — the 11
  December refresh needed a browser-smoke fix for the first priced printing.

## Answers to the open question in `IDEA.md` and the intake

The intake carries one unanswered question: **does the weekly cards-and-prices
pull request merge itself when every check passes?**

Assumption ladder, applied fresh:

1. Active requirements: REQ-195 says `main` "is reached only by a pull request
   the owner merges". That is an authoritative answer for "off".
2. Tested behavior and patterns: nothing in the repository merges a pull
   request; the graph workflow's requirements (REQ-171, REQ-194) keep
   `gh pr merge` denied to every agent.
3. Smallest reversible scope: build the switch and ship it off. Turning it on
   later is one repository variable and no code change.

Genuine-blocker test (all three must hold to block):

1. Do plausible answers materially change behavior or security posture? Yes —
   "on" lets a job deploy to players without a person's click.
2. Do the PRD, tested behavior and patterns give no basis for choosing? No —
   REQ-195's owner-merges constraint is a basis for "off".
3. Would choosing the smaller option still silently decide it? No — "off" is
   put to the owner as its own verdict slot (REQ-253), and flipping it later
   costs one setting.

Conditions 2 and 3 fail, so this is not a blocker. The design builds the same
code either way and proceeds; the owner's answer sets the stated default.

**Owner's answer (2026-12-11): on from day one.** The recommendation below
was not taken, and section 6's guards (REQ-254) were added to cover the gap it
names.

**Recommendation as first written: off at launch.** The checks look at shapes, not at whether a
card's text is right. The 2026-09-08 download garbled 7 rulings and 8 card
texts into replacement characters ("Creature ��� Dragon"), the kind of damage
no check looks for (recorded in the comment above
`createJsonlToJsonArrayTransform` in `refresh-scryfall-data.mjs`). The first
scheduled run is also a trial with a larger-than-normal diff. With supersede
in place, a late merge loses nothing but days: the open pull request is always
the newest week. Once the trial run and a few ordinary weeks have looked
right, setting the variable turns it on.

## Material assumptions (conservative ladder)

| # | Assumption | Evidence / ladder step |
| --- | --- | --- |
| 1 | New ids are REQ-251, REQ-252, REQ-253. REQ-250 is skipped. | REQ-249 is the highest id in `PRD/sections/`; REQ-248 is held by the open life-tracker-desktop-nav proposal; the parked `health-flow` run's `PRD/work/health-pipeline/IDEA.md` (branch `thejudge-auto/health-flow`) says "`health-flow` takes REQ-250". Nothing anywhere uses REQ-251 to REQ-253 (grep over `PRD/`, every worktree's `PRD/`, and `git log --all -S`). A gap costs nothing; a collision costs a renumber. |
| 2 | Three new requirements, not one big amendment to REQ-195. | Each is a separate owner choice — the weekly run, the issue, the self-merge — and gets its own verdict. REQ-195 stays the local command's requirement, amended to point at REQ-251. |
| 3 | Fine-grained personal token over a GitHub App. | Smallest setup the owner does by hand (ladder step 4); the intake allows either. |
| 4 | The published edition is read from the date in the TXT link's file name, not from the rules text. | The owner's decision that the scheduled run never downloads the rules files. Bound on error: if a file-name date ever differs from the "effective as of" date the build records, the worst case is one extra issue for that edition (titles dedupe), never a repeat. If the file name carries no eight-digit date, the job fails loudly. |
| 5 | One issue per edition ever: dedupe against open **and** closed issues by exact title. | The owner's decision "one issue per edition, never a duplicate". Closing it without acting is the owner's call and is respected. |
| 6 | The edition check is its own job using the built-in token. | Least privilege; independent failure, as the intake requires ("must not fail the cards refresh"). |
| 7 | Supersede keys on the body marker plus job-identity commits, not the author. | With a personal token both local and scheduled pull requests show the owner as author. |
| 8 | Schedule: once a week at an off-the-hour UTC time (for example Monday 06:17 UTC). | GitHub recommends avoiding the top of the hour; Scryfall bulk files update daily, so any weekday works. The owner can edit the cron line. |
| 9 | Self-merge waits for the `quality-check.yml` run on the head commit and requires `success`. | One condition that covers every job and tolerates the by-design skipped `changes`/`deploy` jobs; no hard-coded job list to drift. |
| 10 | Merge commit, branch deleted, pinned to the checked head commit. | Matches the repository's history ("Merge pull request #345") and `delete_branch_on_merge: true`. |
| 11 | Node 22 for the refresh job. | Every CI test job uses Node 22; the combo and price artifacts are brotli at fixed quality 11 with no dictionary, so bytes match across Node versions (REQ-093 note). |
| 12 | The double build (inside `data:refresh` and again as the wrapper's second step) is kept. | Existing tested behavior (ladder step 2); fixing it is out of scope. |
| 13 | Wait limit and job timeout are set at build time from the code, not measured live. | No live run is allowed here. The first manual run after merge shows the real duration (owner step 4). |

## Non-goals

- No runtime fetch or sync. The running app reads only committed artifacts.
- No AWS access, no search-model fetch, no rule-file download, build or stage
  in the scheduled job.
- No change to the local command `npm run data:refresh-pr` without flags,
  apart from REQ-254's guards running before it commits.
- No push to `main` by anything.
- No change to the scanner card-image pipeline (`build-card-hashes.mjs`,
  `cardhashes.bin`, `cardScanMap.json`) or its per-run human approval.
- Not the meta-sidecar date follow-up (snapshot date is build time, not
  Scryfall's `updated_at`) and not the 25 unresolved combo templates — both
  are separate parked items.
- Not the double build.
- No change to `quality-check.yml`.

## Acceptance a build can earn before merge, and what only the owner can see after

Before merge (unit and script tests, no network):

- `--cards-only` runs `data:refresh-cards` then `data:build-cards`; stages
  only the seven card-side paths; the rule-side tripwire stops the run on a
  rule-side diff; without the flag the run is today's, plus REQ-254's guards
  before the commit.
- `data:build-cards` equals `data:build` minus the two rule steps, in order.
- `refresh-scryfall-data.mjs --cards-only` skips the rules download and calls
  `data:build-cards` (pure planning helper tested).
- Cards-only pull-request body: plain-language block, run link, marker.
- Supersede selection: closes only marker-plus-job-identity pull requests,
  never a local or hand-edited one; same-day collision handled.
- Edition check: later date opens one issue; same or earlier opens none; an
  existing open or closed issue with the title opens none; unreadable page,
  link or date fails without an issue.
- Self-merge: never merges without the flag; merges only on a `success` run;
  leaves the pull request open on failure, cancel or timeout; never `--auto`;
  `--self-merge` without `--cards-only` is refused.
- Data guards (REQ-254): each guard passes exactly at its limit and trips
  just past it, on small fixtures; a stop pushes nothing; a held leg's paths are
  restored and unstaged while the rest ships; the large-change flag blocks
  `--self-merge` and ends the scheduled run failed; `--accept-count-drop` is
  local-only; the run with a held leg exits non-zero after shipping;
  `check-refreshed-data.mjs` passes on the committed 2026-12-11 artifacts.
- Workflow shape test over `data-refresh.yml` as listed in section 5, and
  `scripts/ci-workflow-parity.test.mjs` still green.
- `npm run quality:check` green; `gh pr checks` green on the code pull
  request.

After merge (owner steps, never acceptance criteria — a scheduled workflow
exists only once it is on `main`):

1. Create the fine-grained token (this repository only; Contents, Pull
   requests, Issues: read and write; note its expiry date) and save it as the
   repository secret `DATA_REFRESH_TOKEN`. Doing this before merging means the
   first scheduled run cannot fail on a missing secret.
2. Merge the code pull request.
3. In the Actions tab, run "Data refresh" by hand (`workflow_dispatch`).
4. Check its pull request: the Quality Check run is green, no `gameRules*`
   file is in the diff, and the diff may be larger than a normal week (first
   build on GitHub's x86 machines with Node 22). Merge it if it looks right.
   Check the edition job ran green.
5. Set the repository variable `DATA_REFRESH_AUTO_MERGE` to `true` (you chose
   self-merge on from day one).

## Doc and code changes outside `PRD/sections/` (made by the build)

- Root `README.md`: keep line 58 as is (agent-run refreshes still need
  approval). Add one short note near the data commands that a weekly GitHub
  Actions run refreshes cards, prices, rulings and combos and opens a pull
  request, that it never touches the rules, and the secret and variable it
  reads.
- `scripts/refresh-and-open-pr.mjs`: header comment and the `runPipeline`
  doc comment say the local run is owner-approved and the scheduled cards-only
  run is approved by the committed workflow (REQ-251).
- `package.json`: add `data:refresh-cards` and `data:build-cards`.

## Product truth this needs

All proposed in `GATE-QUESTIONS.md`, one block per id, each with its complete
diff:

- **REQ-251 (new)** — the weekly scheduled cards-only refresh on GitHub
  Actions: workflow, cards-only mode, supersede rule, token. Companion edits:
  `integrations-and-data.md` (Rulings section lines 242 and 246),
  `system-map.md` (`### Scryfall + CR refresh` and a new
  `### Weekly scheduled data refresh` entry).
- **REQ-252 (new)** — one GitHub issue per newly published Comprehensive Rules
  edition.
- **REQ-253 (new)** — the self-merge switch, on from day one (the owner's
  answer).
- **REQ-254 (new, added 2026-12-11 at the owner's request)** — data guards on
  every refresh, and held-back rulings and combos on the scheduled run.
- **REQ-195 (amend)** — the local command stays owner-approved and gains only
  REQ-254's guards; the
  "never a CI cron" and "owner merges" wording gives way to REQ-251/REQ-253.
- **REQ-196 (amend)** — the rules refresh every *local* run; combo approval
  includes the scheduled workflow.
- **REQ-093 (amend)** — the combo download's approval includes the committed
  scheduled workflow. Companion edits: `integrations-and-data.md` line 288,
  `system-map.md` combo entry.
- **REQ-066 (amend)** — "no scheduled refresh" becomes "no runtime refresh".
- **NFR-013 (amend)** — "no automated/scheduled refresh" becomes "no runtime
  refresh; build-time refresh by the owner or the weekly workflow". Companion
  edits: `integrations-and-data.md` line 327, `system-map.md` printing-price
  entry, `trade-balancer/README.md`, `trade-balancer/data/cardPrintingPrices.md`.

## Amendment set — disposition per grep hit

Enumerated with exactly this command from the working directory:

`grep -rn -i 'human-approved\|human approval\|scheduled refresh\|CI cron\|unattended network\|owner-invoked\|data:refresh-pr' PRD/sections README.md scripts`

57 hits (checked 2026-12-11 on this branch). One row each.

| # | Hit | Disposition | Reason |
| --- | --- | --- | --- |
| 1 | `PRD/sections/system-map.md:291` (card-hash build, "human-approved image download") | leave | Scanner image pipeline; out of scope and keeps its per-run approval. |
| 2 | `PRD/sections/system-map.md:294` (scan coverage "human-approved coverage-extending build") | leave | Scanner image pipeline. |
| 3 | `PRD/sections/system-map.md:431` (`### Scryfall + CR refresh`, "network refresh is human-approved only") | amend (REQ-251 companion) | The scheduled workflow now runs this script, cards-only. |
| 4 | `PRD/sections/system-map.md:452` (printing-price build: "human-approved refresh … weekly one-command local script … `data:refresh-pr`") | amend (NFR-013 companion) | The standing cadence becomes the weekly scheduled run; the local command stays. |
| 5 | `PRD/sections/system-map.md:453` (printing-price "Lives in" naming `data:refresh-pr`) | amend (NFR-013 companion) | Add the workflow and `--cards-only`. |
| 6 | `PRD/sections/system-map.md:459` (combo build: "Human-approved offline refresh … `data:refresh` is itself the explicit human approval") | amend (REQ-093 companion) | The committed workflow is a second, standing approval. The opening "Human-approved" stays true and is left. |
| 7 | `PRD/sections/integrations-and-data.md:242` (Rulings: "Scryfall download or refresh requires explicit human approval") | amend (REQ-251 companion) | Names the scheduled workflow as the one standing exception. |
| 8 | `PRD/sections/integrations-and-data.md:246` (Rulings: `data:refresh` … "agent-run refreshes require explicit human approval") | amend (REQ-251 companion) | Add `data:refresh-cards`; the agent-run rule stays. |
| 9 | `PRD/sections/integrations-and-data.md:264` (Game Rules: "WotC CR download … requires explicit human approval") | leave | The scheduled run never downloads the rules; still true. |
| 10 | `PRD/sections/integrations-and-data.md:270` (Game Rules: same `data:refresh` line as 246) | leave | Game-rules section; the cards-only variant does not concern it. |
| 11 | `PRD/sections/integrations-and-data.md:288` (combo: "network refresh is an explicit human-approved operation; invoking `data:refresh` is that approval") | amend (REQ-093 companion) | Add the standing approval; rules refresh only on a local run. |
| 12 | `PRD/sections/integrations-and-data.md:315` (card-image download "requires explicit human approval") | leave | Scanner image pipeline. |
| 13 | `PRD/sections/integrations-and-data.md:327` (Trade Balancer: "refreshed only via the human-approved `data:refresh` then `data:build`") | amend (NFR-013 companion) | Build-time refresh by owner or weekly workflow. |
| 14 | `PRD/sections/decisions.md:129` (DEC-088 retired row) | leave | Retired historical index; the decision log is not edited. |
| 15 | `PRD/sections/scan/data/cardScanMap.md:25` | leave | Scanner corpus doc. |
| 16 | `PRD/sections/scan/data/cardScanMap.md:57` | leave | Scanner corpus doc. |
| 17 | `PRD/sections/functional-requirements.md:696` (card-hash build image approval) | leave | Scanner image pipeline. |
| 18 | `PRD/sections/functional-requirements.md:786` (REQ-039: "no scheduled/automated/CI refresh is added") | leave | Scanner image pipeline keeps its no-CI rule; this package adds no image download. |
| 19 | `PRD/sections/functional-requirements.md:1571` (REQ-066: "download is human-approved before it runs") | leave | Still true: a person or the committed workflow approves it. The constraint at 1574 carries the change. |
| 20 | `PRD/sections/functional-requirements.md:1574` (REQ-066: "no scheduled refresh") | amend (REQ-066) | Becomes "no runtime refresh". |
| 21 | `PRD/sections/functional-requirements.md:1587` (REQ-066 note: next rebuild via `data:refresh-pr`) | leave | Historical rollout note about printing order; still accurate. |
| 22 | `PRD/sections/functional-requirements.md:2218` (REQ-093: "a human-approved refresh … invoking `data:refresh` is that approval") | amend (REQ-093) | Add the scheduled workflow as standing approval. |
| 23 | `PRD/sections/functional-requirements.md:3581` (REQ-146: eval script "mirroring the human-approved network gate") | leave | About a paid eval script's confirmation flag, not the refresh. |
| 24 | `PRD/sections/functional-requirements.md:4156` (REQ-175: "`data:refresh` requires explicit human approval … (existing policy)") | leave | Defers to the policy defined in `integrations-and-data.md` and REQ-093, which this package amends; restating it here would make two sources. |
| 25 | `PRD/sections/functional-requirements.md:4301` (REQ-180: keywords "refreshed only through the existing human-approved `data:refresh` chain") | leave | The scheduled run uses that same chain (`refresh-scryfall-data.mjs`), approved by the committed workflow. |
| 26 | `PRD/sections/functional-requirements.md:4776` (REQ-195: "human-approved pipeline") | amend (REQ-195) | Description reworded around local vs scheduled approval. |
| 27 | `PRD/sections/functional-requirements.md:4782` (REQ-195: "owner-invoked and local, never a CI cron") | amend (REQ-195) | The core contradiction; replaced. |
| 28 | `PRD/sections/functional-requirements.md:4794` (REQ-195 criterion: one npm script `data:refresh-pr`) | leave, with a sibling criterion added | The criterion stays true; a new criterion adds `--cards-only`. |
| 29 | `PRD/sections/functional-requirements.md:4816` (REQ-195: "no CI cron and no unattended network download") | amend (REQ-195) | Replaced by the local-vs-scheduled constraint. |
| 30 | `PRD/sections/functional-requirements.md:4823` (REQ-195: "no scheduled refresh" posture) | amend (REQ-195) | Becomes "no runtime refresh". |
| 31 | `PRD/sections/functional-requirements.md:4826` (REQ-195 dependency "REQ-093 (human-approved upstream download)") | amend (REQ-195) | Reworded to "approved upstream download"; REQ-251 added. |
| 32 | `PRD/sections/functional-requirements.md:4881` (REQ-196: "explicit human-approved network operation") | amend (REQ-196) | Adds the standing approval. |
| 33 | `PRD/sections/functional-requirements.md:4891` (REQ-196 dependency "DEC-162 (… human approval)") | leave | A label naming what DEC-162 decided; historical and still accurate. |
| 34 | `PRD/sections/functional-requirements.md:5907` (REQ-224: a weekly `data:refresh-pr` is never blocked by awaiting-re-freeze cases) | leave | Still true, and holds equally for the scheduled pull request, which runs the same card refresh. |
| 35 | `PRD/sections/functional-requirements.md:5980` (REQ-225: staleness command never blocks `data:refresh-pr`) | leave | Still true; the scheduled run does not run it either. |
| 36 | `PRD/sections/goals-and-non-goals.md:57` (combo enrichment "a human-approved static community combo corpus") | leave | Describes the corpus; still approved (person or committed workflow). |
| 37 | `PRD/sections/trade-balancer/README.md:150` (snapshot refreshed by "a one-command local script the owner runs (`npm run data:refresh-pr`)") | amend (NFR-013 companion) | Weekly scheduled run is now the cadence. |
| 38 | `PRD/sections/trade-balancer/README.md:230` ("deliberately no runtime fetch or scheduled refresh") | amend (NFR-013 companion) | Becomes "no runtime refresh"; the weekly pull request is build time. |
| 39 | `README.md:58` ("agent-run refreshes require explicit human approval") | leave; add a sibling note at build | Still true. The build adds one line describing the weekly workflow (doc, not product truth). |
| 40 | `README.md:150` (scan-fingerprint downloads: "Running the command is the required human approval") | leave | Scanner image pipeline. The intake listed it as changing; it is the scanner line, so it stays. |
| 41 | `PRD/sections/non-functional-requirements.md:218` (NFR-013: "no automated/scheduled refresh … human-approved data pipeline") | amend (NFR-013) | Core contradiction for prices; replaced. |
| 42 | `PRD/sections/scan/data/cardhashes.md:26` | leave | Scanner corpus doc. |
| 43 | `PRD/sections/scan/data/cardhashes.md:76` | leave | Scanner corpus doc. |
| 44 | `PRD/sections/scan/data/cardhashes.md:101` | leave | Scanner corpus doc. |
| 45 | `PRD/sections/trade-balancer/data/cardPrintingPrices.md:30` ("the Scryfall download is human-approved before it runs") | amend (NFR-013 companion) | Names both approvals. |
| 46 | `PRD/sections/trade-balancer/data/cardPrintingPrices.md:54` ("Refresh happens solely through the human-approved pipeline") | amend (NFR-013 companion) | Rewritten paragraph (lines 52–59). |
| 47 | `PRD/sections/trade-balancer/data/cardPrintingPrices.md:56` ("local script the owner runs (`npm run data:refresh-pr`)") | amend (NFR-013 companion) | Same paragraph. |
| 48 | `PRD/sections/trade-balancer/data/cardPrintingPrices.md:72` ("regenerating requires the human-approved Scryfall network refresh") | leave | "Do not rebuild to read this doc" — still the right instruction. |
| 49 | `scripts/refresh-commander-spellbook-data.mjs:292` (`--confirm-live-calls` message) | leave | Standalone combo script; unchanged. |
| 50 | `scripts/build-card-detail-by-oracle-id.mjs:20` (comment on the snapshot-date sidecar) | leave | Describes the source; still accurate. |
| 51 | `scripts/build-card-rulings.mjs:115` (missing-input error text) | leave | Error hint for a local build; still accurate. |
| 52 | `scripts/build-card-hashes.mjs:71` (help text: running is the approval) | leave | Scanner image pipeline. |
| 53 | `scripts/refresh-and-open-pr.mjs:3` (header: "The owner runs this once a week") | amend (build, doc) | Header covers local and scheduled modes. |
| 54 | `scripts/refresh-and-open-pr.mjs:4` (header: "existing human-approved pipeline") | amend (build, doc) | Same header. |
| 55 | `scripts/refresh-and-open-pr.mjs:5` (header: "running it locally by hand *is* the human approval") | amend (build, doc) | Same header; adds the committed workflow as standing approval for `--cards-only`. |
| 56 | `scripts/refresh-and-open-pr.mjs:105` (`runPipeline` doc: "existing human-approved pipeline, `data:refresh` then `data:build`") | amend (build, doc) | The steps now depend on the mode. |
| 57 | `scripts/refresh-and-open-pr.mjs:156` (full-mode PR body: "run locally by the owner via `npm run data:refresh-pr` … human-approved pipeline") | amend (build) | Full mode keeps "run locally by the owner"; "human-approved" becomes "owner-run". Cards-only mode gets its own body. |

57 rows for 57 hits. Recount at build with the same command; any new hit
gets a row in the receipt.
