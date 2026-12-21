# SailorBridge

人已经上了地铁，电脑里的 AI 还在等你回一句。打开手机上的项目聊天，看看谁在等你，问清出了什么事，直接回复。不用来回切换电脑，也不用在电脑之间配置 SSH。

[免登录，动手试试](https://www.sailorbridge.com/?lang=zh-CN) · [让自己的助手回第一条消息](AGENTS.md)

[English](../../README.md) · [简体中文](README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](../hi/README.md)

在模拟项目里点 **P**。Codex 说 20 项登录测试通过了 19 项，过期链接还能登录。选 **先修好再测**，等跑完点 **T**。这次演示里 20 项全过了，没上线。

<p align="center"><a href="https://www.sailorbridge.com/?lang=zh-CN"><img src="../images/gh-progress-zh-CN.png" alt="模拟聊天中 Linux 上的 Codex 报告登录测试通过 19/20，可选择修复过期链接问题再测" width="316" /></a></p>

## 在路上也能接着聊

在[项目聊天](chat.md)里问进度。想看原始输出或直接给窗口发按键，打开 **实时终端**。[用手机回复，定制 AI 键盘 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/away-preview-zh.mp4)

先问 Mac 上的 Codex 改了什么，再在同一聊天里用 `@` 选 Linux 服务器上的 Claude Code 窗口，请它查查失败的用例。[加一台电脑](teams.md) · [在一个聊天里指挥多台电脑 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/together-preview-zh.mp4)

派活前[看看已付费的订阅还剩多少额度](engine-accounts-and-pacing.md)。支持查询的无头账号可以看余量和重置时间，也能给自己留一些。各账号的额度独立，不能合并或转移。[查看无头账号额度 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/quota-preview-zh.mp4)

## 先接一台电脑

[注册](https://app.sailorbridge.com/register) · [手机安装](install-the-app.md) · [排查问题](troubleshooting.md)

1. 在 Mac 或 Linux 电脑上运行[配对页](https://app.sailorbridge.com/hosts/pairing)的安装命令，填回配对码，核对电脑后批准。
2. 点 **开始项目**。
   - 选一个 tmux 窗口，确认当前活动窗格里跑着 Codex、Claude Code、Antigravity CLI、OpenCode 或 GitHub Copilot CLI。沿用原来的设置，SailorBridge 不另选模型，也不查额度。
   - 也可以用本机已登录的 Claude Code、Codex 或 Antigravity CLI（AGY），选 **从文件夹开始**。
3. 点 **开始聊天**。手机用同一账号打开 **聊天**，问问助手在哪台电脑、哪个文件夹。无需先分工。

电脑别休眠，保持联网，让 `sail` 客户端一直运行。

这里是 SailorBridge 的使用指南和问题反馈区。

- [检查电脑连接](machines.md) · [找快捷命令](commands.md) · [看手机演示](https://www.sailorbridge.com/?lang=zh-CN#videos)
- [记住项目约定](team-memory.md) · [定时问进度](flows-and-scheduled-events.md)
- [请另一位助手独立审查](roles-and-rules.md) · [核对交付结果](jobs.md)
- [保护账号](account-and-security.md) · [比较套餐和账单](plans-and-billing.md) · [官方安装页](https://www.sailorbridge.com/install)

[定价](https://www.sailorbridge.com/#pricing) · [服务条款](https://www.sailorbridge.com/terms.html) · [隐私政策](https://www.sailorbridge.com/privacy.html) · [退款政策](https://www.sailorbridge.com/refund.html)

[私下报告安全问题](../../SECURITY.md) · [私下咨询账号或付款问题](https://www.sailorbridge.com/contact)
