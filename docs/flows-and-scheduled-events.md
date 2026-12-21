[← SailorBridge](../README.md)

# Flows and scheduled events

Need the same check every Friday? Look for an existing flow in the project before scheduling a message to run it.

**Details** → **Customize Project** → **Project Flows**

A flow gives your project a repeatable way to do a task. It has a name you can type in chat, steps and options saved for that project. A scheduled event sends a message to project chat at a time you choose. That message can ask the leader a question or start a flow.

## Find and run a flow

Type `/` for enabled shortcuts such as `/agent` and `/write-review`. Choose **All Commands** or keep typing to find more.

When you send a background flow command, the **Leader** normally uses the conversation to write a task brief and queues the job. If **Start Directly** is on for that flow, your words become the brief and the job queues immediately. This option defaults to off for built-in background flows. When the leader proposes a job on its own, choose **Yes, Do It** to start it.

| Built-in flow | When to use it and what you get |
| --- | --- |
| `/ask` | Clarify a decision. Answer one question at a time to get a requirements brief. |
| `/plan` | Plan work that needs several tasks. Read the plan and proposed batch, then choose **Queue All Tasks**, **Revise Plan** or **Not Now**. The plan is itself a job you can follow. |
| `/agent` | Give a worker a mechanical or time-consuming task. One worker carries it out and reports the result without a review round. |
| `/write-review` | Give the project an implementation task and say how to check it. A writer does the work, checks run, and the writer and reviewer examine the result. |
| `/write-flow` and `/edit-flow` | Describe a repeatable task to create a flow, or describe how an existing flow should change. The result is saved for your project. |

## Write & Review

For an independent check, open **Write & Review** in chat. Choose a writer and a separate eligible reviewer, such as a different window or model family. Save if prompted. These roles apply to the whole project, even across computers.

Check the destination, tap **Prepare Request**, then read the request before sending. Sending can authorize work right away.

[Write & Review](roles-and-rules.md)

## Write or edit a project flow

1. `/write-flow List changed Markdown files and stop.`
2. If the writer needs a decision, answer the question in chat. Once the flow has been written and checked, chat shows the name it was saved under. Choose **View flow** to read its description, steps and options. Its name is now available in the **All Commands** menu.
3. To revise the flow, choose **Edit in Chat** or send `/edit-flow <name> <change>`. Say what should change and what should stay. Editing a custom flow replaces that project’s version. Editing a built-in produces a custom flow with a different name. Read the delivery for the effective option values and any step rules the edit dropped.

You can also edit a flow’s options on its detail page. For a flow that follows a saved set of instructions, you can edit those instructions there for its next run. Turn **Enabled** off to remove a flow from the project’s menu for new runs. Queued and running jobs can finish. The two flow-writing commands stay available.

## Schedule a message

1. **Details** → **Customize Project** → **Scheduled Events** → **+**

   > Summarize pending tasks.

2. Select **Frequency**. Choose **One-Time** for a future local date and time, **Daily** for a time each day, or **Weekdays** for Monday through Friday. With **Every Few Minutes**, set **Interval (Minutes)** from 5 to 720. Use **From** and **To** to limit it to part of the day.
3. Check **Time Zone**, which starts with your browser’s zone, and save. The list shows the first line of your message and the next time it will run. Creating the event authorizes the message. At the appointed time it appears under your name in chat, marked **Scheduled**. Each trigger uses a full leader turn.

Times follow the selected zone. If a daylight-saving change skips a scheduled time, the event uses the next valid time. If the clock repeats that time, it uses the first occurrence. An interval event with a time window skips occurrences outside that window.

Open the event to edit its message or timing. Saving recalculates the next run. Disable the event to stop future messages, then enable it when you want it to resume. Re-enabling starts from that point. After an interruption to the scheduling service, only the most recent missed occurrence is sent. Search for an event by text or by its exact number, such as `#6`. Use **Completed** to find a finished one-time event.

## When it does not work

- A project can have 30 custom flows. At the limit, delete a custom flow you no longer need before creating another. For a name already in use, edit that flow or choose a new name. If an edit reports that a dropped step rule is too long to include in the delivery, shorten or move the rule on the flow page and try the edit again.
- A project can have up to 20 scheduled events. At the limit, delete an event before adding one. If a one-time event has already run, create a new one to repeat it. Use a future time and an interval within the range above.
- If a scheduled message names a missing or disabled flow or a missing numbered item, that occurrence is spent. Correct the message or enable the flow before the next occurrence. If a scheduled interactive flow reports that another is busy, it waits for a later trigger.
