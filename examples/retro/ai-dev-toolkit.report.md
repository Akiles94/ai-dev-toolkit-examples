# Retro · 2026-12-01 · since the start of the history (no earlier retro)

> Commits examined: 128 · Candidates read: 15 of 69 (54 counted, not opened; the digest listed all 69 within its budget, `more` = 0) · History: complete (unshallowed from origin/main before the run)

The 15 diffs opened are the heaviest by lines: 542eaea, 20bd137, 77b07ea, 3cda9ac, 0ee580d, cee2fa8, 2ebb496, 71a1373, 0316ac8, 738ab4e, 7d9b9c0, 1ff2f42, e832b23, ac293c9, ada90b3. Candidates the heaviest-first rule left out but that belong to the groups below (96b040f, 64a76ea, 4735646, 0d9b9d1, e78749c, 8063c28, b8572b7, b608358, 0abc8e2) were judged from their commit messages and stats, not their diffs. Read that way, those judgements are weaker.

Figures (digest, n = 69 candidates, source: git history, rules and lessons files):
- corrections without a test: 22 of 69 (32%)
- corrections in a chain: 12 of 69 (17%)
- corrections where a lesson existed: 0 of 69 (0%). There is no `AGENTS.md`, `CLAUDE.md` or lesson file (`aidt retro lessons --check`: 0 lessons), so this figure says nothing about whether lessons work.
- median age of corrected lines: 0 days. The history is one build-up, so there is no sign of old defects.
- not traceable to a commit (not counted): 9d454bc, b6abc34, 0aa39ef, 9ada328.
- No task records («tasks: not available»), no in-progress task.

## What went wrong

`retro.minCases` is 5 (toolkit default; the project config does not set it). Groups under 5 cases give the cases, no trend.

| Mistake | Cases | Caught by | A lesson existed | Earliest stage |
|---|---|---|---|---|
| A QA walk, pre-approved, could reach hosts outside `qa.origins`. The first fix confined only the page's routing, and each review round found another channel: redirects, SharedWorkers, WebRTC, sockets, `request` steps, tunnels, half-cut answers, an https app with a local certificate. A second thread, the walk's own output folder (`qa.output "."` emptied `src/`), came with it. | 5 (n=5): 20bd137, 7d9b9c0, ada90b3, 1ff2f42, 96b040f; a chain of 4–5 with d36a2f6 and 64a76ea. | reviewer, four rounds on 0.6.0 (F1–F32); 64a76ea by CI. | no | Planner: the plan never listed «every way out of the process». Behind it, Refiner: «what may a pre-approved walk reach?». |
| A started background process outlived or blocked the CLI: Ctrl+C and kill, Windows process tree, a start that dies at once (60 s wait), a failed start leaving the app running, detaching starts. | 3 (not enough data): 542eaea, 4735646, 0d9b9d1 | the demo review, then the reviewer | no | Planner: process lifecycle (signal, failed start, platform) was not in the plan. |
| The `aidt context` budget read Markdown by its own rules (imports, `#` inside fences, fence syntax, paths with line numbers), where CommonMark has precedents. | 3 (not enough data): 738ab4e, e78749c, 8063c28 | reviewer FAIL on c5c67ee, then later review | no | Builder: tests were written case by case, not from the spec's examples. |
| Walkthrough sections broke their limit or came out as 3–4 lines: found on real PRs, and a tests-mirror tree did not join its code. | 2 (not enough data): 71a1373, b8572b7 | the user, on real PRs | no | Reviewer/QA: nothing checked «no section exceeds the limit» on real input. |
| An export made too wide, then too narrow: `Tier`/`AgentContext`. | 2 (not enough data): b608358, 0abc8e2 | CI (knip) | no | Builder: the project's checks were not all run before the commit. |
| Not mistakes: refactors and moves (cee2fa8, 77b07ea, 3cda9ac, 0ee580d, 2ebb496, 0316ac8, e832b23, ac293c9) and features (the rest). 77b07ea added `architecture.test.ts`, which is the mechanical check that kept later moves safe. | 8 opened | n/a | n/a | n/a |

## Cost and model

unknown. The digest has no task records and no session records for this checkout, so there are no passes, findings or cost per agent. No model advice is possible: no change is proposed, and the retro will not guess one by feel.

## Lessons judged

- None. There are no lessons yet.

## Proposals

### R1 · Planner · mechanical check
**Change:** a table-driven test in `src/qa/qa-proxy.test.ts` (or `qa-walker.test.ts`) that lists every way a step can leave the machine (`go`, a page's `fetch`/XHR, a redirect hop, WebSocket, CONNECT tunnel, SharedWorker, `request` step) and asserts that a host outside `qa.origins` is refused and logged once. A new channel is a new row. Also an item in the plan check (`products/qa/…` plan check, read by the planner): «list every channel by which the thing can reach outside the process; each one is in the confinement test». The test comes first, the item second.
**Evidence:** 20bd137, 7d9b9c0, ada90b3, 1ff2f42, 96b040f (5 cases, four review rounds); 64a76ea.
**Worked if:** the next QA or demo feature that opens a network path ships with its row, and the reviewer's findings on it contain no new channel.
**Why not mechanical (for the plan-check item):** only a person can name the channels of a new feature; the test only guards the ones already listed.

### R2 · Builder · mechanical check (not enough data: 3 cases)
**Change:** one shared test helper for `src/demo/` that starts a real child process and asserts, after each of: a failed start, SIGINT/SIGTERM and a start that exits at once, that no child is left and the work folder is gone. The Windows tree kill stays behind an injectable `kill` and is tested as a unit.
**Evidence (cases, not a trend):** 542eaea, 4735646, 0d9b9d1.
**Worked if:** no later `fix(demo)` is about a leftover process.

### R3 · Builder · mechanical check (not enough data: 3 cases)
**Change:** drive the context budget's fence and path tests from a list of CommonMark examples, one row per example the reader meets (fence length, tildes, indentation, unclosed fence), instead of single cases.
**Evidence (cases, not a trend):** 738ab4e, e78749c, 8063c28.
**Worked if:** no further fix about how a Markdown construct is read.

### R4 · Reviewer / QA · mechanical check (not enough data: 2 cases)
**Change:** a property test on `walkthrough-plan`: for any list of files and limit, no section is over the limit and none is under a minimum size unless it is the last. It would have caught b8572b7 and the 3–4 line sections.
**Evidence (cases, not a trend):** 71a1373, b8572b7.
**Worked if:** the next change to the planner finds its defects in the test, not on a real PR.

### R5 · Setting · text, held until there is data
**Change:** none yet. 22 of 69 corrections (32%) had no test, and there are no lessons, task records or session records to say why. Proposal: next retro, compare those 22 with the commits that added the corrected lines, and run `aidt retro` with task records on, so cost and passes per agent exist.
**Evidence:** digest figure, n=69.
**Worked if:** the next retro has per-agent cost.
**Why not mechanical:** the missing thing is data, not a code check.

## Rejected before

- None
