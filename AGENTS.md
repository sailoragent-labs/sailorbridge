# Get your first reply on your phone

[SailorBridge](README.md) · [Install on your phone](docs/install-the-app.md) · [If you're stuck](docs/troubleshooting.md)

[English](AGENTS.md) · [简体中文](docs/zh-CN/AGENTS.md) · [日本語](docs/ja/AGENTS.md) · [한국어](docs/ko/AGENTS.md) · [Deutsch](docs/de/AGENTS.md) · [Français](docs/fr/AGENTS.md) · [Español](docs/es/AGENTS.md) · [Português (BR)](docs/pt-BR/AGENTS.md) · [Bahasa Indonesia](docs/id/AGENTS.md) · [हिन्दी](docs/hi/AGENTS.md)

## Connect a Machine

1. Use a Mac or Linux computer you control, with Git installed. [Register](https://app.sailorbridge.com/register) with an available free numeric Captain ID. Sign in on your phone with the same ID before you leave.
2. Open [pairing](https://app.sailorbridge.com/hosts/pairing) on the computer. Copy the install command into its terminal. Enter the eight characters it prints on the pairing page and tap **Pair**.
3. Check the name and system. Read the notice. Assistants can change files with the permissions of the user running `sail`. If the details match and you accept, tap **Approve Machine**. Wait for the client to check in. Under **Machines**, look for **Online**.

Keep the computer awake and online with `sail` running.

## Start a Project

Choose **Start a Project** on that computer. Pick one way to chat.

- Already working in tmux? Choose the window running your assistant. Check its folder. For a new session, run `tmux new -s shop` in the project folder, start OpenCode or another CLI inside it and refresh the list.
- For a direct connection, choose **Start from a Folder** with Claude Code, Codex or Antigravity CLI (AGY) signed in on that computer. Choose a recent local folder or enter the full path shown by `pwd` there.

## First reply

Check the project name and tap **Start Chatting**. Open **Chats** on your phone, pick the project and send this as a normal message.

> Which computer and project folder are you using? Please leave all files alone.

Check the computer and folder in the reply. If you picked a tmux window, that reply confirms the connection. If it stalls, check **Live terminal** for a permission request. Approve only actions you understand.

## If you're stuck

Expired code? Run `sail login`. Offline? Check `sail host status` on the computer.

[Machines](docs/machines.md) · [Chats · tmux](docs/chat.md) · [Troubleshooting](docs/troubleshooting.md)
