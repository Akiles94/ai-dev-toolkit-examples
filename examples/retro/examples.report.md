# Retro · 2026-12-01 · since the start of the history

> Commits examined: 34 · Candidates read: 6 of 6 · History: complete (the two «not traceable» commits were opened too, to place them)

## What went wrong

Corrections without a test: 4 of 6 (67%) · in a chain: 0 of 6 · where a lesson existed: 1 of 6 (17%) · median age of corrected lines: 0 days (n = 6, git history and rules files). Of the 6 candidates, 3 are not product corrections: `9294c30`, `c162d97` and `2d464d1` are example re-renders and toolkit re-syncs (config and templates), and `c043ebf` is a feature commit flagged only because its stub was replaced. They are not counted below. The real corrections are the four QA findings fixed in SHOP-41.

| Mistake | Cases | Caught by | A lesson existed | Earliest stage |
|---|---|---|---|---|
| A message tied to one action stays on screen after the person moves on (QA-01) | 1 · `c043ebf` → `920a964` | QA (pass 1) | no | Refiner: the spec gave the message at the failed add (R6) and not when it ends |
| A JSON body that is `null` or unparsable answers 500, not 400 `INVALID_ITEM` (QA-02) | 1 · `f5f37a5` | QA (pass 1) | yes (`AGENTS.md`: «Errors are status codes with a JSON `{ "error": "CODE" }`») | Builder, by a mechanical check: a test for malformed bodies on every JSON route |
| The page is built for desktop only; on a phone the cart is below the fold and adding shows nothing (QA-03) | 1 · `c043ebf` → `8694974` | QA (pass 1) | no | Refiner: the spec has no requirement for phone widths |
| The fix for QA-03 clipped the last cart line on a phone (QA-05) | 1 · `8694974` → `5549861` | QA (pass 2) | no | Not enough data: one case. Same family as QA-03 (layout seen only in a browser) |

Not enough data on any single mistake (every row is under `retro.minCases`): the cases are listed, no trend is claimed. Same family, QA-03 and QA-05 (phone layout), 2 cases; the other two are one case each.

Chains: none (0 of 6). The two commits `8694974` and `5549861` are «not traceable» to a corrected line in the digest (they only add CSS), so they are counted by their subject and by the QA report, not by blame.

Not read as corrections: `9294c30` (demo start moved to `demo.start`, video re-rendered), `c162d97` and `2d464d1` (agent and template files taken again from the toolkit). These are re-syncs from a newer toolkit and re-rendered output, not defects of this project's process.

## Cost and model

Unknown. The digest has no cost rows for either block (`rows: []`, source «estimated», total $0): no session records were found. `examples/*/README.md` hold measured costs by hand (workflow $1.43, storefront $1.65, demo $0.28), but the retro does not read them as records, so no model advice is made.

| Block | Passes | Findings | QA passes | Cost |
|---|---|---|---|---|
| feat-SHOP-40-storefront | S1 1 · S2 1 · S3 1 | 4 medium, 1 note (QA) | 2 | unknown |
| fix-SHOP-41-storefront-qa-findings | S1 1 · S2 1 · S3 1 · S4 1 | none | 1 | unknown |

Defect cost by stage: reviewer 0 defects · QA 5 defects · after the merge 0 (none measured: no cost recorded). Every defect of SHOP-40 reached QA, none was found by the reviewer: 0 of 5 caught at review. That is 5 cases, enough to say it, not enough to say why.

## Lessons judged

- None (no `.aidt/lessons/` exists yet; `aidt retro lessons --check`: 0 lessons). The only existing rule that covered a mistake is the line in `AGENTS.md` about errors, which did not stop QA-02: see R1.

## Proposals

### R1 · Builder · mechanical check
**Change:** a test in `tests/server-items.test.ts` (or a new `tests/server-errors.test.ts`) that, for every route that reads a JSON body, sends `null`, `not json{`, `[]`, `"text"` and `123`, and asserts a 4xx with `{ "error": "<CODE>" }` and never 5xx. Written as a table over the routes, so a new body route is added to it. `f5f37a5` added the cases for `POST /carts/:id/items` only; this makes the rule cover the routes that come next (carts, checkout).
**Evidence:** `f5f37a5` (QA-02: 500 `INTERNAL` for `null` and `not json{`); the `AGENTS.md` line on errors existed and did not stop it («a lesson existed»: it did not work, so the route is a check, not more text).
**Worked if:** the next route that reads a body ships with its malformed-body rows in the table, and QA's hostile walk finds no 5xx. Judged at the next retro.

### R2 · Refiner · lesson
**Change:** an entry in `.aidt/lessons/general.md`, stage `refine`: «For every message, notice or error the page shows, the spec states when it ends (the next action, a filter change, a reload) and not only when it appears.»
**Evidence:** `c043ebf` → `920a964` (QA-01, spec R6 gave only the moment of the failed add); QA pass 1, `.aidt/tasks/feat-SHOP-40-storefront/qa/block-storefront.md`.
**Worked if:** the next spec with a visible message states its end, and QA reports no stale message. One case: **not enough data** to call it a trend; propose it as a cheap question, not as a rule.
**Why not mechanical:** a test can check `messageAfter` once the rule is written (it now does, in `tests/shop-view.test.ts`), but no tool can see that a spec left out when the message ends: it depends on what the spec meant.

### R3 · Refiner · lesson
**Change:** an entry in `.aidt/lessons/general.md` (stages `refine`, `plan`, applies to `public/`): «A spec for a page names the narrow-screen behaviour (phone width) for every region the person needs after an action: what is in view, what scrolls, what shows the result.»
**Evidence:** `8694974` (QA-03: cart below the fold on a phone, spec had no phone requirement) and `5549861` (QA-05: the fix for QA-03 clipped the last line). 2 cases, one family: **not enough data** for a trend (`retro.minCases` not met); the two cases are listed.
**Worked if:** the next page task has a phone requirement in its spec, and QA's first pass finds no phone-layout finding.
**Why not mechanical:** layout is only visible in a browser; no unit test sees a clipped button. The check that does exist is the QA walk at phone width (`walks/09`, `walks/10`), already in the workflow. A proposal to add a visual-regression tool is not made: it would be a new dependency in a repository that has none.

### R4 · Setting · none (observation, no change proposed)
**Change:** none. All 5 defects of SHOP-40 were found by QA and none by the reviewer (0 of 5). No change is proposed: the four mistakes were not visible in the diff (an unspecified end of a message, an unspecified phone layout, a missing guard that only a hostile request shows). The reviewer cannot be asked to find what the spec never said.
**Evidence:** digest `defectCosts` (reviewer 0, QA 5); the four rows above.
**Worked if:** not applicable. Re-read at the next retro with measured cost: if the reviewer again finds nothing while QA finds findings, then ask whether the review pass is worth its tier. Not enough data now, and no cost is recorded.

## Rejected before

- None
