# Quiet Pomodoro

Plan your day and run a focus session from Codex, Claude Code or local Cowork. The plugin controls the timer you see in the Quiet Pomodoro menu bar app. It works on the same Mac as the app.

## Connect

1. Use macOS 14 or later and a direct-download build of [Quiet Pomodoro](https://quietpomodoro.com/mac/) that includes **Allow Codex and Claude Code**. The Mac App Store and mobile versions do not support this plugin. If the setting is missing, your build does not include plugin support yet.
2. Install the Quiet Pomodoro plugin in your assistant. The local host needs Node.js 22 or later available as `node`. There are no npm packages to install.
3. Open Quiet, click the gear and turn on **Allow Codex and Claude Code**. Keep Quiet running. Start a new conversation in your assistant and ask “What’s on my Quiet task list today?”

For a local checkout, run the following commands from the repository root for your chosen client.

**Codex**

```sh
codex plugin marketplace add "$PWD"
codex plugin add quiet-pomodoro@code-moore
```

**Claude Code**

```sh
claude plugin marketplace add "$PWD"
claude plugin install quiet-pomodoro@code-moore
```

Regular Claude Desktop chat uses the separate **Connect to Claude** extension in Quiet. Installing this plugin does not change that extension.

## Try a focus block

- “Add a 45-minute task called Draft proposal in Quiet and start it.”
- “How much time is left on my Quiet timer?”
- “Pause Quiet while I take a call.”
- “Resume my Quiet timer.”

A 45-minute task can span several work blocks. The timer follows the lengths you set in Quiet. You can also edit task names, estimates and priorities, mark tasks done, reopen them or reset a countdown. Resetting discards elapsed time. Completing the running task may start the next task.

## Privacy and removal

Quiet’s plugin communicates through a private Unix socket on this Mac. It opens no network port and needs no Quiet account. Tool results can include task names, IDs, priorities, estimates, progress and timer state. Your assistant receives these results and handles them according to its own policies. Calendar titles, notes and attendee lists are excluded.

Other processes with access to the private socket directory under your Mac login can use the same controls while enabled. Turn off **Allow Codex and Claude Code** to stop plugin access for all local clients. Remove the plugin in your assistant to uninstall it. Earlier conversations are retained according to the assistant’s settings.
