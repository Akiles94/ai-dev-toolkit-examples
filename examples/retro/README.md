# Retro: two real runs

The [`retro`](https://github.com/Akiles94/ai-dev-toolkit/blob/main/docs/retro.md) agent run on
two projects, kept in full: what `aidt retro` counted (no model, no tokens) and the report the agent
wrote from it, with what each run cost.

| Run | History | `aidt retro` | Agent | Cost |
|---|---|---|---|---|
| [ai-dev-toolkit](ai-dev-toolkit.report.md), git only | 175 commits (128 not merges), 28 `fix`, no `.aidt/` | 0.6 s: 24 `fix` analysed, 4 not traceable, the chain of five `fix(qa)` and chains of three in `demo` and `context` ([output](ai-dev-toolkit.aidt-retro.txt)) | 15 of 69 candidate diffs opened, 5 proposals, 4 of them tests | $0.51 · 1 min 10 s |
| [This repository](examples.report.md), full workflow records | 36 commits, tasks SHOP-40 and SHOP-41 with review guides and QA reports | 0.7 s: 3 review passes, QA 4 🟡 and 1 ℹ️, 0 caught by the reviewer, 0 after the merge, cost unknown ([output](examples.aidt-retro.txt)) | 6 of 6 opened, 4 proposals: a test over every JSON route (the `AGENTS.md` rule existed and did not stop QA-02), two refiner lessons, one observation | $0.52 · 1 min 0 s |

## How these were measured

- **Tool:** Claude Code on the web, one separate cloud session per project, model
  `claude-sonnet-5-5` (the agent's tier `balanced`), on 2026-12-01, with the toolkit at branch
  `claude/admiring-gates-ttg92l`.
- **No one answered:** the session was told the user had asked for the retro and to write its
  report with every proposal and stop. So the cost covers reading the digest, opening diffs, judging
  and writing proposals; approving them one by one, applying them and `aidt retro close` are not in
  it. Expect a few cents more for those.
- **Cost:** what Claude Code recorded for the session (`total_cost_usd`, at API list prices; most
  input tokens are cache reads). Time: the session's own turn duration.
- **Cost per block is unknown in both:** the session records of the blocks were on another machine.
  The report says so instead of estimating (R11).
- **Two fixes found by these runs** went into the toolkit before publishing: the examples report
  quotes `rows: []` and «total $0» for a block whose session records are elsewhere; `aidt retro`
  now says «cost and model unknown» there, as the reports already read it. A first run on
  ai-dev-toolkit also counted chains through every same-day rewrite («chain 15»); a chain now links
  one `fix` to another.
- One run each: expect some spread from run to run.
