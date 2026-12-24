[← SailorBridge](../README.md) · [简体中文](zh-CN/README.md)

# Free AI team playbooks

About to paste review feedback into another window? Try the first prompt. Each block works on its own in a chat you already use. Delegation needs a tool that can reach other agents. Working solo? Start with the P key or the test exercise.

[Try P on a phone](https://www.sailorbridge.com/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-guide#coding) · [Watch the 28-second demos](https://www.sailorbridge.com/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide#videos) · [Set up Write & Review](../docs/roles-and-rules.md)

## Let one agent manage the others

```text
Restate my goal in one sentence. Pick one writer and an independent reviewer.
Have them work from the same revision. Ask the reviewer for a case that
could break the change. Send reproducible findings back to the writer.
Rerun the failing case after the fix. Report the evidence, anything still
untested and the one decision I need to make. If you cannot reach the
other agents, say so and stop. No merges, releases or production edits.
```

## AI Keyboard starter set

Edit global keys under Me → AI Keyboard. Add a project key from that project’s chat or terminal. Choose an unused label. Check the recipient and active program before sending.

| Key | Message to save |
| --- | --- |
| P | In plain English, what’s done and what went wrong? Give me numbered options, recommend one and tell me why. Wait for my choice. |
| F | Fix the issues you found, retest, and hold the release. |
| T | Verify the final revision against the original request. List what passed, failed or went unchecked. |
| S | Check the subtitles against the final cut. Report the first mismatched timestamp. Make no changes. |

The first three travel well. Keep S in the film project.

## A small Write & Review exercise

[Copy the review scorecard](review-scorecard.md) to compare a single attempt with a reviewed change.

Give the writer a rule from the left. Ask the reviewer to pick an example independently before looking at the right. Use local test data.

| Rule | A check worth trying |
| --- | --- |
| Shipping costs $5 below $50 and is free at $50 or more. | For $49.99, $50 and $50.01 the fees should be $5, $0 and $0. |
| Retrying one order must create only one order. | Drop the response after the order succeeds. Retry the same request and count orders. |
| A reset link works once. | Use the link successfully, open it again and verify the second attempt fails. |

Compare the first and final patches on the same cases. Record time, cost and how often you had to step in. Pause if the rule itself needs clarification.

## Put Claude Code, Codex, Antigravity CLI, GitHub Copilot CLI, OpenCode and Codex Desktop in your pocket

Pick one task below. Adapt the roles to the agents and tools you have.

### Ask for one team answer

```text
Ask the agents involved what they actually checked. Give me one short answer
covering the original problem, the evidence and any open question. Name the
source of each result. If you can’t reach someone, say so.
```

[Put Claude Code, Codex, Antigravity CLI, GitHub Copilot CLI, OpenCode and Codex Desktop in your pocket](https://www.sailorbridge.com/guides/claude-code-codex-antigravity-copilot-opencode-codex-desktop.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

### P · Progress and options

```text
Give me a brief update in plain English. What’s done? What problems did you
find? Based on where we are, give me numbered options for what to do next.
Recommend one and tell me why. Wait for my choice.
```

[The AI keyboard of the future might only need one key](https://www.sailorbridge.com/guides/ai-keyboard.html?utm_source=github&utm_medium=referral&utm_campaign=ai-keyboard-guide)

### Find the blocker

```text
What changed since the last update? Give me one line per active task with
its owner, latest evidence and next step. Put decisions that need me first.
Mark any status you can’t verify as unknown.
```

[How to monitor multiple AI agents from your phone](https://www.sailorbridge.com/guides/monitor-ai-agents.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide)

### Check the active session

```text
Which computer, folder and branch are you working in? What was the last
completed step, and are you waiting for input? Report only what you can
verify. Don’t change anything.
```

[How to use tmux from your phone with a coding agent](https://www.sailorbridge.com/guides/tmux-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

### Hand off a change

```text
Give one agent the change and a second agent the review. Have them check the
same revision. Report what passed, what remains untested, and any decision I
need to make. Give me numbered options and recommend one. Don’t merge or
deploy.
```

[How to use Claude Code and Codex together](https://www.sailorbridge.com/guides/claude-code-and-codex.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-guide)

### Challenge the fix

```text
Review the actual change against the original request. Try the failing case
and a normal case that might now break. Give reproduction steps, expected
and actual results, the revision tested, and any checks you skipped. Leave
the code unchanged.
```

[How to have Claude Code review a Codex change](https://www.sailorbridge.com/guides/codex-code-review-with-claude.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-guide)

### Catch the missed case

```text
Have a separate reviewer choose a case that could break the fix. Run it on
the original and final revisions. Report expected and actual behavior,
skipped checks and any remaining disagreement. Stop if the rule itself is
unclear. Don’t merge.
```

[Can a weaker AI agent beat a stronger model by trying again?](https://www.sailorbridge.com/guides/weaker-ai-agent-write-review.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-guide)

### Compare two machines

```text
For each host, list the working directory, branch, short commit ID, local
changes, runtime version and exact test command. Flag the first difference
that could explain the result. Don’t pull, install or edit anything.
```

[How to run AI agents across a Mac and a Linux server](https://www.sailorbridge.com/guides/multiple-computers.html?utm_source=github&utm_medium=referral&utm_campaign=multi-machine-guide)

### Plan around your quota

```text
Based on the limits and reset times I’ve shared, suggest which work can run
now and which should wait. Leave room for my interactive session. Flag
missing data. Don’t change accounts or start jobs.
```

[How to check Claude and Codex usage limits before assigning work](https://www.sailorbridge.com/guides/claude-codex-usage-limits.html?utm_source=github&utm_medium=referral&utm_campaign=quota-guide)

### Ask Desktop to verify a preview

```text
Ask the connected Codex Desktop conversation to check the agreed preview if
it has browser access. Report the page title, the button text and what you
couldn’t verify. Don’t submit forms or publish anything.
```

[How to connect Codex Desktop on your Mac to your phone](https://www.sailorbridge.com/guides/codex-desktop-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=codex-desktop-guide)

### Get a short update

```text
In plain English, tell me what’s done, what went wrong, and what you haven’t
checked. Keep it short. If you need a decision, give me numbered options,
recommend one, and explain why in one sentence.
```

[How to control Claude Code from your phone](https://www.sailorbridge.com/guides/claude-code-on-phone.html?utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide)

## End-of-shift handoff

```text
Original deliverable
Computer, working directory, branch, revision and uncommitted changes
Last verified result and how to reproduce it
Outstanding work and actions outside the approved scope
First safe step for the next person
```

[Start with one computer](https://www.sailorbridge.com/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=phone-control-guide#how)
