# keel TUI (keel2 tui)

keel TUI is keel in your terminal, the way Claude Code is. Run `keel2` (or `keel2 tui`) while keel runs. It starts on
the project of the folder you are in, and on the KeelBot chat the dashboard has open. Switch the project or the chat
in one, and the other follows. What you do in keel TUI shows in the dashboard as "via keel TUI".

```
 keel v2 0.18.21 · ✓ claude · today 120k $0.84 · month 2.1M $14.20      ← keel itself: version, logins, spend
 ─────────────────────────────────────────────────────────────────
 KeelBot's answers, flow events and command output scroll here
 ─────────────────────────────────────────────────────────────────
 › Ask KeelBot, or / for commands
 [?] ask · shop · main · Refunds · ◆ 1 waiting here · ctx 41%            ← where you are
```

- **Modes**: the first word of the bottom line is KeelBot's mode: `[?] ask`, `[=/] edit`, `[-{] fix`, `[-<] side`.
  **Shift+Tab** or **Alt+Tab** switches to the next one (fix only while a gate waits), or `/mode <ask|edit|fix|side>`.
- **Typing**: Enter sends. **Alt/Option+Enter** or **Ctrl+J** adds a line (Shift+Enter where the terminal reports it).
  A paste of many lines becomes `[pasted 120 lines #1]` and goes to KeelBot whole. Tab completes commands and their
  arguments. `@` opens a picker over files, symbols and the flow's criteria (`@AC-2`).
- **History**: in an empty prompt **↑ / ↓** walk your earlier prompts of the project, newest first (the last 50, kept
  by keel, so they are the same after a restart and on another computer).
- **$EDITOR**: `/editor` or **Ctrl+X E** opens the prompt in `$VISUAL` / `$EDITOR`; what you save comes back.
- **!commands**: `!git status` runs a shell command in the project folder through keel's guard (a command that changes
  something waits for your OK; Ask mode only reads). Its output goes with your next question, once. `!` alone drops it.
- **Images**: a prompt that names an image (`shot.png`, an @mention, or a pasted image) sends it with the question to
  a model that can see it (Claude Code). Otherwise keel says why not.
- **Changed files**: after an answer in Edit, Fix or Side, a block lists the files that answer changed, with their
  diffs; an answer that changed nothing shows no block (0.18.21). `/changes` lists every file KeelBot changed in the
  chat. `/keep [path|all]` runs the checks, then keel commits.
- **/undo /redo**: `/undo` undoes KeelBot's last answer: every file it changed goes back, and your question comes back
  into the prompt. `/undo` again goes one answer further back; `/redo` brings it back until you send something new. It
  never runs git commands that throw work away, and it refuses (naming the files) when you changed them since.
  `/undo <file>` or `/undo all` puts only files back.
- **/compact**: KeelBot writes a real summary (objective, requirements, decisions, work state, next move, relevant
  files, exact commands and errors) and goes on from it in a fresh session; every message stays stored. A second
  `/compact` updates the summary. The **context meter** in the bottom line (`ctx 41%`) is yellow from 70%, red from 85%.
- **/chats** is a picker (title, last message, age, size; type to filter). **/rename <name>** names the open chat.
  **/export** writes it as Markdown into `.keel/chats/<id>.md`. **/new** starts a new chat.
- **Select to copy**: drag with the mouse and the text is copied ("copied N characters"); a double-click copies a word
  (a path or a URL is one word). `/copy` copies the last answer, `/copy 2` the block before it. Copying goes through the
  terminal (OSC 52), so it also works through docker exec and ssh, but not in macOS Terminal: there, `/mouse off` and
  select. Shift/Option + drag gives your terminal's own selection.
- **Permission cards**: KeelBot's questions are a choice right after the answer: Allow once, Allow … in this chat,
  Deny, Deny and say why (see [KeelBot](KeelBot)). KeelBot's buttons (start a flow, git, CI, database) are Yes / No.
- **The failure rule**: a failed command is not tried again unchanged; KeelBot offers the ways forward as a choice.
  After a failed button keel asks "It did not work. Find a fix?"; `/fix` sends the last error to KeelBot.
- **Working**: a spinner with a keel word (*Charting…*, *Tacking…*), seconds and tokens. **Esc** stops the turn.
  "✓ Finished in 4.2s · claude/sonnet · high" ends each turn.
- **Screen**: keel's name on top and the prompt at the bottom stay; the transcript scrolls (PgUp / PgDn, Shift+↑↓, the
  wheel, Home, End). Panels: **Ctrl+F** the flow rail, **Ctrl+A** the agents, **Ctrl+B** the Inbox, **Ctrl+O** follow
  the agent at work. Click an agent to follow it, or "◆ waiting" to answer it. `/clear` keeps the start screen.

**Commands** (`/help` lists them all, grouped):

| Group | Commands |
|---|---|
| Flows | `/project`, `/flow [workflow] [idea…]`, `/flows`, `/resume [n]`, `/stop [all\|n]`, `/run [manual\|important\|auto\|readonly]`, `/status`, `/next`, `/workflows`, `/create <workflow\|rule\|agent\|skill\|stack> [what]` |
| Gates | `/inbox`, `/approve [n]`, `/reject [n] <why>`, `/answer [choice \| q1=answer …]` |
| Look | `/jobs`, `/agent [n \| new <task>]`, `/live`, `/steps`, `/timeline`, `/diagram …`, `/rules`, `/skills`, `/skill …`, `/stacks`, `/stack …`, `/plugins`, `/budget`, `/dashboard` |
| KeelBot | `/model`, `/effort`, `/chats`, `/rename`, `/export`, `/compact`, `/fix`, `/new`, `/mode`, `/changes`, `/keep`, `/undo`, `/redo` |
| Screen | `/help`, `/panel`, `/clear`, `/copy [n]`, `/mouse [on\|off]`, `/editor`, `/quit` |

`/agent new <task>` starts an agent of your own in its own worktree and branch; a notice says when it is finished.
Plugins add commands, panels and whole modes (the Git plugin: `/git`, Ctrl+G; Code Review: `/review`). KeelBot's own
commands (`/gate`, `/where` …) go to KeelBot as they are.

Options: `keel2 tui -c /status -c /next` prints answers without opening the app; `--inline` (or `KEEL_TUI_INLINE=1`)
keeps the transcript in the terminal's scrollback; `--no-mouse` gives the mouse back to the terminal; `--profile`
times the start, API calls and frames. Colours: `NO_COLOR`, `KEEL_TUI_THEME=light`.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#keel-tui-keel2-tui) · [All pages](Home)
