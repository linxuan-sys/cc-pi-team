---
description: Pi mode: team or collaboration; plan, delegate, review
argument-hint: [requirement description]
---

# Pi mode (team / collaboration)

**Message sent by mistake / needs resending**: if the user says a message was sent by mistake, or wants it resent, and hands you the message, do not dispatch again; call `/pi:steer <message>` directly and send that message to the running Pi.

**Every question uses `AskUserQuestion`**, never prose; once you have an answer, continue in the same round.

## Mode (ask first)

If the user states outright that **several Pis** should work together, do not ask team or collaboration; go straight to **multiple members**.

Otherwise use `AskUserQuestion` to ask "Which mode should be enabled?": collaboration mode / team mode.

- **Team mode**: Claude sets the plan, dispatches, and reviews; Pi writes all the core code and Claude only makes small patches.
- **Collaboration mode**: the two sides are peers; Claude decides the file split, both write at the same time; Pi reports when done; Claude raises file conflicts.

The mode is only remembered in this conversation. Both modes share one `.pi-start-task.txt`, so only one can be open.

## Division of work (shared by both modes)

- Pi dispatches its own subagents; Claude does not direct them.
- While Pi writes code, Claude may spawn read-only subagents for code review and file/architecture analysis.
- Reviews must look at the diff and the code yourself; do not relay conclusions.
- One workspace runs one Pi; one Pi belongs to one Claude conversation; multiple members use multiple workspaces/directories.

## 0. Workspace

1. If the requirement contains a path (`~/...`, `/...`, `./...`) → use it.
2. If the current directory is a git repository and is not `$HOME` → use it.
3. If you cannot tell → use `AskUserQuestion` to ask "Which directory should this happen in?": options "Current directory (`<cwd>`)" and "Cancel", with Other taking an absolute path.

Once decided, `cd <workspace>`; every later command runs there. Never use `$HOME` as the workspace.

## 1. Plan + task brief

Call `EnterPlanMode`; write no code and dispatch nothing before the user approves. The plan must spell out:

- The workspace (absolute path) and the goal (acceptable/verifiable).
- Numbered steps, each with one separately verifiable output.
- Which files/interfaces each step changes; mark anything you are unsure about.
- Risks and how to verify (concrete commands or tests).

**Extra requirement for collaboration mode**: the plan must include a "file split" — which files belong to Pi, which belong to Claude, with no overlap; list the uncertain files and ask the user first.

### Multiple members (disabled by default)

Dispatch a single writer by default. Consider it only when the user explicitly asks for "multiple members", and only after a complete plan exists:

- Goals and non-goals;
- A file/directory ownership table with no overlap between members;
- Each member's worktree or separate directory, task brief, and acceptance commands;
- Merge order, conflict handling, and rollback.

If the plan is incomplete, ownership overlaps, or the user has not approved → refuse multiple members and fall back to one writer. The cap is 5 members, each with its own workspace; a single directory still runs only one Pi.

With no workspace / from-scratch generation (for example 10 web pages in different styles): 2–5 members are allowed, each creating its own `pi-team/<n>/` directory; write the style matrix into the plan first, have each member write only inside its own directory, and Claude consolidates and deduplicates the styles.

Once the user approves, **immediately** write the plan into the workspace's `.pi-start-task.txt`:

Write the chosen brief in the user's language; the templates below are in English.

```
[Role] I am Claude, you are this project's secretary; all the core coding is done by you, and I handle planning and review.
[Requirements]
1. Implement according to the plan below; dispatch subagents yourself (pi-subagents) without waiting for Claude's instructions.
2. After finishing each step, report at once: how you implemented it, which files changed, and where the key diffs are.
3. When everything is done, output: the list of changed files, the implementation approach, how to verify, and the remaining risks.
4. Do not make changes the plan does not mention; if you must deviate, stop first and explain why.
5. Do not stage and do not push: `git add` and `git push` are forbidden.
[Plan]
(the complete plan the user approved, pasted in verbatim)
[Original requirement]
(the user's original requirement)
```

Collaboration mode uses this brief (same filename, still `.pi-start-task.txt`):

```
[Role] We are in collaboration mode: you and I are peers, both writing code. I decide the file split, and you change only your share.
[Requirements]
1. Change only the files that are "yours"; do not touch the files that are "mine".
2. Report as soon as you finish: which files you changed, the key diffs, and how to verify.
3. Before touching my files, or if you find a conflict, stop and tell me; do not change them yourself.
4. Do not stage and do not push: `git add` and `git push` are forbidden.
[File split]
Yours (Pi): ...
Mine (Claude): ...
No overlap between the two.
[Plan]
(the complete plan the user approved)
[Original requirement]
(the user's original requirement)
```

## 2. Prepare the branch

Ask the user first:

- **Not a git repository** → `AskUserQuestion` asks "This directory is not a git repository; create one?": options "Create (pi/team)" / "Do not create, just edit".
  - Create → `git init -b pi/team`, commit the current directory (excluding `.pi-*`) as `baseline: before pi task`; stop if the commit fails.
  - Do not create → skip git; skip every later git step and edit the files directly.
- **Already a git repository** → `AskUserQuestion` asks "Create/switch to the pi/team branch?": options "Create/switch to pi/team" / "Do not create, edit on the current branch".
  - Yes → switch to `pi/team`, creating it if needed; if the switch fails, paste the error and stop. Uncommitted changes → commit as `wip: before pi task` (excluding `.pi-*`), and stop if the commit fails.
  - No → stay on the current branch, do not commit, and edit directly.

Commits stay local and are never pushed; when the user agreed to create a repository/branch, commit locally per section 6, otherwise do not commit.

## 3. Dispatch + bind

First check whether this conversation already has a binding record:

```bash
jq -e --arg sid "$CLAUDE_CODE_SESSION_ID" 'has($sid)' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" >/dev/null 2>&1 && echo "ALREADY_BOUND"
```

- On `ALREADY_BOUND` → use `AskUserQuestion` to ask "This conversation already has a binding; how should it be handled?": options "Keep using the binding for the current directory" / "Create a new one".
  - Keep using → pass `bind` only when the current workspace has a binding for the same directory; otherwise pass `new`.
  - Create a new one → pass `new`.
- No output → go straight on to the question below.

Use `AskUserQuestion` to ask "Should this be a new Pi session, or a binding to an existing one?":

- **New** → pass `new` as the second argument and start a brand-new Pi session.
- **Bind existing** → call the `/pi:connect` command (do not rewrite the session listing/binding logic here); once you see `BOUND`, come back and pass `bind` as the second argument.

On an unfamiliar repository, first confirm with `AskUserQuestion` "Allow loading local extensions?" (continue / cancel); cancel means stop.

Run this command: for a new session Pi generates the ID and the broker gets the session file through `get_state`; for an existing session it resumes from the ID in the binding. The broker stays resident as `pi --mode rpc`, writes the binding once it has the session file, and prints `BOUND=`. **It only counts as success on `BOUND=`**; on `BAD_TASK_MODE` / `NOT_BOUND` / `NO_SESSION` / `ALREADY_RUNNING` paste the output and stop.

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-dispatch.sh" "<workspace>" "<new|bind>" "start"
```

## 4. Wait for Pi to finish

While Pi runs, use `/pi:steer <instruction>` to steer and `/pi:abort` to stop; do not dispatch again.

Run this one with Bash `run_in_background`, and only move to step 5 after the exit notification arrives:

```bash
while [ ! -f .pi-done ] && kill -0 "$(cat .pi-pid 2>/dev/null)" 2>/dev/null; do sleep 2; done; echo PI_DONE
```

Multiple members: run it once per member directory, not only in the main workspace:

```bash
for d in pi-team/*/; do (cd "$d" && while [ ! -f .pi-done ] && kill -0 "$(cat .pi-pid 2>/dev/null)" 2>/dev/null; do sleep 2; done); done; echo PI_DONE
```

Collaboration mode: after dispatching, write the files that are yours first; Pi runs in the background, and you review Pi's files and the conflicts after `PI_DONE`.

## 5. Review

1. Read the workspace's `.pi-events.jsonl`: the assistant's text in `message_end` is the report; `tool_execution_end.result.structuredContent` holds command output and exit codes. The trailing `delegate_done` is the closing marker: `status` is `completed` / `aborted` / `failed`, and a non-empty `error` is an error Pi reported. If the last assistant entry's `stopReason` is `error`, paste `errorMessage` to the user verbatim and stop; do not continue reviewing.
2. With git: run `git status --short -- . ':(exclude).pi-*'`, `git diff --stat`, `git diff`; compare against `wip: before pi task` if it exists, otherwise look only at the files Pi reported. Without git: read each changed file according to Pi's report and run the project's tests.
3. Read the key files to confirm the logic is really implemented (not comments, placeholders, or fake data).
4. Check: whether the feature is implemented, whether original logic was deleted or exceptions swallowed, whether there are changes outside the plan, and whether the claimed tests were really run.
5. Collaboration mode checks in addition: whether Pi changed only its own share, whether it overstepped, and whether interfaces/files conflict; raise conflicts yourself first.

## 6. Rework / wrap-up

- Core problems → **append** the rework note to `.pi-start-task.txt`, then run the bash at the end of section 3 directly: use `bind` when the current workspace has a same-directory binding, otherwise use `new`; for multiple members, `cd` into that member's directory first. Do not go through the section 3 questions again.
- Collaboration mode: the rework note covers only the files Pi owns; change your own files directly.
- After each round of changes, commit locally only if the user agreed to create a repository/branch (never push). If the user did not agree, do not commit.
- Small problems (typos, formatting, non-core architecture issues) → fix them yourself and note in the report "this part was patched by me".
- After it passes: commit to `pi/team` only if the user agreed to create a repository/branch (excluding `.pi-*`, commit message `fix: <brief>`, no `git add -A`); if not, skip the commit and report directly.
- After wrapping up, use `AskUserQuestion` to ask "Enable review mode?": yes → do not delete the old binding, call the `/pi:review` command directly and create a clean new Pi session for the review; no → go to the section 7 report.

## 7. Report

- Verdict: success / partially done / failed
- Mode: team / collaboration; collaboration mode adds the file split and each side's changes
- What Pi did (step by step, one line each)
- Actual changes (files + added/removed lines, as the diff shows)
- Review findings (pass / problem list / what I patched)
- Risks and unfinished items

## Forbidden

- Team mode: writing core code for Pi; collaboration mode: changing files Pi owns, or having Pi change files you own
- Relaying Pi's conclusions without reading the code
- Moving on without `BOUND=`
- Running two headless Pis writing the same session at once
- Starting work before the plan is approved (except when the user says "just do it")
- Directing Pi's subagents
- After the user chose a branch, still changing or committing on main/master; pushing when the user did not agree to create a repository/branch
