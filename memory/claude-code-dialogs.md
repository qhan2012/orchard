---
name: claude-code-dialogs
description: Claude Code first-start dialogs and how to pre-accept them
type: reference
---
Tested on Claude Code 2.1.328 in an isolated HOME, interactive start in a pty (2026-11-19). Docs: code.claude.com/docs/en/permissions, /settings, /claude-directory, /permission-modes.

- A new folder shows "Quick safety check ... Yes, I trust this folder". `projects["<abs path>"].hasTrustDialogAccepted: true` in `~/.claude.json`, written before the start, skips it. (verified 2026-11-19, pty test)
- Trust on a folder that is not a git repo covers its subfolders (`myworks/task-a`, `myworks/task-b/sub`), but not a git repo inside it (`myworks/task-git` asked again). orchard workspaces have no `.git`, so trust on `<workdir>` covers them. (verified 2026-11-19, pty test)
- `--dangerously-skip-permissions` does not skip the trust dialog. It shows its own one-time warning, "Yes, I accept". `"skipDangerousModePermissionPrompt": true` in `~/.claude/settings.json` skips it. (verified 2026-11-19, pty test)
- `claude -p` shows neither dialog, but it is not interactive, so it cannot run as a herdr worker. (verified 2026-11-19, docs security and headless)
- The docs describe editing `~/.claude.json` only as a manual way to trust a folder, not as an interface for scripts. Trust in the home directory itself is never saved. (verified 2026-11-19, docs permissions and security)
- Bypass mode is refused as root, except in a sandbox that Claude Code recognizes (this cloud container ran it as root). (verified 2026-11-19, docs permission-modes and pty test)
