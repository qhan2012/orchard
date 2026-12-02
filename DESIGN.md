# orchard design

Status: agreed with the person on 2026-11-11 and 2026-11-12. Cut to decisions
and reasons on 2026-12-02. The skills in `.claude/skills/` and `CLAUDE.md` say
**how**; this file says **why**. If they differ, the skills win. Not yet run on
real machines (`docs/first-run.md`).

## 0. Goal

A master agent on the local machine plans, publishes, monitors, and closes
tasks. A task runs in a coding agent (a worker) inside herdr on a remote
machine, or locally if the remote kills agents. The master can also take
over an agent that the person started.

## 1. No code

The master is an agent and can run `ssh` and `herdr` itself. So orchard is a
harness repo: a machine list, task files, six skills, and `CLAUDE.md`.
Skills load only when used, so `CLAUDE.md` stays short. The one exception is
the guard hook (section 9). Add a script only when the same command fails
again and again.

## 2. Machines

`targets.yaml` has one entry per machine: how to get in (`enter`, always with
`-o BatchMode=yes`, so `ssh` never waits for a password), how to run inside a
scheduler job (`job_exec`), and where the agent runs (`runner`). Machine types
seen so far:

| Type | Get in | Agent can run |
|---|---|---|
| A: direct node | `ssh node` | on the node, or local |
| B1: jumper that can run agents | `ssh jumper`, then the scheduler | on the jumper, or local |
| B2: jumper for scheduler commands only | same | local only |

Config goes in `targets.yaml`. Reasons and quirks go in machine memory.

## 3. Tasks

`tasks/<task>.md` is the index of a task: where it runs, its status, its
counters. The plan in the workspace `README.md § Project Scope` is the source
of truth after publish, because the worker reads it there. The task name is
also the directory name and the herdr agent name, so one name rule serves all
three.

## 4. Publish

- **One review screen, one answer.** Launch card, plan, and directory with
  disk use. Three stops were too many.
- **The person reviews every new directory.** Commands cannot show quota,
  purge policy, or what compute nodes see. Preference: a disk that is not
  purged and that compute nodes see; then home; then home with a purged disk
  as `datadir`. The worklog and memory are the recovery state, so they never
  go on a purged disk.
- **The harness is pinned** (`HARNESS`: URL and full sha), not the latest
  main. All tasks in a batch get the same rules, and an upgrade is a reviewed
  one-line PR. Not a submodule (orchard needs no harness files locally) and
  not a vendored copy (it drifts). `.git` is removed, so nothing is pushed to
  the harness repo.
- **The plan says what, not how.** The worker researches how and goes on.
  Facts that the master needs for the plan come from a subagent.
- **Two kinds.** `experiment` works on one target, read and write.
  `research` runs locally (web access, no single target, safest for long
  sessions) and only reads targets. A new experiment that research asks for
  is a separate task, so analysis and changes to remote state stay apart.
- **Follow-up approved in advance.** Hours of research can lead straight into
  an experiment with no stop, because the person approves the follow-up and
  its limits at the research review. It stops if the proposal is missing or
  goes outside the limits.
- **Agent kind**: the person's request, then the target's `agent`, then
  `claude`. The master checks the CLI is installed and never changes the kind
  itself.
- **Workers skip permission prompts; `claude` workers use Opus 5.5** (the
  person's decisions, 2026-11-12). Nobody is there to answer a prompt. Cost:
  a worker can run any command as the person's account, and "read-only" is
  an instruction only.
- **First-start dialogs are pre-accepted** (2026-12-02). Claude Code asks
  "trust this folder" and, with the skip flag, "accept bypass mode". With the
  person's OK on first use of a target, `/publish` writes both answers ahead
  of time (trust for `<workdir>`, which covers every workspace because
  workspaces have no `.git`). This is not a documented interface, so the
  manual answer in the TUI stays as the fallback.
- **Runner `local`: the harness follows the agent.** The local workspace has
  the plan, reports, and memory; the remote has a plain work directory with
  code and full logs. Known cost: the agent edits remote code through SSH.

## 5. Monitor

- **Two signals**: herdr agent state, and the harness files in the workspace.
  The harness writes the summary only at the end, so **summary exists =
  done**.
- **Unreachable is not killed.** If `ssh` fails, the master knows nothing.
  No kill count, no restart.
- **A check runs in a subagent** (`context: fork`). It looks and records; the
  master acts on its short report. So a `/loop` that checks all night does
  not fill the master's context.
- **The person sets the cadence at runtime.** `/loop` ends with the session,
  so the cadence is also written to the task file.
- **Restart after a kill** uses the same short prompt plus "read the worklog
  first". The plan and progress are in files, so no session restore is
  needed.

## 6. Close, fallback, adopt

- **`done` is not `closed`.** At `done` the agent stays for questions; the
  person closes. Close copies the record back, collects lessons, and closes
  the worker's herdr workspace. The directory stays.
- **The master does not stop herdr servers.** A server belongs to a machine,
  not to a task, and an idle server costs almost nothing.
- **Fallback after 2 kills**: the task moves to a local agent that continues
  from the worklog, and the target's default runner becomes `local`.
- **The master runs inside the person's herdr** (session `default`), named
  `master`. Local workers sit next to it in one TUI. On a target, the master
  uses its own session `orchard`, apart from the person's sessions.
- **An adopted agent stays the person's.** The master checks and reads it,
  and changes it only when the person asks.

## 7. Memory and backup

- One memory file per machine (`memory/target-<name>.md`). Every entry ends
  with `(verified YYYY-MM-DD, <source>)`, because machine facts go stale.
- Memory goes down at publish (machine memory into the workspace) and up at
  close (only lessons that hold across tasks).
- This repo is public, so site data is gitignored. `/backup` copies it to a
  subfolder of a private repo that the person gives. A backup never removes
  files and a restore never overwrites, so a mistake on one side cannot
  destroy the other.

## 8. Not in scope

A Python package, a ledger, a fleet board, cross-model review, digests,
budgets, automatic memory search, hooks beyond section 9. Add one only when
a real need shows up.

## 9. Guard hook

Most rules need judgment, so they stay instructions. A hook is used only
where a mistake is costly, cannot be undone, and shows in the command text:

| Command | Decision | Why |
|---|---|---|
| `herdr ... send-keys` / `pane run` / `pane send-text` | deny | this is how an approval dialog gets answered for the person |
| `herdr ... server stop` / `session stop` | ask | it ends every agent in that server |
| `git add -f` / `--force` | deny | it can publish gitignored site data |

The hook matches text. It guards against a slip by the master; it is not a
security boundary, and it does not apply to workers.

## Open points

- herdr inside a scheduler job (agent on a compute node). Today the agent
  runs on the `enter` machine or locally.
- The in-house scheduler: its `job_exec` and how to list jobs by name at
  close.
- Helper agents for a worker: not built (`docs/herdr-skill.md`).

## Known limits

- Only the three hook rules are enforced. Every other rule, including all
  worker rules, is an instruction.
- A remote agent needs network access to its model API; without it, use
  `runner: local`.
- Agent CLI login cannot be checked by a command; the master asks.
- Resume after close needs the herdr integration of that agent.
- Site data has a backup only after the person gives a location.
