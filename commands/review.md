---
description: Review code with Pi (read-only task), fix and re-review until it passes
---

Pi has all of its own tools and MCP servers; "read-only workspace" is only written into the task brief. `pi --mode rpc` runs tools automatically, and `--approve` additionally loads the project's local extensions and settings; warn the user first on an unfamiliar repository.

**Message sent by mistake / needs resending**: if the user says a message was sent by mistake, or wants it resent, and hands you the message, do not dispatch again; call `/pi:steer <message>` directly and send that message to the running Pi.

## Workspace and scope

The workspace is the current directory, and every later command runs there.

Use `AskUserQuestion` to ask "What is the review scope?":

- The whole repository
- The latest commit (Git repositories only)
- Other, for a specific folder or file

Do not offer "the latest commit" when this is not a git repository.

**Every question uses `AskUserQuestion`**, never prose; once you have an answer, continue in the same round.

## 0. Mode

Ask with `AskUserQuestion` in order, one question at a time:

1. **Mode**: auto-fix / report only.
2. **Granularity**:
   - Fine: find every hazard and bug, point out redundancy, may suggest optimizations (suggestions only).
   - Medium: only find hazards and bugs, do not suggest new features.
   - Coarse: only find severe bugs that affect usage.
3. **Parallel review**: single review / parallel review (one Pi session each for correctness, boundaries and exceptions, performance and resources, with three runtime directories `review/review1`, `review/review2`, `review/review3` in the workspace holding only `.pi-*` runtime files, at roughly 3x the tokens).
4. If **single review** was chosen: ask "Maximum rounds" — weak 1 round / medium 3 rounds / strong 5 rounds.
   If **parallel review** was chosen: ask "Enable mad mode?" —
   - Disabled: all three directions must pass for the review to pass;
   - Enabled: after all three directions pass, bring in one brand-new reviewer for a full final review; fix whatever he rejects, then have the same reviewer re-review, until he passes — do not swap in a new reviewer on every failure.

Mode and round count are only remembered in this conversation and are not written to any file.

## 1. Prepare the repository

First ask the user (`AskUserQuestion`):

- **Not a git repository** → "Create one?": create (pi/team) / do not create, review directly.
  - Create → `git init -b pi/team`, commit the current directory (excluding `.pi-*`) as `baseline: before pi review`; stop if the commit fails.
  - Do not create → skip git; review within the selected scope.
- **Already a git repository** → "Create/switch to the pi/team branch?": create/switch to pi/team / do not create, review on the current branch.
  - Yes → switch to `pi/team`, creating it if needed; if the switch fails, paste the error and stop. No HEAD → report `NO_HEAD` and stop; uncommitted changes → commit as `wip: before pi review` (excluding `.pi-*`), and stop if that fails.
  - No → stay on the current branch; no HEAD → report `NO_HEAD` and stop; do not commit.
- Commit locally only, never push.

## 2. Task brief

Write it to `.pi-review-task.txt` in the workspace (kept here so you can edit it by hand):

Write the brief in the user's language; the template below is in English.

```
[Role] I am Claude, you are an independent code reviewer. You do not change code, you only find problems.
[Task] Use the code-review skill to review: <selected scope: whole repository / latest commit (git show HEAD) / given path>
[Permissions] All tools available: you may read files, run commands, and write temporary scripts (under /tmp).
But the workspace is read-only: modifying, creating, or deleting any file in the project is forbidden.
[Requirements]
1. Confirm the scope first (whole repository / git show HEAD / given path), then read the relevant files one by one; do not rely on a diff summary alone.
2. Focus on: logic errors, boundary conditions, swallowed exceptions, resource leaks, concurrency races, performance problems, security risks, dead code and unused variables, and deviations from project conventions.
3. Every problem must point to a concrete file:line; mark anything uncertain as "to be confirmed"; do not invent.
4. Do not change code, and do not give whole-block rewrites; give only the problem and the suggested fix.
5. If the user agreed to create a repository/branch, I will commit to the local `pi/team` after fixing (no push); if not, nothing is committed. When re-reviewing, compare the repository first with git status / git log --oneline -3 / git show HEAD. Under no circumstances may you create branches, commit, stage, or push (git add / git commit / git push are forbidden).
6. Review granularity: <the section chosen before starting, written here verbatim: fine / medium / coarse>
[Output]
Sorted by severity (blocking / important / minor / suggestion), each entry:
- file:line — the problem — why it is a problem — suggested fix
Finally give a verdict: pass / pass with conditions / fail.
```

Report-only mode: replace item 5 with "This run reports only: no fixing and no committing; do not organize the output by fix rounds."

**Archiving task briefs**: name them `.pi-review-task-<reviewer>-<round>.txt` — single review uses `review/.pi-review-task-main-1.txt`; parallel review uses `review/review1/.pi-review-task-review1-1.txt`, `review/review2/.pi-review-task-review2-1.txt`, `review/review3/.pi-review-task-review3-1.txt`. Create a fresh file each round, **never overwrite an older file**; before dispatching, copy it to `.pi-review-task.txt` in that runtime directory (dispatch reads that fixed name) and keep the numbered file as an archive.

## 3. Dispatch + bind

If this review came from `/pi:team` or `/pi:connect`: **do not delete the old binding** (one conversation may hold several), **just create a new review session** and skip the binding questions below; the old session stays in the binding table and the pane can switch back to it.

If **parallel review** was chosen this time: skip the binding questions below and create a new session (`new`) for each direction, with three runtime directories `review/review1`, `review/review2`, `review/review3` in the workspace (worktrees are unnecessary; write the real repository's absolute path into the task brief, and Pi only reads there).

First check whether this conversation already has a binding record:

```bash
jq -e --arg sid "$CLAUDE_CODE_SESSION_ID" 'has($sid)' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" >/dev/null 2>&1 && echo "ALREADY_BOUND"
```

- On `ALREADY_BOUND` → use `AskUserQuestion` to ask "This conversation already has a binding; how should it be handled?": "Keep using the binding for the current directory" / "Create a new one".
  - Keep using → pass `bind` only when the current workspace has a binding for the same directory; otherwise pass `new`.
  - Create a new one → pass `new`.
- No output → go straight on to the question below.

Use `AskUserQuestion` to ask "Should this be a new Pi session, or a binding to an existing one?":

- **New** → pass `new` as the second argument.
- **Bind existing** → call the `/pi:connect` command; once you see `BOUND`, come back and pass `bind` as the second argument.

On an unfamiliar repository, first confirm with `AskUserQuestion` "Allow loading local extensions?" (continue / cancel); cancel means stop.

Run this command: for a new session Pi generates the ID and the broker gets the session file through `get_state`; for an existing session it resumes from the ID in the binding. The broker stays resident as `pi --mode rpc`, writes the binding once it has the session file, and prints `BOUND=`. **It only counts as success on `BOUND=`**; on `BAD_TASK_MODE` / `NOT_BOUND` / `NO_SESSION` / `ALREADY_RUNNING` paste the output and stop.

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-dispatch.sh" "$PWD" "<new|bind>" "review"
```

Parallel review: replace `$PWD` with the matching `review/reviewN`; dispatch each direction separately — do not use the main workspace for all of them, or they hit `ALREADY_RUNNING`.

## 4. Wait for Pi to finish

While Pi runs, use `/pi:steer <instruction>` to steer and `/pi:abort` to stop; do not dispatch again.

Run this one with Bash `run_in_background`, and only move to step 5 after the exit notification arrives:

```bash
while [ ! -f .pi-done ] && kill -0 "$(cat .pi-pid 2>/dev/null)" 2>/dev/null; do sleep 2; done; echo PI_DONE
```

Parallel review: run it once per directory under `review/review*/`, not only in the main workspace:

```bash
for d in review/review*/; do (cd "$d" && while [ ! -f .pi-done ] && kill -0 "$(cat .pi-pid 2>/dev/null)" 2>/dev/null; do sleep 2; done); done; echo PI_DONE
```

## 5. Verify

1. Read `.pi-events.jsonl`: the assistant's text in `message_end` is the report; `tool_execution_end.result.structuredContent` holds command output and exit codes. The trailing `delegate_done` is the closing marker: `status` is `completed` / `aborted` / `failed`, and a non-empty `error` is an error Pi reported. If the last assistant entry's `stopReason` is `error`, paste `errorMessage` to the user verbatim and stop.
2. Open each `file:line` one by one and verify it: keep the ones that hold up, and mark the wrong ones "verified: false positive".
3. Write "what Pi reported" and "what I verified" separately.
4. Before changing anything, confirm three times over: will this bug really trigger, and is the change really necessary; do not blindly apply Pi's whole list.

## 6. Loop

- **Parallel review (mad mode disabled)**: create `review/` in the workspace with three runtime directories `review1/`, `review2/`, `review3/` (holding only `.pi-*` runtime files; one runtime directory can run only one Pi, because the `.pi-*` filenames are fixed and would overwrite each other; worktrees are unnecessary; write the real repository's absolute path into the task brief, and Pi only reads there), each with its own `.pi-review-task.txt`; dispatch with that runtime directory, and read its own `.pi-events.jsonl` and `.pi-done`; all three directions must pass for the review to pass. If one direction fails, fix it and send that direction back for re-review.
- **Parallel review + mad mode**: after all three directions pass, open one brand-new reviewer for a full final review (reviewing the whole repository); fix whatever he rejects, then have **the same** reviewer re-review, until he passes. Do not swap in a new reviewer after the first failure, which would grow the roster of reviewers.
- **Single review**: at most the number of rounds chosen before starting (weak 1 / medium 3 / strong 5); if it still has not passed at the limit, stop and report honestly.
- **Report-only mode**: after verifying, go through each item for the user: whether it holds up, the evidence (file:line), and the suggested fix; then stop. If the user says "fix it" → follow the automatic steps below to fix, commit, and re-review.
- **Common steps for the automatic mode**:
  1. Commit to the local `pi/team` only when the user agreed to create a repository/branch; otherwise do not commit. Commit message `fix: review round <n>`, excluding `.pi-*`, no push; if HEAD did not change, do not re-run sections 3 and 4.
  2. Write the problem list and the fix notes into the next `.pi-review-task-<reviewer>-<n+1>.txt`, then copy it to `.pi-review-task.txt`; **do not overwrite older files**, keep the numbered ones as archives.
  3. **Immediately** run the bash at the end of section 3: for single review and re-review, use `bind` when the current directory has a same-directory binding, otherwise use `new`; **the first mad-mode final review must use `new`** (a brand-new reviewer), and only the later re-reviews with that same reviewer use `bind`. Do not go through the section 3 questions again. Verify, fix again; commit again only if the user agreed to create the branch.
  4. Ask nothing mid-way and do not report every round; stop only when it passes, when the round limit is reached, or when the user must make the call.
  5. Report once at the end: how many rounds, what was fixed each round, the final verdict, and remaining problems.

## 7. Report

- Verdict: pass / pass with conditions / fail
- How many rounds, and what was fixed in each
- What Pi reported vs. what I verified (call out the false positives)
- Remaining problems and risks
