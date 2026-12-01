---
description: Exit Pi mode: stop the running headless Pi, optionally unbind
argument-hint:
---

Exit Pi mode: stop the running headless Pi, then ask whether to unbind. Use `AskUserQuestion` for every question.

## 1. Read the bindings and stop the processes

This stops the current workspace plus every Pi workspace bound to this conversation; stop `$PWD` first, then walk the remaining bindings.

```bash
FILES=$(jq -r --arg sid "$CLAUDE_CODE_SESSION_ID" '.[$sid] // empty | if type=="array" then .[] else . end' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" 2>/dev/null)
[ -n "$FILES" ] || { echo NOT_BOUND; exit 0; }
# Dispatch runs in the current workspace, so stop this one first
PWD_STOPPED=0
if [ -S "$PWD/.pi-rpc.sock" ]; then
  bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-ctl.sh" "$PWD" abort >/dev/null 2>&1 || true
  sleep 3
  PID=$(cat "$PWD/.pi-pid" 2>/dev/null)
  if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null && tr '\0' ' ' < "/proc/$PID/cmdline" 2>/dev/null | grep -q 'pi-rpc.mjs'; then
    kill "$PID" 2>/dev/null
    sleep 1
  fi
  pkill -f "pi-rpc.mjs $PWD" 2>/dev/null || true
  echo "STOPPED=$PWD"
  PWD_STOPPED=1
fi
echo "$FILES" | while IFS= read -r FILE; do
  [ -f "$FILE" ] || { echo "STALE=$FILE"; continue; }
  ID=$(head -1 "$FILE" | jq -r '.id // empty')
  CWD=$(head -1 "$FILE" | jq -r '.cwd // empty')
  [ -n "$CWD" ] || CWD="$(dirname "$FILE")"
  [ "$PWD_STOPPED" = "1" ] && [ "$CWD" = "$PWD" ] && continue
  if [ -S "$CWD/.pi-rpc.sock" ]; then
    bash "${CLAUDE_PLUGIN_ROOT}/scripts/pi-ctl.sh" "$CWD" abort >/dev/null 2>&1 || true
    sleep 3
  fi
  PID=$(cat "$CWD/.pi-pid" 2>/dev/null)
  if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null && tr '\0' ' ' < "/proc/$PID/cmdline" 2>/dev/null | grep -q 'pi-rpc.mjs'; then
    kill "$PID" 2>/dev/null
    sleep 1
  fi
  pkill -f "pi-rpc.mjs $CWD" 2>/dev/null || true
  sleep 1
  if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null; then echo "STILL_RUNNING=$ID"; else echo "STOPPED=$ID"; fi
  echo "REOPEN=cd $CWD && pi --session $ID"
done
```

- On `NOT_BOUND` → reply "There was no binding anyway; exited", and stop.
- On `STOPPED` / `STILL_RUNNING` / `STALE` / `NO_ID` → continue to step 2.
- `STALE` means the binding row is still there but the session file is gone: do not kill anything, just ask whether to unbind.

## 2. Ask whether to unbind

Use `AskUserQuestion` to ask "Remove the bindings for this conversation?": options "Unbind" / "Keep them and just exit".

- **Unbind**:

```bash
jq --arg sid "$CLAUDE_CODE_SESSION_ID" 'del(.[$sid])' "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json" > "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json.tmp" && mv "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json.tmp" "${CLAUDE_PLUGIN_ROOT}/pi-bindings.json"
```

- **Keep them**: do nothing.

## 3. Report

- Stopped (or it was not running to begin with)
- Bindings: removed / kept
- Manual reopen: print each `REOPEN=...` command from step 1 to the user verbatim (`cd <cwd> && pi --session <ID>`)
- From here on Claude writes the code itself and dispatches nothing further
