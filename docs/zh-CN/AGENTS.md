# 手机上的第一条回复

出门前先用手机确认连对了项目。一台电脑就够，直接聊天，不用先分工或设置流程。

[SailorBridge](README.md) · [手机安装](install-the-app.md) · [没收到回复？](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## 连接机器

1. 准备一台自己能管理、装有 Git 的 Mac 或 Linux 电脑。[注册](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide)时选一个可用的免费数字船长号。出门前，先在手机上用同一个号登录 SailorBridge。
2. 在电脑上打开[配对页](https://app.sailorbridge.com/hosts/pairing)，复制安装命令到这台电脑的终端运行。把显示的 8 位配对码填回网页，点 **配对**。
3. 核对电脑名称和系统，读完权限提示。助手能以运行 `sail` 的用户身份改动文件。确认无误并同意后，点 **批准机器**。等客户端连上，在 **机器** 里确认它已 **在线**。

电脑别休眠，保持联网，别退出 `sail` 和要用的助手。

## 开始项目

点 **开始项目**，选这台电脑，下面两种方式任选一种。

- 选一个 tmux 窗口，确认当前活动窗格里跑着 Codex、Claude Code、Antigravity CLI、OpenCode 或 GitHub Copilot CLI。沿用原来的设置，SailorBridge 不另选模型，也不查额度。要新开一个会话，可以在项目文件夹里运行 `tmux new -s shop`，在里面启动 OpenCode 等命令行工具，再刷新列表。
  核对活动窗格和所在文件夹。保持 tmux 和助手运行。
- 要直接用 Claude Code、Codex 或 Antigravity CLI（AGY），先在这台电脑上登录助手，再点对应账号的 **从文件夹开始**。选最近用过的文件夹，或填入在项目文件夹里运行 `pwd` 看到的完整路径。

## 收到第一条回复

核对项目名称，点 **开始聊天**。在手机的 **聊天** 里打开这个项目，直接发一句。

> 你在哪台电脑、哪个文件夹里？请不要做任何改动。

把回复里的电脑名和 **机器** 里的名称对一下，再看路径是否和目标文件夹里 `pwd` 的输出一致。对不上就先查收件人和文件夹，别急着派活。

如果选的是 tmux 窗口，收到它的第一条回复就说明接通了。迟迟没回时，点 **实时终端** 看工具是否在等授权。只批准你看懂且同意的操作。

## 没收到回复？

配对码过期就运行 `sail login`。电脑离线时，在电脑上用 `sail host status` 查连接。

[机器](machines.md) · [聊天 · tmux](chat.md) · [故障排查](troubleshooting.md)
