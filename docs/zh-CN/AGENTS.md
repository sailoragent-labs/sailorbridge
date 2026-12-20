# 手机上的第一条回复

[SailorBridge](README.md) · [手机安装](install-the-app.md) · [没收到回复？](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## 连接机器

1. 准备一台自己能管理、装有 Git 的 Mac 或 Linux 电脑。[注册](https://app.sailorbridge.com/register)时选一个可用的免费数字船长号。出门前，先在手机上用同一个号登录 SailorBridge。
2. 在电脑上打开[配对页](https://app.sailorbridge.com/hosts/pairing)，复制安装命令到这台电脑的终端运行。把显示的 8 位配对码填回网页，点 **配对**。
3. 核对电脑名称和系统，读完权限提示。助手能以运行 `sail` 的用户身份改动文件。确认无误并同意后，点 **批准机器**。等客户端连上，在 **机器** 里确认它已 **在线**。

电脑别休眠，保持联网，别退出 `sail` 和要用的助手。

## 开始项目

点 **开始项目**，选这台电脑，下面两种方式任选一种。

- 已经在用 tmux？选助手所在的窗口，核对它当前的文件夹。要新开一个会话，可以在项目文件夹里运行 `tmux new -s shop`，在里面启动 OpenCode 等命令行工具，再刷新列表。
- 要直接用 Claude Code、Codex 或 Antigravity CLI（AGY），先在这台电脑上登录助手，再点对应账号的 **从文件夹开始**。选最近用过的文件夹，或填入在项目文件夹里运行 `pwd` 看到的完整路径。

## 收到第一条回复

核对项目名称，点 **开始聊天**。在手机的 **聊天** 里打开这个项目，直接发一句。

> 你现在用的是哪台电脑、哪个项目文件夹？先别改文件。

在原对话里核对回复中的电脑和文件夹。收到窗口的第一条回复就说明接通了。迟迟没回时，点 **实时终端** 看工具是否在等授权。只批准你看懂且同意的操作。

## 没收到回复？

配对码过期就运行 `sail login`。电脑离线时，在电脑上用 `sail host status` 查连接。

[机器](machines.md) · [聊天 · tmux](chat.md) · [故障排查](troubleshooting.md)
