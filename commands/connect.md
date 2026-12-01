---
description: Connect this conversation to an existing Pi session
argument-hint: [working directory]
---

Connect the current conversation to an existing Pi session. This only writes the binding: it does not start Pi, does not dispatch a task, and does not switch branches.

**Every question uses `AskUserQuestion`**; never ask in prose. Once you have an answer, continue within the same command.

## 1. Workspace

If this was entered from `/pi:team` or `/pi:review`, use the `<workspace>` the caller already decided on.

Otherwise: if `$ARGUMENTS` is non-empty → use it directly (expand `~` first; it must be an absolute path).
If empty → use `AskUserQuestion` to ask "Which workspace do you want to connect?":

- Options: "Current directory (`<cwd>`)" and "Cancel"; Other takes an absolute path.

## 2. List sessions

Replace `<workspace>` with the path from the previous step, leave `<number or empty>` empty for now, and run:

```bash
DIR="<workspace>"
DIR="${DIR%/}"
DIR="$(cd "$DIR" 2>/dev/null && pwd -P || printf '%s' "$DIR")"
N="<number or empty>"
n=0
FILE=""
while IFS=$'\t' read -r ts cwd f; do
  [ -n "$f" ] || continue
  n=$((n+1))
  if [ -n "$N" ]; then
    [ "$n" -eq "$N" ] && { FILE=$f; break; }
    continue
  fi
  q=$(tac "$f" 2>/dev/null | jq -r 'select(.type=="message" and .message.role=="user") | [.message.content[]? | select(.type=="text") | .text] | select(length > 0) | join(" ")' 2>/dev/null | head -1 | tr '\n\r\t' '   ' | cut -c1-60)
  [ -n "$q" ] || q="(no prompt)"
  rel=${cwd#"$DIR"/}; [ "$rel" = "$cwd" ] && rel=""
  [ -n "$rel" ] && prefix="[$rel/] " || prefix=""
  printf '%d. %s %s · %s%s\n' "$n" "${ts:5:5}" "${ts:11:5}" "$prefix" "$q"
done < <(
  for f in ~/.pi/agent/sessions/*/*.jsonl; do
    head -1 "$f" 2>/dev/null | jq -r --arg f "$f" --arg d "$DIR" '
      select(.cwd == $d) |
      [.timestamp, .cwd, $f] | @tsv' 2>/dev/null
  done | sort -r
)
if [ -n "$N" ]; then
  [ -n "$FILE" ] || { echo NOT_FOUND; exit 1; }
  [ -f "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" ] || printf '{}' > "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json"
  OTHER=$(jq -r --arg sid "$CLAUDE_CODE_SESSION_ID" --arg p "$FILE" 'to_entries[] | select(.key != $sid) | select((.value | if type=="array" then . else [.] end) | index($p)) | .key' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" 2>/dev/null | head -1)
  [ -n "$OTHER" ] && { echo OCCUPIED; exit 0; }
  jq --arg sid "$CLAUDE_CODE_SESSION_ID" --arg p "$FILE" '.[$sid] = (((.[$sid] // []) | if type=="array" then . else [.] end | map(select(. != $p))) + [$p])' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" > "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json.tmp" && mv "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json.tmp" "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" || { echo BIND_FAILED; exit 1; }
  echo "BOUND"
fi
```

- No output → say "This workspace has no Pi sessions", and stop.
- Exactly one → replace `<number or empty>` with `1` and run the same command again; it only counts as done on `BOUND`.
- Two or more → use `AskUserQuestion` to ask "Which session do you want to connect?":
  - Options: the first 3 listed rows, with label like `1. 11-22 03:44` and description taken from that row's prompt; Other takes a number.
  - Once you have the number, replace `<number or empty>` with it and run the same command again; it only counts as done on `BOUND`.

## 3. Done

**Done only on `BOUND`.** Bindings are additive: one Claude can hold several Pi sessions, and one Pi session belongs to exactly one Claude. `OCCUPIED` means another conversation already holds that session, so unbind it there first and come back; also paste `NOT_FOUND` / `BIND_FAILED` as-is and stop.

Reply with three lines:
  - Connected
  - `/pi-pane` shows this session's history
  - `/pi:team` or `/pi:review` uses it directly
