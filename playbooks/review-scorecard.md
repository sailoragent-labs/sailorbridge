# Is another round of AI code review worth it?

[Playbooks](README.md) · [简体中文](zh-CN/review-scorecard.md)

Use this worksheet on a real bug. Before you spend another round of tokens, write down what would convince you to accept the change. Keep a test case out of the conversation until the end.

## 1. Write the brief once

```text
User-visible problem
Requirement in one sentence
Starting revision, environment and test data
Allowed changes
Actions that need my approval
Time or cost limit
Stop and ask me if
```

## 2. Pick the comparison

- To measure what review added, save the writer’s first patch, then save the reviewed patch. Keep the writer and starting point fixed.
- To compare a stronger model’s first attempt with a smaller model plus review, start from the same clean revision in separate workspaces. Record both models, including the reviewer. You’re comparing the whole setups. A single run won’t tell you which model is better.
- Give both runs the same brief. Preserve the final diff or commit from each. Count time spent waiting for approvals and the cost of unsuccessful attempts.

## 3. Check what each one delivered

Use the same checks on both final submissions. Record unknowns as unknown.

| Check | First attempt | With review |
| --- | --- | --- |
| Writer, model and settings | | |
| Reviewer, model and rounds | None | |
| Revision or saved patch | | |
| Original failure reproduced before editing | | |
| Original issue fixed | | |
| Existing behavior still works | | |
| Held-out case and actual result | | |
| Skipped checks | | |
| Time to a usable result | | |
| Total usage or cost, including retries | | |
| Decisions I had to make | | |
| Would I accept this change? Why? | | |

## 4. Make the call

A correct patch buried in a stack of discarded attempts doesn’t count as a successful delivery. Score the patch you actually received. If both pass, compare the cost and time required. If both fail the same case, look for a missing requirement or a weak test before paying for another pass.

[Read the worked example](https://www.sailorbridge.com/guides/weaker-ai-agent-write-review.html?utm_source=github&utm_medium=referral&utm_campaign=write-review-guide)
