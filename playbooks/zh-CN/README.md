[← SailorBridge](../../docs/zh-CN/README.md) · [English](../README.md)

# 免费 AI 协作模板

下次准备把一段审查意见复制到另一个窗口时，先试第一个模板。下面的指令可以单独复制到已有对话里。团队协作需要你的工具能联系其他 Agent。只有一个 Agent，也可以直接试 P 键或边界测试。

[试试手机上的 P 键](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-guide#coding) · [看 28 秒视频](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide#videos) · [写审设置说明](../../docs/zh-CN/roles-and-rules.md)

## 让一个 Agent 管其他 Agent

```text
先用一句话复述我要的结果。指定一位写手和一位独立审查员，让他们对着同一版本工作。
请审查员先给出一个能证明改动有问题的例子。能复现就把例子交回写手，修好后重测。
回报时只列实际验证过的结果、没有验证的地方和需要我做的决定。
没有权限联系其他人就停下来说明。不要合并、发布或更改生产数据。
```

## 手机 AI 键盘

在「我 → AI 键盘」里编辑全局键。在项目聊天或终端里编辑项目键。给项目键选个还没用过的名字。先确认收件人和窗口里正在运行的程序。

| 键 | 可以保存的指令 |
| --- | --- |
| P | 用大白话讲进度和发现的问题。列出可选的下一步，推荐一个并说说原因，等我选择。 |
| F | 修好发现的问题，重新测试，先别发布。 |
| T | 对照最初的要求验证最终版本。列出通过、失败和没有检查的地方。 |
| S | 拿最终成片对一遍字幕，告诉我第一处对不上的时间点。先不要修改。 |

前三个适合全局。最后一个只给剪片项目。

## 一道可以复用的写审练习

[拿一份写审对照表](review-scorecard.md)，比较一次作答和多轮写审的结果。

把左边的规则交给写手。让审查员先独立选例子，再看右边的答案。使用本地测试数据。

| 规则 | 审查员可以试什么 |
| --- | --- |
| 满 50 元包邮，否则收 5 元 | 49.99、50、50.01 元的运费依次应为 5、0、0 元。 |
| 同一次提交重试只生成一个订单 | 第一次下单成功但客户端没有收到回复，用同一请求重试，查看订单总数。 |
| 重置链接只能用一次 | 成功使用后，再打开同一链接，确认第二次被拒。 |

记录第一版和最后一版分别通过了哪些例子、耗时、花费和你插手的次数。遇到规则不清楚的地方，先问再改。

## 把 Claude Code、Codex、Antigravity CLI、GitHub Copilot CLI、OpenCode 和 Codex Desktop 统统装进口袋

下面按任务选一句。模板里的工具名和角色可以换成你已配置的组合。

### 让小组长给一个准话

```text
请问清参与这件事的 Agent 各自实际验证了什么。用几句话回答最初的问题，说明证据、来源和还没确认的地方。联系不上谁就直说。
```

[把 Claude Code、Codex、Antigravity CLI、GitHub Copilot CLI、OpenCode 和 Codex Desktop 统统装进口袋](https://www.sailorbridge.com/zh-CN/guides/claude-code-codex-antigravity-copilot-opencode-codex-desktop.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

### P · 进度与建议

```text
请用大白话简短汇报进度和发现的问题。根据目前的情况，把接下来的做法列成带编号的选项，推荐其中一个，告诉我为什么。等我选择。
```

[未来的 AI 键盘，也许只需要一个键](https://www.sailorbridge.com/zh-CN/guides/ai-keyboard.html?utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-guide)

### 先找谁在等我

```text
从上次汇报到现在有什么变化？每个进行中的任务只写一行，说明谁在做、最新证据和下一步。需要我拍板的放在最前面，确认不了的写「未知」。
```

[怎样用手机查看多个 AI Agent 的进度？](https://www.sailorbridge.com/zh-CN/guides/monitor-ai-agents.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide)

### 确认当前会话

```text
你正在用哪台电脑、哪个目录、哪个分支？上一步完成了什么，正在等我输入吗？只汇报能确认的内容，不要做任何修改。
```

[如何用手机操作 tmux 里的编程助手？](https://www.sailorbridge.com/zh-CN/guides/tmux-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

### 交接一项改动

```text
安排一个 Agent 修改，另一个独立审查，确认双方检查的是同一版。汇报通过了什么、哪些没测、需要我决定什么。给出编号选项，推荐一个并说清原因。不要合并或发布。
```

[Claude Code 和 Codex 怎么一起干活？](https://www.sailorbridge.com/zh-CN/guides/claude-code-and-codex.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide)

### 独立检查修复

```text
按最初的要求检查实际改动。复现原来的问题，再测一个可能受影响的正常场景。给出复现步骤、预期和实际结果、测试版本，以及没做的检查。不要修改代码。
```

[如何让 Claude Code 独立审查 Codex 的代码？](https://www.sailorbridge.com/zh-CN/guides/codex-code-review-with-claude.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-guide)

### 找出漏掉的那一例

```text
请另一位审查员独立找一个能推翻当前修复的例子，在最初和最终版本上各测一次。报告预期、实际、跳过的检查和仍有的分歧。规则本身不清楚就停下来问我。先别合并。
```

[弱一点的 Agent 多试几次，能超过强模型吗？](https://www.sailorbridge.com/zh-CN/guides/weaker-ai-agent-write-review.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-guide)

### 对照两台机器

```text
分别列出每台主机的工作目录、分支、短提交号、本地改动、运行环境版本和实际测试命令。指出最可能解释结果的第一处差异。不要拉代码、安装软件或改文件。
```

[怎样让 Mac 和 Linux 上的 AI Agent 协同工作？](https://www.sailorbridge.com/zh-CN/guides/multiple-computers.html?utm_source=github&utm_medium=referral&utm_campaign=multi-machine-guide)

### 按额度安排下一步

```text
根据我提供的额度和重置时间，建议哪些任务现在做，哪些可以等。给我自己的对话留出余量。缺数据就直说，先别切账号或派活。
```

[怎么查看 Claude 和 Codex 的剩余额度，给自己留够用？](https://www.sailorbridge.com/zh-CN/guides/claude-codex-usage-limits.html?utm_source=github&utm_medium=referral&utm_campaign=quota-guide)

### 让桌面端检查预览

```text
请联系已连接的 Codex Desktop 对话。如果它有浏览器权限，请查看约定的预览页，告诉我页面标题、按钮原文和无法核实的部分。不要提交表单，不要发布。
```

[如何用手机连接 Mac 上的 Codex Desktop？](https://www.sailorbridge.com/zh-CN/guides/codex-desktop-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=codex-desktop-guide)

### 一句话问进度

```text
用大白话简短汇报进度、发现的问题和还没验证的地方。根据目前情况，把需要我决定的事列成带编号的选项，推荐一个，用一句话说清原因。
```

[怎样用手机远程操作 Claude Code？](https://www.sailorbridge.com/zh-CN/guides/claude-code-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

## 给下个班次的交接单

```text
最初要交付什么？
机器、工作目录、分支、版本号和未提交改动
最后一条已验证的结果和复现步骤
还没做或明确不能做的事
下一位可以安全开始的第一步
```

[用一台电脑开始](https://www.sailorbridge.com/?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide#how)
