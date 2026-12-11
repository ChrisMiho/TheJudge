# Gate questions — scheduled-data-refresh

**Decide:** nine product-truth changes, one block each. Answer each
`Verdict:` with accept, edit or reject; a reason is required for edit and
reject. The design behind them is in `DESIGN-BRIEF.md`. There are no blocker
questions.

**All nine are answered** (in session, 2026-12-11). The one that was open,
REQ-253, is decided: the weekly pull request merges itself from day one, once
you set one repository setting after the code merges. That choice is why
REQ-254's guards were added.

Order: the four new requirements first (REQ-251, REQ-252, REQ-253, REQ-254,
the last added on 2026-12-11 at the owner's request), then the
five amendments (REQ-195, REQ-196, REQ-093, REQ-066, NFR-013). Companion edits
to non-requirement pages ride with the block they follow from.

Every "today" text below was checked against this branch on 2026-12-11 and
matches exactly once in its file unless the block says otherwise. New
requirements are appended at the end of
`PRD/sections/functional-requirements.md`, after REQ-249's last Notes line:

```
  - reserved and proposed by the `scanner-recovers-and-runs-lighter` package (2026-10-18); REQ-248 is held by the open life-tracker-desktop-nav proposal
```

REQ-250 is skipped on purpose: the parked `health-flow` run has said it takes
REQ-250.

## REQ-251 — every week, GitHub refreshes cards, prices, rulings and combos and opens a pull request

**What this decides:** whether a job on GitHub's own machines refreshes the
app's card data every week and opens a pull request for it, instead of
waiting for you to run a command by hand — and whether that job counts as
your standing permission to download the data.

**In plain terms:** today new cards, prices, rulings and combos reach players
only when you run `npm run data:refresh-pr` (the one-command refresh that
downloads the data, rebuilds the app's data files and opens a pull request,
REQ-195). The gaps so far were one to three months, so a player searching a
new set's card did not find it and the Trade Balancer's `Prices as of <date>`
line fell behind. With this, a GitHub Actions job (a script GitHub runs on a
timer, free on a public repository) runs the same refresh every week, and on
demand from the Actions tab, and opens the pull request itself. It refreshes
cards, prices, rulings and combos only. It never downloads, builds or commits
the Comprehensive Rules files, even when a new edition is out — those stay a
hands-on session, cued by REQ-252's issue — so it needs no AWS access. Merging
its pull request deploys the data as every data merge does today. When it
opens a new weekly pull request it closes its own older one, but never one you
opened or pushed to. It uses one token you create and save as a repository
secret (`DATA_REFRESH_TOKEN`), because a pull request opened with GitHub's
built-in token starts no checks. The workflow file sitting on `main` is your
standing approval for this one download; today's rule is that every download
needs a person to run it (REQ-093). Your local command works as before, plus REQ-254's guards.

**What happens if you say no:** nothing runs on a timer. Data moves only when
you remember to run `npm run data:refresh-pr`, and REQ-252 and REQ-253 have
nothing to attach to.

Proposed diff — `PRD/sections/functional-requirements.md`: append at the end
of the file, after REQ-249.

```diff
@@ end of file, after REQ-249's last Notes line @@
   - reserved and proposed by the `scanner-recovers-and-runs-lighter` package (2026-10-18); REQ-248 is held by the open life-tracker-desktop-nav proposal
+
+### REQ-251
+- Title: Weekly scheduled refresh of cards, prices, rulings and combos on GitHub Actions
+- Priority: medium
+- Description: A GitHub Actions workflow (`.github/workflows/data-refresh.yml`) runs the REQ-195 refresh wrapper once a week, and on demand from the Actions tab, in a cards-only mode: it downloads the Scryfall card and rulings bulk data and the Commander Spellbook combo export, rebuilds the card-side committed artifacts, and, when any of them changed, opens a pull request to `main`. It never downloads, builds or stages the Comprehensive Rules files, even when a new edition is published (REQ-252 flags that instead), so it needs no AWS access and no search model. The workflow committed to `main` is the owner's standing approval for this one download (REQ-093); removing or disabling the workflow withdraws it. The runtime posture is unchanged: the running app reads only committed artifacts (NFR-013). Merging the pull request deploys through the existing `main` pipeline and moves the `Prices as of <date>` line forward (REQ-145). Before this requirement the refresh ran only when the owner ran `npm run data:refresh-pr` by hand, and the gaps between refreshes were one to three months.
+- Acceptance Criteria:
+  - `.github/workflows/data-refresh.yml` triggers on a weekly `schedule` and on `workflow_dispatch` and on nothing else — no `push`, no `pull_request` — so no contributor-controlled ref ever runs with its secret
+  - it runs on `ubuntu-24.04` with Node 22 and `ONNXRUNTIME_NODE_INSTALL_CUDA: skip`, sets `timeout-minutes` on every job, and uses a `concurrency` group that never runs two refreshes at once and never cancels one in flight
+  - it has no AWS credentials, no `id-token` permission, and no step that fetches the search model; the workflow-level permission is `contents: read`
+  - the wrapper's cards-only mode (`node scripts/refresh-and-open-pr.mjs --cards-only`) runs `npm run data:refresh-cards` (the existing `scripts/refresh-scryfall-data.mjs` with `--cards-only`, which skips the Comprehensive Rules download and runs `data:build-cards` as its own build) then `npm run data:build-cards` (the `data:build` chain with `build-game-rules.mjs` and `build-rule-embeddings.mjs` removed, same order); neither reimplements a download or a transform, and a script test fails if `data:build-cards` ever differs from `data:build` minus those two steps
+  - in cards-only mode the change check and the staged list are exactly the seven card-side paths, hard-coded and never globbed: `apps/frontend/public/data/cardMetadata.json`, `apps/backend/data/cardDetailByOracleId.json.br`, `apps/backend/data/cardRulingsByOracleId.json.br`, `apps/backend/data/cardPrintingPricesByOracleId.json.br`, `apps/backend/data/commanderSpellbookComboBlocks.br`, `apps/backend/data/commanderSpellbookComboIndex.json.br`, `apps/backend/data/commanderSpellbookComboSource.meta.json`; the card-side and rule-side lists together equal REQ-195's fourteen paths and never overlap
+  - in cards-only mode, if any of the seven rule-side paths (`gameRulesByTopic.json`, `gameRulesRuleIndex.json`, `gameRulesTokenStats.json`, `gameRulesGlossary.json`, `gameRulesBookMeta.json` and `gameRulesRuleEmbeddings.json` under `apps/backend/data/`, and `apps/frontend/public/data/gameRulesCoreTopics.json`) differs after the build, the run stops before committing, with an error naming the path
+  - the pull request opens with a plain-language block saying the weekly scheduled job opened it, what to do (review and merge; a red check means fix before merging) and that the rules files were not touched; it links the workflow run, says whether self-merge (REQ-253) is on, and ends with a fixed marker line identifying it as a scheduled refresh; its commit is made under one fixed job identity (git author name and email)
+  - a failed Scryfall `default_cards` download keeps REQ-195's hard failure: the job exits non-zero, pushes nothing, and opens no pull request; GitHub's failed-run email is the alert. A failed `rulings` download holds back only the rulings (REQ-254)
+  - before anything is committed the run passes REQ-254's data guards; a tripped card or price guard stops it, and a tripped rulings or combos guard holds back only that piece
+  - when nothing changed, the job ends green with no branch, commit or pull request
+  - after opening a new pull request, the run closes every older open refresh pull request that is provably its own — head branch `chore/data-refresh-<date>`, body carrying the scheduled marker, and every commit made under the job identity — with a comment naming the new pull request, and deletes that branch; a refresh pull request the owner opened with the local command, or one anyone pushed a commit to, is never closed, edited or deleted
+  - when the remote already has today's branch, the run supersedes it if it is provably the job's own and otherwise stops with a clear message and pushes nothing
+  - every push, pull-request, close and merge call uses one repository secret, `DATA_REFRESH_TOKEN` — a fine-grained personal access token scoped to this repository with Contents, Pull requests and Issues set to read and write — so the pull request starts the normal Quality Check run (a pull request opened with the workflow's built-in token starts none); the job checks the token is present and accepted before downloading anything, and when it is missing or rejected fails at once with a message naming the secret and how to replace it
+  - it never starts `quality-check.yml` by `workflow_dispatch`, because that trigger always deploys
+  - the mode selection, path lists, tripwire, pull-request body and supersede selection are pure helpers unit-tested with injected git, gh and pipeline effects in the shape of `scripts/refresh-and-open-pr.test.mjs`, and a script test parses `data-refresh.yml` and asserts its triggers, permissions and flags; no test hits the network
+- Constraints:
+  - never pushes to `main`; `main` is reached only by a pull request
+  - never builds or stages a rule-side file and never needs AWS; a design step that seems to need the S3 search model is wrong
+  - the local command `npm run data:refresh-pr` without flags still refreshes, builds and stages all fourteen artifacts, rules included (REQ-195); its one change is that REQ-254's guards run before it commits
+  - no runtime code path changes; mock-default local development is untouched
+  - the scanner card-image pipeline (`cardhashes.bin`, `cardScanMap.json`) is out of scope and keeps its own per-run human approval
+  - a pull request with a red check stays open for the owner; the job never merges it (REQ-253)
+- Dependencies:
+  - REQ-195 (the wrapper this runs)
+  - REQ-196 (the combo hash gate, unchanged inside this run)
+  - REQ-093 (the approval this workflow stands in for)
+  - REQ-252 (the new-rules-edition issue, run by the same workflow)
+  - REQ-253 (the self-merge switch)
+  - REQ-254 (the data guards and held-back legs)
+  - REQ-145 (the freshness line that moves when the pull request merges)
+  - NFR-013 (static snapshot, no runtime sync)
+- Notes:
+  - reserved and proposed by the `scheduled-data-refresh` package (2026-12-11); REQ-250 is skipped because the parked `health-flow` run has said it takes it
+  - the first scheduled run builds on GitHub's x86 machines with Node 22, while the committed card artifacts were last built on the owner's arm64 machine with a newer Node, so its first diff may be larger than one week's real change; that is expected once and is checked by the owner after merge, since a scheduled workflow exists only once it is on `main`
+  - GitHub pauses scheduled workflows in a repository with no activity for 60 days; the workflow file says so in a comment
+  - a rules week stays a hands-on session with the local command: the 2026-12-11 refresh (PR #345) added 132 rule ids, removed 117, reworded 209, staled 26 approved rules test cases and needed two accepted rule-hit losses — owner judgment a job cannot supply
+  - a personal access token acts as the owner's account, so the scheduled pull requests show the owner as author; that is why supersede keys on the marker and the job identity, never on the author
```

Companion edit — `PRD/sections/integrations-and-data.md`, `## Rulings Data
Strategy`. Line 242 today:

```
- Scryfall download or refresh requires explicit human approval before the command runs
```

```diff
-- Scryfall download or refresh requires explicit human approval before the command runs
+- Scryfall download or refresh requires explicit human approval before the command runs; the one standing exception is the weekly scheduled cards-only workflow committed to `main` (`.github/workflows/data-refresh.yml`), whose presence there is the owner's approval for its own download (REQ-251). Agent-run and ad hoc refreshes still need explicit approval each time
```

Companion edit — `PRD/sections/integrations-and-data.md`, `## Rulings Data
Strategy`, line 246. The same text also appears at line 270 under
`## Game Rules Data Strategy`; only the Rulings copy changes.

```diff
-- `npm run data:refresh` downloads Scryfall bulk data and WotC CR source, then rebuilds local artifacts; agent-run refreshes require explicit human approval before any download command
+- `npm run data:refresh` downloads Scryfall bulk data and WotC CR source, then rebuilds local artifacts; `npm run data:refresh-cards` does the same without the WotC CR source and rebuilds only the card-side artifacts (the scheduled run's mode, REQ-251); agent-run refreshes require explicit human approval before any download command
```

Companion edit — `PRD/sections/system-map.md`, `### Scryfall + CR refresh`
(lines 428–433), plus a new entry inserted right after it, before
`### Artifact builders`. The Summary line matches once; `- Backed by: DEC-012`
occurs four times in the file, and the one that changes is under
`### Scryfall + CR refresh`:

```diff
 ### Scryfall + CR refresh
 
 - Status: shipped
-- Summary: Downloads/refreshes Scryfall data and comprehensive-rules source (network refresh is human-approved only).
-- Lives in: `scripts/refresh-scryfall-data.mjs`
-- Backed by: DEC-012
+- Summary: Downloads/refreshes Scryfall data and comprehensive-rules source. Network refresh runs only when a person runs the command or when the weekly scheduled workflow committed to `main` runs it; the scheduled run passes `--cards-only`, which skips the comprehensive-rules download and rebuilds only the card-side artifacts (REQ-251).
+- Lives in: `scripts/refresh-scryfall-data.mjs` (`npm run data:refresh`; `npm run data:refresh-cards` for cards-only)
+- Backed by: DEC-012, REQ-251
+
+### Weekly scheduled data refresh
+
+- Status: shipped
+- Summary: A GitHub Actions workflow runs once a week, and on demand, on GitHub's machines. It refreshes cards, prices, rulings and combos through the REQ-195 wrapper in cards-only mode and opens a pull request to `main` when a card-side artifact changed; it never downloads, builds or stages the rules files and needs no AWS access. When it opens a new pull request it closes its own older open one (never one a person opened or pushed to). A second job opens one GitHub issue per newly published Comprehensive Rules edition (REQ-252). The job can merge its own green pull request only while the `DATA_REFRESH_AUTO_MERGE` repository variable is `true` (REQ-253). Pushes, pull requests and merges use the `DATA_REFRESH_TOKEN` repository secret, so the normal checks and deploy run.
+- Lives in: `.github/workflows/data-refresh.yml`; `scripts/refresh-and-open-pr.mjs` (`--cards-only`, `--self-merge`, supersede); `scripts/check-refreshed-data.mjs` and `scripts/lib/data-guards.mjs` (REQ-254's guards); `scripts/check-rules-edition.mjs`; `npm run data:refresh-cards` / `npm run data:build-cards` in `package.json`
+- Backed by: REQ-251, REQ-252, REQ-253, REQ-254, REQ-195, NFR-013
 
 ### Artifact builders
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11. The REQ-254 lines (held-back rulings, guards) were added to this diff afterwards, when the owner approved REQ-254 in the same session.

## REQ-252 — a new Comprehensive Rules edition opens one GitHub issue

**What this decides:** whether you get told, the week it happens, that Wizards
has published a new Comprehensive Rules edition — as one GitHub issue per
edition.

**In plain terms:** the rule book behind every answer moves roughly once per
set, and today you find out months later when you happen to run a refresh.
With this, the weekly job (REQ-251) also looks at Wizards' rules page, reads
the date in the link to the newest rules file, and compares it with the
edition your app was built from (the `edition` field the rules build records,
today 2026-11-06). When the published one is newer it opens an issue titled
with that date, as your cue to run the rules session by hand with
`npm run data:refresh-pr`. It opens one issue per edition, ever — if one with
that title exists, open or closed, it opens nothing. It never downloads the
rules text and never changes a file. If the check breaks (say Wizards changes
the page), that job fails on its own and GitHub emails you; the weekly card
refresh still runs.

**What happens if you say no:** the weekly refresh still runs, but you learn
of a new rules edition only when you go looking, as today.

Proposed diff — `PRD/sections/functional-requirements.md`: append after the
REQ-251 block above.

```diff
@@ end of file, after REQ-251's last Notes line @@
   - a personal access token acts as the owner's account, so the scheduled pull requests show the owner as author; that is why supersede keys on the marker and the job identity, never on the author
+
+### REQ-252
+- Title: A newly published Comprehensive Rules edition opens one GitHub issue
+- Priority: medium
+- Description: Each week the scheduled data-refresh workflow (REQ-251) checks whether Wizards of the Coast has published a newer Comprehensive Rules edition than the one the app was built from and, when it has, opens one GitHub issue for that edition as the owner's cue for a hands-on rules session with the local command (REQ-195). The published edition is read from the eight-digit date (`YYYYMMDD`) in the file name of the rules TXT link on `https://magic.wizards.com/en/rules`, found the way `scripts/refresh-scryfall-data.mjs` already finds it (`findComprehensiveRulesTxtUrl`); the built edition is `edition` in the committed `apps/backend/data/gameRulesBookMeta.json`. The check never downloads the rules text, never builds or stages a rule file, and never opens a pull request.
+- Acceptance Criteria:
+  - it runs as its own job in `.github/workflows/data-refresh.yml`, independent of the cards job: either job can fail without stopping or failing the other
+  - when the published edition date is later than the committed `edition`, it opens an issue titled `Comprehensive Rules <YYYY-MM-DD> published — rules session needed` whose body names the published and committed editions and the TXT link, says the weekly cards refresh continues without the rules, and says the rules session runs locally with `npm run data:refresh-pr`
+  - it opens at most one issue per edition, ever: when an issue with that exact title already exists, open or closed, it opens nothing
+  - when the published edition is the same as or earlier than the committed one, it opens nothing
+  - when the rules page cannot be fetched, carries no TXT link, or the link's file name carries no eight-digit date, the job fails with a message saying which and opens no issue; the cards job is unaffected
+  - it uses the workflow's built-in token with `issues: write` and `contents: read` only; it needs no repository secret and no AWS access
+  - the date reading, the comparison and the duplicate check are pure helpers unit-tested with injected fetch and gh effects (`scripts/check-rules-edition.mjs` and its test); no test hits the network
+- Constraints:
+  - read-only toward the repository: no branch, commit or pull request
+  - the committed edition is read from the committed file, never from the network
+- Dependencies:
+  - REQ-251 (the workflow that runs it)
+  - REQ-195 (the local command the rules session uses)
+- Notes:
+  - reserved and proposed by the `scheduled-data-refresh` package (2026-12-11)
+  - the file-name date is used, not the rules text, because the scheduled run never downloads the rules files; if a file-name date ever differs from the "effective as of" date the rules build records in `gameRulesBookMeta.json`, the worst case is one extra issue for that edition (titles dedupe), never a repeat
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11, after asking whether a new edition should start a rules refresh instead; issue only.

## REQ-253 — the weekly pull request may merge itself, behind a switch you turn on at launch

**What this decides:** whether the weekly cards-and-prices pull request may
merge itself into the live site when every check passes — and whether it
starts on or off. You answered: on from day one.

**In plain terms:** today every merge into `main` is your click, and the
local refresh's rules say so (REQ-195: "trunk is reached only by a pull
request the owner merges"). If you forget to merge the weekly pull request,
players get the same stale data with one less step in the way. This builds a
switch: when the repository variable `DATA_REFRESH_AUTO_MERGE` is set to
`true`, the weekly job waits for its pull request's checks to finish and
merges it only if all of them passed; a red or unfinished check leaves it open
for you. It never uses GitHub's own auto-merge, because `main` requires no
checks and that would merge at once without waiting. The merge deploys to
players as any merge does. It only ever merges the scheduled cards-only pull
request, never anything else. You chose on from day one: setting the variable is one of
your steps right after the code merges, and nothing merges until you do.

My recommendation was to start with it off, because the existing checks look
at shapes, not at whether card text is right. You chose on, and REQ-254's
guards were added to cover that gap: a refresh that trips one is stopped,
held back or left for your merge.

**What happens if you say no:** no self-merge is built. Every weekly pull
request waits for your click, permanently, and turning it on later means a
new change.

Proposed diff — `PRD/sections/functional-requirements.md`: append after the
REQ-252 block above.

```diff
@@ end of file, after REQ-252's last Notes line @@
   - the file-name date is used, not the rules text, because the scheduled run never downloads the rules files; if a file-name date ever differs from the "effective as of" date the rules build records in `gameRulesBookMeta.json`, the worst case is one extra issue for that edition (titles dedupe), never a repeat
+
+### REQ-253
+- Title: Switchable self-merge of the green weekly scheduled refresh pull request
+- Priority: low
+- Description: The scheduled data-refresh workflow (REQ-251) can merge its own cards-only refresh pull request into `main` once every check on it has passed, but only while the repository variable `DATA_REFRESH_AUTO_MERGE` is set to exactly `true`. It is on from launch: the owner sets the variable as a post-merge step. With the variable unset or any other value, the pull request waits for the owner's merge like every other one. A merged refresh deploys through the existing `main` pipeline. This is the one exception to "every merge into `main` is the owner's click", and it covers only this pull request.
+- Acceptance Criteria:
+  - with `DATA_REFRESH_AUTO_MERGE` unset or not exactly `true`, the job never merges; the workflow passes the wrapper's `--self-merge` flag only when the variable is `true`
+  - with it `true`, after opening the pull request the job waits for the `quality-check.yml` run on the pull request's head commit to appear and finish, and merges only when that run concluded `success`; the merge uses a merge commit, deletes the branch, and is pinned to the head commit it checked, so a commit pushed while it waited blocks the merge
+  - when that run fails, is cancelled, or has not finished within the job's wait limit, the pull request is left open and untouched and the job log says why
+  - it never uses GitHub's auto-merge (`gh pr merge --auto`): `main` requires no status checks, so auto-merge would merge at once without waiting
+  - it merges with `DATA_REFRESH_TOKEN` (REQ-251), so the merge's push to `main` starts the normal deploy run; a merge made with the workflow's built-in token would start no workflow and nothing would deploy
+  - a run REQ-254 flagged as a large change is never merged by the job; a held-back rulings or combos leg does not block the merge
+  - only a pull request the same run opened in cards-only mode is ever merged; `--self-merge` without `--cards-only` is refused, and the local command (REQ-195) never merges
+  - the wait-and-merge decision is a pure helper unit-tested with injected gh effects; no test hits the network
+- Constraints:
+  - every other merge into `main` stays the owner's
+  - turning the switch on or off is a repository setting and needs no code change
+- Dependencies:
+  - REQ-251 (the workflow and token)
+  - REQ-254 (the guards a merged refresh has passed)
+  - REQ-195 (the owner-merges rule this makes one exception to)
+- Notes:
+  - reserved and proposed by the `scheduled-data-refresh` package (2026-12-11)
+  - default at launch: on, decided by the owner at the `scheduled-data-refresh` define gate (2026-12-11); the owner sets the variable right after the code pull request merges, and REQ-254's guards are what a self-merged refresh has passed
```

- Verdict: accept
- Reason: Owner chose on from day one in session, 2026-12-11. The block above was rewritten to say so and is accepted as rewritten.

## REQ-254 — every refresh is checked before it ships, and rulings and combos can be held back

**What this decides:** whether a refresh checks the data it just built before
committing it, and whether a problem with rulings or combos holds back only
that piece while cards and prices still ship.

**In plain terms:** today a refresh only checks that each download finished.
Nothing looks inside. The 2026-09-08 refresh committed rulings with 15 junk
replacement characters in them, and no check failed. With self-merge on from
day one (REQ-253), a bad download would reach players with no one looking. This
adds five guards that compare the freshly built data with what is committed:

1. Garbled text: any junk replacement character in a card name, card text or
   ruling.
2. Shrinking data: the card, printing, ruling or combo count drops by more
   than a small margin.
3. Missing prices: fewer than 88% of printings carry a price (it has been 91%
   to 92%).
4. Known cards: five staples, such as Sol Ring and Lightning Bolt, must be
   present with card text and a price.
5. Unusually large change: more than 600 new cards, or more than 50 existing
   cards gone or renamed.

Cards and prices are all or nothing: a tripped guard stops the run and nothing
is pushed. Rulings and combos are separate legs on the weekly run: if a leg's
download fails or its guard trips, that piece keeps last week's committed data
and the rest ships in one pull request that says what was held back. Guard 5
does not stop anything: the pull request opens with a note and waits for your
merge instead of merging itself. The guards also run on your local refresh.
There, guards 1 to 4 stop the run, since you are there to rerun it, and guard
5 only adds its note. If a count really did drop, one local flag lets you
ship it; the weekly job can never use that flag.

You get told two ways. A stopped run fails, and GitHub emails you. A run that
held a piece back, or left a large change for you, still ships or opens what
it can and then ends as failed on purpose, so the same email reaches you.

Every refresh is a commit, so a bad one is undone by reverting its pull
request; the pull request description says so.

**What happens if you say no:** no guards are built. Self-merge relies on the
existing checks, which look at the shape of the data and not its content, and
one failed rulings download stops the whole weekly refresh.

Proposed diff — `PRD/sections/functional-requirements.md`: append after the
REQ-253 block above.

```diff
@@ end of file, after REQ-253's last Notes line @@
   - default at launch: on, decided by the owner at the `scheduled-data-refresh` define gate (2026-12-11); the owner sets the variable right after the code pull request merges, and REQ-254's guards are what a self-merged refresh has passed
+
+### REQ-254
+- Title: Data guards on every refresh, and held-back rulings and combos on the scheduled run
+- Priority: medium
+- Description: Before a refresh commits anything, the refresh wrapper (REQ-195) compares the freshly built card-side artifacts with the committed ones and runs a fixed set of guards. A guard that trips on cards or prices stops the run with nothing pushed. On the scheduled cards-only run (REQ-251) rulings and combos are separate legs: when a leg's download fails or its guard trips, that leg's committed artifacts are kept byte for byte and the rest still ships in one pull request. An unusually large card change opens the pull request but blocks self-merge (REQ-253). The guards also run on the local command, where every tripped guard stops the run. Before this requirement a refresh checked only that each download succeeded, and the 2026-09-08 refresh committed rulings carrying 15 U+FFFD replacement characters.
+- Acceptance Criteria:
+  - the guards are pure functions in `scripts/lib/data-guards.mjs` that take the committed artifact (read from `HEAD`) and the freshly built one and return a result; `scripts/check-refreshed-data.mjs` runs them and the wrapper calls it after the build and before any commit or push (the wrapper has already cut its branch off `origin/main`, so `HEAD` is `origin/main`); every limit below is a named constant in that one module
+  - garbled text: any U+FFFD in a `name` in `cardMetadata.json` or in an `oracleText` or `typeLine` in `cardDetailByOracleId.json.br` stops the run; any U+FFFD in a ruling `comment` trips the rulings leg; any U+FFFD in the combo index or in any combo block trips the combos leg; `commanderSpellbookComboBlocks.br` is many separate brotli streams, so each block is decoded through the index's `blocks` offsets, never the file as one stream
+  - shrinking data: the run stops when the built card count (`cardMetadata.json` entries) or the built printing count (`cardPrintingPricesByOracleId.json.br`) is more than 1% below the committed count; the rulings leg trips when the total ruling count is more than 2% below; the combos leg trips when the combo index `manifest.variantCount` is more than 5% below
+  - missing prices: the run stops when fewer than 88% of built printings carry a `usd` or `usdFoil` value
+  - known cards: the run stops unless Sol Ring, Lightning Bolt, Counterspell, Swords to Plowshares and Llanowar Elves are each present by exact name in `cardMetadata.json`, with non-empty `oracleText` in the card detail artifact and at least one priced printing
+  - large change: card ids are the `cardId` values in `cardMetadata.json`. When more than 600 are new, or more than 50 committed ones are missing or carry a different name, the run is flagged as needing the owner: the pull request still opens, its description opens with a note giving the numbers, `--self-merge` leaves it unmerged and says why in the job log, and the scheduled run then exits non-zero so GitHub's failed-run email reaches the owner. On a local run the flag only adds the note
+  - a stop exits non-zero before any commit or push, leaves nothing on `origin` and opens no pull request; the error names the guard, the measured value and the limit
+  - held-back legs exist only in cards-only mode. The rulings leg is `apps/backend/data/cardRulingsByOracleId.json.br`; the combos leg is the three `commanderSpellbookCombo*` paths, always held or shipped together so the source marker and the combo artifacts agree (REQ-196). A held leg's paths are restored to `HEAD` and never staged, and the pull request description lists each held piece with its reason
+  - the refresh script and `scripts/check-refreshed-data.mjs` write to one ignored report file, `.tmp/data-refresh-report.json`: download holds, guard stops, guard holds, the large-change flag and the measured numbers; the wrapper reads it through an injected effect
+  - in cards-only mode a failed Scryfall `rulings` download holds the rulings leg rather than stopping the run: `refresh-scryfall-data.mjs --cards-only` logs the failure, deletes any stale rulings download so `build-card-rulings.mjs` keeps the committed artifact (its existing behaviour when the download file is missing), and records the hold in the report file; a failed Commander Spellbook download keeps today's reuse of the committed combo artifacts and counts as a held combos leg; a failed `default_cards` download still stops the run (REQ-251)
+  - a run that held a leg back ships the rest first — opens the pull request and, under REQ-253, merges it — and then exits non-zero with a message naming the held piece, so GitHub's failed-run email is the alert; when the held legs were the only changes, no pull request opens and the run still exits non-zero
+  - without `--cards-only` nothing is held back: a tripped rulings or combos guard stops the local run like any other guard, a failed rulings download is the hard failure it is today, and the large-change flag only adds its note
+  - a local-only `--accept-count-drop` flag lets the owner ship a real drop: it turns off the shrinking-data guard for that run and nothing else, and the pull request description says it was used; it is refused together with `--cards-only`, and the workflow shape test asserts the workflow never passes it
+  - `scripts/check-refreshed-data.mjs` passes when the committed artifacts are compared with themselves, and a script test asserts it
+  - every limit is exclusive: a value exactly at a limit passes, and the unit tests pin both sides of each limit
+  - every refresh pull request description, local or scheduled, ends its plain-language block with the recovery line: reverting the pull request restores the previous data and redeploys it
+  - the guards and the hold decisions are unit-tested with small fixtures and injected file and git effects; no test hits the network
+- Constraints:
+  - guards read only committed and freshly built artifacts; no network call and no runtime code path
+  - cards and prices are never held back or shipped in part: they ship whole or the run stops
+  - price movement is not a guard: 79% and 87% of prices changed between the last three refreshes, so it carries no signal
+  - a limit changes only by amending this requirement
+- Dependencies:
+  - REQ-195 (the wrapper the guards run in)
+  - REQ-251 (the scheduled run and its legs)
+  - REQ-253 (the self-merge the large-change flag blocks)
+  - REQ-196 (the combo marker the combos leg keeps consistent)
+- Notes:
+  - reserved and proposed by the `scheduled-data-refresh` package (2026-12-11), added at the owner's request after choosing self-merge on from day one
+  - limits were measured on 2026-12-11 against the committed artifacts of the 2026-09-09, 2026-10-06 and 2026-12-11 refreshes: cards 34,356 → 34,639 → 35,144; printings 105,557 → 106,746 → 108,380; rulings 78,734 → 79,491 → 80,726; combos 108,484 → 113,858 → 132,055; priced share 91.3% → 91.7% → 92.5%. No count ever fell. Across all refreshes since June 2026 the most card ids removed in one refresh was 38 and the most renamed was 2; cards added per refresh were 287 (one month), 506 (two months) and 973 (three months)
+  - a set release week will trip the large-change flag a few times a year by design: those are the weeks the owner looks
+  - a real count drop past a limit holds that piece on every scheduled run, with a failed-run email each week, until the owner ships it once with the local `--accept-count-drop` flag
```

- Verdict: accept
- Reason: Owner approved this design in session, 2026-12-11 ("this is exactly what i meant"), after asking for guard rails and for failed pieces not to block the rest.

## REQ-195 — your local refresh command gains the guards; the "never on a timer" rule goes

**What this decides:** whether the requirement for your local one-command
refresh drops its "never a CI cron" and "the owner merges every refresh"
wording, so it agrees with the weekly job (REQ-251) and the switch (REQ-253).

**In plain terms:** `npm run data:refresh-pr` today refreshes all the app's
Magic data (cards, prices, rulings, combos and the rules), rebuilds the data
files, and opens a pull request you merge. Its requirement says it is
"owner-invoked and local, never a CI cron" (CI cron: a job a build server runs
on a timer) and that `main` is reached only by a pull request you merge. With
REQ-251 the same wrapper also runs weekly on GitHub in a cards-only mode. This
rewrites those sentences: run locally, the command is still yours and still
covers everything, rules included; the only timed run is REQ-251's cards-only
job, approved by the workflow being on `main`; and the only pull request that
may merge itself is the scheduled one, under REQ-253's switch. It describes
the local command as run on demand and for every rules session, rather than
weekly, and adds one acceptance line for the `--cards-only` flag. The one
change to how the local command behaves is REQ-254's guards, which run before
it commits.

**What happens if you say no:** REQ-195 keeps saying "never a CI cron" and
"owner merges", which contradicts REQ-251 and REQ-253 if you accept them.

Proposed diff — `PRD/sections/functional-requirements.md`, `### REQ-195`
(lines 4771–4848):

```diff
@@ ### REQ-195 — Description @@
-- Description: A single local command the owner runs on a weekly cadence
+- Description: A single local command the owner runs on demand (and for every
+  rules session, since the weekly scheduled run skips the rules, REQ-251)
   refreshes the committed Magic-data artifacts through the existing
-  human-approved pipeline (`npm run data:refresh` then `npm run data:build`),
+  data pipeline (`npm run data:refresh` then `npm run data:build`),
   and when any committed artifact changed, cuts a branch off `origin/main`,
   commits the refreshed artifacts, pushes, and opens a pull request to `main`
   for the owner to merge. The runtime posture is unchanged: no live fetch, no
   runtime sync, and no scheduled runtime refresh — the running app reads only
-  the committed artifact (DEC-087, DEC-088, NFR-013). The command is
-  owner-invoked and local, never a CI cron; the owner running it is the human
-  approval the upstream Scryfall/Comprehensive-Rules/combo download requires
-  (REQ-093, DEC-162). Merging the resulting pull request and deploying is what
+  the committed artifact (DEC-087, DEC-088, NFR-013). Run locally, the command
+  is owner-invoked, and the owner running it is the human approval the
+  upstream Scryfall/Comprehensive-Rules/combo download requires (REQ-093,
+  DEC-162). The same wrapper also runs weekly on GitHub Actions in a
+  cards-only mode that never touches the rules files (REQ-251). Merging the
+  resulting pull request and deploying is what
   moves the player-visible `Prices as of <date>` freshness line (REQ-145)
@@ ### REQ-195 — Acceptance Criteria, after "fails clearly when `gh` is unauthenticated" @@
   - fails clearly when `gh` is unauthenticated rather than half-completing
+  - a `--cards-only` flag selects REQ-251's cards-only mode (card-side refresh,
+    build and staged paths only); without it the command refreshes, builds and
+    stages all fourteen committed artifacts as before; REQ-254's data guards
+    run in both modes before anything is committed
 - Constraints:
-  - local and owner-invoked only; no CI cron and no unattended network download
-    (the REQ-093 / DEC-162 human-approval posture is unchanged)
+  - run locally it is owner-invoked: a local run never downloads unattended,
+    and the owner running it is the approval (REQ-093 / DEC-162). The only
+    unattended run is the weekly scheduled workflow in cards-only mode
+    (REQ-251), whose presence on `main` is the owner's standing approval
   - touches no runtime code path and no provider boundary; mock-default local
     dev is unaffected
-  - never pushes to `main`; trunk is reached only by a pull request the owner
-    merges
+  - never pushes to `main`; trunk is reached only by a pull request. A local
+    run's pull request is always merged by the owner; the scheduled cards-only
+    pull request may merge itself only under REQ-253's switch
   - introduces no runtime sync; the DEC-087 / DEC-088 / NFR-013 "no live fetch,
-    no scheduled refresh" posture stands
+    no runtime refresh" posture stands
 - Dependencies:
   - REQ-066 (the artifact build and its graceful degradation, wrapped here)
-  - REQ-093 (human-approved upstream download)
+  - REQ-093 (approved upstream download)
   - REQ-145 (the freshness line that advances when the refresh merges)
   - NFR-013 (static-snapshot, no-runtime-sync posture)
+  - REQ-251 (the weekly scheduled cards-only run of this wrapper)
+  - REQ-254 (the data guards this wrapper runs before committing)
 - Notes:
@@ ### REQ-195 — Description, the "Fresh card prices are the headline" sentence @@
   forward. Fresh card prices are the headline: if the upstream card/rulings
-  bulk download fails, the run is a hard failure that opens no pull request
-  rather than a misleading one. The Commander Spellbook combo corpus — which
+  bulk download fails on a local run, the run is a hard failure that opens no
+  pull request rather than a misleading one (on the scheduled cards-only run a
+  failed rulings download holds back only the rulings, REQ-254). The Commander
+  Spellbook combo corpus — which
@@ ### REQ-195 — Acceptance Criteria, the failed-download line @@
-  - a failed `default_cards`/`rulings` bulk download is a hard failure: the run
-    exits non-zero, cuts no branch, commits nothing, and opens no pull request
-    (never a stale or misleading one)
+  - on a local run a failed `default_cards`/`rulings` bulk download is a hard
+    failure: the run exits non-zero, commits nothing, and opens no pull request
+    (never a stale or misleading one); on the scheduled cards-only run a failed
+    `rulings` download holds back only the rulings (REQ-254)
@@ ### REQ-195 — last Notes item @@
   - the original "every corpus fresh weekly" scope is amended by REQ-196: cards,
-    rulings, and rules still refresh every run, but combos are hash-gated (reused
+    rulings, and rules still refresh every local run, but combos are hash-gated (reused
     unless the card-identity set or the combo template set changed) to avoid
     re-running the throttle-prone Scryfall template expansion every week
+  - amended by REQ-251 (2026-12-11): the weekly cadence now runs itself on
+    GitHub Actions in cards-only mode; the rules move only in a hands-on
+    session with this local command, cued by REQ-252's new-edition issue
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11.

## REQ-196 — the combo shortcut is unchanged; the wording admits the weekly job

**What this decides:** whether the combo-refresh requirement's wording changes
to fit a weekly run that skips the rules.

**In plain terms:** the combo data (Commander Spellbook's list of card combos)
is rebuilt only when the set of cards or the set of combo templates changed,
because a full rebuild fires about 200 rate-limited Scryfall searches; this
shortcut is REQ-196. Its text says "Cards, rulings, and Comprehensive Rules
still refresh every run" and that refreshing combos "remains an explicit
human-approved network operation". With REQ-251, the weekly job refreshes
cards and rulings but not the rules, and the workflow on `main` is the
approval. This rewrites those two sentences. The shortcut itself works the
same in both runs.

**What happens if you say no:** REQ-196 keeps saying the rules refresh every
run and that combos need a person's approval each time, which the weekly job
would contradict.

Proposed diff — `PRD/sections/functional-requirements.md`, `### REQ-196`
(lines 4850–4897):

```diff
@@ ### REQ-196 — Description, last lines @@
   popularity, the export timestamp) are excluded from both hashes, so weekly price
-  churn never triggers a rebuild. Cards, rulings, and Comprehensive Rules still
-  refresh every run; only combos are gated. Mirrors the rule-embeddings "rebuild
-  only when a content hash differs" behavior. No runtime change (NFR-013).
+  churn never triggers a rebuild. Cards and rulings still refresh every run, and
+  Comprehensive Rules every local run (the weekly scheduled cards-only run,
+  REQ-251, skips them); only combos are gated, and the gate works the same in
+  both runs. Mirrors the rule-embeddings "rebuild
+  only when a content hash differs" behavior. No runtime change (NFR-013).
@@ ### REQ-196 — Acceptance Criteria, last item @@
-  - refreshing combos remains an explicit human-approved network operation
-    (REQ-093, DEC-162)
+  - refreshing combos remains an approved network operation: a person running
+    the refresh, or the weekly scheduled workflow committed to `main`
+    (REQ-093, DEC-162, REQ-251)
@@ ### REQ-196 — Dependencies @@
   - REQ-195 (the weekly refresh this gates a step within)
   - DEC-162 (Commander Spellbook bulk-export sourcing and human approval)
+  - REQ-251 (the weekly scheduled cards-only run, where the gate also runs)
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11.

## REQ-093 — the combo download may also be approved by the weekly job

**What this decides:** whether the weekly job counts as approval for
downloading the Commander Spellbook combo list, alongside you running the
command.

**In plain terms:** REQ-093 is the requirement for the app's committed combo
data. It says the combo download needs human approval, and that you running
`data:refresh` is that approval. The weekly job (REQ-251) runs the same chain,
so this adds: the workflow file on `main` is also that approval, as your
standing permission. It also notes the rules refresh happens only on a local
run. Two companion pages that restate the rule get the same sentence. The
standalone combo script keeps its own extra confirmation flag.

**What happens if you say no:** REQ-093 keeps saying only a person running the
command can approve the combo download, which the weekly job would break
every week.

Proposed diff — `PRD/sections/functional-requirements.md`, `### REQ-093`,
first Acceptance Criteria item (line 2218):

```diff
-  - a human-approved refresh retrieves Commander Spellbook's public bulk export into gitignored raw inputs; invoking the repository's `data:refresh` command is that approval, so the combo download runs as part of that chain alongside the Scryfall and Comprehensive Rules refreshes, and the standalone combo script additionally refuses to make a request without `--confirm-live-calls` (DEC-162)
+  - an approved refresh retrieves Commander Spellbook's public bulk export into gitignored raw inputs; a person invoking the repository's `data:refresh` command is that approval, and so is the weekly scheduled workflow committed to `main` (its presence there is the owner's standing approval, REQ-251), so the combo download runs as part of that chain alongside the Scryfall refresh (and the Comprehensive Rules refresh on a local run); the standalone combo script additionally refuses to make a request without `--confirm-live-calls` (DEC-162)
```

Companion edit — `PRD/sections/integrations-and-data.md`, `## Commander
Spellbook Combo Data Strategy`, line 288. The line is long; only its first
sentence changes. Exact text replaced (occurs once in the file):

```
- network refresh is an explicit human-approved operation; invoking `data:refresh` is that approval, so the combo download runs in that chain beside the Scryfall and Comprehensive Rules refreshes (DEC-162).
```

Replacement:

```
- network refresh is an approved operation: a person invoking `data:refresh` is that approval, and so is the weekly scheduled workflow committed to `main` (REQ-251), so the combo download runs in that chain beside the Scryfall refresh and, on a local run, the Comprehensive Rules refresh (DEC-162).
```

The rest of line 288, from ` The combo refresh is hash-gated (REQ-196):` to
its end, is unchanged.

Companion edit — `PRD/sections/system-map.md`, `### Commander Spellbook combo
artifact build`, Summary (line 459). The line is long; only one sentence
changes. Exact text replaced (occurs once in the file):

```
Running the repository's `data:refresh` command is itself the explicit human approval REQ-093 requires — the combo download joins that chain alongside the existing Scryfall and Comprehensive Rules refreshes (hash-gated:
```

Replacement:

```
A person running the repository's `data:refresh` command is itself the explicit human approval REQ-093 requires, and the weekly scheduled workflow committed to `main` is the owner's standing approval (REQ-251) — the combo download joins that chain alongside the existing Scryfall refresh and, on a local run, the Comprehensive Rules refresh (hash-gated:
```

And its `- Backed by:` line (line 461):

```diff
-- Backed by: DEC-116, DEC-162, REQ-093
+- Backed by: DEC-116, DEC-162, REQ-093, REQ-251
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11.

## REQ-066 — prices: "no scheduled refresh" becomes "no runtime refresh"

**What this decides:** whether the Trade Balancer price-data requirement stops
forbidding a scheduled refresh, while still forbidding any live price lookup.

**In plain terms:** REQ-066 is the requirement for the committed price file
the Trade Balancer reads (every printing's dollar price, built from Scryfall).
One constraint says "no live/real-time price sync and no scheduled refresh".
The live-lookup ban stays: the app never fetches a price while a player uses
it. "No scheduled refresh" becomes "no runtime refresh", and the constraint
names the two ways the file moves — your local command or the weekly pull
request (REQ-251). Players still see prices as of the last merged and deployed
snapshot.

**What happens if you say no:** REQ-066 keeps forbidding a scheduled refresh,
which contradicts REQ-251.

Proposed diff — `PRD/sections/functional-requirements.md`, `### REQ-066`,
first Constraints item (line 1574):

```diff
-  - static committed snapshot: no live/real-time price sync and no scheduled refresh; the on-demand backend read serves the committed snapshot in memory and makes no external call (DEC-012 posture)
+  - static committed snapshot: no live/real-time price sync and no runtime refresh; the snapshot moves only when a refreshed artifact is committed — by the owner's local `npm run data:refresh-pr` (REQ-195) or the weekly scheduled cards-only pull request (REQ-251); the on-demand backend read serves the committed snapshot in memory and makes no external call (DEC-012 posture)
```

```diff
@@ ### REQ-066 — Dependencies @@
   - REQ-175
+  - REQ-251
   - data pipeline (`scripts/`)
```

The anchor line `  - REQ-175` occurs more than once in the file; this one is
the line directly above `  - data pipeline (\`scripts/\`)` inside REQ-066.

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11.

## NFR-013 — prices stay a snapshot, now refreshed weekly at build time

**What this decides:** whether the price-freshness rule allows the weekly
build-time refresh while keeping "no live price lookup".

**In plain terms:** NFR-013 is the rule that Trade Balancer prices are a
snapshot, not live: no price fetch while a player uses the app, no runtime
sync, and — today — "no automated/scheduled refresh", refreshed only through
the "human-approved data pipeline". This keeps every runtime ban and replaces
the scheduled-refresh ban: the snapshot is refreshed at build time, by your
local refresh or by the weekly job (REQ-251), and reaches players only when
that pull request merges and deploys. Four pages that describe the price
refresh get matching wording; none changes what a player sees except that the
`Prices as of <date>` line falls behind by a week at most instead of months.

**What happens if you say no:** NFR-013 keeps forbidding a scheduled refresh,
which contradicts REQ-251, and the four pages keep describing a refresh you
must remember to run.

Proposed diff — `PRD/sections/non-functional-requirements.md`, `### NFR-013`
(lines 213–229):

```diff
@@ ### NFR-013 — Constraints, second item (line 218) @@
-  - prices are a static build-time snapshot: no runtime price fetch, no runtime sync, and no automated/scheduled refresh; the committed snapshot is refreshed only through the human-approved data pipeline (`data:refresh` then `data:build`)
+  - prices are a static build-time snapshot: no runtime price fetch, no runtime sync, and no runtime refresh; the committed snapshot is refreshed only at build time through the data pipeline — by the owner's local refresh (`data:refresh` then `data:build`, wrapped by `data:refresh-pr`, REQ-195) or by the weekly scheduled cards-only workflow (REQ-251) — and reaches players only when that pull request merges and deploys
@@ ### NFR-013 — Dependencies @@
   - REQ-175
   - FLOW-025
+  - REQ-195
+  - REQ-251
```

The anchor lines `  - REQ-175` / `  - FLOW-025` are the last two Dependencies
of NFR-013 (lines 228–229).

Companion edit — `PRD/sections/integrations-and-data.md`, `## Trade Balancer
Data Strategy`, line 327:

```diff
-- the artifact records a snapshot date; prices are a static build-time snapshot with **no runtime price fetch and no runtime sync** — refreshed only via the human-approved `data:refresh` then `data:build` (DEC-012 posture, NFR-013)
+- the artifact records a snapshot date; prices are a static build-time snapshot with **no runtime price fetch and no runtime sync** — refreshed only at build time via `data:refresh` then `data:build`, run by the owner locally or by the weekly scheduled cards-only workflow (DEC-012 posture, NFR-013, REQ-251)
```

Companion edit — `PRD/sections/system-map.md`, `### Printing-price artifact
build`, Summary (line 452). The line is long; only its last two sentences
change. Exact text replaced (occurs once in the file):

```
Static snapshot, human-approved refresh, served on demand by the backend with no runtime network call. Its standing refresh cadence is a weekly one-command local script the owner runs (`npm run data:refresh-pr`), which runs the `data:refresh` → `data:build` pipeline and, when a committed artifact changed, opens a pull request to `main` the owner merges (REQ-195).
```

Replacement:

```
Static snapshot, refreshed at build time, served on demand by the backend with no runtime network call. Its standing refresh cadence is a weekly scheduled GitHub Actions run (REQ-251) that refreshes and rebuilds the card-side artifacts and, when one changed, opens a pull request to `main`; the owner's one-command local script (`npm run data:refresh-pr`, REQ-195) still runs the full `data:refresh` → `data:build` pipeline, rules included, on demand.
```

Same entry, `- Lives in:` and `- Backed by:` (lines 453–454):

```diff
-- Lives in: `scripts/build-card-detail-by-oracle-id.mjs` → `apps/backend/data/cardDetailByOracleId.json.br` + `apps/backend/data/cardPrintingPricesByOracleId.json.br` (wired into `npm run data:build`); weekly refresh-and-PR wrapper `scripts/refresh-and-open-pr.mjs` (wired as `npm run data:refresh-pr`, runs the `data:refresh` → `data:build` pipeline then opens a pull request to `main`)
-- Backed by: REQ-066, REQ-175, NFR-013, REQ-195
+- Lives in: `scripts/build-card-detail-by-oracle-id.mjs` → `apps/backend/data/cardDetailByOracleId.json.br` + `apps/backend/data/cardPrintingPricesByOracleId.json.br` (wired into `npm run data:build` and `npm run data:build-cards`); refresh-and-PR wrapper `scripts/refresh-and-open-pr.mjs` (wired as `npm run data:refresh-pr`, runs the `data:refresh` → `data:build` pipeline then opens a pull request to `main`; run weekly with `--cards-only` by `.github/workflows/data-refresh.yml`)
+- Backed by: REQ-066, REQ-175, NFR-013, REQ-195, REQ-251
```

Companion edit — `PRD/sections/trade-balancer/README.md`, `### Prices and
freshness` (lines 144–153):

```diff
 - Built: prices come from a committed printing-price snapshot served by the
   backend on demand, one card at a time — on a manual search when the player
   taps that card's suggestion, on a scan when the card is added — and cached
   for the rest of the session — there is no live or real-time lookup, no
-  runtime sync, and no up-front bulk download. The snapshot is refreshed on a
-  weekly cadence by a one-command local script the owner runs
-  (`npm run data:refresh-pr`), which opens a pull request to `main`; merging it
-  and deploying moves the `Prices as of <date>` line forward. The artifact is
-  documented in `data/cardPrintingPrices.md`. (REQ-066, REQ-145, REQ-175,
-  NFR-013, FLOW-025, REQ-195)
+  runtime sync, and no up-front bulk download. The snapshot is refreshed every
+  week by a scheduled GitHub Actions run that opens a pull request to `main`
+  with the new cards, prices, rulings and combos (the owner can also run the
+  same refresh by hand with `npm run data:refresh-pr`); merging it and
+  deploying moves the `Prices as of <date>` line forward. The artifact is
+  documented in `data/cardPrintingPrices.md`. (REQ-066, REQ-145, REQ-175,
+  NFR-013, FLOW-025, REQ-195, REQ-251)
```

Companion edit — `PRD/sections/trade-balancer/README.md`, `## Rejected
alternatives and deferred scope` (lines 228–232):

```diff
 - **Live / real-time price sync — closed door.** Pricing was narrowed into scope
   only as a static build-time snapshot (`no live/real-time price sync`); there is
-  deliberately no runtime fetch or scheduled refresh. The on-demand backend read
-  serves that same static snapshot from memory — it is not a live lookup.
-  (NFR-013)
+  deliberately no runtime fetch or runtime refresh. The weekly scheduled data
+  refresh (REQ-251) is a build-time pull request, not a sync: the app still
+  reads only what is committed and deployed. The on-demand backend read serves
+  that same static snapshot from memory — it is not a live lookup. (NFR-013)
```

Companion edit — `PRD/sections/trade-balancer/data/cardPrintingPrices.md`,
`- Backed by:` (line 7):

```diff
-- Backed by: REQ-066, REQ-175, NFR-013, REQ-195 (and the `CardPrintingPrice`
+- Backed by: REQ-066, REQ-175, NFR-013, REQ-195, REQ-251 (and the `CardPrintingPrice`
```

Same file, `## Why it is a corpus, not a feature spec` (lines 29–30):

```diff
-  — the retired `scripts/build-card-prices.mjs` no longer exists); the upstream
-  bulk is refreshed via `npm run data:refresh` (the Scryfall download is
-  human-approved before it runs).
+  — the retired `scripts/build-card-prices.mjs` no longer exists); the upstream
+  bulk is refreshed via `npm run data:refresh` (the Scryfall download runs only
+  when the owner runs it, or when the weekly scheduled workflow committed to
+  `main` does, REQ-251).
```

Same file, `## Where it comes from and how it is built` (lines 52–59):

```diff
 - **Static snapshot, no runtime sync:** the committed file is the only source at
   runtime. There is no live price fetch, no runtime sync, and no scheduled
-  runtime refresh. Refresh happens solely through the human-approved pipeline
-  (`data:refresh` → `data:build`); its standing cadence is a weekly one-command
-  local script the owner runs (`npm run data:refresh-pr`), which runs that
-  pipeline and, when an artifact changed, opens a pull request to `main` the
-  owner merges — the runtime still reads only the committed artifact (DEC-088,
-  NFR-013, REQ-195).
+  runtime refresh. Refresh happens solely at build time through the data
+  pipeline (`data:refresh` → `data:build`); its standing cadence is a weekly
+  scheduled GitHub Actions run that refreshes the card-side artifacts and, when
+  one changed, opens a pull request to `main` (REQ-251), and the owner can run
+  the full refresh by hand with `npm run data:refresh-pr` (REQ-195) — the
+  runtime still reads only the committed artifact (DEC-088, NFR-013).
```

- Verdict: accept
- Reason: Owner accepted in session, 2026-12-11.

## Blocker questions

None. The one unanswered question — whether the weekly pull request merges
itself — fails the blocker test: REQ-195's owner-merges rule gives a basis for
"off", and "off" is put to you openly in REQ-253 and can be flipped later with
one setting. Full test in `DESIGN-BRIEF.md`, "Answers to the open question".
