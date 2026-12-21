[← SailorBridge](README.md)

# 额度与账号

晚上还想自己用订阅里的额度？打开 **聊天** → **额度与账号**，先比较各个账号的余量。

选中账号，核对电脑、读取时间和重置时间。比如每周还有额度，但最近 5 小时的额度用完了，仍然要等。

只有支持额度查询的无头账号才能显示余量、重置时间和 **预留线**。给自己要用的账号设好预留线。不同账号的额度不能合并或转移。

登记的 tmux 窗口沿用活动窗格里的工具和登录状态。SailorBridge 不替它选模型，也不查额度。用量请在工具里看。

## 查找或添加账号

找不到助手？先在这台电脑上登录，再用 `sail account list` 查账号。用 OpenCode 时，在 tmux 里启动它，再刷新窗口列表。

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

要添加另一个登录，请在单独的账号目录中登录引擎。运行 `sail account add <name> <directory>`，指定该目录和一个在该机器上唯一、长度为 1–64 个字符且没有空格或斜杠的名称。例如，如果第二个登录在相应目录中，可运行 `sail account add work "$HOME/codex-work"`。下次读取额度时会识别它，无需重启。

## 使用兼容 Claude 的端点

如要使用 DeepSeek 或 GLM 等提供商，请在机器上单独配置一个 Claude Code 账号目录。在该目录的 `settings.json` 中，将提供商的基础 URL 填入 `env.ANTHROPIC_BASE_URL`，将凭证填入 `env.ANTHROPIC_API_KEY` 或 `env.ANTHROPIC_AUTH_TOKEN`。在同一 `env` 对象中，将 `ANTHROPIC_MODEL` 设置为提供商的模型名称。你还可以分别用 `ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL` 和 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 映射 Opus、Sonnet 和 Haiku 系列。

在这台机器上运行 `sail account add <name> <directory>`，使用你选定的名称和路径。账号通过 Claude Code 运行。打开 **可用模型**，查看从目录中读到的模型名称。端点模型采用上述映射，没有推理强度设置。任务详情会显示实际运行的模型。

## 用模板配置 GLM、DeepSeek 或 Kimi 账号

`sail account create` 会在本机写入 Claude Code 配置文件，其中包含提供商的端点、高中低 3 档的建议模型，以及密钥占位符。命令不会询问、读取或发送你的密钥，也不会登记账号。

要配置 GLM，请在打算使用该账号的机器上运行以下命令。

```sh
sail account create glm
```

用文本编辑器打开该文件，例如 `nano`。

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

将 `REPLACE_WITH_YOUR_API_KEY` 替换为你自己的 GLM 密钥，保留引号并保存文件。用你选定的名称登记该目录。本例用 `glm`。名称在这台机器上须唯一，长度为 1–64 个字符，不得包含空白字符或 `/`。

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

对于 DeepSeek 或 Kimi，先运行对应提供商的命令。打开命令显示的 `settings.json` 路径，将占位符替换为该提供商的密钥。使用输出的 `sail account add` 命令和你选定的名称，再用 `sail account list` 检查。

| 生成模板的命令 | 文件中的端点 | 输出的建议模型 |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | 高档使用 `deepseek-v4-pro`，中档和低档共用 `deepseek-flash`。 |
| `sail account create kimi` | `https://api.kimi.com/coding/` | 使用 Kimi Coding Plan 密钥。3 个档位均使用 `k3.1-pro[1m]`。 |

MiniMax 需要指定 `--region international` 或 `--region china`。GLM、DeepSeek 和 Kimi 不接受 `--region`。

## 查看额度并为自己预留一部分

在 **账号** 中打开账号。结合查看 **额度**、**重置** 和 **读数于**。订阅的读数可能显示 5 小时窗口、周窗口，或特定模型的每周额度。Codex 上报其标准的每周额度池。读取额度不消耗模型 token。读取失败时，最多 1 小时前的成功读数仍可能显示，并会标记为旧读数。没有读数时会显示原因，账号仍可能接活。

- **能用** 控制你所有项目是否可向该账号分配新工作。关闭后，已在运行的工作可以完成。
- **预留线** 为你自己保留一定百分比的额度。可在 0% 到 100% 之间以 5 个百分点为步长设置。对于超过 1 天的窗口，剩余额度降到该比例或更低时，工人和 **小组长** 都停止使用该账号。短窗口可用完全部额度。
- 对于按费用计量的账号，用 **每月上限** 设置这台机器在一个自然月内可花费的最大金额。例如 DeepSeek 适用这一设置。GLM 会提供自己的额度读数。达到上限后，新工作会等到下月 1 日 UTC 零点，除非你提高上限。已经开始的步骤可以完成，即使超出上限。同一账号登记在多台机器上时，每台机器单独统计开支。如果出现 **费用不可计算**，你可以看到 token 数，上限无法生效。
- Claude 或 Codex 上报时会显示 **重置券**。打开一张重置券，查看它重置的范围及有效期，再选择 **兑换** 并确认。从账号列表选择 **兑换重置** 会使用最先到期且可用的重置券。持有账号的机器会执行重置。先检查结果，再使用另一张券。

## 项目分工

**详情** → **定制项目** → **项目分工**

普通消息发给 **小组长**。点输入框旁的这个按钮，可以换成可用的账号或已登记的窗口。日常聊天无需安排写手和审员。

[写审](roles-and-rules.md)

## 设置新工作领取速度

**我** → **限速方式**

**按额度限速** — 账号到达配速线时等待。

选择 **不限速**，让所有项目领取新任务时无需等待回到限速线内。账号的预留阈值和额度已用完的窗口仍然适用。如果某个账号被你的任一项目选为 **小组长** 的账号，且在账号级窗口内只剩不到 10% 的额度，工人会将它留给聊天。可以在同一页切回 **按额度限速**。

## 遇到问题时

- 如果模板文件已存在，命令不会覆盖，并会显示路径。编辑现有文件再登记它所在的目录。
- 如果命令拒绝使用目录，请检查它显示的路径。目录必须属于当前用户且权限为 `0700`，这样只有你能访问。确认所有者和权限正确后，再次运行生成模板的命令。
- `sail uninstall` 会删除 `~/.sailorbridge/`，包括这些配置文件，请在别处另存一份密钥。
- 如果登记失败，请按终端显示的命令登录到你提供的目录。该目录必须只对应一种引擎。用 `sail account list` 检查名称。要撤销登记或忽略默认登录，运行 `sail account remove <name>`。本地凭证会保留。要重新识别默认登录，运行 `sail account restore claude` 或 `sail account restore codex`，也可以打开机器的 **已忽略的登录** 并选择 **恢复**。
- 对于 **登录已过期**，请在指定机器上重新登录。对于 **登录待续期**，机器会尝试续登录。对于 **网络不可用**，请检查该机器的网络连接。如果提供商限流或不可用，稍后会重试。模型选择器中的账号若显示 **还没读到模型**，请等待读数，或选择已检测到模型的账号。
- 打开 **任务列表**，阅读 **为什么没在跑**。限速等待会给出预估时间。你可以等待，或确认对所有项目使用 **切到不限速**。用尽可用账号额度的任务会在同一机器上等待，并在显示的时间重新检查。登录或恢复额度后会自动继续。
