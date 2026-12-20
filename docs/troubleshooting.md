[English](troubleshooting.md) · [简体中文](zh-CN/troubleshooting.md) · [日本語](ja/troubleshooting.md) · [한국어](ko/troubleshooting.md) · [Deutsch](de/troubleshooting.md) · [Français](fr/troubleshooting.md) · [Español](es/troubleshooting.md) · [Português (BR)](pt-BR/troubleshooting.md) · [Bahasa Indonesia](id/troubleshooting.md) · [हिन्दी](hi/troubleshooting.md)

[← SailorBridge](../README.md)

# Troubleshooting

Expired code? Run `sail login`. Offline? Check `sail host status` on the computer.

Look for the reply in that chat and check the computer and folder. The first reply confirms a tmux connection. If it stalls, check **Live terminal** for a permission request. Approve only actions you understand.

If the window closed, reopen the same named tmux session in the project folder and start your CLI. In **Live terminal**, try **Reconnect**. If several panes match, check the path before choosing. A session name alone cannot restore the tool’s conversation.

Missing an assistant? Sign in on that computer and check `sail account list`. For OpenCode, start it in tmux and refresh the window list.

**Chats** → **Quota**

Check the account and computer, both short and weekly limits when shown, the reading time and the next reset. An enabled account can still be out of quota.

[First reply](../AGENTS.md) · [Machines](machines.md) · [Quota & Accounts](engine-accounts-and-pacing.md)

## Get back into your account

| What you see | What to do |
| --- | --- |
| Your Captain ID is taken, or registration is full for today | Try another available ID. If the daily free registration limit was reached, come back tomorrow. For a paid ID, use the original **Redeem link** to finish registration. |
| **Confirm It’s You** after entering your password | Use your authenticator, run `sail confirm` on a paired machine and enter its code, or match the displayed number in a recognized browser when offered. Use the most recent sign-in request. If it expires, sign in again. |
| Too many failed sign-ins or a reused authenticator code | After 5 failures in 15 minutes, the default lock is 15 minutes. Wait for the time shown. If an authenticator code was already used, wait for the next one. |
| You forgot your password, or the recovery code expired | Run `sail recover` in a terminal on a paired machine. Select **Forgot password?** and enter the Captain ID and 8-character code it prints. The code lasts 10 minutes and works once. A new code from that machine replaces the old one. If it rejects the machine’s credentials, try another paired machine. Without a usable paired machine, you need to register a new ID. |
| **Account Recovery Is Pending** | A machine paired less than 72 hours ago requires a 72-hour wait, including after a repair that replaced its credentials. For an older pairing, two-step verification enabled for at least 72 hours requires the authenticator code for immediate recovery. Without that code, submit the 72-hour request. Wait until the time shown. If you did not request recovery, choose **Cancel This Recovery** on a signed-in device. |

## Machines

- If the pairing code expires, run `sail login` for a new one. Enter it on **Pair a New Machine**, choose **Pair**, and check the machine name and details shown. Read and accept the notice on your first pairing, then choose **Approve Machine** and wait for the machine to connect.
- If the machine has not connected within 10 minutes, run `sail host status`. It shows the service state and log path. At the same address, run `sail login` to restore the service. For `origin_mismatch`, if you intend to switch addresses, `sail uninstall` removes the local SailorBridge data, including job working copies. Then run the installation command from the intended app’s **Machines** page and pair again.
- If an update fails, open the machine in **Machines** and follow the reason and repair command shown. For a download failure, retry later with `sail upgrade`. For a write failure, check disk space and use the account that installed `sail`.

## Get an answer in chat

- If the **Leader**’s machine is offline, the project chat saves your message and delivers it when that machine reconnects. If the project has no usable machine, add one and send the message again.
- If the engine needs a login, sign in on the named machine. If all accounts usable by the **Leader** are out of quota, send the message again after the reset time. For a rejected model, follow the engine update instruction and retry, or select an available account and model. [Engine accounts and pacing](engine-accounts-and-pacing.md)
- If your message went to a question instead of the **Leader**, answer the open question or choose **Stop** on its card. Then send the message. If a confirmation card was replaced or already answered, check the latest card or job before acting.
- If a file is refused, use project chat and send at most 4 attachments per message, up to 5 MiB each. Supported files are PNG, JPEG, WebP, PDF, plain text, and Markdown. Reselect an unavailable attachment. An unsent upload expires after 24 hours. At the 1 GiB account limit, wait for space to free up as sent files expire after 30 days. For an oversized message, split the text into messages of at most 64 KiB each.
- In an agent session, if the account needed a login or quota, fix that first and then choose **Resume**. If a project-to-project session reached its round limit, the recipient can extend it by 10 or 20 rounds or choose **Unlimited Rounds**. The initiator waits for the recipient. [Chat](chat.md)

## Find out why a job is waiting

Open the job in **Job List**. Read **Why It Isn't Running** before deciding whether to restart anything.

| What is holding up the job | What to do |
| --- | --- |
| Dispatch is paused, or this job is paused | Use **Resume Dispatch** for the project, or **Resume** for the individual job. |
| The machines are busy, the project is at its job limit, or your plan is at its agent limit | Work starts when a slot opens. Check **Concurrent Jobs** for the project or **Concurrency Limit** under **Subscription** for your account. |
| Write & Review | For an independent check, open **Write & Review** in chat. Choose a writer and a separate eligible reviewer, such as a different window or model family. Save if prompted. These roles apply to the whole project, even across computers. |
| The machine has reached a pacing line or exhausted quota | Wait for the estimate shown. For a pacing wait, **Switch to Unlimited** changes pacing for all your projects after confirmation. For exhausted quota, the job checks again and resumes on the same machine when quota returns. |
| The job needs an answer or a prerequisite | Choose **Answer** if the question is yours. After 5 minutes waiting for an answer the job gives up its slot. Once answered, it continues when its original machine is free. For a prerequisite, open the job number shown and check its outcome. |
| A machine declined the job or stopped checking in | Read the reason under the job. Another eligible machine can pick up a declined job. If all candidates declined, open **Machine Note** to see their reasons. If the running machine lost its connection, it can resume if it returns first. After 30 minutes without renewal another machine can start from the beginning. |
| **Incomplete** or **Failed** | Open **Delivery Report** for the last step, reason, and any kept work. Correct the reported problem. Use **Continue** if offered to pick up the same job on its kept work, or **Redo** to start again. If a push failed, the report gives the branch, commit, and push command for the work kept locally. |

## Fix a command, schedule, or memory entry

Type `/` for enabled shortcuts such as `/agent` and `/write-review`. Choose **All Commands** or keep typing to find more.

[Commands](commands.md) · [Project Memory](team-memory.md) · [Flows and scheduled events](flows-and-scheduled-events.md)

- If a scheduled event is refused, choose a future time for a one-time event, or an interval of 5–720 minutes for a repeating one. A project can have up to 20 events. Delete an unneeded event to make room. A completed one-time event must be created again to run again. If an event refers to a disabled flow or a missing number, correct the message for the next run. [Flows and scheduled events](flows-and-scheduled-events.md)
- If a memory change is refused, open **Project Memory**. A locked entry can be changed there by you. If someone else changed it first, read the latest body before saving. For a full pin allowance, unpin or shorten an entry before pinning another. [Project memory](team-memory.md)

## Check a payment that has not gone through

If payment is pending, return to the original purchase and check its status before paying again. For **Payment Failed** on a subscription, **Update Payment Method and Pay Balance** opens checkout for the outstanding balance. [Plans and billing](plans-and-billing.md)

## Help

Issues are public. Leave out secrets, pairing codes, payment details and private code. Use private support for account or payment problems.

[Bug report in English](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report.yml) · [简体中文问题报告](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report_zh.yml) · [Suggestion in any language](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=suggestion.yml)

[Report a security problem privately](../SECURITY.md) · [Contact support privately about accounts or payments](https://www.sailorbridge.com/contact)
