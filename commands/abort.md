---
description: Abort the running Pi dispatch
---

Stop the Pi that is currently running. Use `AskUserQuestion` for every question.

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
- `NOT_RUNNING` → reply "Pi was not running anyway", and stop.
- `RUNNING` → continue to step 2.

## 2. Abort

Use `AskUserQuestion` to ask "Abort the running Pi?": options "Abort" / "Cancel".

- **Cancel** → stop.
- **Abort**:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-ctl.sh" "<workspace>" abort
cat "<workspace>/.pi-done" 2>/dev/null
```

- On `ABORTED` → reply "Aborted; Pi will exit after wrapping up"; once `.pi-done` appears, its status is authoritative.
- On `NO_SOCKET` → reply "Pi was not running anyway".
