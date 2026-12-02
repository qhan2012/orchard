# orchard

A harness for a **master agent**. The master runs on your local machine. It plans, publishes, monitors, and closes tasks. Each task runs in a coding agent inside [herdr](https://github.com/ogulcancelik/herdr) on a remote machine, in a workspace made from [qhan2012/harness](https://github.com/qhan2012/harness). If a remote machine often kills agents, the agent runs locally and works on the remote through SSH.

There is no program here. The master uses `ssh` and `herdr` directly and follows six Claude Code skills. Read `DESIGN.md` for the full design.

## Quick start

```bash
cp targets.example.yaml targets.yaml     # edit; keep ProxyJump etc. in ~/.ssh/config
ssh -o BatchMode=yes <host> true         # the master never answers a password prompt
```

Workers run without permission prompts by default (`DESIGN.md` 4, "Workers skip permission prompts"). On the first `claude` worker on a machine, the master asks if it may pre-accept Claude Code's first-start dialogs there, so you do not have to answer them in the TUI. You choose the master's own permission mode when you start `claude`.

Start the master inside your own herdr (the default session is fine). The master and local workers then share that session, and herdr tells you when any of them needs you:

```bash
herdr                                    # your herdr, as you start it every day; in one pane:
cd <orchard checkout> && claude          # the master names itself `master` at start
```

On a target, the master starts its own herdr server in a session named `orchard`, apart from sessions that you run there.

Then tell the master what to do. Start the request with the kind ("Experiment on ...", "Research: ..."). To choose the worker's CLI, say it ("... with codex"); otherwise the default in `targets.yaml` applies, then `claude`. Before it makes anything, the master shows one review screen (launch card, plan, directory and disk use) and waits for your OK. For example:

- "Experiment on `box1`: find why the MoE run gives NaN. Use `files/run.log` and `files/config.yaml`." → `/publish`, kind `experiment`. Put a task's input files in `files/` first; the master moves them to `tasks/<task>/` and copies them to the worker
- "Research: compare the MoE runs on `corp` and `box1`, search for known causes, write a report." → `/publish`, kind `research` (local agent, reads the targets, web search)
- "Research why the MoE runs give NaN, then run the fix on `box1`. Check every 15 minutes." → a `research` task with a follow-up `experiment`. You approve both at one review; the experiment starts by itself when the research is done
- "Check all tasks." → `/check`
- "Check `moe-nan-debug` every 10 minutes until done." → `/loop 10m /check moe-nan-debug`
- "Close `moe-nan-debug`." → `/close`
- "Run this task locally instead." → `/fallback`
- "Take over the long run I started on `box1` in pane w2:p1." → `/adopt`

Before the first real task, do `docs/first-run.md` (about 15 minutes). It checks each thing that this repo has not yet seen on a live machine.

### Keep the master's context small

Many small questions fill the master's context, mostly with command output. The master keeps its state in files, so its context can be thrown away at any time.

| Your question | Use |
|---|---|
| About something the master already knows ("which target runs that task?") | `/btw <question>`: answered from the context, not added to the history, no tools |
| Needs a look at a machine or a task ("is box1's GPU free?") | Just ask. The master sends a subagent and keeps only the conclusion |
| A new topic, or a long session | `/clear`. Nothing is lost. The master then offers to start your `/loop` checks again |
| Not about orchard | A different Claude Code session, not the master |

This repo is public. Your machine list, task files, machine memory, and reports are gitignored and stay on your machine. To back them up, give the master a subfolder of a private repo: "Back up to `<clone path or repo URL>` `<subfolder>`" (`/backup`). Run one master session per checkout.

## Layout

```
.
├── DESIGN.md             # why: decisions and reasons (the skills say how)
├── HARNESS               # pinned harness repo + commit used for every task workspace
├── CLAUDE.md             # master rules (AGENTS.md, .cursorrules point here)
├── targets.yaml          # machine list (gitignored; see targets.example.yaml)
├── files/                # inbox (gitignored): put the files for a new task here
├── tasks/                # one <task>.md per task, its input files in <task>/ (gitignored); TEMPLATE.md
├── .claude/skills/       # publish, check, close, fallback, adopt, backup (the procedures)
├── .claude/hooks/        # guard.py + ../settings.json: three hard rules (needs python3)
├── memory/ + MEMORY.md   # target-<name>.md per machine (gitignored); entries end with (verified date, source)
├── reports/              # gitignored: YYYY-MM-DD_worklog.md; tasks/<task>/ = records copied back by /close
└── docs/                 # first-run.md (do this first); herdr-skill.md; history/ = design worklogs
```

## Project Scope

**Goal.** From one local machine, a master agent plans, publishes, monitors, and closes agent tasks on remote machines. It moves a task to a local agent when the remote kills agents, and it can take over an agent that the person started.

**Success criteria.**
1. Publish: after the person reviews the launch card, the plan, and the directory with its disk use, a task gets a workspace at `<workdir>/<task>/` (default `~/myworks/<task>/`) made from the harness, with the plan in `README.md § Project Scope`, and an agent that starts from it.
2. Monitor: a check gives the right status (`running`, `done`, `blocked`, `idle`, `killed`) from herdr and the workspace files.
3. Close: when the person closes a done task, its record is copied back, its lessons are in master memory, and its agent is closed. The workspace directory stays.
4. Fallback: after two kills, the task continues with a local agent from the last worklog entry.
5. Adopt: the master can monitor an agent that the person started by hand, and changes it only when the person asks.
6. The master never stops or changes something it did not start, unless the person confirms it.

**Verifier.** Run one real task through publish, check, done, and close on a direct node. Then one through fallback, and one through adopt.

**Scope boundary.**
- In scope: the machine list, task files, skills, memory.
- Out of scope: any code except the guard hook (see `DESIGN.md` 8 and 9), installing herdr or agents on targets, changing cluster configuration, merging code.

**Constraints.**
- The local machine has no scheduler. Scheduler commands run on the head or jumper.
- SSH uses the system `ssh`, so `~/.ssh/config` applies as is.
