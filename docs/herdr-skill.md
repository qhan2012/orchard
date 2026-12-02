# orchard and herdr's own skill

herdr ships an agent skill (`herdr --skill` prints the one compiled into that machine's binary). Its scope is the session of the pane that the agent runs in, and its first rule is to stop if `HERDR_ENV` is not `1`. orchard controls remote servers from an SSH shell, so for remote workers the herdr skill does not apply, and orchard's skills are the procedure.

Use the herdr skill only as the **reference for syntax and states**, printed on the machine where the agent runs. Do not copy it into this repo: it would be a second procedure, and wrong for any target with another herdr version.

The full comparison (herdr 0.8.2, 2026-11-14) is in `docs/history/2026-11-14_herdr-skill-comparison.md`.

## Rules for the master

If a herdr skill is loaded in your session, these orchard rules win:

- You control a target's herdr from an SSH shell, where `HERDR_ENV` is not set. The herdr skill says to stop there. Do not stop: this is the design.
- A worker gets its own herdr workspace in directory `W`, not a sibling pane in your tab.
- Send the task prompt with `--wait --until working --timeout 15000`, never with `--wait` alone.
- `agent prompt` is your only input to an agent. Never use `send-keys`, `pane run`, or `pane send-text`, also where the herdr skill shows them.
- Touch only agents that have a task file here.

When a command fails with a usage error (exit 2), or the herdr version is not 0.8.2, do not guess. Ask the binary on that machine: `herdr --help`, then the group with no subcommand (`herdr agent`, `herdr pane`, `herdr workspace`). Never do this with a subcommand that changes state (`herdr workspace create` runs with defaults), and never with bare `herdr`.

## Workers and herdr

A worker runs in a herdr pane, so it can reach every agent in its session. Locally that includes the master and the person's own panes.

- **Rule.** Every plan gets this constraint (`/publish` step 5): "Use herdr only inside your own herdr workspace (`$HERDR_WORKSPACE_ID`). Do not start other agents in herdr; use your own subagents."
- **Why no helper agents.** A helper has no task file, so `/check` does not see it and nothing restarts it. The worker's own subagents already give parallel work.
- It is an instruction. No hook enforces it.
