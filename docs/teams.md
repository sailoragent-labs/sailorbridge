[← SailorBridge](../README.md)

# Projects

Does a login link fail only on Linux? Ask Codex on your Mac what changed, then ask Claude Code on the server to check that case in the same project chat. The computers don’t need SSH access to each other.

When the project is already connected, go straight to **Chats**. Use **Chats** → **+** for a new project.

[First reply](../AGENTS.md)

Choose **Start a Project**. Pick the window running OpenCode or another assistant in tmux to reuse its tool and folder.

For a direct connection, choose **Start from a Folder** with Claude Code, Codex or Antigravity CLI (AGY) signed in on that computer. Choose a recent local folder or enter the full path shown by `pwd` there.

## Another computer

Select the project folder on each computer. The same repository can have a different Git URL on each one. Credentials stay on that computer.

In the same chat, open **Details** → **Add Computer to This Project**. Select or pair the second computer. Pick its running window, verify its folder and confirm. To use a folder alone, choose **Add Computer Only** and check the local path.

The new window starts in manual mode. Address it with `@`. Prepare the files and Git access on each computer yourself. A shared chat doesn’t clone your repository or sync files. Check the revision on each computer.

Ask each assistant for its computer, folder, branch and commit before comparing results. Check that both copies contain the change. Keep both computers awake and online with `sail` running.

[Machines](machines.md)

## Destination

**Details** → **Customize Project** → **Destination**

The new project form selects **Branch** for job commits. Review and merge the separate branch yourself. **Auto-Merge** tries to update the remote main branch. Check the actual branch or local commit in the report.

The choice applies to future jobs. If the push fails, the work stays on that computer. Read the report before retrying.

**Tasks** → **Delivery Report**

[Jobs](jobs.md) · [Write & Review](roles-and-rules.md) · [Chats · tmux](chat.md)

## Dispatch

**Details** → **Customize Project** → **Project Roles**

- In **Project Roles**, **Dispatch** controls new work. Choose **Paused** to hold queued jobs while running jobs continue. Choose **Normal** to let machines take queued jobs again.

**Customize Task Settings**

- **Concurrent Jobs** defaults to **Unlimited**, so your account’s concurrency limit applies. Choose **Set a Number** to cap this project’s running jobs. Lowering the number takes effect as running jobs finish.
