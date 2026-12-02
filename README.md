# pi

**A Claude Code plugin that gives Claude a second pair of hands — a long-lived Pi coding session it can plan for, dispatch to, review, and watch live.**

macOS, Linux and WSL2 are supported. Native Windows is not.

![Pi output pane](docs/pi.png)

Claude plans, dispatches, reviews and commits. Pi writes the code in a long-lived RPC session. While it works, a side pane next to your conversation shows what Pi is doing — the task it was given, what it says, and every tool call it makes.

It drives Pi's own RPC mode (`pi --mode rpc`) and reads Pi's session files. There is no ACP adapter, no `acpx`, and nothing to wire into your settings.

## Why this one

### One plugin, no integration tax

Most "let another agent write the code" setups make you install glue everywhere: a hook in `settings.json` to inject context, an extension on the other side, an ACP bridge, a terminal emulator to capture, screenshots to read. This plugin has none of that. Install it, reload, done — it spawns Pi's native RPC process, talks JSON over stdin/stdout, and reads Pi's own session log. The only hook it registers is the pane itself (the engine's plugin entry), not a prompt-injection hook. Pi stays a normal Pi: your session files, your context, your model config.

### Projects are the unit of work

A dispatch belongs to a workspace, and the workspace holds the evidence: `.pi-start-task.txt` (the brief Pi is actually told to do — hand-editable), `.pi-events.jsonl` (every event and the final `completed` / `aborted` / `failed`), `.pi-done`, `.pi-pid`. One workspace runs one Pi at a time — the dispatcher refuses with `ALREADY_RUNNING` rather than clobbering a live run. Multi-member jobs get one directory per member (`pi-team/<n>/`), each with its own brief and acceptance commands. Nothing is hidden in the plugin folder; the runtime files are safe to delete and `/pi:clear` does exactly that.

### Sessions are managed and bound, not spawned and forgotten

`pi-bindings.json` is a persistent map: one Claude conversation ↔ a list of Pi session files. A Pi session belongs to exactly one conversation; a conversation may bind several Pi sessions and switch between them in the pane with `[1]` `[2]`. A new dispatch lets Pi mint its own session ID; the next round resumes the same session by `bind`, so context survives across runs. `/pi:connect` binds an existing Pi session without starting anything; `/pi:stop` asks whether to unbind; `/pi-unbind` clears the table. Close Claude and the Pi process keeps living — bindings are the handshake, not the process.

### You can see what Pi is producing

The pane polls the bound session file once a second and renders three kinds of entries: the task brief Claude sent (boxed), Pi's assistant text (Markdown, tables and code fences when cc-skin-pro is present), and each tool call as a one-line title like `⚙ bash: npm test`. Tool output and Pi's thinking are deliberately not shown — the pane answers "what is Pi doing right now", not "dump everything". When several Pi sessions are bound, `[1]`…`[9]` switch between them.

### Intervene without killing the run

`/pi:steer` and `/pi:abort` go over a Unix socket to the broker and map to Pi's own `steer` and `abort` RPC commands. Course-correct a drifting Pi, or stop it, without restarting the process or re-dispatching the task.

## Commands

| Command | What it does |
|---|---|
| `/pi:start` | Turn on Pi mode and print the in-conversation manual |
| `/pi:team` | Enter Pi mode: team or collaboration; plan, dispatch, review |
| `/pi:review` | Pi reviews the code read-only, Claude fixes, re-review until it passes |
| `/pi:steer` | Send a course correction into the running Pi without restarting it |
| `/pi:abort` | Abort the running Pi |
| `/pi:stop` | Stop the headless Pi, then ask whether to unbind |
| `/pi:connect` | Bind this conversation to an existing Pi session (pick a workspace, then a session) |
| `/pi:clear` | Remove the temporary `.pi-*` runtime files in this workspace |
| `/pi-pane` | Open the Pi output pane |
| `/pi-unbind` | Clear every Pi binding |

## Two modes

Both modes are started by `/pi:team`, and the difference is **who writes the code**.

- **Team mode** — Claude is the lead: it writes the plan, dispatches, reviews and commits. Pi writes all the core code; Claude only makes small patches.
- **Collaboration mode** — Claude and Pi are peers: both write code at the same time, and the file split is decided up front so they never touch the same file.

The mode is remembered only in the current conversation. Both modes write the same `.pi-start-task.txt`, so only one mode can be open in a workspace at a time. If you say outright that several Pis should work together, Claude skips the question and goes straight to [multiple members](#multiple-members).

### Team mode

Claude plans and reviews; Pi implements.

| | Claude | Pi |
|---|---|---|
| Plan | Writes the full plan, step by step | — |
| Core code | Only small patches to core code | All core code |
| Subagents | May spawn read-only subagents for review and code/architecture analysis | Spawns its own writers; Claude does not direct them |
| Review | Reads every diff itself | Reports each step as it finishes |
| Commit | Commits locally (never pushes) | Never stages, never pushes |

What happens, in order:

1. **Workspace.** Claude uses the path you named, or the current directory when it is a git repository that is not `$HOME`, and asks only when it cannot tell. `$HOME` is never used as a workspace.
2. **Plan first.** Claude calls `EnterPlanMode` and writes nothing and dispatches nothing until you approve. The plan names the workspace, numbered steps that can each be verified on their own, which files and interfaces each step touches, the risks, and the commands or tests that prove it works.
3. **Task brief.** On approval Claude writes `.pi-start-task.txt` next to the code, in your language: Pi's role, requirements, the approved plan verbatim, and your original request. You can read and edit this file by hand — it is what Pi is actually told to do.
4. **Branch, if you want one.** Claude asks before touching git. Not a repository → it offers to `git init -b pi/team` and commit a `baseline: before pi task` snapshot. Already a repository → it offers to switch to `pi/team`, committing any uncommitted work as `wip: before pi task` first. Decline and everything is edited in place with no commits at all.
5. **Dispatch.** `scripts/pi-dispatch.sh` starts the broker, which spawns `pi --mode rpc` and keeps it resident. A brand-new Pi session gets its ID from Pi itself; an existing one is resumed from the binding. Claude only continues on the `BOUND=` line — `BAD_TASK_MODE`, `NOT_BOUND`, `NO_SESSION` or `ALREADY_RUNNING` all mean stop and show you the output.
6. **Work.** Pi writes code, dispatches its own subagents, and reports after every step: how it was implemented, which files changed, where the key diffs are. While it runs you can steer it with `/pi:steer` instead of killing and restarting. Claude reads its own review subagents' results in the meantime, but must still read the code itself.
7. **Review.** `.pi-events.jsonl` holds everything: `message_end` carries Pi's reports, `tool_execution_end.result.structuredContent` carries command output and exit codes, and the closing `delegate_done` record gives `completed` / `aborted` / `failed` plus any error. Claude then reads `git status --short -- . ':(exclude).pi-*'`, `git diff --stat` and `git diff`, opens the key files to confirm the logic is real and not comments or fake data, and checks whether anything was changed outside the plan or quietly swallowed.
8. **Rework.** Problems go back in as an **appended** note in the same task brief, then the same dispatch command runs again with `bind` — no re-asking, no new session. Typo-level issues Claude patches itself and says so in the report.
9. **Wrap-up.** If you agreed to a branch, changes are committed to `pi/team` (never pushed, never `git add -A`). Then Claude offers `/pi:review` for a clean read-only second opinion before the final report.

### Collaboration mode

Two writers, one plan, zero overlap.

| | Claude | Pi |
|---|---|---|
| Plan | Writes the plan, including the file split | — |
| File split | Owns the decision and enforces it | Stays inside the files it was given |
| Writing | Starts writing its own files immediately after dispatch | Writes in the background at the same time |
| Conflicts | Raises them, and settles them | Stops and reports instead of changing your files |
| Review | Reviews Pi's files and the interfaces between them | Reviews its own share, reports the diffs |

What changes compared with team mode:

1. **The plan must contain a file split.** Every file is assigned to either Pi or Claude, with no overlap, and any file Claude is unsure about is raised with you before the plan is approved. This is the part that makes parallel writing safe, so it is not optional.
2. **The task brief has a different role and a `[File split]` section.** Pi is told it is a peer rather than a secretary, that it must change only the files marked as its own, and that it must stop and report — never edit its way in — when it wants to touch one of Claude's files or finds a conflict.
3. **Both sides write right after dispatch.** Claude does not wait: it writes its own share of the files while Pi works in the background, then reviews Pi's share and the interfaces after `PI_DONE`.
4. **Review adds ownership and conflict checks.** Besides the normal review, Claude verifies that Pi stayed inside its own files, did not overstep, and that no interface or file was fought over by both sides.
5. **Rework is per-owner.** A rework note sent to Pi covers only Pi's files; anything wrong on Claude's side Claude fixes directly.

Choose collaboration when the work splits cleanly by file (a frontend and a backend, a feature module and its tests, independent pages) and you want the wall-clock time of two writers. Choose team mode when the change is tightly coupled, when one file decides the whole design, or when you want a single accountable author for the core logic.

### Team vs collaboration

| | Team mode | Collaboration mode |
|---|---|---|
| Core code | Pi writes all of it | Both write their own share |
| Claude's edits | Small patches only | Full ownership of its files |
| File split | Not needed | Required, no overlap |
| Timing | Pi works, Claude reviews | Both work in parallel |
| Conflict handling | N/A | Claude raises it; Pi stops rather than edits |
| Rework scope | The whole task brief | Pi's files only |
| Session record | One Pi session | One Pi session |
| Git | Same: local commits only, never push | Same: local commits only, never push |

### Rules for both modes

- Pi dispatches its own subagents; Claude does not direct them.
- While Pi writes, Claude may spawn **read-only** subagents for code review and file/architecture analysis. Their conclusions are input, not the review itself — Claude reads the diff and the code.
- One workspace runs one Pi; one Pi belongs to exactly one Claude conversation. A conversation may bind several Pi sessions, and the pane shows the most recently bound one.
- Nothing is written and nothing is dispatched before the plan is approved, unless you explicitly say to just do it.
- Pi never runs `git add` or `git push`. Commits stay local, and only when you agreed to a repository/branch.
- Questions are asked through the engine's structured question UI, not as prose, so a mode or a split is a click rather than a paragraph.

### Multiple members

Disabled by default. Claude dispatches a single writer unless you explicitly ask for several, and even then only after a complete plan exists: goals and non-goals, a file/directory ownership table with no overlap, a separate worktree or directory plus its own task brief and acceptance commands per member, and a merge order with conflict handling and rollback.

If the plan is incomplete, ownership overlaps, or you have not approved it, Claude refuses and falls back to one writer. The cap is 5 members, each in its own workspace directory (`pi-team/<n>/`); a single directory still runs only one Pi. For from-scratch generation with no existing workspace — ten pages in different styles, say — 2–5 members are allowed, each writing only inside its own `pi-team/<n>/` directory, with the style matrix fixed in the plan first so Claude can consolidate and de-duplicate afterwards.

## Requirements

- [Pi](https://github.com/badlogic/pi-mono) — `pi` on `PATH`, driven over RPC
- Node.js ≥ 22 — runs the RPC broker and the control client
- `jq` — reads and edits the bindings file and Pi session headers
- `tac` (GNU coreutils) — reads the last user message for the `/pi:connect` session list
- `bash` — the dispatcher and control scripts are shell scripts
- `git` — optional, only for the branch and commit flow

No ACP adapter, no `acpx`.

## Install

```bash
claude plugin marketplace add linxuan-sys/cc-pi-team
claude plugin install pi@cc-pi-team
```

For local development, point the marketplace at the folder instead:
`claude plugin marketplace add /path/to/cc-pi-team`.

Then reload the plugins inside Claude Code:

```
/reload-plugins
```

## The pane

![With cc-skin-pro installed](docs/skin.png)

The pane is registered by the plugin itself and shows three kinds of entries: the task brief Claude sent, Pi's assistant text, and Pi's tool call titles. It does not show tool output or Pi's thinking.

When nothing is bound it doubles as a cheat sheet: a short command list with what each one does.

Tables, code fences and colours come from **cc-skin-pro**: the pane asks the skins plugin for a markdown renderer, and falls back to Claude Code's built-in markdown when skins is absent. Text still renders without it, but tables are not drawn. Install it first, then reload:

```bash
claude plugin marketplace add linxuan-sys/cc-skin-pro
claude plugin install skins@cc-skin-pro
claude plugin install cc-band-pro@cc-skin-pro   # optional: powerline bar with the Pi block
```

## How it works

```
Claude ──(pi-dispatch.sh → pi-rpc.mjs)──> pi --mode rpc (long-lived)
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
        events → .pi-events.jsonl    get_state → binding       session → ~/.pi/agent/sessions/<cwd>/<id>.jsonl
        (Claude reads)                (pi-bindings.json)        (the pane polls it every second)
```

- `pi-bindings.json` in the plugin root (`${CLAUDE_PLUGIN_ROOT}`) maps one Claude Code session id to a list of Pi session files. A conversation can bind several Pi sessions; each Pi session belongs to exactly one conversation.
- Each dispatch writes its runtime files into the workspace being worked on — `.pi-start-task.txt`, `.pi-review-task.txt`, `.pi-events.jsonl`, `.pi-events.stderr.log`, `.pi-pid`, `.pi-bound`, `.pi-done`, `.pi-rpc.sock`. They are safe to delete, and the task brief is meant to be read and edited by hand.
- `/pi:steer` and `/pi:abort` reach the broker over `.pi-rpc.sock`, which maps them to Pi's own `steer` and `abort` RPC commands. The Pi process itself is never restarted.
- Pi's session records stay in Pi's store (`~/.pi/agent/sessions`); the plugin only reads them.

## Layout

| Path | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Lets the folder act as its own marketplace |
| `commands/start.md` | `/pi:start` prompt: the manual and the entry point |
| `commands/team.md` | `/pi:team` prompt: mode choice, plan, both task briefs, dispatch, review, wrap-up |
| `commands/review.md` | `/pi:review` prompt: read-only review and fix loop |
| `commands/steer.md` | `/pi:steer` prompt: live course correction |
| `commands/abort.md` | `/pi:abort` prompt |
| `commands/stop.md` | `/pi:stop` prompt: process cleanup and unbinding |
| `commands/connect.md` | `/pi:connect` prompt: pick an existing Pi session |
| `commands/clear.md` | `/pi:clear` prompt: remove temporary `.pi-*` files |
| `hooks/hooks.json` | Points the engine at the code entry |
| `hooks/register.tsx` | Registers `/pi-pane` and `/pi-unbind`, polls and renders the pane |
| `scripts/pi-dispatch.sh` | Starts the broker and waits for `BOUND=` (`start` reads `.pi-start-task.txt`, `review` reads `.pi-review-task.txt`) |
| `scripts/pi-rpc.mjs` | Broker: spawns `pi --mode rpc`, forwards events, serves the control socket |
| `scripts/pi-ctl.sh` | `steer` / `abort` against the running broker |
| `vendor/pi-delegate/` | MIT-licensed RPC/JSONL skeleton adapted from LarryStanley/pi-delegate |
| `pi-bindings.json` | Binding table (created at runtime, git-ignored) |
| `types/index.d.ts` | Plugin state declaration |
| `tsconfig.json` | Editor and type-checking only. It extends `.claude-plugin/types`, which the engine generates per machine and which is not committed, so a fresh clone cannot run `tsc` until the engine has written it |

## Notes

- One workspace at a time.
- The pane keeps its entries in memory; the only file written inside the plugin folder is the bindings table.
- A single message over 3 MiB (a base64 screenshot, say) is skipped and the rest keeps flowing. A text block over 200k characters is truncated with an ellipsis.
- `/pi-unbind` clears every binding and takes no file lock: do not run it concurrently with `/pi:team` or `/pi:stop`.
- With one process running several conversations, the pane follows the current conversation's binding.
- On Windows the control socket and the process cleanup need a POSIX environment. Run everything (Claude Code included) inside WSL2; a native Windows shell has no Unix socket path for `.pi-rpc.sock` and no `/proc` for `/pi:stop`.
