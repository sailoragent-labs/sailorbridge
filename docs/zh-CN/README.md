# SailorBridge — 一部手机掌控整个 AI 团队

[English](../../README.md) · [简体中文](README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](../hi/README.md)

**更多 AI，更多自由。**

Codex 写好了，Claude Code 审出了问题。怎么来回复制粘贴的人又是你？

**用 Agent 管理 Agent。** 把目标交给 AI 小组长，让它分派任务、协调写审。你用手机看进度，需要拍板时再出手。

[免登录，动手试试](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#coding) · [让自己的助手回第一条消息](AGENTS.md) · [免费 AI 协作模板](../../playbooks/zh-CN/README.md) · [读 AI 团队实战教程](https://www.sailorbridge.com/zh-CN/guides.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-readme)

## [把 Claude Code、Codex、Antigravity CLI、GitHub Copilot CLI、OpenCode 和 Codex Desktop 统统装进口袋](https://www.sailorbridge.com/zh-CN/guides/claude-code-codex-antigravity-copilot-opencode-codex-desktop.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-readme)

先从一个 Agent 开始。已经在 tmux 里工作的 CLI，可以连回原来的窗口。想派一件新活，就选已登录的无头账号。在 Mac 上接入 Codex Desktop 后，小组长可以联系你选中的项目对话。

试试问小组长这句话。

> 请用大白话简短汇报进度和发现的问题。根据目前的情况，把接下来的做法列成带编号的选项，推荐其中一个，告诉我为什么。等我选择。

[把这句话存成 P 键，看看手机上的效果](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-readme#coding)

**从这两篇开始**

- [未来的 AI 键盘，也许只需要一个键](https://www.sailorbridge.com/zh-CN/guides/ai-keyboard.html?utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-readme)
- [弱一点的 Agent 多试几次，能超过强模型吗？](https://www.sailorbridge.com/zh-CN/guides/weaker-ai-agent-write-review.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-readme)

## 试试用手机带一支 AI 团队

- [**编程**](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#coding) 登录测试有一项没过。让小组长安排修复和复测，先别发布。 **P** → **先修好再测** → **T**
- [**电影制作**](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#film) 预告片超了 8 秒。看小组长如何协调剪辑、重排字幕，再由 Codex Desktop 在浏览器里准备 YouTube 发布草稿。
- [**股票研究**](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#investing) 营收涨了，现金流却降了。对照两位 Agent 的分析，选择继续观察或查看模拟订单。

三个场景均为浏览器模拟，不会部署代码、发布视频或真实下单。

<p align="center"><a href="https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#coding"><img src="../images/gh-progress-zh-CN.png" alt="模拟聊天中 Linux 上的 Codex 报告登录测试通过 19/20，可选择修复过期链接问题再测" width="316" /></a></p>

## 在路上也能接着聊

在[项目聊天](chat.md)里问进度。想看原始输出或直接给窗口发按键，打开 **实时终端**。[用手机回复，定制 AI 键盘 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/away-preview-zh.mp4)

先问 Mac 上的 Codex 改了什么，再在同一聊天里用 `@` 选 Linux 服务器上的 Claude Code 窗口，请它查查失败的用例。[加一台电脑](teams.md) · [在一个聊天里指挥多台电脑 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/together-preview-zh.mp4)

派活前[看看已付费的订阅还剩多少额度](engine-accounts-and-pacing.md)。支持查询的无头账号可以看余量和重置时间，也能给自己留一些。各账号的额度独立，不能合并或转移。[查看无头账号额度 · 28 秒 · 中文](https://www.sailorbridge.com/landing/demo/quota-preview-zh.mp4)

## 先接一台电脑

[注册](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-agent-readme) · [手机安装](install-the-app.md) · [排查问题](troubleshooting.md)

1. 在 Mac 或 Linux 电脑上运行[配对页](https://app.sailorbridge.com/hosts/pairing)的安装命令，填回配对码，核对电脑后批准。
2. 点 **开始项目**。
   - 选一个 tmux 窗口，确认当前活动窗格里跑着 Codex、Claude Code、Antigravity CLI、OpenCode 或 GitHub Copilot CLI。沿用原来的设置，SailorBridge 不另选模型，也不查额度。
   - 也可以用本机已登录的 Claude Code、Codex 或 Antigravity CLI（AGY），选 **从文件夹开始**。
3. 点 **开始聊天**。手机用同一账号打开 **聊天**，问问助手在哪台电脑、哪个文件夹。无需先分工。

电脑别休眠，保持联网，让 `sail` 客户端一直运行。

这里是 SailorBridge 的使用指南和问题反馈区。

- [检查电脑连接](machines.md) · [找快捷命令](commands.md) · [看手机演示](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_campaign=multi-agent-readme#videos)
- [记住项目约定](team-memory.md) · [定时问进度](flows-and-scheduled-events.md)
- [请另一位助手独立审查](roles-and-rules.md) · [核对交付结果](jobs.md)
- [保护账号](account-and-security.md) · [比较套餐和账单](plans-and-billing.md) · [官方安装页](https://www.sailorbridge.com/install?utm_source=github&utm_campaign=phone-control-readme)

[定价](https://www.sailorbridge.com/?utm_source=github&utm_campaign=multi-agent-readme#pricing) · [服务条款](https://www.sailorbridge.com/terms.html) · [隐私政策](https://www.sailorbridge.com/privacy.html) · [退款政策](https://www.sailorbridge.com/refund.html)

[私下报告安全问题](../../SECURITY.md) · [私下咨询账号或付款问题](https://www.sailorbridge.com/contact)
