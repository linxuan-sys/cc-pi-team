---
description: Clear temporary Pi runtime files in this workspace
---

Clean up the `.pi-*` temporary files in the current workspace; leave `pi-bindings.json` alone, leave Pi's session history (`~/.pi/agent/sessions`) alone, and leave the numbered task files under `review/` alone.

## 1. Check

```bash
[ -S "$PWD/.pi-rpc.sock" ] && echo RUNNING || echo IDLE
```

- `RUNNING` → reply "Pi is still running; run `/pi:stop` first, then clean up", and stop.
- `IDLE` → continue.

## 2. Clean up

```bash
rm -f .pi-*
echo CLEARED
```

- On `CLEARED` → reply "Cleared the temporary files in the current workspace".
- On failure → paste the error and stop.
