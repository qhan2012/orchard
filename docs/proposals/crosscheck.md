# Proposal: crosscheck, minimal version

Status: **proposal for the person's review, 2026-11-19. Not agreed. Nothing here is built.**
This replaces the first version of 2026-11-15/16 (gates for each
experiment, watch lists, thresholds). The person judged that version
over-engineered. This version adds only what the person asked for. More
comes only when a real task shows the need (section 7).

## 1. Problem

Today a check reads status only: herdr state, the worklog tail, and whether
a summary exists. Nobody checks the **content** of a worker's work:

- A worker can misread the plan and work for hours on the wrong goal.
- A summary can state a number that the logs do not show.

The person also wants each status report to show the latest metrics.

## 2. What this adds

| # | Addition | Cost |
|---|---|---|
| 1 | **Plan review**: the worker restates the plan and breaks it down. A fresh context checks it once, before the first long run. | one review per task |
| 2 | **Result review**: before the master reports `done`, a fresh context checks that each number in the summary is in the logs. | one review per task |
| 3 | **Metrics in the light check**: each `/check` report shows the newest metrics. | one `tail` per check |

Two levels of check:
- `/check` (light) runs on the cadence. It reads status and metrics, and it
  sees when a review waits.
- `/review` (deep) runs only when a review waits, or when the person asks.
  It never runs on a clock.

Both run in a subagent, so neither fills the master's context.

## 3. What the worker does

The master adds these lines to the plan Constraints at publish (text in
`.claude/skills/publish/blocks.md`). The harness does not change.

- "After your first research, write `reports/plan.md`: (1) the goal,
  success criteria, verifier, scope boundary, and constraints in your own
  words; (2) what you will not do; (3) your questions, each with the default
  answer that you will use; (4) your task list, each task with its done
  condition. Then go on with research, setup, and smoke tests. Start no long
  run until `reports/plan.review.md` says `pass`. If it says `revise`, change
  `reports/plan.md` and wait again."
- `experiment` only: "Append each metric that a run reports to
  `reports/metrics.log`, one line per reading:
  `<time>  <code name>  name=value ...`. Do not edit old lines."
- "In the summary, give the file and the command that show each number."

A **long run** is anything that is not a smoke test. The worker decides;
the plan review can correct it.

Example `reports/metrics.log`:

```
2026-11-15T14:20  lr-sweep  step=4000  val_loss=2.31  tok_per_s=5120
2026-11-15T14:50  lr-sweep  step=6000  val_loss=nan   tok_per_s=5090
```

## 4. Light check: `/check` additions

- **Metrics.** `tail -n 40 W/reports/metrics.log`. Report the newest value
  of each metric for each code name, with its step and age. Write the same
  line to the new task-file field `metrics:`. No comparison: the person
  judges the numbers.
- **Review waiting.** `reports/plan.md` exists and `reports/plan.review.md`
  does not, or is older: report `review: plan waiting`. A summary exists and
  `reports/summary.review.md` does not, or is older: report
  `review: result waiting`. In the second case the status is still `done`,
  but see section 6.

The report for each task grows from 8 to at most 10 lines:

```
lr-sweep-debug | running | was running | box1
latest: iteration 4, sweep 3 of 5 running
metrics: lr-sweep step=6000 val_loss=nan tok_per_s=5090 (10 min ago)
review: plan waiting
```

## 5. Deep check: `/review <task> plan|result`

A new skill with `context: fork`. It **reads, decides, writes one file, and
reports**. It does not prompt, start, or stop an agent.

1. Read the plan (`README.md § Project Scope` in the workspace) and the
   file under review.
2. Check the list:

   | Review | Checklist |
   |---|---|
   | `plan` | Each plan item is there and means the same as the plan; nothing is added or dropped. Each default answer agrees with the plan. Each success criterion has a task. A smoke test comes before the first long run. |
   | `result` | Each number in the summary is in the named file (run the named command). Each success criterion is answered yes or no. No scheduler job named `<task>-*` still runs. |

3. **Each item needs evidence**: a file and line, or a command and its
   output line. An item without evidence is `not checked`. The verdict is
   `pass` only if no item is `fail` or `not checked`.
4. Write `reports/plan.review.md` or `reports/summary.review.md` in the
   workspace: the verdict (`pass` or `revise`), the checklist with
   evidence, and the required changes.
5. Return at most 6 lines: task, review, verdict, failed items.

## 6. What the master does

| Report | Master does |
|---|---|
| `review: plan waiting` | Run `/review <task> plan`. |
| plan `pass` or first `revise` | If the worker is idle, prompt "Read reports/plan.review.md and continue." If it works, nothing: it finds the file. |
| plan `revise` a second time | Tell the person the failed items. Do not prompt the worker. |
| `review: result waiting` | Run `/review <task> result`. Do not report `done` yet. |
| result `pass` | Report `done` with the result. Publish a follow-up (`then:`) only now. |
| result `revise` | Report `done` with the failed items on the first line. No follow-up starts by itself. The person decides. |
| `metrics:` | Give it to the person as part of the report. |

Which tasks have reviews:

| Task | Plan review | Result review | Metrics |
|---|---|---|---|
| `experiment` | yes | yes | yes |
| `research` | yes | yes | no |
| adopted | no | no | only if the person's agent writes `reports/metrics.log` |

The person can turn the reviews off for one task on the launch card.

A waiting review is seen only by a check. So a task with reviews needs a
check cadence, or the master must check when the person asks. The launch
card says so.

## 7. Not in this version

Each item comes back only when a real task shows the need:

| Left out | Add it when |
|---|---|
| A review before each experiment (design, cost, baseline) | a run wastes compute because its design was wrong |
| Watch lists and automatic metric comparison | the person misses a bad metric in the reports |
| Cost thresholds for the person's approval | a run costs more than the person accepts |
| Detection of a long run without a passed plan | a worker ignores the rule |
| More than one `revise` round for the result | a result fails for a reason that the worker can fix alone |

## 8. Changes if approved

| File | Change |
|---|---|
| `.claude/skills/review/SKILL.md` (new) | section 5 |
| `.claude/skills/check/SKILL.md` | section 4; report of up to 10 lines |
| `.claude/skills/publish/` | the constraint lines of section 3 (`blocks.md`); one launch-card line `Reviews: on` |
| `CLAUDE.md` "After a check" | section 6 |
| `tasks/TEMPLATE.md` | field `metrics:` |
| `DESIGN.md` | a short section 5b |
| `README.md` | seven skills |

`/fallback` needs no change: it already copies `reports/`, so the review
files move with the task.

## 9. Known limits

- **Instructions only.** A worker can start a long run before the plan
  review. A later check does not detect this.
- **Same model.** The reviewer has a fresh context but, by default, the same
  model as the worker.
- **Metrics are what the worker writes.** The light check trusts
  `metrics.log`. The result review checks the summary numbers against the
  logs, not each metrics line.
- **Delay.** A waiting review costs up to one check interval.
- **Not run on a real machine**, like the rest of this repo. Do
  `docs/first-run.md` first.

## 10. Open questions

| # | Question | Recommended default |
|---|---|---|
| 1 | Result review fails: report `done` with the failure, or hold `done` until the person answers? | Report `done` with the failure on the first line |
| 2 | Metrics format: `metrics.log` as in section 3? | Yes |
| 3 | Reviews on by default for `experiment` and `research`? | Yes |
