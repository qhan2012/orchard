# 2026-12-02 worklog

## 1. Revisit: what must be done, what to cut
- Request (user): revisit the repo and the pending work; find what is required and what can be cut; no over-engineering.
- Required: run `docs/first-run.md` (nothing is verified on a real machine); record the tested trust-dialog fix; decide PR #26 (pushed as a minimal draft, to wait for first-run).
- DECISION (user): do the cuts and the trust fix on a local branch, no push before review.

## 2. Pre-accept Claude Code's first-start dialogs
- Need (user): a remote worker stops at "trust this folder", and the person must open `herdr --remote` to answer it.
- Test (Claude Code 2.1.328, isolated HOME, pty): pre-written `hasTrustDialogAccepted` skips the trust dialog; trust on a non-git parent covers subfolders but not a nested git repo; `skipDangerousModePermissionPrompt` skips the bypass warning; `--dangerously-skip-permissions` alone does not skip trust. Facts in memory `claude-code-dialogs`.
- Change: `/publish` step 3 asks once per machine; step 7 runs a short script that only adds the two keys, at every publish. The manual "First-start dialog" path stays as the fallback. `docs/first-run.md` step 9 checks it.
- Script test: keeps other keys, second run changes nothing, files stay mode 600, invalid JSON stops it, and a real Claude Code under `myworks/` started with no dialog.

## 3. Cuts
- `DESIGN.md`: 504 to 165 lines. Kept decisions and reasons; the steps are in the skills and `CLAUDE.md`, which win if they differ.
- `docs/herdr-skill.md`: 89 to 27 lines (rules only). The line-by-line comparison moved to `docs/history/2026-11-14_herdr-skill-comparison.md`.
- Not cut: the six skills, the guard hook (its three rules tested again: deny, ask, deny, pass), `docs/first-run.md`, memory, `/backup`.
- BLOCKER: deleting 23 merged or abandoned remote branches was refused by the session's permission check. The person decides how to proceed.
