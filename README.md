# pi

![Pi output pane](docs/pi.png)

A Claude Code plugin that lets Claude lead and Pi write the code, with Pi's live output rendered in a side pane.

## What it does

- `/pi:start` — enable Pi mode and read the plugin manual
- `/pi:team` — Pi mode: team or collaboration; Claude plans, Pi implements, Claude reviews and commits
- `/pi:review` — Pi reviews code read-only, Claude fixes, re-review until it passes
- `/pi:steer` — send a course correction to the running Pi (no restart)
- `/pi:abort` — abort the running Pi
- `/pi:stop` — stop the headless Pi, then ask whether to unbind
- `/pi:connect` — connect this conversation to an existing Pi session (asks for the working directory, lists sessions, you pick one)
- `/pi-pane` — open the Pi output pane
- `/pi-unbind` — clear all Pi bindings
- `/pi:clear` — clear temporary Pi runtime files in this workspace

## Requirements

- [Pi](https://github.com/badlogic/pi-mono) (`pi` on `PATH`) — driven over RPC (`pi --mode rpc`)
- Node.js ≥ 22 — runs the RPC broker
- `jq` — reads and edits the bindings file and Pi session headers
- `tac` (GNU coreutils) — reads the last user message for the `/pi:connect` list

No ACP adapter and no `acpx`: the plugin drives Pi's own RPC mode and reads its session file.

## Install

```bash
claude plugin marketplace add linxuan-sys/cc-pi-team
claude plugin install pi@cc-pi-team
```

Local development (before pushing): use the folder path instead —
`claude plugin marketplace add /path/to/cc-pi-team`.

Then reload plugins in Claude Code:

```
/reload-plugins
```

## Look

![With cc-skin-pro installed](docs/skin.png)

The second screenshot is the pane with **cc-skin-pro** installed: tables, code fences and colours are drawn by the skin's markdown renderer. Without cc-skin-pro the pane falls back to Claude Code's built-in markdown — text still shows, but tables are not drawn.

Install cc-skin-pro first, then reload:

```bash
claude plugin marketplace add linxuan-sys/cc-skin-pro
claude plugin install skins@cc-skin-pro
claude plugin install cc-band-pro@cc-skin-pro   # optional: the powerline bar with the Pi block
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

- The bindings file `pi-bindings.json` in the plugin root (`${CLAUDE_PLUGIN_ROOT}`) maps one Claude Code session id
  to a list of Pi session files. A conversation can bind several Pi sessions; each Pi session belongs to exactly
  one conversation. The pane shows the most recently bound one.
- Runtime files `.pi-start-task.txt`, `.pi-review-task.txt`, `.pi-events.jsonl`, `.pi-events.stderr.log`,
  `.pi-pid`, `.pi-bound`, `.pi-done` and `.pi-rpc.sock` are created in the working directory of each dispatch,
  so you can read and edit the task book by hand. They are safe to delete. `/pi:steer` and `/pi:abort` talk to
  the running broker over `.pi-rpc.sock`; the broker maps them to Pi's `steer` / `abort` RPC commands.
  Pi's own session records stay in Pi's session store (`~/.pi/agent/sessions`), which the plugin only reads.

## Layout

| Path | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Lets the folder act as its own marketplace |
| `commands/start.md` | `/pi:start` prompt: the Pi plugin manual and entry |
| `commands/team.md` | `/pi:team` prompt |
| `commands/review.md` | `/pi:review` prompt |
| `commands/steer.md` | `/pi:steer` prompt: send a live course correction |
| `commands/abort.md` | `/pi:abort` prompt |
| `commands/clear.md` | `/pi:clear` prompt: remove temporary `.pi-*` files |
| `commands/stop.md` | `/pi:stop` prompt |
| `commands/connect.md` | `/pi:connect` prompt: pick an existing Pi session to bind |
| `hooks/hooks.json` | Points the engine at the code entry |
| `hooks/register.tsx` | Registers `/pi-pane` and `/pi-unbind`, polls and renders the pane |
| `scripts/pi-dispatch.sh` | Starts the RPC broker, waits for its binding (`start` reads `.pi-start-task.txt`, `review` reads `.pi-review-task.txt`) |
| `scripts/pi-rpc.mjs` | Broker: spawns `pi --mode rpc`, forwards events, serves the control socket |
| `scripts/pi-ctl.sh` | `steer` / `abort` against the running broker (`/pi:steer`, `/pi:abort`) |
| `vendor/pi-delegate/` | MIT-licensed RPC/JSONL skeleton adapted from LarryStanley/pi-delegate |
| `pi-bindings.json` | Binding table (created at runtime, git-ignored) |
| `types/index.d.ts` | Plugin state declaration |
| `tsconfig.json` | Editor/type-checking configuration only. It extends `.claude-plugin/types`, which the engine generates on each machine and which is not committed — a fresh clone cannot run `tsc` until the engine has written it |

## Notes

- The pane shows the task Claude sent, Pi's assistant text, and Pi's tool call
  titles (not tool output, not thinking).
- One workspace at a time.
- The pane keeps entries in memory; the only file written in the plugin folder is the bindings file.
  Each dispatch also writes its `.pi-*` runtime files in the target workspace, for you to inspect and edit.
- A single message over 3 MiB (a base64 screenshot, say) is skipped and the rest keeps flowing. A text block over 200k characters is truncated with an ellipsis.
- `/pi-unbind` clears every binding and takes no file lock: don't run it concurrently with `/pi:team` or `/pi:stop`.
- One process with several conversations: the pane follows the current conversation's binding.
- Tables are drawn by the skins plugin; without it the pane falls back to plain markdown.

---

# pi（中文）

一个 Claude Code 插件：Claude 领航、Pi 写核心代码，Pi 的实时输出显示在右侧侧边栏。

## 命令

- `/pi:start` —— 开启 Pi 模式并读插件说明书
- `/pi:team` —— Pi 模式：团队或协同；Claude 出计划，Pi 实现，Claude 审核并提交
- `/pi:review` —— Pi 只读审查代码，Claude 按结论修复，再审直到通过
- `/pi:steer` —— 给正在跑的 Pi 发一句纠偏指令，不用重启
- `/pi:abort` —— 叫停正在跑的 Pi
- `/pi:stop` —— 停掉 headless Pi，然后问是否解绑
- `/pi:connect` —— 连接一段已有的 Pi 会话（先问工作目录，列出该目录下所有会话，你选一条）
- `/pi-pane` —— 打开 Pi 输出面板
- `/pi-unbind` —— 清空所有 Pi 绑定
- `/pi:clear` —— 清理当前工作区的临时 Pi 文件

## 依赖

- [Pi](https://github.com/badlogic/pi-mono)（`pi` 在 `PATH` 里）—— 用 RPC 长连接驱动（`pi --mode rpc`）
- Node.js 22 及以上 —— 运行 RPC broker
- `jq` —— 读写绑定表和 Pi 会话头
- `tac`（GNU coreutils）—— 读取最后一条用户消息，用于 `/pi:connect` 列表

不需要 ACP 适配器，也不需要 `acpx`：插件直接驱动 Pi 的 RPC 模式，再读它的会话文件。

## 安装

```bash
claude plugin marketplace add linxuan-sys/cc-pi-team
claude plugin install pi@cc-pi-team
```

本地开发（推送前）用文件夹路径代替：
`claude plugin marketplace add /path/to/cc-pi-team`。

然后在 Claude Code 里重载插件：

```
/reload-plugins
```

## 外观

第二张图是装了 **cc-skin-pro** 的效果：表格、代码块、配色都交给皮肤的 markdown 渲染器。没装 cc-skin-pro 时，面板退回 Claude Code 内置的 markdown——文字照常显示，但**表格不画**。

先装 cc-skin-pro，再重载插件：

```bash
claude plugin marketplace add linxuan-sys/cc-skin-pro
claude plugin install skins@cc-skin-pro
claude plugin install cc-band-pro@cc-skin-pro   # 可选：带 Pi 块的 powerline 状态栏
```

## 工作原理

```
Claude ──(pi-dispatch.sh → pi-rpc.mjs)──> pi --mode rpc（常驻）
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
        事件 → .pi-events.jsonl    get_state → 绑定表           会话 → ~/.pi/agent/sessions/<工作区>/<id>.jsonl
        （Claude 读取）            （pi-bindings.json）          （面板每秒读一次）
```

- 插件根目录（`${CLAUDE_PLUGIN_ROOT}`）下的绑定表 `pi-bindings.json` 把「一个 Claude Code 会话 ID」映射到
  「一组 Pi 会话文件」。一个对话可以绑多条 Pi 会话；每条 Pi 会话只属于一个对话。面板显示最近绑定的那条。
- 每次派单会在工作区生成 `.pi-start-task.txt`、`.pi-review-task.txt`、`.pi-events.jsonl`、`.pi-events.stderr.log`、`.pi-pid`、`.pi-bound`、`.pi-done`、`.pi-rpc.sock`，都是临时文件，可随时删；任务书可以直接手动改。`/pi:steer` 和 `/pi:abort` 通过 `.pi-rpc.sock` 让 broker 向 Pi 发 `steer` / `abort`。Pi 自己的会话记录仍在 `~/.pi/agent/sessions`，插件只读不搬。

## 目录结构

| 路径 | 作用 |
|---|---|
| `.claude-plugin/plugin.json` | 插件清单 |
| `.claude-plugin/marketplace.json` | 让这个目录本身能当市场被安装 |
| `commands/start.md` | `/pi:start` 的提示词：Pi 插件说明书与入口 |
| `commands/team.md` | `/pi:team` 的提示词 |
| `commands/review.md` | `/pi:review` 的提示词 |
| `commands/steer.md` | `/pi:steer` 的提示词：给运行中的 Pi 发纠偏指令 |
| `commands/abort.md` | `/pi:abort` 的提示词 |
| `commands/clear.md` | `/pi:clear` 的提示词：清理临时 `.pi-*` 文件 |
| `commands/stop.md` | `/pi:stop` 的提示词 |
| `commands/connect.md` | `/pi:connect` 的提示词：挑一条已有 Pi 会话绑上来 |
| `hooks/hooks.json` | 指向代码入口 |
| `hooks/register.tsx` | 注册 `/pi-pane`、`/pi-unbind`，轮询并渲染面板 |
| `scripts/pi-dispatch.sh` | 启动 RPC broker 并等它写绑定（`start` 读协作任务书，`review` 读审核任务书） |
| `scripts/pi-rpc.mjs` | broker：拉起 `pi --mode rpc`、转发事件、提供控制 socket |
| `scripts/pi-ctl.sh` | 对运行中的 broker 发 `steer` / `abort`（`/pi:steer`、`/pi:abort`） |
| `vendor/pi-delegate/` | 改编自 LarryStanley/pi-delegate 的 MIT 源码片段 |
| `pi-bindings.json` | 绑定表（运行时生成，已被 .gitignore 忽略） |
| `types/index.d.ts` | 插件状态声明 |
| `tsconfig.json` | 只给编辑器和类型检查用，运行时不参与。它 extends 的 `.claude-plugin/types` 由引擎在本机生成、不随仓库分发，新克隆要先让引擎生成才能跑 `tsc` |

## 说明

- 面板显示三类内容：Claude 发出的任务书、Pi 的正文、Pi 的工具调用标题
  （不显示工具输出，也不显示思考过程）。
- 同一时间只支持一个工作区。
- 面板内容全部在内存里；插件文件夹里只写绑定表；每次派单的 `.pi-*` 运行时文件写在目标工作区，方便查看和手动改任务书。
- 单条消息超过 3 MiB（比如 base64 截图）会被跳过，后续内容照常。正文超过 20 万字符会截断并加省略号。
- 一个进程多个对话时，面板跟随当前对话的绑定。
- 表格由 skins 插件渲染；没有 skins 时退回普通 markdown。
- `/pi-unbind` 会清空整张绑定表，且不带文件锁；不要和 `/pi:team`、`/pi:stop` 并发执行。
