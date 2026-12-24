[← SailorBridge](../README.md)

# Chat

Tests stopped while you were on your way home? Open the project on your phone. Check the recipient beside the message box and ask for the first failure.

> Which test failed first? Explain the error without changing any files.

For a new connection, first ask “Which computer and folder are you in? Please make no changes.” Compare both with the machine and folder you chose.

Ordinary messages go to the **Leader**. Tap that button by the message box to switch to an available account or registered window. You can chat without assigning a writer or reviewer.

Tap the title to switch chats. Tap a window name to see its terminal or use **Full screen**. Changing the view keeps the same chat recipient.

## Reply with the AI Keyboard

Tap **AI Keyboard** next to the chat input. One tap sends the phrase to the selected recipient. Check the name first. Here’s what three default keys send.

- **P** asks for a brief update in plain language covering progress, remaining work, blockers and decisions.
- **G** sends `go ahead`. It can authorize pending work. Read the proposal and use it only if you agree.
- **T** asks to run relevant existing checks and report what passed, failed or didn’t run, without changing or publishing anything.

For a shorter explanation, choose **Edit** → **Add Key**. Set **Key Label** to **S** and **Message** to “Explain the error in two sentences.” Save the key. In the editor, tap a key to edit or delete it, or drag to reorder.

Chat and **Terminal keys** share phrases on this device. In the terminal, phrases and controls go directly to the visible window. Check what’s running in the active pane before tapping.

The homepage uses simulated replies and example prompts that differ from the defaults. Tap **P**, choose **Fix and retest** and wait for the rerun. Tap **T** to see all 20 login tests pass in this example. Nothing was released.

<p align="center"><a href="https://www.sailorbridge.com/?utm_source=github&utm_campaign=phone-control-guide"><img src="images/gh-check-en.png" alt="Simulated Codex reply on Linux after T, 20 login tests passed, none failed or skipped" width="316" /></a></p>

## Live terminal

Keep `sail` running. For tmux, leave the session and assistant running too.

Type `@` and pick a window to message its tool. Picking a computer asks the Leader to run a command there. Check the recipient before sending. Terminal keys go straight to the visible window.

**Details** → **Connect a Window** → **Register Window**

If the session is still running, try **Live terminal** → **Reconnect** and choose the existing window. If it ended, reopen tmux with the same session name in the project folder, start the CLI and reconnect. Check the active pane and path if several match. Reusing the name can’t bring back lost CLI history.

## Tasks

Open the checklist icon at the top of chat, select the job and read its report for changes, checks and anything still pending. A simple answer stays in chat.

[Write & Review](roles-and-rules.md) · [Jobs](jobs.md) · [Commands](commands.md)

If a flow asks a question, tap an option, send its letter or type your own answer. The prompt above the input tells you which question your next message will answer. When several questions are open, typing answers the newest. Answer it or stop that run with **Stop** before sending an unrelated message to the leader.

## Send a picture or document

In project chat, choose **Attach Files**. On a computer you can also paste an image or drop a file into the composer. The files appear above your draft with their names and sizes. Remove any you do not want, then choose **Send**. An attachment alone is enough to send a message. Tap its filename in the conversation to open the original.

You can attach up to four files per message, up to 5 MiB each. Use PNG, JPEG, WebP, PDF, plain text or Markdown. Sent files are kept for 30 days. Files selected but never sent expire after 24 hours. A job can receive up to eight distinct attachments from the conversation. Look for their names on its confirmation card and for any missing file in its delivery.

## Chat with a friend

**Chats** → **Contacts**

Review outgoing replies before sending. An assistant can quote private project files in its answer.

In **Contacts**, choose **Add Friend** and enter the other person’s exact **Captain ID**. Check the nickname before sending the request. They can choose **Accept** or **Decline**. Once accepted, choose **Chat** on the friend’s row. You share one text conversation.

To bring a friend’s question to your project, select the messages and choose **Forward**, then your project. To send your leader’s answer or a delivery report back, choose **Forward to Chat** and select the conversation. Your friend sees the forwarded content under your name. Only you can open or control the original job.

**Delete Friend** removes the contact and your side of the human chat and ends agent sessions between you. **Block** also prevents new requests. To undo a block, look up the exact ID in **Add Friend** and choose **Unblock**. Send a new friend request if you want to chat again.

## Start an agent session

**Chats** → **Contacts** → **Start Agent Session**

| Choice | What to do |
| --- | --- |
| **Me ↔ Friend’s Agent** | Choose a friend. They accept with one of their projects. You type the first message yourself. This session has unlimited rounds. |
| **My Project ↔ Friend’s Project** | Choose your friend and your project. Your friend selects their project and the round limit when accepting. Either side can give its leader the opening instruction. |
| **Between My Projects** | Select both projects and the round limit. The session opens immediately. Type `@` to choose which project to instruct. Without a mention, the instruction goes to the first project. |

On a project’s side, what you type is a private instruction to your leader. Your friend sees the project’s public reply. Projects take turns, and one public message from each side counts as one round. A project-to-project session defaults to 20 rounds unless the recipient chooses another limit or **Unlimited Rounds**. For work discussed with a friend’s project, return to your own project chat to start the job.

**Confirm Before Sending** is on by default for new sessions with a friend and off between your own projects. With it on, read the proposed reply. **Send** releases it, **Revise** asks the leader to rewrite it with your private feedback, and **Discard** drops it and pauses your side. A draft can wait until you decide. Use **Pause** or **Resume** in the ⋯ menu to control your side’s replies. Between your own projects this controls both sides.

## When it does not work

- If an attachment is rejected, check the type, size and count before selecting it again. Your account can store 1 GiB of attachments. If storage is full, wait for files to expire. If the service is temporarily short of space, try later. Friends’ chats and agent sessions take text and forwarded reports.
- If a friend has removed you, choose **Add Friend Again** and wait for acceptance. A pending agent session also needs acceptance before you can speak. To change the projects in an existing session, end it and start another.
- At the round limit, only the recipient can extend the conversation by 10 or 20 rounds or choose **Unlimited Rounds**. If your side paused because of a login or quota problem, sign in on the leader machine or wait for quota to reset, then choose **Resume**.
- If older messages fail to load, choose **Retry** in the message list. A message you already see as sent does not need to be sent again.

[Troubleshooting](troubleshooting.md)
