---
description: Enable Pi mode and read the Pi plugin manual
argument-hint: [requirement description]
---

# Enabling Pi mode

When the user mentions Pi ("let Pi do...", "Pi, help me with...") or types `/pi:start`, follow this document first, then confirm the mode. **Do not dispatch anything on your own.**

**Follow the user's language**: if the user writes Chinese, answer in Chinese; if the user writes English, answer in English; do not default to Chinese.

## What this is

`cc-pi-team` is a Claude Code plugin that lets Claude and the local Pi work together:

- Claude plans, splits tasks, reviews, and commits;
- Pi is a separate coding agent process that writes the actual code;
- the two sides talk over Pi's headless RPC channel, and the plugin binds Pi's session to the current Claude conversation.

## How it works

- **Pi is not a Claude subagent**. It has its own process, session, context, and model configuration, and it runs in an independent process; closing Claude does not take it down.
- **Communication runs over Pi's `--mode rpc`**: Pi natively supports JSON commands and events on stdin/stdout; the plugin uses that to send task briefs (`prompt`), receive the message body and tool calls, and `steer`/`abort` mid-run, without emulating a terminal or taking screenshots.
- **The task brief is the only input**: Claude writes the plan into the task brief and Pi executes it; Pi's reports, tool calls, and results are written into the session file in real time.
- **The plugin handles binding and display**: it binds this Pi session to the current Claude conversation; the right-hand pane reads the same session file, so Claude and the user see the same output.
- **You can intervene mid-run**: send `steer` when Pi drifts, send `abort` when you want it to stop; no restart and no re-dispatch needed.
- **Sessions are resumable**: after one round the Pi process exits but the binding stays; the next round uses `bind` to resume the same session without losing context.
- **Parallel runs need separate directories**: one workspace can only run one Pi at a time (the fixed `.pi-*` filenames would overwrite each other); one Claude can bind several Pis and switch with `[1] [2]` in the pane; to run several at once, give each Pi its own runtime directory.

**The plugin provides**: team/collaborative coding, read-only review, session binding and resumption, a live output pane, mid-run steering, abort, exit, and cleanup.

## Caveats

**`/pi:start` cannot run on its own, and it never dispatches by itself.** It only enables Pi mode and reads this document; actually dispatching requires one of:

- Team/collaboration: `/pi:team`
- Read-only review: `/pi:review`

## Commands

- `/pi:start`: enable Pi mode and read this document; call it first whenever the user mentions Pi.
- `/pi:team`: team/collaboration mode; Claude plans and reviews, Pi writes code; a single writer by default, multiple members require a complete plan.
- `/pi:review`: read-only review; Pi reports problems, Claude verifies and fixes; supports single review, parallel review, and mad mode.
- `/pi:steer <instruction>`: interject a steering instruction to the running Pi without restarting; also use it when a message was sent by mistake or needs resending.
- `/pi:abort`: abort only the current Pi, without removing bindings or stopping other sessions.
- `/pi:stop`: exit Pi mode: abort and kill every bound Pi process, then ask whether to unbind.
- `/pi:connect`: connect the current conversation to an existing Pi session, writing only the binding without starting anything; one conversation can hold several.
- `/pi:clear`: clean up the `.pi-*` temporary files in the current workspace; leaves bindings, session history, and review archives alone.
- `/pi-pane`: open the right-hand output pane to see the current Pi's live output and history.
- `/pi-unbind`: clear all Pi bindings for the current conversation without stopping the running Pi.

**Activation rule**: whenever the user mentions Pi (for example "let Pi do...", "Pi, help me with..."), call `/pi:start` first, then follow it into Pi mode; when the user only says "subagent", or does not mention Pi at all, do not enable it, do not infer it, and do not dispatch on your own.

## Dispatch example

The command Claude actually uses to dispatch:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-dispatch.sh" "<workspace>" "new" "start"
```

Finally, point the user at:

- Team mode: `/pi:team`
- Review mode: `/pi:review`
