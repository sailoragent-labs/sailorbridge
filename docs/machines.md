[English](machines.md) · [简体中文](zh-CN/machines.md) · [日本語](ja/machines.md) · [한국어](ko/machines.md) · [Deutsch](de/machines.md) · [Français](fr/machines.md) · [Español](es/machines.md) · [Português (BR)](pt-BR/machines.md) · [Bahasa Indonesia](id/machines.md) · [हिन्दी](hi/machines.md)

[← SailorBridge](../README.md)

# Machines

Heading out? Open **Machines** on your phone and check that the computer running your assistant is **Online**.

[First reply](../AGENTS.md)

Keep the computer awake and online with `sail` running.

## Install and pair a machine

Git · `git --version`

1. Use a Mac or Linux computer you control, with Git installed. [Register](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-machine-guide) with an available free numeric Captain ID. Sign in on your phone with the same ID before you leave.
2. Open [pairing](https://app.sailorbridge.com/hosts/pairing) on the computer. Copy the install command into its terminal. Enter the eight characters it prints on the pairing page and tap **Pair**.
3. Check the name and system. Read the notice. Assistants can change files with the permissions of the user running `sail`. If the details match and you accept, tap **Approve Machine**. Wait for the client to check in. Under **Machines**, look for **Online**.

[Isolation guide](https://www.sailorbridge.com/isolation.html)

## Check a connection or pair more machines

Open a machine in **Machines** to see its name, platform, **Last Online**, **Paired on** and **Client Version**. You can edit the name here to make machines easier to tell apart. On the machine itself, run `sail host status` to check pairing, connection and service status and find the local log.

[Another computer](teams.md)

## Update or repair an installation

Automatic updates are on by default. After verifying an update, the service restarts and picks up local work again. Completed steps are kept. An interrupted local step may run again. To update manually, run `sail upgrade` on the machine. It tells you whether it installed an update, was already current or encountered an error. Run `sail --version` to check the installed version.

If the service needs restoring, run `sail login`. At the same address, it reinstalls and restarts the service with its existing credentials. If those credentials are rejected and the machine is still registered, it starts a repair pairing. The browser shows **Pair an Existing Machine Again** and identifies the machine being replaced. Verify the details and approve the new code. The machine keeps its projects. Its pairing date for password recovery starts again when it receives new credentials.

## Retire or uninstall a machine

To stop using a machine across your account, open the machine row’s menu in **Machines**, choose **Delete** and confirm. Its credentials are revoked. It leaves its projects and stops work when it receives the notice, immediately if connected or on its next connection. Its local working copies are kept. To use it again, run `sail login` on it, approve the new pairing and add it to the projects that need it.

To remove the installation from the computer, first save any work you need from its SailorBridge working copies. Run `sail uninstall` on that machine. It stops the service and removes `sail`, its service definition, the installer’s shell path entry and the entire `~/.sailorbridge/` directory. This includes credentials, account registrations, logs, local chat records, working copies and the backup copy of `sail`. Your own project directories and engine login directories are kept. To install again, use the command on **Pair a New Machine**.

## When it does not work

- If the code expires, run `sail login` for a new one. If the page shows a different machine, check the pairing code in the terminal on the intended machine and enter it again. After approval, you can choose **Cancel Pairing** until the machine collects its credentials. If approval went through but the machine has not connected within 10 minutes, run `sail host status`, then `sail login` to reconnect.
- If a machine goes offline unexpectedly, check its network and service with `sail host status`. The default offline window is 90 seconds. The offline notification appears only after the machine has stayed offline for 10 minutes and clears when it returns.
- If an update fails, open the machine to read the reason and run the repair command shown as the user who installed `sail`. If the local backup cannot be used, use the install command from the pairing page.
- If the machine reports that the server identity has changed, it refuses the connection. Use `sail host status --trust` to inspect the saved fingerprint on the machine. For an expected identity change, run `sail login`, check the new fingerprint in the terminal and approve a new pairing.
- If `sail login` reports `origin_mismatch`, use the uninstall procedure above before switching addresses. Then copy the install command from the intended application’s **Machines** page. Unreadable local pairing credentials also require uninstalling and pairing again.
- If `sail uninstall` reports that the service could not confirm retirement, the local files have been removed. Open **Machines** and retire the entry there.
