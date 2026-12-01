---
description: Steer the running Pi dispatch
argument-hint: [steering instruction]
---

Send a steering instruction to the Pi that is currently running. Use `AskUserQuestion` for every question.

## 1. Find the running Pi

```bash
LIST=$(jq -r --arg sid "$CLAUDE_CODE_SESSION_ID" '.[$sid] // empty | if type=="array" then .[] else . end' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" 2>/dev/null)
[ -n "$LIST" ] || { echo NOT_BOUND; exit 0; }
WS=""
[ -S "$PWD/.pi-rpc.sock" ] && WS="$PWD"
if [ -z "$WS" ]; then
  while IFS= read -r FILE; do
    [ -f "$FILE" ] || continue
    CWD=$(head -1 "$FILE" | jq -r '.cwd // empty')
    [ -S "$CWD/.pi-rpc.sock" ] && WS="$CWD"
  done <<< "$LIST"
fi
[ -n "$WS" ] && echo "RUNNING=$WS" || echo "NOT_RUNNING"
```

- `NOT_BOUND` → reply "This conversation has no bound Pi session", and stop.
- `NOT_RUNNING` → reply "Pi is not running, so there is nothing to steer", and stop.
- `RUNNING` → continue to step 2.

## 2. Send the instruction

If `$ARGUMENTS` is empty → use `AskUserQuestion` to ask "What should Pi change?", with Other taking the instruction; continue once you have it.

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-ctl.sh" "<workspace>" steer "<instruction>"
```

- On `STEERED` → reply "Sent the steering instruction to Pi".
- On `NO_SOCKET` / `SEND_FAILED` / `BAD_MESSAGE` → paste as-is and stop.

Do not restart Pi, and do not dispatch the task again.
